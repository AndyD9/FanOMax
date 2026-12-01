# Phase 7 : bascule de FanOMax aux commandes

> Principe : **un canal à la fois**, et un retour arrière en une commande à chaque étape.
> Toutes les commandes se lancent dans un **terminal administrateur**, depuis le dossier du projet (`cd $HOME\Documents\DEV\FanControl`).
> Les fichiers `docs\phase7\*.json` sont des configurations complètes, testées automatiquement (`Phase7ConfigFiles_AreValid_AndMatchTheHardware`). Le service les applique à chaud, sans redémarrage.

## Retour arrière (à tout moment)

```powershell
Copy-Item docs\phase7\etape-0-fantome.json C:\ProgramData\FanOMax\config.json -Force
```
FanOMax repasse en mode fantôme et rend immédiatement au BIOS les sorties qu'il pilotait. En dernier recours : `Stop-Service FanOMax`, ou redémarrer le PC (TROUBLESHOOT.md §1).

## Étape 0 : préparation

1. **Mettre à jour le service** (démarrage en douceur, ventilation fixe pour l'identification) :
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\install-service.ps1
   ```
2. **Appliquer la configuration de départ** (mode fantôme, cible CPU 69 °C) :
   ```powershell
   Copy-Item docs\phase7\etape-0-fantome.json C:\ProgramData\FanOMax\config.json -Force
   ```
3. **FanControl** : le laisser fermé et **désactiver son démarrage automatique** (Gestionnaire des tâches → Applications de démarrage, ou dans ses paramètres). Tant qu'il tourne, FanOMax refuse de piloter.
4. **Espace disque** : libérer de la place sur `C:` (2,6 % libres le 2026-10-09).

## Étape 1 : vérifier le BIOS (filet de sécurité)

Au redémarrage, entrer dans l'UEFI (touche `F2` ou `Suppr` sur ASRock), menu **H/W Monitor** :
1. **Courbes des ventilateurs** (CPU_FAN1, CHA_FAN…) : elles doivent réagir à la température CPU, de façon raisonnable (par exemple 50 % vers 50 °C, 100 % vers 75–80 °C). Ni « Silent » extrême, ni arrêt complet. C'est ce que tu retrouveras chaque fois que FanOMax rend la main.
2. **Noter, pour chaque prise** (CPU_FAN1, CPU_FAN2/WP, CHA_FAN1/WP, CHA_FAN2/WP, CHA_FAN3/WP) : y a-t-il un ventilateur, son régime affiché, et ce qui y est branché (ventirad, hub).
3. Prendre une photo de ces écrans, puis quitter sans rien modifier.

## Étape 2 : identifier les canaux

Trois canaux ont un ventilateur qui tourne : **Fan #1** (jusqu'à ≈ 3 060 RPM), **Fan #2** (≈ 1 670 RPM), **Fan #7** (≈ 1 500 RPM). Pour chacun, FanOMax le met **seul** à 100 % ; les autres restent au BIOS.

```powershell
Copy-Item docs\phase7\etape-1-identifier-fan1.json C:\ProgramData\FanOMax\config.json -Force
```
Attendre 10 s, regarder et écouter : **quel ventilateur accélère** ? (ventirad, ventilateurs du hub, autre). Puis :
```powershell
Copy-Item docs\phase7\etape-1-identifier-fan2.json C:\ProgramData\FanOMax\config.json -Force
```
```powershell
Copy-Item docs\phase7\etape-1-identifier-fan7.json C:\ProgramData\FanOMax\config.json -Force
```
Et pour finir, retour au mode fantôme :
```powershell
Copy-Item docs\phase7\etape-0-fantome.json C:\ProgramData\FanOMax\config.json -Force
```

Le journal confirme chaque étape : `Groupe Identification Fan #1 : — → Fixed`.

**Si un ventilateur n'a réagi à aucun des trois** (constaté le 2026-10-09) : il est sans doute branché sur un canal **sans régime remonté** (Fan #3, #4 ou #5 : pilotables, mais 0 RPM affiché). Même méthode avec `etape-1-identifier-fan3.json`, `fan4` et `fan5`, puis retour à `etape-0-fantome.json`. S'il ne réagit à aucun canal, il est alimenté directement (Molex/SATA, alimentation) et n'est pas pilotable par la carte mère.

➡️ **Me transmettre** : canal → ventilateur(s) observé(s), et les notes du BIOS. Je prépare alors les fichiers des étapes suivantes.

### Résultat de l'identification (2026-10-09)

| Canal | Ventilateur | Courbe BIOS au repos |
|---|---|---|
| Fan #1 (`control/0`) | **Ventirad** (≈ 3 060 RPM max) | ≈ 49 % |
| Fan #2 (`control/1`) | **Haut, 2 ventilateurs en hub**, extraction (≈ 1 670 RPM max, régime d'un seul des deux) | ≈ 68 % |
| Fan #3 (`control/2`) | rien | — |
| Fan #4 (`control/3`) | **Avant, hub de 3 ventilateurs**, admission. **Aucun régime remonté** (0 RPM affiché) | ≈ 46–55 % |
| Fan #5 (`control/4`) | rien | — |
| Fan #7 (`control/6`) | **Arrière**, extraction (≈ 1 500 RPM max) | ≈ 30 % |

Écriture à 100 % et retour au BIOS vérifiés sur Fan #1, #2, #7 (09:21–09:22), puis #2, #7, #3, #4, #5 (11:42–11:49), en observant le boîtier, avec le tableau de bord sur « Tous les canaux ».

> La première identification (09:21) était incomplète : seuls les canaux qui remontent un régime avaient été testés. Le hub avant, sur Fan #4, est resté sur la courbe du BIOS pendant les premiers pilotages (TROUBLESHOOT.md §5). Depuis, `etape-3-groupe-cpu.json` pilote les 4 canaux.

**Pression dans le boîtier (choix du 2026-10-09 : positive).** 3 ventilateurs en admission (avant) contre 3 en extraction (2 en haut, 1 à l'arrière) : au même %, la pression serait neutre, voire négative (le filtre avant freine l'admission). Le facteur par sortie `ControlScales` met donc les extracteurs à **75 % de la consigne** : 3 × 0,75 = 2,25 contre 3 (approximation « débit ∝ % »). L'air entre par les filtres de l'avant, la poussière n'entre pas par les fentes non filtrées. Facteur borné entre 20 et 100 %, ignoré à la température critique (tout à 100 %). Le ventirad et l'avant restent la référence du % appliqué.

### Nouveau boîtier : identification du 2026-12-01

Changement de boîtier : 3 ventilateurs en façade (admission, prise CHA_FAN1), 3 en bas (admission, CHA_FAN2), 1 extracteur à l'arrière (CHA_FAN3). Le tableau du 2026-10-09 ne vaut plus. Chaque canal a été mis seul à 100 % pendant 15 s (10:08–10:10 : Fan #2, #4, #7, #3, #5 ; 10:13 : Fan #1, #6), régimes relevés dans `live.json`, boîtier observé.

| Canal | Ventilateur | Régime à 100 % |
|---|---|---|
| Fan #1 (`control/0`) | **Extracteur arrière** (CHA_FAN3) | ≈ 3 000 tr/min (≈ 1 000 à 25 %) |
| Fan #2 (`control/1`) | **Ventirad** | ≈ 1 600 tr/min (≈ 410 à 20 %) |
| Fan #3 (`control/2`) | rien | — |
| Fan #4 (`control/3`) | **Façade, 3 ventilateurs**, admission (CHA_FAN1) | ≈ 1 280 tr/min (≈ 490 à 25 %) |
| Fan #5 (`control/4`) | **Bas, 3 ventilateurs**, admission (CHA_FAN2). **Aucun régime remonté** | — |
| Fan #6 (`control/5`) | rien | — |
| Fan #7 (`control/6`) | rien (l'ancien arrière) | — |

Conséquences :
- avec la configuration de l'étape 4c, les 3 ventilateurs du bas restaient sur la courbe du BIOS, le ventirad était bridé à 75 % de la consigne (facteur prévu pour l'ancien extracteur du haut) et Fan #7 était piloté dans le vide ;
- `etape-4d-nouveau-boitier.json` reprend les réglages de l'étape 4c sur les 4 canaux ci-dessus, **sans `ControlScales`** : 6 ventilateurs en admission pour 1 en extraction, la pression est déjà positive ;
- les étapes 3 à 4c visent l'ancien câblage : ne plus les utiliser ;
- le modèle thermique du CPU (docs/phase1-resultats.md) a été calé dans l'ancien boîtier : à vérifier sur le journal d'une session de jeu, à recalibrer si l'écart est net ;
- les ventilateurs du bas ne remontent aucun régime : un blocage passerait inaperçu, contrôle visuel seulement.

