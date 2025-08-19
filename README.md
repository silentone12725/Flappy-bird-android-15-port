# Flappy Bird Android 15 Compatible

A modernized version of the classic Flappy Bird game, updated for full compatibility with Android 15 and modern Android devices.

## 📱 About

This project brings the beloved Flappy Bird game to modern Android devices by updating the original APK for Android 15 compatibility. The game maintains its classic gameplay while ensuring smooth performance on contemporary smartphones and tablets.

## ✨ Features

- 🎮 **Classic Flappy Bird gameplay** - The original addictive experience
- 🚀 **Android 15 compatible** - Fully tested on the latest Android version
- 📱 **Modern device support** - Optimized for ARM64 and legacy architectures
- 🎯 **Predictive back gesture** - Supports Android's new navigation system
- ⚡ **Hardware acceleration** - Enhanced performance on modern devices
- 🔧 **Improved stability** - Updated permissions and configurations

## 🛠️ Technical Specifications

- **Target SDK**: Android 15 (API Level 35)
- **Minimum SDK**: Android 5.0 (API Level 21)
- **Architecture Support**: ARM32, ARM64, x86
- **Engine**: AndEngine 2D Game Engine
- **Graphics**: OpenGL ES 2.0

## 📋 System Requirements

- Android 5.0 (API 21) or higher
- OpenGL ES 2.0 support
- 50MB free storage space
- Network connection (for ads, optional)

## 🚀 Installation

### Method 1: Direct Install (Recommended)
1. Download the latest release APK
2. Enable "Install from unknown sources" in your device settings
3. Install the APK file
4. Launch and enjoy!

### Method 2: Build from Source
1. Install [APKTool](https://ibotpeaches.github.io/Apktool/)
2. Clone this repository
3. Follow the build instructions below

## 🔧 Building from Source

### Prerequisites
- APKTool 2.12.0 or higher
- Java Development Kit (JDK) 8+
- Android SDK Build Tools
- Keystore for signing (or create a new one)

### Build Steps
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/flappybird-android15.git
cd flappybird-android15

# 2. Build the APK
apktool b . -o flappybird-android15-unsigned.apk

# 3. Sign the APK (create keystore if needed)
keytool -genkey -v -keystore release.keystore -alias flappybird -keyalg RSA -keysize 2048 -validity 10000
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore release.keystore flappybird-android15-unsigned.apk flappybird

# 4. Align the APK
zipalign -v 4 flappybird-android15-unsigned.apk flappybird-android15-final.apk
```

## 📁 Project Structure

```
flappybird-android15/
├── AndroidManifest.xml          # Updated manifest with Android 15 compatibility
├── apktool.yml                  # APKTool configuration
├── tree.txt                     # Project structure documentation
├── assets/                      # Game assets and resources
│   ├── gfx/                     # Graphics assets
│   │   └── atlas.png           # Main sprite atlas
│   └── sounds/                  # Audio files
│       ├── sfx_die.ogg         # Death sound effect
│       ├── sfx_hit.ogg         # Collision sound effect
│       ├── sfx_point.ogg       # Score sound effect
│       ├── sfx_swooshing.ogg   # Wing swoosh sound
│       └── sfx_wing.ogg        # Wing flap sound
├── build/                       # Build artifacts
│   ├── resources.zip           # Compiled resources
│   └── apk/                    # APK build components
│       ├── AndroidManifest.xml
│       ├── classes.dex         # Compiled Java bytecode
│       ├── resources.arsc      # Compiled resources table
│       └── res/                # Processed resources
│           ├── color/          # Color state lists
│           ├── drawable/       # Vector drawables and XML graphics
│           ├── drawable-hdpi-v4/    # High density graphics
│           ├── drawable-ldpi-v4/    # Low density graphics  
│           ├── drawable-mdpi-v4/    # Medium density graphics
│           ├── drawable-xhdpi-v4/   # Extra high density graphics
│           ├── drawable-xxhdpi-v4/  # Extra extra high density graphics
│           ├── drawable-xxxhdpi-v4/ # Extra extra extra high density graphics
│           ├── layout/         # UI layout files
│           │   └── activity_splash.xml
│           └── raw/            # Raw resources
│               └── atlas.txt   # Sprite atlas configuration
├── lib/                        # Native libraries (AndEngine)
│   ├── arm64-v8a/             # ARM64 support (64-bit, NEW)
│   │   └── libandengine.so
│   ├── armeabi/               # Legacy ARM support (32-bit)
│   │   └── libandengine.so
│   ├── armeabi-v7a/          # Modern ARM support (32-bit)
│   │   └── libandengine.so
│   └── x86/                   # Intel x86 support (32-bit)
│       └── libandengine.so
├── original/                   # Original APK backup and metadata
│   ├── AndroidManifest.xml    # Original manifest (for reference)
│   └── META-INF/              # Original signing certificates
│       ├── CERT.RSA
│       ├── CERT.SF
│       └── MANIFEST.MF
└── smali/                     # Decompiled Java code (not shown in tree)
```

### 🎨 Asset Details

#### **Graphics (`assets/gfx/`)**
- `atlas.png` - Complete sprite sheet containing all game graphics (bird, pipes, background, UI elements)

#### **Audio (`assets/sounds/`)**
- High-quality OGG audio files for all game sound effects
- Optimized for mobile playback with minimal latency

#### **Multi-Density Support**
The project includes launcher icons and UI elements optimized for all Android screen densities:
- **LDPI** (120dpi) - Legacy low-density screens
- **MDPI** (160dpi) - Medium-density screens  
- **HDPI** (240dpi) - High-density screens
- **XHDPI** (320dpi) - Extra high-density screens
- **XXHDPI** (480dpi) - Extra extra high-density screens
- **XXXHDPI** (640dpi) - Extra extra extra high-density screens

## 🔄 Changelog

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for detailed version history.

## 🤝 Contributing

While this is a compatibility update for a classic game, contributions are welcome for:
- Bug fixes and stability improvements
- Additional device compatibility
- Performance optimizations
- Documentation improvements

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Test thoroughly on multiple devices
5. Submit a pull request

## ⚠️ Important Notes

- This is a **compatibility update** of the original Flappy Bird APK
- The game maintains its original gameplay and assets
- This project is for **educational and preservation purposes**
- Always respect intellectual property rights

## 🐛 Troubleshooting

### Common Issues

**Installation fails with "Unknown sources"**
- Enable "Install unknown apps" for your file manager in Android settings

**Game crashes on startup**
- Ensure your device meets minimum requirements
- Check that OpenGL ES 2.0 is supported
- Try clearing cache and reinstalling

**Poor performance**
- Ensure hardware acceleration is enabled in device settings
- Close other apps to free up memory
- Check if your device supports the required graphics features

**Touch controls not responsive**
- Disable any screen overlay apps
- Check touch sensitivity settings
- Ensure the game has necessary permissions

## 📄 License

This project updates the original Flappy Bird for modern Android compatibility. Please respect all applicable intellectual property rights and use responsibly.

## 🙏 Acknowledgments

- Original Flappy Bird by Dong Nguyen (.GEARS Studio)
- AndEngine community for the game engine
- APKTool developers for reverse engineering tools
- Android community for compatibility guidance

## 📞 Support

For technical issues or questions:
- Open an issue on GitHub
- Check the troubleshooting section above
- Ensure you're using a supported Android version

---

**Enjoy the classic Flappy Bird experience on your modern Android device!** 🐦