# 🔧 API Documentation

## 📋 Overview

Krylix provides a simple API for developers to integrate kill feed functionality into their mods. The API allows you to send custom kill notifications and interact with the kill feed system.

---

## 🎯 Getting Started

### Adding Krylix as Dependency

#### Gradle (Forge)
```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    implementation "maven.modrinth:krylix:{version}"
}
```

#### Maven
```xml
<repository>
    <id>modrinth</id>
    <url>https://api.modrinth.com/maven</url>
</repository>

<dependency>
    <groupId>maven.modrinth</groupId>
    <artifactId>krylix</artifactId>
    <version>{version}</version>
</dependency>
```

---

## 📦 Core Classes

### KillEntry
The main data class representing a kill notification.

```kotlin
data class KillEntry(
    val killerName: String,
    val killerUUIDString: String?,
    val victimName: String,
    val victimUUIDString: String?,
    val killerHealth: Float,
    val weaponName: String,
    val distance: Double,
    val timestamp: Long = System.currentTimeMillis(),
    val isHeadshot: Boolean = false
)
```

#### Fields
- **killerName**: Name of the killer (player or mob)
- **killerUUIDString**: UUID of killer player (null for mobs)
- **victimName**: Name of the victim (player or mob)
- **victimUUIDString**: UUID of victim player (null for mobs)
- **killerHealth**: Remaining health (0-20)
- **weaponName**: Weapon used (e.g., "Diamond Sword", "Projectile")
- **distance**: Distance in blocks
- **timestamp**: When the kill occurred
- **isHeadshot**: Whether it was a headshot

---

## 🚀 Quick Examples

### Basic Kill Notification
```kotlin
import com.example.modid.krylix.model.KillEntry
import com.example.modid.krylix.network.NetworkPackets

// Create a simple kill entry
val killEntry = KillEntry(
    killerName = "Steve",
    killerUUIDString = "12345678-1234-1234-1234-123456789abc",
    victimName = "Zombie",
    victimUUIDString = null, // mob has no UUID
    killerHealth = 18.0f,
    weaponName = "Diamond Sword",
    distance = 5.0
)

// Send to all clients
NetworkPackets.sendKillNotificationToAll(killEntry)
```

### Mob Kill Notification
```kotlin
// Skeleton kills player
val mobKill = KillEntry(
    killerName = "Skeleton",
    killerUUIDString = null, // mob has no UUID
    victimName = "Alex",
    victimUUIDString = "87654321-4321-4321-4321-cba987654321",
    killerHealth = 15.0f,
    weaponName = "Projectile", // arrow
    distance = 22.5
)

NetworkPackets.sendKillNotificationToAll(mobKill)
```

### Headshot Kill
```kotlin
val headshotKill = KillEntry(
    killerName = "Sniper",
    killerUUIDString = "11111111-1111-1111-1111-111111111111",
    victimName = "Target",
    victimUUIDString = "22222222-2222-2222-2222-222222222222",
    killerHealth = 20.0f,
    weaponName = "Bow",
    distance = 45.0,
    isHeadshot = true
)

NetworkPackets.sendKillNotificationToAll(headshotKill)
```

---

## 🎮 Game Integration Examples

### PvP Plugin Integration
```kotlin
@SubscribeEvent
fun onPlayerDeath(event: LivingDeathEvent) {
    val victim = event.entity
    val source = event.source
    
    // Check if victim is player and killer is player
    if (victim is Player && source.entity is Player) {
        val killer = source.entity as Player
        
        val killEntry = KillEntry(
            killerName = killer.name.string,
            killerUUIDString = killer.uuid.toString(),
            victimName = victim.name.string,
            victimUUIDString = victim.uuid.toString(),
            killerHealth = killer.health,
            weaponName = getWeaponName(killer.mainHandItem),
            distance = killer.distanceToSqr(victim)
        )
        
        NetworkPackets.sendKillNotificationToAll(killEntry)
    }
}

private fun getWeaponName(item: ItemStack): String {
    return when (item.item) {
        Items.DIAMOND_SWORD -> "Diamond Sword"
        Items.BOW -> "Bow"
        Items.CROSSBOW -> "Crossbow"
        else -> item.displayName.string
    }
}
```

