# Quick Start Guide - VR Heritage Education

## 5-Minute Setup

### Prerequisites Check
```bash
# Verify Git installed
git --version

# Check Unity Hub is installed
# Download from: https://unity.com/download
```

### Step 1: Clone Repository (2 minutes)

```bash
# Navigate to desired folder
cd C:\Dev  # or your preferred directory

# Clone the repository
git clone https://github.com/tcs/vr-heritage-education.git
cd vr-heritage-education

# Verify project structure
dir  # Check that Assets, Documentation, etc. exist
```

### Step 2: Open in Unity (2 minutes)

```
Method 1: Via Unity Hub
1. Open Unity Hub
2. Click "Open project from disk"
3. Navigate to vr-heritage-education folder
4. Click "Open"
5. Wait for Unity to load (first time: 5-10 minutes)

Method 2: Direct Open
1. Open Unity Editor (2022.3 LTS)
2. File → Open Project
3. Select vr-heritage-education folder
```

### Step 3: Verify Setup (1 minute)

```
Inside Unity Editor:
1. Wait for import process to complete
2. Open "MonumentExploration" scene in Assets/Scenes
3. Press Play (or Ctrl+P)
4. Verify game runs without errors
5. Check Console window for any warnings
```

## Project Structure Quick Reference

```
vr-heritage-education/
├── Assets/
│   ├── Scripts/                 # All C# code
│   │   ├── VR/                 # Locomotion, controllers
│   │   ├── Heritage/           # Monument and hotspot logic
│   │   ├── Audio/              # Audio management
│   │   ├── UI/                 # User interface
│   │   └── Managers/           # Game management systems
│   ├── Scenes/                 # Unity scene files
│   ├── Resources/              # Audio, models, materials
│   ├── Prefabs/                # Reusable components
│   └── Documentation/          # In-engine documentation
├── Documentation/              # Project documentation
├── README.md                   # Start here!
├── REQUIREMENTS.md             # Dependencies
└── CHANGELOG.md               # Version history
```

## Common Development Tasks

### Running the Application

#### Play in Editor
```
1. Open MonumentExploration scene
2. Press Play (or Space)
3. Move mouse to rotate view, WASD to move
4. Press Escape to exit play mode
```

#### Build for Meta Quest
```
1. File → Build Settings
2. Switch Platform to Android
3. Configure XR Settings (Meta Quest enabled)
4. File → Build And Run
5. Select connected Quest device
6. Wait for build completion (15-30 min)
```

#### Build for PC VR
```
1. File → Build Settings
2. Keep Platform as Windows Standalone
3. Configure for 1920x1200 resolution
4. File → Build
5. Select output folder
6. Wait for build completion (10-15 min)
7. Run .exe to launch
```

### Making Code Changes

#### Adding a New Script
```
1. Right-click in Assets/Scripts → C# Script
2. Name your script (e.g., NewFeature.cs)
3. Open and start coding
4. Unity auto-compiles on save
5. Check Console for compilation errors
```

#### Editing Existing Code
```
Option 1: Via Visual Studio
1. Assets → Open C# Project
2. Visual Studio launches
3. Edit and Save
4. Return to Unity (auto-compiles)

Option 2: Via VS Code
1. Open folder in VS Code
2. Edit files in Assets/Scripts
3. Save (Unity auto-compiles in background)
```

#### Testing Your Changes
```
1. Make changes to scripts
2. Save file
3. Return to Unity Editor (wait for compilation)
4. Press Play to test
5. Use Console to view Debug.Log() output
6. Fix issues and iterate
```

### Importing Assets

#### 3D Models (Blender/FBX)
```
1. File → Export as FBX from Blender
2. Drag FBX into Assets/Models
3. Configure import settings in Inspector
4. Assign materials if needed
5. Create prefab and place in scene
```

#### Audio Files
```
1. Convert to MP3 or WAV (44.1kHz recommended)
2. Drag into Assets/Resources/Audio
3. Configure audio import settings
4. Reference in code: Resources.Load("Audio/filename")
```

