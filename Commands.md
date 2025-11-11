# 🎮 Commands

## 📋 Overview

Krylix provides several commands for testing and managing the kill feed. All commands are **client-side** and require **OP permission** (level 4) to use.

---

## 🔧 Basic Commands

### `/testkill`
**Description**: Generate a random test kill notification
**Permission**: OP (level 4)
**Usage**: `/testkill`

**Examples**:
```bash
/testkill
# Output: "Added test kill: Notch killed Zombie"
```

**What it does**:
- Creates a random kill entry
- Shows player/mob heads with correct textures
- Plays kill sound
- May trigger kill streak if used repeatedly

---

## 🗡️ Weapon-Specific Commands

### `/testkill sword`
**Description**: Generate a sword kill test
**Permission**: OP (level 4)
**Usage**: `/testkill sword`

**Features**:
- Shows ⚔️ Diamond Sword icon
- Random player vs mob kill
- Distance: 1-10 blocks (melee range)

### `/testkill bow`
**Description**: Generate a bow kill test
**Permission**: OP (level 4)
**Usage**: `/testkill bow`

**Features**:
- Shows 🏹 Bow icon
- Random player vs mob kill
- Distance: 15-30 blocks (ranged)

### `/testkill axe`
**Description**: Generate an axe kill test
**Permission**: OP (level 4)
**Usage**: `/testkill axe`

**Features**:
- Shows 🪓 Iron Axe icon
- Random player vs mob kill
- Distance: 1-8 blocks (melee range)

### `/testkill headshot`
**Description**: Generate a headshot kill test
**Permission**: OP (level 4)
**Usage**: `/testkill headshot`

**Features**:
- Shows ⚔️ Sword with headshot indicator
- Random player vs player kill
- Distance: 20-40 blocks
- Special headshot notification

---

## 🎯 Advanced Commands

### `/testkill multi`
**Description**: Generate 5 test kills rapidly
**Permission**: OP (level 4)
**Usage**: `/testkill multi`

**Features**:
- Creates 5 kills with 1-second intervals
- Perfect for testing kill streaks
- Mixed weapons and distances
- Triggers all streak levels (Double → Godlike)

**Example Output**:
```
[Krylix] DOUBLE KILL!
[Krylix] TRIPLE KILL!
[Krylix] MEGA KILL!
[Krylix] ULTRA KILL!
[Krylix] MONSTER KILL!
[Krylix] RAMPAGE!
[Krylix] GODLIKE!
```

---

## 📊 Command Output Examples

### Player vs Mob Kill
```
[02:15:23] [Server thread/INFO]: Added test kill: Notch killed Zombie
```
**Kill Feed Display**:
```
👤 Notch ⚔️ Diamond Sword 💚 20HP → 🧟 Zombie
```

### Mob vs Player Kill
```
[02:15:45] [Server thread/INFO]: Added test kill: Skeleton killed Player2
```
**Kill Feed Display**:
```
💀 Skeleton 🏹 Arrow 💚 15HP → 👤 Player2
```

### Headshot Kill
```
[02:16:10] [Server thread/INFO]: Added test kill: Jeb_ killed Alex
```
**Kill Feed Display**:
```
👤 Jeb_ 💀 Headshot 💚 18HP → 👤 Alex
```

---

## 🔍 Testing Scenarios

### Testing Kill Streaks
1. **Run**: `/testkill multi`
2. **Observe**: Streak announcements in chat
3. **Check**: Sound effects (increasing pitch)
4. **Verify**: Golden text formatting

### Testing Different Mobs
```bash
# Test various mobs
/testkill sword
/testkill sword
/testkill sword
# Repeat to see different mob heads
```

### Testing Weapon Icons
```bash
# Test all weapon types
/testkill sword    # ⚔️ Sword
/testkill bow      # 🏹 Bow
/testkill axe      # 🪓 Axe
/testkill headshot # 💀 Headshot
```

### Testing Distance Display
```bash
# Close range (melee)
/testkill sword

# Long range (ranged)
/testkill bow

# Very long range
/testkill headshot
```

---

## ⚙️ Command Configuration

### Permission Setup
Add to your server's `ops.json`:
```json
{
  "uuid": "player-uuid-here",
  "name": "player-name",
  "level": 4,
  "bypassesPlayerLimit": false
}
```

Or with permission plugins:
```
# PermissionsEx
krylix.command.testkill: true

# LuckPerms
permission set player krylix.command.testkill true

# Group Manager
g:admin krylix.command.testkill: true
```

### Command Aliases (Future Feature)
Planned aliases for easier access:
```
/k, /killfeed, /kf - aliases for /testkill
```

---

## 🐛 Troubleshooting Commands

### "Unknown Command" Error
**Causes**:
- Not OP (need level 4)
- Mod not loaded properly
- Server missing mod

**Solutions**:
1. Check OP status: `/op your-name`
2. Verify mod is in server mods folder
3. Restart server if needed

### No Kill Feed Display
**Causes**:
- HUD disabled
- Client-side mod missing
- Render issue

**Solutions**:
1. Check mod is loaded in mods list
2. Try different screen resolution
3. Restart Minecraft client

### No Sound Effects
**Causes**:
- Sound volume muted
- Audio bug
- Resource pack conflict

**Solutions**:
1. Check Minecraft sound settings
2. Remove conflicting resource packs
3. Restart Minecraft

---

## 📈 Command Statistics

Track your testing with these metrics:

### Kill Feed Performance
- **Display Duration**: 15 seconds per entry
- **Max Entries**: 5 simultaneous
- **Fade Out**: Smooth 1-second transition
- **Position**: Top-right corner

### Kill Streak Timing
- **Streak Window**: 10 seconds
- **Sound Delay**: 0.5 seconds
- **Text Duration**: 3 seconds in chat
- **Max Streak**: Unlimited (GODLIKE+)

---

## 🎮 Pro Tips

### For Content Creators
1. Use `/testkill multi` for dramatic streaks
2. Combine with recording software
3. Position camera to show kill feed clearly

### For Server Admins
1. Test commands before enabling for players
2. Monitor performance with many users
3. Configure permissions appropriately

### For Developers
1. Use commands to test mod integration
2. Verify network packet handling
3. Test with different mod combinations

---

## 📞 Need Help?

If commands aren't working:

- 🐛 **Report issues**: [GitHub Issues](https://github.com/eliasnvx/Krylix/issues)
- 💬 **Ask questions**: [Discord](https://discord.gg/krylix)
- 📖 **Check wiki**: [Full Documentation](https://github.com/eliasnvx/Krylix/wiki)

---

<div align="center">

**🎯 Use these commands to master Krylix!**

</div>
