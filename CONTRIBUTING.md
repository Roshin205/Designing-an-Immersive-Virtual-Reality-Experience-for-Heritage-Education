# Contributing to VR Heritage Education

Thank you for your interest in contributing to the VR Heritage Education project! This document provides guidelines and instructions for contributing.

## Code of Conduct

- Be respectful and inclusive
- No harassment or discrimination
- Professional communication
- Focus on code quality and project goals

## Types of Contributions

### 1. Bug Reports
Report bugs by creating an issue on GitHub with:
- Clear description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Screenshots/videos if applicable
- System information (device, OS, Unity version)

### 2. Feature Requests
Suggest features by creating a GitHub discussion with:
- Clear description of the feature
- Use case and benefits
- Example implementation if possible
- Priority level (High/Medium/Low)

### 3. Code Contributions
We welcome code contributions! See [Development Setup](#development-setup) below.

### 4. Documentation
Help improve documentation by:
- Fixing typos and unclear sections
- Adding examples and clarifications
- Creating tutorials
- Translating documentation

### 5. Testing
Help improve quality by:
- Writing unit tests
- Integration testing
- Performance testing
- Testing on different devices

## Development Setup

### 1. Fork the Repository
```bash
# Go to GitHub and click "Fork"
# Clone your fork locally
git clone https://github.com/YOUR-USERNAME/vr-heritage-education.git
cd vr-heritage-education
```

### 2. Create a Feature Branch
```bash
# Create and checkout new branch
git checkout -b feature/your-feature-name

# Branch naming conventions:
# feature/feature-name      - New features
# bugfix/bug-description    - Bug fixes
# docs/documentation-update - Documentation
# test/test-addition        - Tests
# refactor/component-name   - Code refactoring
```

### 3. Set Up Development Environment
```bash
# Install dependencies as per REQUIREMENTS.md
# Open project in Unity 2022.3 LTS
# See QUICKSTART.md for detailed setup
```

## Coding Standards

### C# Code Style

```csharp
// Namespace structure follows directory structure
namespace HeritageVR.FeatureName
{
    /// <summary>
    /// Clear description of what this class does
    /// </summary>
    public class MyComponent : MonoBehaviour
    {
        // Private fields with underscore prefix (optional, Unity convention allows both)
        private int myPrivateField;
        
        // Public fields with [SerializeField] for editor exposure
        [SerializeField]
        private string myEditableField;
        
        // Properties with proper casing
        public int MyProperty { get; set; }
        
        // Methods with PascalCase
        public void MyPublicMethod()
        {
            // Implementation
        }
        
        // Private methods with PascalCase
        private void MyPrivateMethod()
        {
            // Implementation
        }
        
        // Async methods end with Async
        public async void LoadDataAsync()
        {
            // Implementation
        }
    }
}
```

### Documentation Standards

```csharp
/// <summary>
/// Brief description of the method
/// </summary>
/// <param name="parameter">What the parameter is for</param>
/// <returns>What the method returns</returns>
public void MyMethod(string parameter)
{
    // Implementation
}

/// <summary>
/// Indicates what property does
/// </summary>
public bool IsActive { get; private set; }
```

### File Organization

```
Assets/Scripts/
├── namespace folders (one folder per namespace)
│   ├── MyComponent.cs (one class per file generally)
│   ├── MyHelper.cs
│   └── MyData.cs
├── Editor/ (editor-only scripts)
└── Tests/ (unit tests)
```

## Commit Messages

Write clear, descriptive commit messages:

```
# Format: [Type] Brief description

[Feature] Add hotspot audio synchronization
[Bugfix] Fix null reference in monument loader
[Docs] Update architecture documentation
[Test] Add performance tests for monument loading
[Refactor] Simplify UI manager event system

# Optionally include body with details:
[Feature] Add hotspot audio synchronization

- Implemented 3D spatial audio positioning
- Added audio buffer management
- Synchronized with monument state changes
- Tested on Quest 2 and PC

Fixes #123
```

## Pull Request Process

### 1. Before Creating PR
- [ ] Tests pass locally
- [ ] Code follows style guide
- [ ] No compilation errors or warnings
- [ ] Documentation updated
- [ ] Commit messages are clear

### 2. Create Pull Request
1. Push your branch to your fork
2. Go to GitHub and create a Pull Request
3. Use this template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature causing existing functionality to change)
- [ ] Documentation update

