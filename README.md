# 🎋 BambooEat

> A lightweight Paper plugin that makes bamboo edible — complete with eating animation, particles, and sound. 

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.x-brightgreen)
![Paper](https://img.shields.io/badge/Server-Paper-blue)
![Geyser](https://img.shields.io/badge/Bedrock-Geyser%20Compatible-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## ✨ Features

- 🍃 Bamboo is now edible — right-click to eat just like any vanilla food
- 🎬 Custom eating animation with arm swing and item particles
- 🔊 Layered eating sounds (generic eat + bamboo hit) for a satisfying crunch
- ⚖️ Balanced stats — bamboo is a weak survival food, not a cheese item
- ⏱️ Configurable eat speed, hunger restore, saturation, and cooldown
- 🧱 Smart placement detection — right-clicking to **plant** bamboo still works normally
- 🌐 Fully compatible with **Geyser** (Bedrock players see and hear all effects)
- ⚙️ Reload config without restarting the server

---

## 📋 Requirements

| Requirement | Version |
|-------------|---------|
| Java | 17+ |
| Paper / Purpur | 1.21.0 – 1.21.x |
| Geyser *(optional)* | Any current release |

> ⚠️ **Does not support 1.20.x.** The plugin uses the `FoodComponent` API introduced in Paper 1.21.

---

## 🚀 Installation

1. Purchase and download the plugin from **[BuiltByBit](https://builtbybit.com/resources/bambooeat-edible-bamboo-plugin.101395/)**
2. Drop the JAR into your server's `/plugins` folder
3. Restart the server
4. Edit `plugins/BambooEat/config.yml` to your liking
5. Run `/bambooeat reload` to apply changes without a restart

---

## ⚙️ Configuration

```yaml
# ╔══════════════════════════════════════╗
# ║     BambooEat  |  GalaxyModz Dev    ║
# ╚══════════════════════════════════════╝

# Your license key — obtain via our Discord
license-key: "YOUR-KEY-HERE"

eating:
  hunger-restore: 2
  saturation-restore: 0.4
  cooldown-ticks: 10
  sound-volume: 1.0
  sound-pitch: 1.0
  effect: NONE
  effect-duration-ticks: 60
  effect-amplifier: 0
```

### Config Reference

| Key | Default | Description |
|-----|---------|-------------|
| `license-key` | `""` | Your license key — get it via Discord |
| `hunger-restore` | `2` | Hunger points restored (2 = one full shank) |
| `saturation-restore` | `0.4` | Saturation restored — low means hunger drains back quickly |
| `cooldown-ticks` | `10` | Ticks between eating (10 = 0.5 seconds) |
| `sound-volume` | `1.0` | Volume of eating sounds (0.0 – 1.0) |
| `sound-pitch` | `1.0` | Pitch of eating sounds (0.5 – 2.0) |
| `effect` | `NONE` | Potion effect on eat — e.g. `SPEED`, `REGENERATION`, `NONE` |
| `effect-duration-ticks` | `60` | How long the effect lasts (20 ticks = 1 second) |
| `effect-amplifier` | `0` | Effect strength (0 = level I, 1 = level II) |

### Balance Reference

| Food | Hunger | Saturation | Eat Speed |
|------|--------|------------|-----------|
| Bamboo *(this plugin)* | 2 | 0.4 | 1.6s |
| Carrot | 3 | 3.6 | 1.61s |
| Apple | 4 | 2.4 | 1.61s |
| Bread | 5 | 6.0 | 1.61s |

Bamboo is intentionally weak — good for emergencies, not a replacement for real food.

---

## 🛠️ Commands & Permissions

| Command | Permission | Description |
|---------|-----------|-------------|
| `/bambooeat reload` | `bambooeat.reload` | Reloads the config file |

> Ops have all permissions by default.

---

## 🌐 Bedrock / Geyser Support

> ⚠️ **Bedrock Edition Notice:** Bedrock players (via Geyser) have full functionality — hunger restore, sounds, particles and burp all work perfectly. However due to a Bedrock client limitation, the eating hand animation is not visible on Bedrock. We are currently working on a custom texture pack solution to make the full experience available for Bedrock players as well. This will be released as a **free update** once ready. Stay tuned in our Discord for updates!

| Feature | Java | Bedrock (Geyser) |
|---------|------|-----------------|
| Hunger restore | ✅ | ✅ |
| Sounds & burp | ✅ | ✅ |
| Particles | ✅ | ✅ |
| Eating hand animation | ✅ | ⚠️ Coming soon |

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
