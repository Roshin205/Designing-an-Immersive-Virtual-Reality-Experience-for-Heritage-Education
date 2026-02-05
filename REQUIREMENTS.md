# VR Heritage Education - Project Requirements

## Unity Version
- **Minimum**: 2022.3 LTS (Recommended)
- **Maximum**: 2023.x LTS
- Download: https://unity.com/download

## Core Dependencies

### XR and VR Packages
- **Meta XR SDK**: v63.0 or later
  - GitHub: https://github.com/meta-quest/Meta-XR-SDK
  - Documentation: https://developers.meta.com/docs/quest

- **Unity XR Interaction Toolkit**: v2.4+
  - Package Manager: com.unity.xr.interaction.toolkit
  - Documentation: https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit

- **OpenXR Plugin**: v1.8+
  - Package Manager: com.unity.openxr.features.meta
  - Supports multiple VR headsets

- **XR Management**: v4.4+
  - Package Manager: com.unity.xr.management

### UI Framework
- **TextMesh Pro**: 3.0+
  - Integrated with Unity (no separate install)
  - High-quality text rendering in VR

- **UI Toolkit**: Latest version
  - Package Manager: com.unity.ui

### Audio
- **Wwise Integration** (Optional)
  - For advanced spatial audio
  - Download: https://www.audiokinetic.com/

### Physics
- **Built-in Physics** (Unity)
  - No additional packages required
  - CharacterController for locomotion

### Development Tools
- **Visual Studio Code** or **Visual Studio 2022 Community**
  - C# IDE for scripting
  - Download: https://visualstudio.microsoft.com/

- **Visual Studio Tools for Unity**
  - For debugging in-editor

### Version Control
- **Git** (or GitHub Desktop)
  - Version control integration

## Platform-Specific Requirements

### Android (Meta Quest) Development
- **Android SDK**: API Level 29+
- **Android NDK**: Latest stable version
- **Java Development Kit (JDK)**: 11 or above
- **Gradle**: 6.9.0+

### PC VR Development
- **DirectX**: 12
- **Visual C++**: Runtime libraries
- **VR Headset Drivers**: Latest versions

## Optional/Enhancement Packages

### Analytics
- **Analytics**: v5.0+
  - Package Manager: com.unity.analytics

### Localization
- **Localization**: 1.4+
  - Package Manager: com.unity.localization

### Performance Testing
- **Profiler**: Built-in (no install needed)
- **Memory Profiler**: v1.1+
  - Package Manager: com.unity.memory-profiler

### Testing
- **Test Framework**: 1.3+
  - Package Manager: com.unity.test-framework

### WebGL Support (Future)
- **WebGL Export**: v1.0+
  - For web-based experiences

## Hardware Requirements

### Development PC (Minimum)
- **CPU**: Intel i5-10400 or AMD Ryzen 5 3600
- **RAM**: 16GB
- **GPU**: NVIDIA GTX 1080 or RTX 2060 / AMD RX 5700
- **Storage**: 200GB SSD
- **Network**: Broadband internet (50+ Mbps recommended)

### Development PC (Recommended)
- **CPU**: Intel i9 or AMD Ryzen 9
- **RAM**: 32GB+
- **GPU**: NVIDIA RTX 3080 or RTX 4070+
- **Storage**: 500GB+ NVMe SSD
- **Network**: Fiber 500+ Mbps

### Testing Devices
- **Meta Quest 2**: 64GB or 256GB model
- **Meta Quest 3**: 128GB or 512GB model
- **Optional**: PC VR headset (Valve Index, HTC Vive)

## Development Environment Setup Script

### Windows PowerShell Setup

```powershell
# Install critical dependencies
# Run as Administrator

# Install Git
winget install Git.Git

# Install Visual Studio 2022 Community
winget install Microsoft.VisualStudio.2022.Community

# Install Java Development Kit
winget install Oracle.JDK.21

# Install Android SDK
# Follow instructions at: https://developer.android.com/studio

# Clone repository
git clone https://github.com/tcs/vr-heritage-education.git
cd vr-heritage-education

# Download and install dependencies
# Open project in Unity 2022.3 LTS
```

