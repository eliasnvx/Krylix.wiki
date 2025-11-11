# 🐛 Troubleshooting

## 📋 Overview

This guide helps you resolve common issues with Krylix. If you don't find your problem here, please [report it](https://github.com/eliasnvx/Krylix/issues).

---

## 🚨 Critical Issues

### Game Crashes on Startup

**Symptoms:**
- Minecraft crashes when loading
- Error mentions Krylix or Kotlin
- Black screen after Forge loading

**Common Causes:**
1. **Wrong Forge Version** - Need 47.1.0+ for 1.20.1
2. **Missing KotlinForForge** - Required dependency
3. **Corrupted Download** - File damaged during download
4. **Java Version** - Need Java 17+

**Solutions:**
```bash
# 1. Check Forge version
# Make sure you have Forge 47.1.0 or higher

# 2. Install KotlinForForge (if not bundled)
# Download from: https://www.curseforge.com/minecraft/mc-mods/kotlin-for-forge

# 3. Redownload Krylix
# Delete old file and download fresh copy

# 4. Check Java version
java -version
# Should show Java 17 or higher
```

**Latest Log Location:**
- Windows: `%APPDATA%\.minecraft\logs\latest.log`
- macOS: `~/Library/Application Support/minecraft/logs/latest.log`
- Linux: `~/.minecraft/logs/latest.log`

---

## 📺 Display Issues

### Kill Feed Not Showing

**Symptoms:**
- No kill feed in top-right corner
- `/testkill` command works but no visual
- Other HUD elements work fine

**Solutions:**
1. **Check Mod Loading:**
   - Go to Mods menu in Minecraft
   - Verify Krylix appears in list
   - Check for any error messages

2. **Test with Command:**
   ```bash
   /testkill
   # Should see message in chat
   # Kill feed should appear in top-right
   ```

3. **Check Screen Resolution:**
   - Try different window sizes
   - Check if kill feed is off-screen
   - Reset GUI scale in video settings

4. **Disable Conflicting Mods:**
   - Remove other HUD mods temporarily
   - Test with only Krylix installed
   - Add mods back one by one

### Kill Feed Position Wrong

**Symptoms:**
- Kill feed appears in wrong location
- Overlaps with other UI elements
- Goes off screen

**Current Position:** Top-right corner, 5px from edge

**Temporary Fix:**
- Adjust GUI scale in video settings
- Try different window resolutions
- Move other HUD elements if possible

**Future Fix:** Position customization (planned v1.1.0)

---

## 🔊 Sound Issues

### No Sound Effects

**Symptoms:**
- Kill feed appears but no sounds
- Other Minecraft sounds work
- Volume settings are correct

**Solutions:**
1. **Check Minecraft Sound Settings:**
   - Master Volume: Not muted
   - Player/Block sounds: Enabled
   - Music/Sound sliders: Not at minimum

2. **Check Resource Packs:**
   - Disable custom resource packs
   - Test with default textures
   - Remove conflicting sound mods

3. **Verify Audio System:**
   - Test other Minecraft sounds
   - Check system audio output
   - Restart Minecraft client

### Wrong Sound Pitch/Volume

**Symptoms:**
- Sounds too loud or quiet
- Pitch seems incorrect
- Streak sounds don't escalate

**Default Settings:**
- Regular kill: Volume 0.5, Pitch 1.2
- Double kill: Volume 0.7, Pitch 1.2
- Godlike: Volume 1.0, Pitch 2.0

**Solutions:**
- Adjust Minecraft master volume
- Check for audio enhancement software
- Report if sounds seem incorrect

---

## 🎮 Command Issues

### "Unknown Command" Error

**Symptoms:**
- `/testkill` shows "Unknown command"
- Other commands work fine
- Mod appears loaded in mods list

**Causes:**
1. **Not OP on Server** - Need operator level 4
2. **Singleplayer Cheats Off** - Enable cheats
3. **Server Missing Mod** - Server needs Krylix too

**Solutions:**

**Singleplayer:**
1. Open world to LAN
2. Enable "Allow Cheats: ON"
3. Use `/testkill` command

