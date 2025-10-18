# JennyProtects

[![Minecraft](https://img.shields.io/badge/Minecraft-1.17--1.21-brightgreen.svg)](https://www.spigotmc.org/)
[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> Advanced land protection system with golden shovel simplicity

JennyProtects is a comprehensive land protection plugin for Spigot/Paper servers that allows players to claim and protect their builds using an intuitive golden shovel tool. With multi-language support, Vault integration, and interactive GUIs, it provides a complete solution for server land management.

---

## ✨ Features

### 🛡️ Advanced Protection System
- **Golden Shovel Claims**: Simple corner-based claim creation
- **Visual Boundaries**: Particle effects show claim borders
- **Complete Protection**: Blocks, containers, entities, PvP, explosions, crop trampling
- **Smart Validation**: Automatic overlap detection and size limits
- **Buffer Zones**: Configurable spacing between claims

### 👥 Trust Management
- **Three Trust Levels**: NONE, ACCESS (containers), FULL (build rights)
- **Interactive GUI**: Easy-to-use graphical interface
- **Visual Feedback**: Clear trust level indicators
- **Quick Management**: Add/remove trusted players instantly

### 🌍 Biome Customization
- **50+ Biomes**: Change your claim's biome
- **Economy Integration**: Vault support for biome costs
- **Cooldown System**: Prevents abuse with configurable timers
- **Daily Limits**: Control how often players can change biomes

### 💾 Database & Backup
- **SQLite Storage**: Reliable primary database
- **JSON Backups**: Automatic backup system
- **Auto-Migration**: Seamless database updates
- **Data Integrity**: Protected against corruption

### 🎨 Interactive GUIs
- **Claim List Viewer**: Browse and teleport to your claims
- **Trust Management**: Visual trust player management
- **Trust Level Selector**: Easy trust level assignment
- **Biome Selector**: Browse and select biomes

### 🌐 Multi-Language Support
- **6 Languages**: English, Portuguese (BR), Spanish, Italian, Russian, Chinese
- **150+ Messages**: Fully translated per language
- **Command Aliases**: Native language commands
- **Auto-Detection**: Server language configuration

---

## 📦 Installation

1. **Download** the latest `JennyProtects.jar` from releases
2. **Place** the JAR file in your server's `plugins` folder
3. **(Optional)** Install [Vault](https://www.spigotmc.org/resources/vault.34315/) for economy features
4. **Start** or restart your server
5. **Configure** settings in `plugins/JennyProtects/config.yml`
6. **Reload** with `/jennyprotects reload`

---

## 🎮 Quick Start

### Creating a Claim
1. Get a golden shovel (or use `/claimtool`)
2. **Right-click** to set first corner
3. **Right-click** to set second corner
4. **Shift + Right-click** to confirm (or Right-click to cancel)
5. Visual particles show your claim boundaries

### Managing Trust
1. Stand in your claim
2. Use `/trust <player>` to open GUI
3. Select trust level (ACCESS or FULL)
4. Player can now interact based on trust level

### Changing Biome
1. Stand in your claim
2. Use `/setbiome list` to see available biomes
3. Use `/setbiome <biome>` to change
4. Requires Vault economy if enabled

---

## 📝 Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/claim` | Create a new claim | `jennyprotects.claim` |
| `/trust <player>` | Open trust management GUI | `jennyprotects.trust` |
| `/untrust <player>` | Remove player trust | `jennyprotects.trust` |
| `/claimlist` | View all your claims | `jennyprotects.list` |
| `/abandonclaim` | Delete current claim | `jennyprotects.abandon` |
| `/claiminfo` | View claim information | `jennyprotects.info` |
| `/setbiome <biome>` | Change claim biome | `jennyprotects.setbiome` |
| `/claimtool` | Get golden shovel tool | `jennyprotects.claim` |
| `/claimgui` | Open claims GUI | `jennyprotects.list` |
| `/trustlist` | List trusted players | `jennyprotects.trust` |
| `/jennyprotects` | Main plugin command | - |
| `/jennyprotects reload` | Reload configuration | `jennyprotects.reload` |

### Command Aliases
- **Portuguese**: `/terreno`, `/proteger`, `/confiar`, `/abandonar`
- **Spanish**: `/territorio`, `/proteger`, `/confiar`, `/abandonar`

---

## ⚙️ Configuration

### Main Settings
```yaml
claims:
  min-size: 10              # Minimum claim size (10x10)
  max-size: 500             # Maximum claim size (500x500)
  max-claims-per-player: 5  # Max claims per player
  initial-blocks: 500       # Starting claim blocks
  blocks-per-hour: 100      # Blocks earned per hour
  buffer-distance: 10       # Space between claims

biome:
  enabled: true             # Enable biome changes
  cost:
    enabled: true           # Require payment
    amount: 1000.0          # Cost per change
  cooldown: 86400           # 24 hours in seconds

protection:
  block-break: true         # Protect from breaking
  block-place: true         # Protect from placing
  pvp: true                 # Disable PvP in claims
  explosions: true          # Prevent explosions
  crop-trample: true        # Protect farmland
```

### Language Configuration
```yaml
language: en  # Options: en, pt_br, es, it, ru, zh
```

### Database Settings
```yaml
database:
  type: sqlite              # Database type
  backup:
    enabled: true           # Auto JSON backup
    interval: 3600          # Backup every hour
```

---

## 🔐 Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `jennyprotects.claim` | Create claims | true |
| `jennyprotects.trust` | Manage trust | true |
| `jennyprotects.untrust` | Remove trust | true |
| `jennyprotects.abandon` | Delete claims | true |
| `jennyprotects.info` | View claim info | true |
| `jennyprotects.list` | List claims | true |
| `jennyprotects.setbiome` | Change biomes | true |
| `jennyprotects.admin` | Admin commands | op |
| `jennyprotects.reload` | Reload config | op |
| `jennyprotects.blocks.bonus.<amount>` | Bonus claim blocks | false |

### Bonus Blocks Example
```yaml
# Give players extra claim blocks
jennyprotects.blocks.bonus.1000  # +1000 blocks
jennyprotects.blocks.bonus.5000  # +5000 blocks
```

---

## 🔌 Dependencies

### Required
- **Spigot/Paper**: 1.17.x - 1.21.x
- **Java**: 17 or higher

### Optional (Soft Dependencies)
- **[Vault](https://www.spigotmc.org/resources/vault.34315/)**: Economy integration for biome costs
- **[Essentials](https://www.spigotmc.org/resources/essentialsx.9089/)**: Full compatibility

---

## 🛠️ Technical Details

### Architecture
- **Modular Design**: 10 separate packages
- **52+ Classes**: Optimized Java code
- **Event-Driven**: Efficient protection system
- **SQLite Database**: Fast local storage
- **JSON Backups**: Redundant data protection

### Performance
- **Particle Cooldown**: 500ms prevents spam
- **Efficient Lookups**: Optimized claim algorithms
- **Minimal Memory**: Small footprint design
- **Async Operations**: Non-blocking database
- **Scalable**: Tested on large servers

### Project Structure
```
src/main/java/com/jennyprotects/
├── commands/         # Command handlers (11 classes)
├── database/         # Database management (3 classes)
├── events/           # Event listeners (5 classes)
├── gui/              # GUI interfaces (4 classes)
├── hooks/            # Plugin integrations (2 classes)
├── managers/         # Core managers (6 classes)
├── models/           # Data models (3 classes)
├── trust/            # Trust system (2 classes)
├── utils/            # Utilities (4 classes)
└── JennyProtects.java # Main plugin class

src/main/resources/
├── config.yml        # Main configuration
├── plugin.yml        # Plugin metadata
└── languages/        # Translation files
    ├── messages_en.yml     # English
    ├── messages_pt_br.yml  # Portuguese (BR)
    ├── messages_es.yml     # Spanish
    ├── messages_it.yml     # Italian
    ├── messages_ru.yml     # Russian
    └── messages_zh.yml     # Chinese
```

---

## 🌐 Supported Languages

| Language | Code | Status |
|----------|------|--------|
| 🇺🇸 English | `en` | ✅ Complete (150+ keys) |
| 🇧🇷 Portuguese (BR) | `pt_br` | ✅ Complete (150+ keys) |
| 🇪🇸 Spanish | `es` | ✅ Complete (150+ keys) |
| 🇮🇹 Italian | `it` | ✅ Complete (150+ keys) |
| 🇷🇺 Russian | `ru` | ✅ Complete (150+ keys) |
| 🇨🇳 Chinese | `zh` | ✅ Complete (150+ keys) |

---

## 🐛 Bug Reports & Support

If you encounter any issues or have suggestions:

1. **Check** existing issues on GitHub
2. **Provide** the following information:
   - Server version (Spigot/Paper)
   - Plugin version
   - Console error messages
   - Steps to reproduce
3. **Submit** a detailed bug report

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

### Development Requirements
- Java 17+
- Maven 3.6+
- Spigot API 1.17.1+

### Building from Source
```bash
git clone https://github.com/yourusername/JennyProtects.git
cd JennyProtects
mvn clean package
```

The compiled JAR will be in `target/JennyProtects-1.0.3.jar`

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Credits

- **Developer**: [Your Name]
- **Contributors**: [List contributors]
- **Special Thanks**: Minecraft community for testing and feedback

---

## 📊 Statistics

- **52+** Java classes
- **150+** translated messages per language
- **11** commands with aliases
- **8** protection types
- **4** interactive GUIs
- **6** language translations
- **50+** supported biomes

---

## 🚀 Roadmap

### Future Features
- [ ] SubZone system (subdivide claims)
- [ ] Advanced permission flags
- [ ] API for other plugins
- [ ] WorldGuard integration
- [ ] MySQL/PostgreSQL support
- [ ] Web dashboard

---

## ⭐ Show Your Support

If you like this plugin, please:
- ⭐ Star the repository
- 📢 Share with your friends
- 🐛 Report bugs
- 💡 Suggest features
- ✍️ Write a review

---

**Made with ❤️ for the Minecraft community**