### Mob Farm Integration
```kotlin
@SubscribeEvent
fun onMobDeath(event: LivingDeathEvent) {
    val victim = event.entity
    val source = event.source
    
    // Player kills mob
    if (source.entity is Player && victim !is Player) {
        val player = source.entity as Player
        
        val killEntry = KillEntry(
            killerName = player.name.string,
            killerUUIDString = player.uuid.toString(),
            victimName = getMobName(victim),
            victimUUIDString = null,
            killerHealth = player.health,
            weaponName = getWeaponName(player.mainHandItem),
            distance = 1.0 // close range for mob kills
        )
        
        NetworkPackets.sendKillNotificationToAll(killEntry)
    }
}

private fun getMobName(entity: Entity): String {
    return when (entity.type) {
        EntityType.ZOMBIE -> "Zombie"
        EntityType.SKELETON -> "Skeleton"
        EntityType.CREEPER -> "Creeper"
        else -> entity.type.description.string
    }
}
```

---

## 🌐 Network Integration

### Sending to Specific Player
```kotlin
// Send to single player
val player = server.getPlayerList().getPlayerByName("TargetPlayer")
if (player != null) {
    NetworkPackets.sendKillNotificationToPlayer(player, killEntry)
}
```

### Sending to All Players
```kotlin
// Send to all players on server
NetworkPackets.sendKillNotificationToAll(killEntry)
```

### Custom Network Handler
```kotlin
// Register custom packet handler
@SubscribeEvent
fun onRegisterNetwork(event: RegisterPacketHandlerEvent) {
    event.registerCustomPacket(KillEntryPacket::class.java) { packet, context ->
        // Handle custom kill entry logic
        processCustomKillEntry(packet.killEntry)
    }
}
```

---

## 🎨 Customization API

### Custom Weapon Icons
```kotlin
// Register custom weapon mapping
KillFeedAPI.registerWeapon("Custom Laser Gun") { 
    Items.BLAZE_ROD.defaultInstance 
}

// Register with custom item
KillFeedAPI.registerWeapon("Magic Wand") { 
    ItemStack(Items.STICK, 1).apply {
        enchant(Enchantments.FIRE_ASPECT, 1)
    }
}
```

### Custom Mob Textures
```kotlin
// Register custom mob texture
KillFeedAPI.registerMobTexture("Custom Dragon") { 
    ResourceLocation("mymod", "textures/entity/custom_dragon.png")
}

// Register with fallback color
KillFeedAPI.registerMobTexture("Ghost") { 
    null // uses white fallback square
}
```

### Custom Colors
```kotlin
// Register custom killer color
KillFeedAPI.setKillerColor(Color.CYAN.rgb)

// Register custom victim color
KillFeedAPI.setVictimColor(Color.YELLOW.rgb)
```

---

## 🔧 Events API

### Kill Feed Events
```kotlin
@SubscribeEvent
fun onKillFeedEntry(event: KillFeedEntryEvent) {
    val entry = event.killEntry
    
    // Log kills for statistics
    logger.info("Kill: ${entry.killerName} killed ${entry.victimName}")
    
    // Modify entry before display
    if (entry.distance > 100.0) {
        event.killEntry = entry.copy(
            weaponName = "Long Shot! ${entry.weaponName}"
        )
    }
}

@SubscribeEvent
fun onKillStreak(event: KillStreakEvent) {
    val player = event.playerName
    val streak = event.streakCount
    
    // Award special achievements
    if (streak >= 10) {
        awardAchievement(player, "Legendary Streak")
    }
}
```

### HUD Render Events
```kotlin
@SubscribeEvent
fun onHUDRender(event: HUDRenderEvent) {
    // Add custom elements to kill feed
    val guiGraphics = event.guiGraphics
    val font = event.font
    
    // Draw custom stats
    guiGraphics.drawString(
        font,
        "Kills Today: ${getTodayKills()}",
        10, 100,
        Color.WHITE.rgb
    )
}
```

---

