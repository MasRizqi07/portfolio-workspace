# 03_Desktop_Applications

Desktop applications for Windows, macOS, and Linux including Electron, Tauri, and native apps.

## Purpose

This category houses all desktop application projects. Desktop apps have different distribution, installation, and update mechanisms compared to web and mobile apps.

## Goals

Projects in this category should:

- Run on desktop operating systems (Windows, macOS, Linux)
- Follow platform-specific UI guidelines
- Handle platform-specific features (file system, system tray)
- Support auto-updates
- Package for distribution (installers, app stores)

## Recommended Tech Stack

### Cross-Platform

- **Electron**: JavaScript/TypeScript-based, Chromium + Node.js
- **Tauri**: Rust-based, lightweight, web frontend
- **Flutter Desktop**: Flutter for desktop

### Platform-Specific

- **Windows**: .NET (WPF, WinForms, UWP), C++
- **macOS**: Swift (SwiftUI, AppKit), Objective-C
- **Linux**: GTK, Qt, Electron

### UI Frameworks

- **Electron**: HTML/CSS/JavaScript
- **Tauri**: Any web framework (React, Vue, Svelte)
- **.NET**: WPF, WinForms, UWP
- **Qt**: C++ or Python bindings

## Folder Convention

Organize by platform:

```
03_Desktop_Applications/
├── electron/
├── tauri/
├── flutter-desktop/
├── dotnet/
├── qt/
└── native/
```

## Naming Convention

Use kebab-case for project names:

- `electron-app`
- `tauri-app`
- `flutter-desktop-app`
- `dotnet-app`
- `qt-app`

## Architecture Recommendation

### Electron Architecture

```
src/
├── main/
│   ├── index.ts
│   ├── ipc/
│   └── window/
├── renderer/
│   ├── components/
│   ├── pages/
│   └── services/
└── shared/
    ├── types/
    └── utils/
```

### Tauri Architecture

```
src-tauri/
├── src/
│   ├── main.rs
│   ├── commands/
│   └── lib.rs
src/
├── components/
├── pages/
└── services/
```

## Best Practices

### Do's

- **Follow platform guidelines**: Windows, macOS, Linux UI guidelines
- **Handle window management**: Multiple windows, resizing
- **Support auto-updates**: Electron Updater, Sparkle
- **Package for distribution**: Installers, app stores
- **Handle file system**: File dialogs, drag and drop
- **System tray**: Support system tray when appropriate
- **Accessibility**: Platform accessibility APIs
- **Performance**: Optimize for memory and CPU

### Don'ts

- **Don't ignore platform differences**: Each platform is different
- **Don't skip packaging**: Distribution is critical
- **Don't ignore updates**: Auto-updates are expected
- **Don't skip accessibility**: Desktop accessibility is mandatory
- **Don't ignore performance**: Desktop apps can be resource-heavy
- **Don't hardcode paths**: Use platform-specific path APIs

## Future Expansion

As this category grows, consider:

- **Separate by platform**: If volume grows significantly
- **Shared components**: Extract common desktop components
- **Desktop design system**: Build reusable desktop component library
- **Monorepo**: Use for multiple desktop apps

## Project Checklist

Before starting a desktop project:

- [ ] Choose platform (cross-platform or native)
- [ ] Set up development environment
- [ ] Configure auto-updates
- [ ] Set up crash reporting
- [ ] Configure analytics
- [ ] Prepare distribution (signing, notarization)
- [ ] Plan testing strategy
- [ ] Prepare installer

## Resources

- **[ENGINEERING_STANDARDS.md](../ENGINEERING_STANDARDS.md)**: Quality standards
- **[CODING_STANDARDS.md](../CODING_STANDARDS.md)**: Coding practices
- **[ARCHITECTURE_GUIDELINES.md](../ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14