## Étapes suivantes

> Changement de plan (2026-10-09) : l'étape « un seul canal de boîtier » est sautée. Seul, un ventilateur de boîtier agit à peine sur la température CPU : le régulateur le pousserait au maximum en jeu sans rien apprendre sur la régulation. L'écriture et le retour au BIOS étant déjà validés, on passe directement au groupe CPU complet.

| Étape | Ce que pilote FanOMax | Durée d'observation | Contrôle |
|---|---|---|---|
| 3 | Groupe CPU complet (ventirad + boîtier) : `etape-3-groupe-cpu.json` | 1 à 2 jours, dont une session de jeu | `.\probe shadow-report --days 1` : températures, bruit, états |
| 4 | + le GPU : `etape-4b-gpu-jeu.json` (CPU réglé comme à l'étape 3b ; `etape-4-gpu.json` reprend l'étape 3) | 1 à 2 jours | point chaud ≤ 85 °C, ventilateur GPU qui suit vraiment la consigne |
| 4c | Comme l'étape 4, ventilation CPU plafonnée à 70 % et montées adoucies : `etape-4c-gpu-jeu-doux.json` (service du 2026-11-13 ou plus récent) | une session de jeu | plus rien au-dessus de 70 %, moins de 6 min par semaine à 80 °C ou plus |
| 4d | Les réglages de l'étape 4c sur le câblage du nouveau boîtier : `etape-4d-nouveau-boitier.json` | une session de jeu | `.\probe shadow-report --days 1` : températures et bruit comparés à l'ancien boîtier ; les 3 ventilateurs du bas tournent (à l'œil) |
| 5 | Tests finaux | 2 h | Cinebench 30 min, jeu 1 h ; `Stop-Service` → retour au BIOS audible ; `Start-Service` → reprise en douceur |

```powershell
Copy-Item docs\phase7\etape-3-groupe-cpu.json C:\ProgramData\FanOMax\config.json -Force
```

## Ce qui change en mode Active

- **Démarrage en douceur** : à chaque prise de main, FanOMax part de la ventilation trouvée et la garde 25 s, le temps que la moyenne de puissance soit fiable (sauf si la température dépasse déjà la cible + 3 °C).
- La **température critique** (90 °C CPU, 105 °C GPU) impose 100 % quoi qu'il arrive, y compris pendant l'identification.
- Arrêt du service, erreur répétée, capteur perdu, boucle bloquée : **retour au BIOS** des sorties pilotées (docs/phase3-service.md §2).
