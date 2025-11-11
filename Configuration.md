# ⚙️ Configuration

## 📋 Overview

Krylix works out of the box with no configuration required! However, you can customize various aspects of the kill feed to suit your preferences.

---

## 🎨 Visual Settings

### Position & Layout
Currently, the kill feed is positioned in the **top-right corner** with these defaults:

| Setting | Default | Description |
|---------|---------|-------------|
| **Position** | Top-right | Fixed position on screen |
| **Max Entries** | 5 | Maximum simultaneous kills |
| **Entry Height** | 20px | Height of each kill entry |
| **Entry Spacing** | 4px | Vertical spacing between entries |
| **Start Y** | 5px | Distance from top edge |

### Colors & Styling
| Element | Default Color | Description |
|---------|---------------|-------------|
| **Killer Name** | Red (#FF6464) | Player/mob who killed |
| **Victim Name** | White (#FFFFFF) | Player/mob who died |
| **Weapon Icon** | Default | Weapon texture colors |
| **Health Text** | Green (#00FF00) | Killer's remaining HP |
| **Distance Text** | Gray (#AAAAAA) | Kill distance |

---

## ⏱️ Timing Settings

### Display Duration
| Setting | Default | Description |
|---------|---------|-------------|
| **Kill Display** | 15 seconds | Time before fade-out |
| **Fade Duration** | 1 second | Smooth transition time |
| **Streak Window** | 10 seconds | Time to continue streak |

### Animation Settings
| Setting | Default | Description |
|---------|---------|-------------|
| **Weapon Bobbing** | Enabled | Smooth weapon animation |
| **Bob Frequency** | 2.0 Hz | Animation speed |
| **Bob Amplitude** | 2.0 pixels | Animation intensity |

---

## 🔊 Sound Settings

### Volume & Pitch
| Sound Type | Volume | Pitch | Description |
|------------|--------|-------|-------------|
| **Regular Kill** | 0.5f | 1.2f | Experience orb sound |
| **Double Kill** | 0.7f | 1.2f | Level up sound |
| **Triple Kill** | 0.8f | 1.4f | Level up sound |
| **Mega Kill** | 0.9f | 1.6f | Level up sound |
| **Ultra Kill** | 1.0f | 1.8f | Level up sound |
| **Monster Kill** | 1.0f | 2.0f | Level up sound |
| **Rampage** | 1.0f | 2.0f | Level up sound |
| **Godlike** | 1.0f | 2.0f | Level up sound |

---

## 🎮 Kill Streak Settings

### Streak Levels
| Kills | Streak Name | Sound | Chat Color |
|-------|-------------|-------|------------|
| 2 | DOUBLE KILL! | Level Up | Gold |
| 3 | TRIPLE KILL! | Level Up+ | Gold |
| 4 | MEGA KILL! | Level Up++ | Gold |
| 5 | ULTRA KILL! | Level Up+++ | Gold |
| 6 | MONSTER KILL! | Level Up++++ | Gold |
| 7 | RAMPAGE! | Level Up+++++ | Gold |
| 8+ | GODLIKE! | Level Up++++++ | Gold |

### Customization Options
- **Streak Messages**: Customize text for each streak level
- **Sound Effects**: Change sounds per streak
- **Chat Formatting**: Modify colors and styles
- **Reset Timer**: Adjust streak timeout duration

---

## 🔧 Advanced Configuration

### File Location (Future Feature)
Planned configuration file location:
```
.config/krylix/config.json
```

### Example Config (Future)
```json
{
  "visual": {
    "position": "top-right",
    "maxEntries": 5,
    "entryHeight": 20,
    "entrySpacing": 4,
    "startY": 5,
    "colors": {
      "killerName": "#FF6464",
      "victimName": "#FFFFFF",
      "healthText": "#00FF00",
      "distanceText": "#AAAAAA"
    }
  },
  "timing": {
    "killDisplay": 15000,
    "fadeDuration": 1000,
    "streakWindow": 10000
  },
  "animation": {
    "weaponBobbing": true,
    "bobFrequency": 2.0,
    "bobAmplitude": 2.0
  },
  "sound": {
    "enabled": true,
    "volume": 0.5,
    "regularKill": {
      "sound": "experience_orb_pickup",
      "volume": 0.5,
      "pitch": 1.2
    }
  },
  "streaks": {
    "enabled": true,
    "window": 10000,
    "levels": {
      "2": {
        "name": "DOUBLE KILL!",
        "sound": "player_levelup",
        "volume": 0.7,
        "pitch": 1.2
      }
    }
  }
}
```

---

## 🎨 Themes (Future Feature)

### Default Theme
- Clean, minimalist design
- Standard Minecraft colors
- No background overlay

### Dark Theme (Planned)
- Darker color scheme
- Higher contrast text
- Subtle background

### Compact Theme (Planned)
- Smaller entry height
- Reduced spacing
- More entries visible

### Custom Theme (Planned)
- User-defined colors
- Custom fonts
- Personalized layouts

---

## 🔍 Debug Settings

### Logging Levels
| Level | Description | Usage |
|-------|-------------|-------|
| **DEBUG** | Detailed logs | Development |
| **INFO** | General information | Normal use |
| **WARN** | Warning messages | Troubleshooting |
| **ERROR** | Error messages | Bug reports |

### Debug Commands (Future)
```
/krylix debug toggle    # Enable/disable debug mode
/krylix debug info      # Show current settings
/krylix debug reload    # Reload configuration
/krylix debug reset     # Reset to defaults
```

---

## 📊 Performance Settings

### Optimization Options
| Setting | Impact | Recommendation |
|---------|--------|----------------|
| **Max Entries** | Memory usage | Keep at 5 or less |
| **Animation** | CPU usage | Disable on low-end PCs |
| **Sound Effects** | Performance | Disable if lagging |
| **Fade Effects** | GPU usage | Reduce if FPS drops |

### Recommended Settings
**Low-end PC:**
- Max Entries: 3
- Animation: Disabled
- Sound Effects: Optional
- Fade Effects: Fast

**High-end PC:**
- Max Entries: 8
- Animation: Enabled
- Sound Effects: Enabled
- Fade Effects: Smooth

---

## 🔧 Manual Configuration (Advanced)

### Editing Source Code
For advanced users, you can modify settings directly in the source:

**File**: `KillFeedHud.kt`
```kotlin
// Position settings
private val maxEntries = 5
private val entryHeight = 20
private val entrySpacing = 4
private val startY = 5

// Timing settings
private val displayDuration = 15000L // 15 seconds
private val fadeTime = 1000L // 1 second
private val streakWindow = 10000L // 10 seconds
```

**After editing:**
1. Rebuild the mod: `./gradlew build`
2. Replace the JAR in mods folder
3. Restart Minecraft

---

## 🎮 In-Game Configuration (Future Feature)

### GUI Settings Menu
Planned features:
- **Visual Tab**: Position, colors, layout
- **Timing Tab**: Durations, animations
- **Sound Tab**: Volume, effects
- **Streaks Tab**: Messages, thresholds
- **Advanced Tab**: Debug, performance

### Hotkeys (Future Feature)
- **Toggle HUD**: `F6` (planned)
- **Clear Feed**: `Ctrl + F6` (planned)
- **Settings Menu**: `F7` (planned)

---

## 📱 Compatibility

### Resource Packs
Krylix is compatible with most resource packs:
- **Texture Packs**: No conflicts
- **Shader Packs**: Works with most shaders
- **HUD Mods**: May have conflicts with other HUD mods

### Known Conflicts
- **Other kill feed mods**: Disable one
- **Custom HUD mods**: May overlap
- **Screen overlay mods**: May interfere

---

## 🔄 Updates & Migration

### Configuration Migration
When updating Krylix:
- Settings are preserved automatically
- New options use sensible defaults
- Old settings are marked as deprecated

### Backup Settings
Before major updates:
1. Export current settings (future feature)
2. Note custom configurations
3. Test after update

---

## 📞 Need Help?

### Configuration Issues
- 🐛 **Report problems**: [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💬 **Get help**: [Discord](https://discord.gg/krylix)
- 📖 **Read guides**: [Wiki Home](https://github.com/eliasnvx/Krylix/wiki)

### Feature Requests
Want more configuration options?
- 💡 **Suggest features**: [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 🗳️ **Vote on ideas**: [Discord Polls](https://discord.gg/krylix)

---

<div align="center">

**⚙️ Customize Krylix to match your style!**

</div>
