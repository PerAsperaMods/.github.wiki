# Per Aspera - Complete GameEventType Reference

This documentation lists all events available for Per Aspera YAML mods through the `rule-patch.yaml` system.

## 📋 Table of Contents

- [Building Events](#building-events) (31 events)
- [Faction Events](#faction-events) (29 events) 
- [Universe Events](#universe-events) (10 events)
- [Drone Events](#drone-events) (8 events)
- [Way/Infrastructure Events](#wayinfrastructure-events) (10 events)
- [Planet/Environment Events](#planetenvironment-events) (7 events)
- [Swarm Events](#swarm-events) (5 events)
- [Special Events](#special-events) (22 others)

---

## Building Events

These events are triggered during building construction, modification or destruction.

| Event | Description | Typical Usage |
|-------|-------------|---------------|
| `GevBuildingAfterChangeBuildingType` | After building type change | Upgrade reactions |
| `GevBuildingAttacked` | Building attacked | Combat/defense system |
| `GevBuildingAudioRelevantPropertyChanged` | Building audio property changed | Sound effects |
| `GevBuildingBeforeChangeBuildingType` | Before building type change | Upgrade validation |
| `GevBuildingBuilt` | Building constructed | 🔥 **Very useful** - Counters, rewards |
| `GevBuildingCanceledScrapping` | Scrapping canceled | Resource management |
| `GevBuildingCitizenBorn` | Citizen born in building | Demographics system |
| `GevBuildingCitizenDied` | Citoyen décédé dans un bâtiment | Gestion de la mortalité |
| `GevBuildingCitizenStarving` | Citoyen affamé | Alertes de famine |
| `GevBuildingDamagedByAsteroid` | Bâtiment endommagé par astéroïde | Gestion des catastrophes |
| `GevBuildingDestroyedByDamage` | Bâtiment détruit par dégâts | Système de combat |
| `GevBuildingDistrictChangedActive` | État actif du district modifié | Gestion des districts |
| `GevBuildingExtendsClusterRangeChanged` | Portée du cluster modifiée | Optimisation des réseaux |
| `GevBuildingFinishedScrapping` | Démolition terminée | 🔥 **Très utile** - Récupération ressources |
| `GevBuildingInternalAdd` | Ajout interne de bâtiment | Système interne |
| `GevBuildingInternalAddNew` | Nouvel ajout interne | Système interne |
| `GevBuildingInternalLoad` | Chargement interne | Système interne |
| `GevBuildingInternalPreRemove` | Pré-suppression interne | Système interne |
| `GevBuildingInternalRemove` | Suppression interne | Système interne |
| `GevBuildingOperativeChanged` | État opérationnel modifié | Gestion de l'efficacité |
| `GevBuildingOutOfPower` | Bâtiment sans énergie | Alertes d'énergie |
| `GevBuildingSelfDespawned` | Bâtiment auto-supprimé | Système de disparition |
| `GevBuildingSpawned` | Bâtiment apparu/créé | Système de création |
| `GevBuildingStartedRebuild` | Reconstruction commencée | Gestion des réparations |
| `GevBuildingStartedScrapping` | Démolition commencée | Gestion des ressources |
| `GevBuildingToggledScrapping` | Démolition activée/désactivée | Interface utilisateur |
| `GevBuildingUpgradeCanceled` | Upgrade annulée | Gestion des améliorations |
| `GevBuildingUpgradedTo` | Upgrade terminée vers un type | 🔥 **Très utile** - Compteurs avancés |
| `GevBuildingUpgradeStarted` | Upgrade commencée | Notifications |
| `GevBuildingUpgradeToggled` | Upgrade activée/désactivée | Interface |

---

## Faction Events

Événements liés aux factions (joueur, IA, colonies).

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevFactionAIWaveEnded` | Vague IA terminée | Combat/stratégie |
| `GevFactionAIWaveStarted` | Vague IA commencée | Combat/stratégie |
| `GevFactionBestDronesReassigned` | Meilleurs drones réassignés | Optimisation |
| `GevFactionBuildingTypeRemoved` | Type de bâtiment retiré | Tech tree |
| `GevFactionBuildingTypeUnlocked` | Type de bâtiment débloqué | 🔥 **Essentiel** - Progression |
| `GevFactionCloseAllWindows` | Toutes fenêtres fermées | Interface |
| `GevFactionColonistsDeparted` | Colons partis | Système démographique |
| `GevFactionDefeated` | Faction vaincue | Fin de partie |
| `GevFactionDialogueFinished` | Dialogue terminé | Narration |
| `GevFactionDialoguePulse` | Impulsion de dialogue | Narration |
| `GevFactionDialogueStarted` | Dialogue commencé | Narration |
| `GevFactionElectricityClusteringChanged` | Clustering électrique modifié | Gestion énergie |
| `GevFactionKnowledgeRead` | Connaissance lue | Système recherche |
| `GevFactionKnowledgeUnlocked` | Connaissance débloquée | 🔥 **Essentiel** - Progression |
| `GevFactionMaintenanceClusteringChanged` | Clustering maintenance modifié | Maintenance |
| `GevFactionMilitaryDroneKilled` | Drone militaire tué | Combat |
| `GevFactionOrbitalBuildingChanged` | Bâtiment orbital modifié | Espace |
| `GevFactionPipesClusteringChanged` | Clustering tuyaux modifié | Infrastructure |
| `GevFactionQuestAborted` | Quête abandonnée | Système quêtes |
| `GevFactionQuestCompleted` | Quête terminée | 🔥 **Très utile** - Récompenses |
| `GevFactionQuestUnlocked` | Quête débloquée | Progression |
| `GevFactionResourceVeinRevealed` | Veine de ressource révélée | Exploration |
| `GevFactionRivalInitialized` | Rival initialisé | IA/Combat |
| `GevFactionScannerTileChanged` | Tuile scanner modifiée | Exploration |
| `GevFactionScannerTileRevealed` | Tuile scanner révélée | Exploration |
| `GevFactionSectorsCreated` | Secteurs créés | Carte |
| `GevFactionSectorUnlocked` | Secteur débloqué | Progression |
| `GevFactionShipArrived` | Vaisseau arrivé | Commerce/transport |
| `GevFactionShipMissed` | Vaisseau manqué | Commerce/transport |
| `GevFactionSpecialProjectAdded` | Projet spécial ajouté | Grands projets |
| `GevFactionSpecialProjectCompleted` | Projet spécial terminé | 🔥 **Essentiel** - Victoire |
| `GevFactionSpecialProjectLaunchPerformed` | Lancement de projet effectué | Espace |
| `GevFactionSpecialProjectPortAdded` | Port de projet ajouté | Infrastructure |
| `GevFactionSpecialProjectPortRemoved` | Port de projet retiré | Infrastructure |
| `GevFactionSpecialProjectStageStarted` | Étape de projet commencée | Progression |
| `GevFactionSpecialSiteBuildingSpawned` | Bâtiment de site spécial créé | Sites uniques |
| `GevFactionSpecialSiteResearched` | Site spécial recherché | Exploration |
| `GevFactionSpecialSiteRevealed` | Site spécial révélé | Exploration |
| `GevFactionSwarmDetected` | Essaim détecté | Combat/danger |
| `GevFactionTechnologyResearchFinished` | Recherche technologique terminée | 🔥 **Essentiel** - Tech tree |
| `GevFactionTechnologyResearchStarted` | Recherche technologique commencée | Progression |
| `GevFactionWayTypeUnlocked` | Type de voie débloqué | Infrastructure |

---

## Universe Events

Événements globaux affectant l'univers de jeu.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevUniverseContinueEndedGame` | Continuation d'une partie terminée | Système de jeu |
| `GevUniverseDayPassed` | Jour passé | 🔥 **Très utile** - Timers quotidiens |
| `GevUniverseExplosion` | Explosion globale | Effets dramatiques |
| `GevUniverseGameOver` | Fin de partie | Conditions de victoire/défaite |
| `GevUniverseGameSpeedChanged` | Vitesse de jeu modifiée | Interface |
| `GevUniverseHideVein` | Masquer une veine | Système de ressources |
| `GevUniverseNewGameStarted` | 🔥 **Essentiel** - Nouvelle partie commencée | Initialisation |
| `GevUniverseStatsUpdated` | Statistiques mises à jour | Interface/stats |
| `GevUniverseSwapFaction` | Changement de faction | Multijoueur |

---

## Drone Events

Événements liés aux drones de travail.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevDroneDespawned` | Drone supprimé | Gestion des drones |
| `GevDroneInternalAdd` | Ajout interne de drone | Système interne |
| `GevDroneInternalLoad` | Chargement interne | Système interne |
| `GevDroneInternalRemove` | Suppression interne | Système interne |
| `GevDroneSpawned` | Drone créé | Gestion des drones |
| `GevDroneStartWorking` | Drone commence à travailler | Productivité |
| `GevDroneStopWorking` | Drone arrête de travailler | Productivité |
| `GevMaintenanceDroneStartWorking` | Drone de maintenance commence | Maintenance |
| `GevMaintenanceDroneStopWorking` | Drone de maintenance arrête | Maintenance |

---

## Way/Infrastructure Events

Événements liés aux routes et infrastructures.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevWayChanged` | Voie modifiée | Infrastructure |
| `GevWayDespawned` | Voie supprimée | Gestion réseau |
| `GevWayInternalAdd` | Ajout interne de voie | Système interne |
| `GevWayInternalLoad` | Chargement interne | Système interne |
| `GevWayInternalRemove` | Suppression interne | Système interne |
| `GevWayOperativeChanged` | État opérationnel de voie modifié | Maintenance |
| `GevWaySpawned` | Voie créée | Construction réseau |
| `GevWayUpgradeCancel` | Upgrade de voie annulée | Infrastructure |
| `GevWayUpgraded` | Voie améliorée | 🔥 **Utile** - Progression réseau |
| `GevWayUpgradeStart` | Upgrade de voie commencée | Infrastructure |
| `GevWayUpgradeToggleOn` | Upgrade de voie activée | Interface |

---

## Planet/Environment Events

Événements liés à la planète et l'environnement.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevPlanetO2PressureChanged` | Pression O2 modifiée | 🔥 **Terraforming** - Atmosphère |
| `GevPlanetPressureChanged` | Pression atmosphérique modifiée | 🔥 **Terraforming** - Global |
| `GevPlanetPressureCO2LevelChanged` | Niveau CO2 modifié | 🔥 **Terraforming** - Atmosphère |
| `GevPlanetPressureO2LevelChanged` | Niveau O2 modifié | 🔥 **Terraforming** - Atmosphère |
| `GevPlanetTemperatureChanged` | Température planétaire modifiée | 🔥 **Terraforming** - Climat |
| `GevHazardDespawned` | Danger supprimé | Gestion des risques |
| `GevHazardSpawned` | Danger apparu | Événements catastrophiques |

---

## Swarm Events

Événements liés aux essaims ennemis.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevSwarmDespawned` | Essaim supprimé | Combat |
| `GevSwarmInternalAdd` | Ajout interne d'essaim | Système interne |
| `GevSwarmInternalLoad` | Chargement interne | Système interne |
| `GevSwarmInternalRemove` | Suppression interne | Système interne |
| `GevSwarmSpawned` | Essaim apparu | Combat/défense |

---

## Special Events

Autres événements spécialisés.

| Événement | Description | Usage Typique |
|-----------|-------------|---------------|
| `GevFactoryProducedResource` | Usine a produit une ressource | 🔥 **Production** - Compteurs |
| `GevMilitaryInflictDamage` | Dégâts militaires infligés | Combat |
| `GevNotificationsListChanged` | Liste notifications modifiée | Interface |
| `GevRailedCarrierDespawned` | Transporteur sur rails supprimé | Transport |
| `GevRailedCarrierSpawned` | Transporteur sur rails créé | Transport |
| `GevZeppelinDespawned` | Zeppelin supprimé | Transport aérien |
| `GevZeppelinSpawned` | Zeppelin créé | Transport aérien |
| `GevOnClusteringChanged` | Clustering modifié | Infrastructure |

---

## 🎯 Événements Essentiels pour les Mods

### Pour les compteurs et statistiques :
- `GevBuildingBuilt` - Compter les bâtiments construits
- `GevBuildingUpgradedTo` - Compter les améliorations
- `GevFactoryProducedResource` - Compter la production
- `GevFactionSpecialProjectCompleted` - Détecter la fin de projets

### Pour la progression technologique :
- `GevFactionTechnologyResearchFinished` - Nouvelle tech
- `GevFactionKnowledgeUnlocked` - Nouvelle connaissance
- `GevFactionBuildingTypeUnlocked` - Nouveau bâtiment

### Pour le terraforming :
- `GevPlanetTemperatureChanged` - Changements climatiques
- `GevPlanetO2PressureChanged` - Oxygène atmosphérique
- `GevPlanetPressureChanged` - Pression globale

### Pour l'initialisation :
- `GevUniverseNewGameStarted` - Démarrage de partie
- `GevUniverseDayPassed` - Événements quotidiens

---

## 📝 Utilisation dans rule-patch.yaml

```yaml
# Exemple d'utilisation
rules:
  - eventType: !gameEventType GevBuildingBuilt
    domain: !domain Player
    criteria:
      - !operand-building-type
        buildingType: !building space_mirror
    effects:
      - !effects-set-blackboard-number
        name: "space_mirrors_built"
        value: "increment"
```

Cette référence permet de créer des mods YAML sophistiqués en réagissant aux événements appropriés du jeu.