#### Textures/Materials
```
1. Place PNG/JPG files in Assets/Materials
2. Create Material from Shader
3. Assign texture to material
4. Apply to 3D model
```

## Troubleshooting Quick Fixes

### Project Won't Open
```
Error: "Invalid path"
Fix:
1. Ensure path has no special characters
2. Check for spaces in folder names
3. Try moving to C:\Projects\vr-heritage

Error: "Missing packages"
Fix:
1. Window → Package Manager
2. Install missing packages automatically
3. Wait for import completion
```

### Play Mode Errors
```
Error: "NullReferenceException"
Fix:
1. Check Console for which script/line
2. Verify GameObject/Component exists
3. Add Debug.Log() to trace execution
4. Check scene hierarchy for missing objects

Error: "Missing script"
Fix:
1. Reimport project: Assets → Reimport All
2. Check if script file still exists
3. Reattach script to GameObject if needed
```

### Build Failures
```
Error: "Android SDK not found"
Fix:
1. Edit → Preferences → External Tools
2. Set Android SDK and NDK paths
3. Ensure API 29+ installed in SDK Manager
4. Rebuild project

Error: "XR Plugin not loaded"
Fix:
1. Window → XR Plugin Management
2. Ensure Meta XR and OpenXR enabled
3. Reimport XR packages
4. Reimport project
```

### Performance Issues
```
FPS too low:
1. Lower Quality settings (Edit → Project Settings)
2. Reduce texture resolution
3. Disable shadow effects during testing
4. Open Profiler (Window → Analysis → Profiler)
5. Check for expensive operations

Memory too high:
1. Check Profiler for leaks
2. Reduce audio buffer size
3. Implement texture streaming
4. Remove unnecessary GameObjects from scene
```

## Development Workflow

### Typical Development Day

```
1. Pull latest code
   git pull origin main

2. Open project in Unity
   - Wait for import
   - Check for compilation errors

3. Create feature branch
   git checkout -b feature/my-feature

4. Make changes
   - Edit scripts in IDE
   - Test in Play mode frequently
   - Check console for errors

5. Commit changes
   git add .
   git commit -m "Add feature description"

6. Push to GitHub
   git push origin feature/my-feature

7. Create Pull Request
   - On GitHub.com
   - Request review
   - Address review comments
   - Merge when approved
```

### Testing Checklist Before Commit

```
☐ Code compiles without errors
☐ No warnings in Console
☐ Feature works in Play mode
☐ No performance regression
☐ Updated documentation if needed
☐ Following code style guide
☐ New features have unit tests
```

## Useful Keyboard Shortcuts

```
Ctrl+P : Play/Stop
Ctrl+Shift+F : Search in all scripts
Ctrl+H : Find and Replace
Ctrl+T : Asset Search
W, E, R : Transform/Rotate/Scale tools
F : Frame selected object
Ctrl+Z : Undo
Ctrl+Y : Redo
```

## Getting Help

### Documentation
- **Main README**: [README.md](README.md)
- **Architecture**: [Documentation/Architecture.md](Documentation/Architecture.md)
- **Design**: [Documentation/Design_Document.md](Documentation/Design_Document.md)
- **API Docs**: In-code comments and docstrings

### Online Resources
- **Unity Docs**: https://docs.unity3d.com
- **XR Toolkit**: https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit/latest
- **Meta XR**: https://developers.meta.com/docs/quest

### Community
- **GitHub Issues**: https://github.com/tcs/vr-heritage-education/issues
- **Discussions**: https://github.com/tcs/vr-heritage-education/discussions
- **Email Support**: vr-heritage@tcs.com

## Next Steps

1. ✅ Clone repository
2. ✅ Open in Unity 2022.3 LTS
3. ✅ Run scene in Play mode
4. ✅ Read [Architecture.md](Documentation/Architecture.md)
5. ✅ Explore code in Assets/Scripts
6. ✅ Try making small changes
7. ✅ Build for your target platform
8. ✅ Start contributing!

---

**Last Updated**: February 5, 2026  
**Time to Complete**: ~15 minutes total  
**Difficulty**: Beginner-friendly with Unity experience