**Multiplayer Server:**
```bash
# Give yourself OP (if you're server admin)
/op your_username

# Or ask server admin to run:
/op your_username
```

**Server Admin Setup:**
```bash
# Install Krylix on server
# Add to ops.json:
{
  "uuid": "your-uuid-here",
  "name": "your_username",
  "level": 4,
  "bypassesPlayerLimit": false
}
```

### Commands Work But No Effect

**Symptoms:**
- `/testkill` shows success message
- No kill feed appears
- No sound effects

**Solutions:**
1. **Check Client-Side Installation:**
   - Verify mod is in client mods folder
   - Restart Minecraft completely
   - Check for loading errors

2. **Test Different Commands:**
   ```bash
   /testkill sword
   /testkill bow
   /testkill multi
   ```

3. **Check Network:**
   - Singleplayer: Should work immediately
   - Multiplayer: Server needs mod too

---

## 🎨 Visual Glitches

### Player/Mob Heads Not Showing

**Symptoms:**
- Names appear but no heads
- Colored squares instead of textures
- Some heads work, others don't

**Known Working Mobs:**
✅ Zombie, Skeleton, Creeper, Spider, Blaze, Ghast
✅ Piglin, Zombified Piglin, Wither Skeleton
✅ Witch, Pillager, Vindicator, Evoker
✅ And 20+ more!

**Known Issues:**
❌ **Enderman** - Shows purple square (texture complexity)
❌ Some modded mobs - May need custom registration

**Solutions:**
1. **Check Internet Connection:**
   - Player skins need internet to load
   - Mob textures are local but may need proper mapping

2. **Wait for Loading:**
   - Skins may take time to download
   - Give it 10-30 seconds after join

3. **Test Different Players:**
   ```bash
   /testkill  # Tests with known player UUIDs
   # Should show Notch, Jeb_, Alex skins
   ```

### Wrong Weapon Icons

**Symptoms:**
- Shows sword instead of bow
- Projectile kills show melee icon
- Custom weapons show default icon

**Current Weapon Mapping:**
- `Projectile` → 🏹 Arrow
- `Bow` → 🏹 Bow
- `Sword` → ⚔️ Diamond Sword
- `Axe` → 🪓 Iron Axe
- `Melee` → ⚔️ Iron Sword

**Solutions:**
1. **Check Weapon Name:**
   - Log shows actual weapon name used
   - Check if name matches mapping

2. **Test Different Weapons:**
   ```bash
   /testkill sword    # Should show sword
   /testkill bow      # Should show bow
   /testkill headshot # Should show headshot
   ```

---

## 🔄 Performance Issues

### Lag When Using Commands

**Symptoms:**
- FPS drops when kill feed appears
- Stuttering with multiple kills
- Delay in kill feed display

**Optimization Tips:**
1. **Reduce Entry Count:**
   - Default: 5 max entries
   - Consider reducing to 3 on low-end PCs

2. **Disable Animations:**
   - Weapon bobbing uses minimal CPU
   - Can be disabled in future versions

3. **Check System Resources:**
   - Close background applications
   - Allocate more RAM to Minecraft
   - Update graphics drivers

### Memory Usage

**Symptoms:**
- Minecraft memory usage increases
- Garbage collection lag
- Out of memory errors

**Solutions:**
1. **Monitor Memory:**
   ```bash
   # In Minecraft debug menu (F3)
   # Check memory allocation
   # Look for increasing trend
   ```

2. **Adjust JVM Arguments:**
   ```
   # In Minecraft launcher
   # JVM Arguments:
   -Xmx4G -Xms2G -XX:+UseG1GC
   ```

3. **Restart Periodically:**
   - Restart Minecraft every few hours
   - Clear kill feed with planned command

---

## 🌐 Network Issues

### Multiplayer Not Working

**Symptoms:**
- Works in singleplayer, not multiplayer
- Other players don't see kill feed
- Server console shows errors

**Requirements:**
- Server needs Krylix installed
- All players need client-side version
- Same mod version on server and clients

