# Immersive Virtual Reality Experience for Heritage Education

## Project Overview

This is a cross-platform VR application that enables users to explore Indian heritage monuments (Konark Sun Temple / Hampi) in an immersive, interactive, and educational manner. The application is built using Unity with C# and integrates spatial audio narration, interactive hotspots, and performance-optimized rendering.

## Objectives

- Simulate a single heritage monument in realistic detail
- Provide comfortable VR locomotion for spatial exploration
- Integrate educational hotspots with historical information
- Implement spatial audio narration
- Optimize performance for real-time VR rendering on multiple platforms

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Game Engine | Unity (LTS Version) |
| Programming Language | C# |
| VR SDK | Unity XR Interaction Toolkit / Meta XR SDK |
| 3D Modeling | Blender |
| Audio Processing | Audacity |
| IDE | Visual Studio / VS Code |
| Version Control | Git/GitHub |
| Testing Device | Meta Quest / PC VR |

## Project Structure

```
Assets/
├── Scripts/
│   ├── VR/
│   │   ├── VRLocomotion.cs
│   │   ├── VRController.cs
│   │   └── VRInteractionManager.cs
│   ├── Heritage/
│   │   ├── HeritageMonument.cs
│   │   ├── HotspotTrigger.cs
│   │   └── MonumentData.cs
│   ├── Audio/
│   │   ├── SpatialAudioManager.cs
│   │   └── AudioNarration.cs
│   ├── UI/
│   │   ├── InfoPanel.cs
│   │   ├── UIManager.cs
│   │   └── HotspotUIController.cs
│   └── Managers/
│       ├── GameManager.cs
│       ├── ConfigurationManager.cs
│       └── PerformanceOptimizer.cs
├── Scenes/
│   ├── MainMenu.unity
│   ├── MonumentExploration.unity
│   └── EducationalContent.unity
├── Resources/
│   ├── Audio/
│   │   ├── Narrations/
│   │   └── Ambient/
│   ├── Models/
│   │   └── HeritageAssets/
│   └── Materials/
├── Prefabs/
│   ├── Hotspots/
│   ├── UI/
│   └── Interactive/
└── Documentation/
    ├── Design_Document.md
    ├── Architecture.md
    ├── Testing_Report.md
    └── Deployment_Guide.md
```

## Installation & Setup

### Prerequisites

- Unity 2022 LTS or later
- Meta XR SDK v63 or higher
- Visual Studio 2022 Community Edition or VS Code
- Git for version control

### Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/vr-heritage-education.git
   cd vr-heritage-education
   ```

2. **Open in Unity**
   - Open Unity Hub
   - Click "Add project from disk"
   - Select the project folder
   - Wait for asset import to complete

3. **Import XR Plugins**
   - Window → TextMesh Pro → Import TMP Essential Resources
   - Window → XR Plugin Management → Install XR Plugin Management
   - Install Meta XR SDK through Package Manager

4. **Build Settings Configuration**
   - File → Build Settings
   - Select Android (for Meta Quest) or Windows Standalone (for PC VR)
   - Configure Quality and XR settings

5. **Deploy to Device**
   - For Meta Quest: File → Build And Run (with headset connected via USB)
   - For PC VR: File → Build and run as standalone application

## Core Features

### 1. VR Locomotion System
- **Teleportation**: Click-based movement for comfort
- **Smooth Locomotion**: Controller-based continuous movement option
- **Physics-based Navigation**: Collision detection and gravity

### 2. Interactive Hotspots
- Click/gaze-based interactions
- Information panels with historical context
- 360° information display
- Educational quiz integration

### 3. Spatial Audio Narration
- 3D audio positioning
- Synchronized narration with user position
- Ambient environmental audio
- Multi-language support ready

### 4. Educational Content
- Historical facts and monuments details
- Architectural explanations
- Cultural significance
- Interactive learning checkpoints

### 5. Performance Optimization
- Dynamic LOD (Level of Detail) system
- Occlusion culling
- Batch rendering
- Memory optimization
- Targeted 90 FPS for comfort

## Key Scripts

### VRLocomotion.cs
Handles comfortable movement in VR space with teleportation and smooth locomotion.

### HeritageMonument.cs
Manages monument data, models, and interactions.

### HotspotTrigger.cs
Controls hotspot interactions and educational content display.

### SpatialAudioManager.cs
Manages 3D audio positioning and narration synchronization.

### UIManager.cs
Handles all UI elements including info panels and menus.

### PerformanceOptimizer.cs
Monitors and optimizes rendering performance.

## Testing

Comprehensive test cases cover:
- Locomotion comfort and accuracy
- Hotspot trigger detection
- Audio synchronization
- UI responsiveness
- Performance metrics (FPS, memory usage)
- Device compatibility

See `Documentation/Testing_Report.md` for detailed test results.

## Deployment

### For Meta Quest
1. Build as Android APK
2. Deploy via sideloading or Meta App Lab
3. Minimum specs: 2GB RAM, Snapdragon 670+

### For PC VR
1. Build as Windows Standalone
2. Deploy via Steam VR or standalone executable
3. Minimum specs: RTX 1080, 16GB RAM, i7-8700K

## Architecture

The application follows a **layered architecture**:

1. **VR Environment Layer**: 3D monument and surroundings
2. **Interaction Layer**: Hotspots, controllers, gaze-based input
3. **Audio Layer**: Spatial audio and narration
4. **UI Layer**: Floating information panels
5. **Optimization Layer**: LODs, occlusion culling, batching

## Performance Targets

| Metric | Target |
|--------|--------|
| Frame Rate | 90 FPS (Quest), 120 FPS (PC) |
| Memory Usage | < 2GB (Quest), < 4GB (PC) |
| Load Time | < 30 seconds |
| Audio Latency | < 100ms |
| Hotspot Response | < 200ms |

## Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| High FPS maintenance | LOD system, dynamic resolution |
| Asset optimization | Blender mesh optimization, texture compression |
| Audio synchronization | Position-based audio triggering, buffer management |
| Large asset management | Streaming, static batching, asynchronous loading |

## Future Enhancements

- Multi-user VR experiences (social learning)
- AI-powered virtual guides
- Cloud-based heritage repositories
- AR and web platform integration
- Day/night environment modes
- Adaptive difficulty for learning content
- Advanced analytics for learning outcomes

## Recommendations

1. Implement guided tour modes for first-time users
2. Add accessibility features (subtitles, hearing aid compatibility)
3. Include quiz-based learning checkpoints
4. Introduce dynamic environment modes
5. Support multiple heritage sites in single app

## Contributing

1. Create a feature branch
2. Implement changes following code standards
3. Submit pull request with documentation
4. Pass all test cases

## License

This project is licensed under the MIT License.

## Authors

TCS iON Heritage Education VR Team

## References

- [Unity XR Documentation](https://docs.unity3d.com/Manual/XR.html)
- [Meta XR Developer Guides](https://developers.meta.com/docs/quest)
- [UNESCO Digital Heritage Resources](https://en.unesco.org/)
- Academic papers on VR-based learning systems

## Support

For issues, questions, or suggestions, please create an issue in the GitHub repository.

---

**Last Updated**: February 2026