## Related Issues
Closes #(issue number)

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing Done
- [ ] Tested on Meta Quest 2
- [ ] Tested on PC VR
- [ ] Unit tests pass
- [ ] No performance regression

## Screenshots (if applicable)
[Add screenshots]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] No new warnings generated
```

### 3. Review Process
- Maintainers will review your PR
- Address feedback and make changes
- Re-request review once changes are made
- PR will be merged once approved

## Testing Your Changes

### Unit Tests
```bash
# Run all tests
Window → Test Runner → Run All

# Run specific test
Window → Test Runner → [Select Test] → Run
```

### Manual Testing
```bash
# Test in editor
1. Open relevant scene
2. Press Play
3. Test your changes
4. Check Console for errors

# Test on device
1. Build for target platform
2. Deploy to device
3. Thoroughly test feature
4. Check device logs for errors
```

### Performance Testing
```
Window → Analysis → Profiler
├── CPU Usage
├── Memory
├── GPU Usage
└── Audio

Ensure no regressions in:
- Frame time
- Memory usage
- Draw calls
- Audio latency
```

## Documentation

### In-Code Documentation
Always document:
- Public methods and properties
- Complex algorithms
- Non-obvious logic
- Edge cases handled

```csharp
/// <summary>
/// Loads the heritage monument and initializes hotspots
/// </summary>
/// <remarks>
/// This method handles asset loading from disk and is
/// computationally expensive - call once at startup
/// </remarks>
public void LoadMonument()
{
    // Implementation
}
```

### README/Wiki Updates
- Update README.md for user-facing changes
- Update appropriate guide for technical changes
- Include examples for new features
- Link to relevant documentation

## Reporting Security Issues

**Do NOT** create public issues for security vulnerabilities.

Email: vr-heritage-security@tcs.com

Please include:
- Description of vulnerability
- Steps to reproduce
- Severity assessment
- Suggested fix (if any)

## Community Guidelines

- Use professional language
- Be constructive in feedback
- Acknowledge contributions
- Help newer contributors
- Report problematic behavior to maintainers

## Areas Open for Contribution

### High Priority
- [ ] Additional heritage monuments
- [ ] Performance optimization for low-end devices
- [ ] Accessibility features
- [ ] Comprehensive documentation

### Medium Priority
- [ ] Localization (Hindi, Spanish, etc.)
- [ ] Educational assessment tools
- [ ] Advanced analytics
- [ ] Web companion app

### Lower Priority
- [ ] Additional visual effects
- [ ] Advanced avatar system
- [ ] Multiplayer features
- [ ] Social sharing

## Mentorship

New contributors are welcome! We have:
- [Issues labeled "good-first-issue"](https://github.com/tcs/vr-heritage-education/labels/good-first-issue)
- [Issues labeled "help-wanted"](https://github.com/tcs/vr-heritage-education/labels/help-wanted)
- Mentors available in Discussions

## Recognition

Contributors are recognized in:
- [CONTRIBUTORS.md](CONTRIBUTORS.md)
- Release notes
- Project website
- GitHub contributors page

## Resources

- **Main Documentation**: [README.md](README.md)
- **Quick Start**: [QUICKSTART.md](QUICKSTART.md)
- **Architecture**: [Documentation/Architecture.md](Documentation/Architecture.md)
- **Design**: [Documentation/Design_Document.md](Documentation/Design_Document.md)
- **API Reference**: In-code comments and docstrings

## FAQ

**Q: How long does PR review take?**
A: Typically 3-7 days depending on complexity

**Q: Can I work on multiple features?**
A: Yes, use separate branches and PRs for each

**Q: What if my PR has conflicts?**
A: Maintainers can help resolve, or rebase your branch

**Q: Can I add new dependencies?**
A: Please discuss in GitHub issue first

**Q: How do I test on Meta Quest?**
A: See [Deployment_Guide.md](Documentation/Deployment_Guide.md)

## Support

- **Discussions**: https://github.com/tcs/vr-heritage-education/discussions
- **Issues**: https://github.com/tcs/vr-heritage-education/issues
- **Email**: vr-heritage@tcs.com

---

**Thank you for contributing to VR Heritage Education!**

Together, we're preserving cultural heritage through technology. Your contributions make a real difference.

**Last Updated**: February 5, 2026