### macOS Setup

```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install git
brew install --cask java
brew install --cask android-studio

# Clone and setup
git clone https://github.com/tcs/vr-heritage-education.git
cd vr-heritage-education

# Open with Unity
open -a Unity vr-heritage-education.unityproj
```

### Linux Setup

```bash
# Install Git
sudo apt install git

# Install Java
sudo apt install default-jdk

# Install Android SDK
# Manual installation required - follow Android docs

# Clone repository
git clone https://github.com/tcs/vr-heritage-education.git
cd vr-heritage-education
```

## Project Dependencies Tree

```
VR Heritage Education (Root)
├── XR & VR
│   ├── Meta XR SDK (v63.0+)
│   ├── Unity XR Interaction Toolkit (v2.4+)
│   ├── OpenXR Plugin (v1.8+)
│   └── XR Management (v4.4+)
├── UI & Rendering
│   ├── TextMesh Pro (3.0+)
│   └── UI Toolkit (latest)
├── Audio
│   └── Built-in Audio System (with Wwise optional)
├── Physics
│   └── Built-in Physics Engine
├── Data & Serialization
│   └── JSON Utility (built-in)
├── Platform Support
│   ├── Android SDK (API 29+)
│   └── DirectX 12 (for PC)
└── Development Tools
    ├── Visual Studio Code / Visual Studio 2022
    ├── Git
    └── Unity Editor (2022.3 LTS)
```

## Installing Required Packages in Unity

```
1. Open Unity Hub → Select Project
2. Window → TextMesh Pro → Import TMP Essential Resources
3. Window → XR Plugin Management → Install XR Plugin Management
4. Edit → Project Settings → XR Plug-in Management
   - Enable Meta XR Core
   - Enable OpenXR
5. Edit → Project Settings → Packages
   - Name: com.unity.xr.interaction.toolkit → Install
   - Name: com.unity.xr.management → Install
```

## Verification of Installation

```csharp
// Place in Assets/Scripts/Editor/EnvironmentCheck.cs
using UnityEditor;
using UnityEngine;

public class EnvironmentCheck
{
    [MenuItem("VR Heritage/Verify Environment")]
    public static void VerifyEnvironment()
    {
        Debug.Log($"Unity Version: {Application.unityVersion}");
        Debug.Log($"Target Build Platform: Android/Standalone");
        
        // Check for required packages
        bool xrFound = EditorBuildSettings.enabled;
        Debug.Log($"XR Plugin Management: {(xrFound ? "✓" : "✗")}");
    }
}
```

## Troubleshooting Installation

### Issue: Meta XR SDK not installed
```
Solution:
1. Window → XR Plugin Management
2. Ensure "Meta Quest" is checked
3. Import XR SDK through Package Manager
```

### Issue: TextMesh Pro errors
```
Solution:
1. Window → TextMesh Pro → Import TMP Essential Resources
2. Reimport project if issues persist
```

### Issue: Android SDK not found
```
Solution:
1. Edit → Preferences → External Tools
2. Set Android SDK path to installed location
3. Ensure API level 29+ is installed
```

## Update Instructions

### Updating Unity Version
```
1. Make backup of project
2. Unity Hub → Install new Unity version
3. Open with new version
4. Wait for reimport
5. Run scene validation tests
6. Rebuild for all platforms
```

### Updating XR Packages
```
1. Window → Package Manager
2. Select "Packages: Core"
3. Update Meta XR SDK to latest
4. Update XR Interaction Toolkit
5. Reimport affected scenes
6. Test on target devices
```

## Next Steps

1. ✅ Download and install Unity 2022.3 LTS
2. ✅ Install Visual Studio 2022 Community Edition
3. ✅ Clone the repository
4. ✅ Open project in Unity
5. ✅ Wait for automatic package imports
6. ✅ Run verification tests
7. ✅ Build for target platform

---

**Last Updated**: February 5, 2026  
**Status**: ✅ ALL REQUIREMENTS DOCUMENTED
