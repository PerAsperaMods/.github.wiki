# Per Aspera - Event Classes Technical Reference

Cette documentation technique détaille les classes C# derrière chaque événement GameEventType de Per Aspera.

## 📋 Table des Matières

- [Architecture des Classes d'Événements](#architecture-des-classes-dévénements)
- [Types de Classes](#types-de-classes)
- [Mapping Événement → Classe](#mapping-événement--classe)
- [Structure IL2CPP](#structure-il2cpp)
- [Usage pour le Modding](#usage-pour-le-modding)

---

## Architecture des Classes d'Événements

### Structure de Base
Tous les événements Per Aspera suivent ce pattern IL2CPP :

```csharp
// Exemple : GevBuildingBuilt
using System;
using PerAspera.Events;

public static GameEventType GevBuildingBuilt
{
    get
    {
        throw new NotImplementedException();
    }
    set
    {
    }
}
```

### Catégories d'Implémentation

#### 1. **Événements Statiques** (Majorité)
```csharp
public static GameEventType GevEventName
```
- Événements standard utilisés par le système de jeu
- Accessibles via YAML avec `!gameEventType GevEventName`

#### 2. **Événements Override** (Spécialisés)
```csharp
public override GameEventType GevOnClusteringChanged
```
- Événements hérités ou spécialisés
- Généralement liés à des systèmes spécifiques (Pipes, Electricity)

---

## Types de Classes

### 🏗️ **Building Events Classes**
Localisées dans les fichiers de bâtiments décompilés.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `GevBuilding.cs` | `GevBuildingAfterChangeBuildingType` | static |
| `GevBuilding.cs` | `GevBuildingAttacked` | static |
| `GevBuilding.cs` | `GevBuildingBuilt` | static |
| `GevBuilding.cs` | `GevBuildingUpgradedTo` | static |
| `GevBuilding.cs` | `GevBuildingFinishedScrapping` | static |

### 👥 **Faction Events Classes**
Gestion des factions et progression.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `Faction.cs` | `GevFactionAIWaveEnded` | static |
| `Faction.cs` | `GevFactionTechnologyResearchFinished` | static |
| `Faction.cs` | `GevFactionKnowledgeUnlocked` | static |
| `Faction.cs` | `GevFactionSpecialProjectCompleted` | static |

### 🌍 **Universe Events Classes**
Événements globaux du système de jeu.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `Universe.cs` | `GevUniverseNewGameStarted` | static |
| `Universe.cs` | `GevUniverseDayPassed` | static |
| `Universe.cs` | `GevUniverseGameOver` | static |
| `GevUniverseSwapFaction.cs` | `GevUniverseSwapFaction` | static |

### 🤖 **Drone Events Classes**
Gestion des drones de travail et maintenance.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `drone.cs` | `GevDroneDespawned` | static |
| `drone.cs` | `GevDroneSpawned` | static |
| `drone.cs` | `GevDroneStartWorking` | static |
| `GevMaintenanceDroneStopWorking.cs` | `GevMaintenanceDroneStopWorking` | static |

### 🛣️ **Infrastructure Classes**
Routes, pipes, électricité.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `GevWayChanged.cs` | `GevWayChanged` | static |
| `aGevWayChanged.cs` | `GevWayChanged` | static |
| `Electricicy.cs` | `GevOnClusteringChanged` | **override** |
| `PipeGevOnClusteringChanged.cs` | `GevOnClusteringChanged` | **override** |

### 🌡️ **Environment Classes**
Planète, climat, terraforming.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `GevPlanetTemperatureChanged.cs` | `GevPlanetTemperatureChanged` | static |
| `Planet.cs` | `GevPlanetPressureChanged` | static |
| `Planet.cs` | `GevPlanetO2PressureChanged` | static |

### 🚂 **Transport Classes**
Systèmes de transport spécialisés.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `GevRailedCarrierDespawned.cs` | `GevRailedCarrierDespawned` | static |
| `Transport.cs` | `GevRailedCarrierSpawned` | static |
| `GevZeppelinSpawned.cs` | `GevZeppelinSpawned` | static |

### ⚔️ **Combat Classes**
Essaims, combat, dégâts.

| Classe Source | Événement | Type |
|---------------|-----------|------|
| `GevSwarmDespawned.cs` | `GevSwarmDespawned` | static |
| `Combat.cs` | `GevSwarmSpawned` | static |
| `GevMilitaryInflictDamage.cs` | `GevMilitaryInflictDamage` | static |

---

## Structure IL2CPP

### Caractéristiques Techniques

#### Import Standards
```csharp
using System;
using PerAspera.Events;          // Core event system
using Il2CppInterop.Common.Attributes;  // Pour certains override
```

#### Pattern NotImplementedException
```csharp
get
{
    throw new NotImplementedException();
}
```
- **Tous** les événements utilisent ce pattern
- Les implémentations réelles sont dans le code natif IL2CPP
- Les classes décompilées sont des **stubs** pour l'interopérabilité

#### Attributs IL2CPP Avancés
```csharp
[CallerCount(0)]
[CachedScanResults(RefRangeStart = 0, RefRangeEnd = 0, 
                   XrefRangeStart = 664787, XrefRangeEnd = 664791, 
                   MetadataInitTokenRva = 0L, MetadataInitFlagRva = 0L)]
```
- Métadonnées de décompilation IL2CPP
- Indiquent les références et optimisations

---

## Usage pour le Modding

### 1. **Référencement YAML**
```yaml
# Dans rule-patch.yaml
rules:
  - eventType: !gameEventType GevBuildingBuilt  # ← Nom exact de la classe
    domain: !domain Player
    effects:
      - !effects-set-blackboard-number
        name: "buildings_count"
        value: "increment"
```

### 2. **Validation des Événements**
Vérifiez que l'événement existe en cherchant :
- Fichier source dans `gev/`
- Type `static` vs `override`
- Catégorie appropriée

### 3. **BepInEx C# Hooking**
```csharp
// Pour hooker un événement en C#
[HarmonyPatch(typeof(GameEventBus), "TriggerEvent")]
public static void Prefix(GameEventType eventType, ref GameEventData data)
{
    if (eventType == GevBuildingBuilt)
    {
        // Votre logique ici
    }
}
```

### 4. **Debugging des Événements**
```csharp
// Logger tous les événements
public static void LogAllEvents(GameEventType eventType, GameEventData data)
{
    Debug.Log($"Event: {eventType.GetType().Name} | Data: {data}");
}
```

---

## 🔍 Mapping Complet Événement → Classe

### Pattern de Nommage
- **Fichier** : `GevEventName.cs` ou catégorie générale (`Building.cs`, `Faction.cs`)
- **Classe** : `public static GameEventType GevEventName`
- **Usage YAML** : `!gameEventType GevEventName`

### Événements avec Classes Dédiées
Ces événements ont leur propre fichier C# :

| Événement | Fichier Source |
|-----------|----------------|
| `GevMaintenanceDroneStopWorking` | `GevMaintenanceDroneStopWorking.cs` |
| `GevMilitaryInflictDamage` | `GevMilitaryInflictDamage.cs` |
| `GevPlanetTemperatureChanged` | `GevPlanetTemperatureChanged.cs` |
| `GevRailedCarrierDespawned` | `GevRailedCarrierDespawned.cs` |
| `GevSwarmDespawned` | `GevSwarmDespawned.cs` |
| `GevUniverseSwapFaction` | `GevUniverseSwapFaction.cs` |
| `GevWayChanged` | `GevWayChanged.cs` + `aGevWayChanged.cs` |
| `GevZeppelinSpawned` | `GevZeppelinSpawned.cs` |

### Événements Multiples (Override)
Ces événements ont des implémentations spécialisées :

| Événement | Classes Sources |
|-----------|-----------------|
| `GevOnClusteringChanged` | `Electricicy.cs`, `PipeGevOnClusteringChanged.cs`, `GevOnClusteringChanged.cs` |

---

## 💡 Conseils pour les Modders

### ✅ **Bonnes Pratiques**
1. **Utilisez les noms exacts** des classes pour `!gameEventType`
2. **Préférez les événements static** aux override
3. **Testez d'abord** avec des événements simples comme `GevUniverseDayPassed`
4. **Consultez les logs** BepInEx pour valider les déclenchements

### ❌ **Évitez**
1. Les événements `Internal*` (système interne)
2. Les override complexes sans comprendre le contexte
3. Les événements sans documentation claire

### 🔧 **Debug & Validation**
```yaml
# Test basique dans rule-patch.yaml
rules:
  - eventType: !gameEventType GevUniverseDayPassed
    domain: !domain Player
    effects:
      - !effects-debug-log
        message: "Event GevUniverseDayPassed triggered successfully!"
```

Cette référence technique vous permet de comprendre l'architecture sous-jacente des événements Per Aspera et d'optimiser vos mods YAML et C#.

---

## 📚 Ressources Complémentaires

- [Events Reference](Per-Aspera-Events-Reference.md) - Guide utilisateur des événements
- [YAML Modding Guide](YAML-Modding-Guide.md) - Syntaxe et exemples YAML
- [BepInEx Guide](BepInEx-Modding-Guide.md) - Modding C# avancé
- Fichiers sources : `f:\ModPeraspera\Documentation\Hardpoint\class\Event\gev\`