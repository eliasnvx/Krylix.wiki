# 📥 Installation Guide

## 📋 Requirements

Before installing Krylix, make sure you have:

- **Minecraft**: 1.20.1
- **Forge**: 47.1.0 or higher
- **Java**: 17 or higher
- **RAM**: Minimum 2GB (4GB recommended)

---

## 🚀 Quick Installation

### Method 1: CurseForge (Recommended)

1. **Download** [Forge Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html)
2. **Run** the installer and select "Install Client"
3. **Download** Krylix from [CurseForge](https://curseforge.com/minecraft/mc-mods/krylix)
4. **Place** the downloaded JAR in `.minecraft/mods/`
5. **Launch** Minecraft with the Forge profile

### Method 2: Modrinth

1. **Download** [Forge Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html)
2. **Run** the installer and select "Install Client"
3. **Download** Krylix from [Modrinth](https://modrinth.com/mod/krylix)
4. **Place** the downloaded JAR in `.minecraft/mods/`
5. **Launch** Minecraft with the Forge profile

### Method 3: Manual (GitHub)

1. **Download** [Forge Installer](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html)
2. **Run** the installer and select "Install Client"
3. **Download** the latest JAR from [GitHub Releases](https://github.com/eliasnvx/Krylix/releases)
4. **Place** the downloaded JAR in `.minecraft/mods/`
5. **Launch** Minecraft with the Forge profile

---

## 📁 File Locations

### Windows
```
%APPDATA%\.minecraft\mods\
```

### macOS
```
~/Library/Application Support/minecraft/mods/
```

### Linux
```
~/.minecraft/mods/
```

---

## ✅ Verification

After installation:

1. **Launch** Minecraft with Forge
2. **Create** a new world or join an existing server
3. **Open** chat and type `/testkill`
4. **Check** that kill feed appears in top-right corner
5. **Test** kill streaks by running `/testkill` multiple times quickly

If everything works, you should see:
- 🎮 Kill feed entries with player/mob heads
- 🏹 Correct weapon icons
- 🔊 Sound effects
- 💬 Kill streak announcements

---

## 🔧 Troubleshooting

### Mod doesn't appear in game

**Possible Causes:**
- Wrong Forge version (need 47.1.0+)
- Incorrect file location
- Corrupted download

**Solutions:**
1. Check Forge version in Minecraft launcher
2. Verify JAR is in correct mods folder
3. Redownload the mod file

### Crash on startup

**Common Issues:**
- Missing dependencies
- Conflicting mods
- Outdated Java version

**Solutions:**
1. Update Java to 17+
2. Remove conflicting HUD mods
3. Check logs for specific error messages

### Kill feed not showing

**Things to check:**
1. Run `/testkill` command
2. Check if mod is loaded in mods list
3. Verify you're in singleplayer or on a server with the mod

### Performance issues

**Optimization tips:**
1. Reduce render distance
2. Close background applications
3. Allocate more RAM to Minecraft

---

## 🗑️ Uninstallation

To remove Krylix:

1. **Close** Minecraft completely
2. **Navigate** to your mods folder
3. **Delete** `Krylix-*.jar` file
4. **Launch** Minecraft normally

---

## 📦 Server Installation

### For Server Owners

Krylix is **client-side only**, but for the best experience:

1. **Install** the same version on the server
2. **Configure** server permissions for `/testkill` commands
3. **Restart** the server
4. **Inform** players to install client-side version

### Permission Setup

Add to `ops.json` or use permission plugin:
```json
{
  "uuid": "player-uuid",
  "name": "player-name",
  "level": 4,
  "bypassesPlayerLimit": false
}
```

Or with permissions plugin:
```
krylix.command.testkill: true
```

---

## 🔄 Updates

### Automatic Updates
Krylix checks for updates automatically and notifies you in chat.

### Manual Updates
1. **Download** the latest version
2. **Delete** the old JAR from mods folder
3. **Place** the new JAR in mods folder
4. **Restart** Minecraft

### Update Channels
- **Stable**: Recommended for most users
- **Beta**: Testing versions with new features
- **Alpha**: Development versions (may contain bugs)

---

## 📞 Need Help?

If you're still having trouble:

- 🐛 **Report bugs**: [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💬 **Community**: [Discord Server](https://discord.gg/krylix)
- 📧 **Email**: support@krylix-mod.com
- 📖 **Wiki**: [Full Documentation](https://github.com/eliasnvx/Krylix/wiki)

---

<div align="center">

**🎮 Happy killing with Krylix!**

</div>