## 📊 Statistics API

### Kill Statistics
```kotlin
// Get player statistics
val stats = KillFeedAPI.getPlayerStats(playerUUID)
println("Total kills: ${stats.totalKills}")
println("Best streak: ${stats.bestStreak}")
println("Favorite weapon: ${stats.favoriteWeapon}")

// Get server statistics
val serverStats = KillFeedAPI.getServerStats()
println("Total server kills: ${serverStats.totalKills}")
println("Most active player: ${serverStats.mostActivePlayer}")
```

### Custom Tracking
```kotlin
// Track custom events
KillFeedAPI.trackCustomEvent("pvp_tournament_kill", playerUUID)
KillFeedAPI.trackCustomEvent("boss_defeated", playerUUID, mapOf(
    "boss" to "Ender Dragon",
    "time" to System.currentTimeMillis()
))
```

---

## 🔍 Debugging API

### Debug Mode
```kotlin
// Enable debug logging
KillFeedAPI.setDebugMode(true)

// Get current HUD state
val hudState = KillFeedAPI.getHUDState()
println("Active entries: ${hudState.activeEntries}")
println("Is enabled: ${hudState.isEnabled}")

// Test kill feed
KillFeedAPI.sendTestKill()
```

### Validation
```kotlin
// Validate kill entry
val result = KillFeedAPI.validateKillEntry(killEntry)
if (!result.isValid) {
    logger.error("Invalid kill entry: ${result.errors}")
}
```

---

## 📚 Best Practices

### Performance
```kotlin
// ❌ Bad: Creating many entries at once
for (i in 1..100) {
    NetworkPackets.sendKillNotificationToAll(createKillEntry())
}

// ✅ Good: Batch or rate limit
val entries = createKillEntries()
entries.chunked(5).forEach { batch ->
    batch.forEach { entry ->
        NetworkPackets.sendKillNotificationToAll(entry)
    }
    Thread.sleep(100) // small delay
}
```

### Error Handling
```kotlin
// ✅ Good: Proper error handling
try {
    NetworkPackets.sendKillNotificationToAll(killEntry)
} catch (e: Exception) {
    logger.error("Failed to send kill notification", e)
    // Fallback behavior
    player.sendSystemMessage(Component.literal("Kill occurred!"))
}
```

### Resource Management
```kotlin
// ✅ Good: Reuse item stacks
private val WEAPON_CACHE = mutableMapOf<String, ItemStack>()

fun getWeaponItem(name: String): ItemStack {
    return WEAPON_CACHE.getOrPut(name) {
        when (name) {
            "Diamond Sword" -> Items.DIAMOND_SWORD.defaultInstance
            "Bow" -> Items.BOW.defaultInstance
            else -> Items.IRON_SWORD.defaultInstance
        }
    }
}
```

---

## 🔧 Version Compatibility

### API Versioning
```kotlin
// Check API version
val apiVersion = KillFeedAPI.getAPIVersion()
if (apiVersion >= SemanticVersion(1, 0, 0)) {
    // Use new features
    useNewKillStreakSystem()
} else {
    // Fallback for older versions
    useLegacyKillStreakSystem()
}
```

### Migration Guide
```kotlin
// v0.9.x to v1.0.0 migration
@Deprecated("Use KillEntry constructor instead")
fun createLegacyKillEntry(...) {
    return KillEntry(
        // Map old parameters to new constructor
        ...
    )
}
```

---

## 📞 Support

### Getting Help
- 📖 **Documentation**: [Wiki Home](https://github.com/eliasnvx/Krylix/wiki)
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/eliasnvx/Krylix/discussions)
- 💬 **Discord**: [Developer Channel](https://discord.gg/krylix)

### Contributing
1. Fork the repository
2. Create feature branch
3. Add API tests
4. Submit pull request
5. Get code review

---

## 📄 License

The Krylix API is licensed under the MIT License. You can:
- ✅ Use in commercial mods
- ✅ Modify and redistribute
- ✅ Include in mod packs
- ❌ Claim as your own work

---

<div align="center">

**🔧 Build amazing mods with Krylix API!**

</div>