**Setup Guide:**
```bash
# Server Setup:
1. Download Krylix server version
2. Place in server/mods/ folder
3. Restart server
4. Give players download link

# Client Setup:
1. Download same Krylix version
2. Place in .minecraft/mods/
3. Connect to server
4. Test with /testkill
```

### Connection Errors

**Symptoms:**
- "Failed to connect to server"
- Network timeout errors
- Packet loss warnings

**Solutions:**
1. **Check Mod Versions:**
   - Server and client must match exactly
   - Check version numbers

2. **Verify Network:**
   - Test internet connection
   - Check firewall settings
   - Try different server

3. **Clear Cache:**
   - Delete `.minecraft/config/krylix/` (if exists)
   - Restart Minecraft

---

## 🔧 Advanced Troubleshooting

### Debug Mode (Future Feature)

Planned debug commands:
```bash
/krylix debug toggle    # Enable debug logging
/krylix debug info      # Show current state
/krylix debug reload    # Reload configuration
/krylix debug reset     # Reset to defaults
```

### Log Analysis

**Important Log Messages:**
```
[Krylix]: Mod initialized successfully
[Krylix]: Received kill notification on client
[Krylix]: DOUBLE KILL! (streak: 2)
[Krylix]: Kill feed rendered X entries
```

**Error Messages to Watch For:**
```
[Krylix]: Failed to load mob texture
[Krylix]: Network packet error
[Krylix]: Render exception
```

### Clean Reinstall

**Complete Reinstall Steps:**
1. **Backup Configs:**
   ```bash
   # Save any custom settings
   cp -r .minecraft/config/krylix/ ~/krylix-backup/
   ```

2. **Remove All Files:**
   ```bash
   # Delete mod file
   rm .minecraft/mods/krylix-*.jar
   
   # Delete config (if exists)
   rm -rf .minecraft/config/krylix/
   ```

3. **Fresh Install:**
   ```bash
   # Download latest version
   # Place in mods folder
   # Start Minecraft
   ```

---

## 📞 Getting Help

### Before Reporting Issues

**Information to Include:**
1. **Minecraft Version:** 1.20.1
2. **Forge Version:** 47.1.0+
3. **Krylix Version:** Check in mods menu
4. **Java Version:** Run `java -version`
5. **Other Mods:** List of installed mods
6. **Error Log:** Latest.log file
7. **Steps to Reproduce:** What you did

**How to Get Logs:**
```bash
# Windows
%APPDATA%\.minecraft\logs\latest.log

# macOS
~/Library/Application Support/minecraft/logs/latest.log

# Linux
~/.minecraft/logs/latest.log
```

### Report Channels

- 🐛 **Bug Reports:** [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💡 **Feature Requests:** [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💬 **General Help:** [GitHub Discussions](https://github.com/eliasnvx/Krylix/discussions)
- 💬 **Live Chat:** [Discord Server](https://discord.gg/krylix)

### Issue Template

```markdown
## Bug Description
Brief description of the issue

## Steps to Reproduce
1. Go to...
2. Click on...
3. Run command...
4. See error...

## Expected Behavior
What should have happened

## Actual Behavior
What actually happened

## Screenshots/Videos
If applicable, add screenshots

## System Information
- Minecraft: 1.20.1
- Forge: 47.1.0
- Krylix: 1.0.0
- Java: 17.0.x
- OS: Windows 10 / macOS / Linux

## Additional Context
Any other relevant information
```

---

## 🏆 Common Solutions

### Quick Fixes That Work 90% of Time

1. **Restart Minecraft** - Clears temporary issues
2. **Check Forge Version** - Must be 47.1.0+
3. **Verify OP Status** - Need level 4 for commands
4. **Update Java** - Use Java 17 or higher
5. **Redownload Mod** - Fixes corrupted files
6. **Disable Conflicting Mods** - Other HUD mods can conflict
7. **Check Internet** - Needed for player skins

### Prevention Tips

- Keep mods updated to latest versions
- Read changelog before updating
- Test in singleplayer first
- Backup worlds before major updates
- Use same mod versions on server and clients

---

<div align="center">

**🐛 Found a bug? Help us improve by reporting it!**

**💡 Most issues are solved with a simple restart or update**

</div>
