# 02_Mobile_Applications

Mobile applications for iOS and Android including native, cross-platform, and hybrid apps.

## Purpose

This category houses all mobile application projects. Mobile development has distinct tooling, patterns, and deployment processes that separate it from web development.

## Goals

Projects in this category should:

- Run on mobile devices (iOS, Android)
- Follow platform-specific guidelines (Human Interface Guidelines, Material Design)
- Optimize for mobile performance and battery life
- Handle mobile-specific features (push notifications, camera, GPS)
- Follow app store submission guidelines

## Recommended Tech Stack

### Cross-Platform

- **React Native**: React for mobile, JavaScript/TypeScript
- **Flutter**: Dart-based, performant, single codebase
- **Ionic**: Web technologies wrapped in WebView
- **Capacitor**: Native web view container

### Native

- **Android**: Kotlin (recommended), Java
- **iOS**: Swift (recommended), Objective-C

### Mobile UI

- **React Native Paper**: Material Design components
- **NativeBase**: Cross-platform components
- **UI Kitten**: Eva Design System
- **Shoutem UI**: Themeable components

## Folder Convention

Organize by platform:

```
02_Mobile_Applications/
├── android-native/
├── ios-native/
├── react-native/
├── flutter/
├── ionic/
└── hybrid/
```

## Naming Convention

Use kebab-case for project names:

- `android-native-app`
- `ios-native-app`
- `react-native-app`
- `flutter-app`
- `hybrid-app`

## Architecture Recommendation

### Clean Architecture for Mobile

```
src/
├── presentation/
│   ├── screens/
│   ├── components/
│   └── navigation/
├── domain/
│   ├── entities/
│   ├── usecases/
│   └── repositories/
└── data/
    ├── repositories/
    ├── datasources/
    └── models/
```

### Feature-Based Architecture

```
src/
├── features/
│   ├── authentication/
│   ├── user-profile/
│   └── dashboard/
└── shared/
    ├── components/
    └── utils/
```

## Best Practices

### Do's

- **Follow platform guidelines**: Human Interface Guidelines, Material Design
- **Test on real devices**: Emulators don't catch all issues
- **Optimize performance**: Profile and optimize
- **Handle offline**: Offline-first when possible
- **Use native features**: Camera, GPS, push notifications
- **Accessibility**: VoiceOver, TalkBack support
- **Error handling**: Graceful error messages
- **Analytics**: Track user behavior

### Don'ts

- **Don't ignore platform differences**: iOS and Android are different
- **Don't skip testing**: Mobile testing is critical
- **Don't ignore performance**: Mobile devices have limited resources
- **Don't hardcode values**: Use environment variables
- **Don't skip accessibility**: Mobile accessibility is mandatory
- **Don't ignore battery**: Optimize for battery life

## Future Expansion

As this category grows, consider:

- **Separate iOS and Android**: If volume grows significantly
- **Shared components**: Extract common mobile components
- **Mobile design system**: Build reusable mobile component library
- **Monorepo**: Use for multiple mobile apps

## Project Checklist

Before starting a mobile project:

- [ ] Choose platform (native or cross-platform)
- [ ] Set up development environment
- [ ] Configure CI/CD for mobile builds
- [ ] Set up crash reporting
- [ ] Configure analytics
- [ ] Set up app store accounts
- [ ] Prepare app store assets
- [ ] Plan testing strategy

## Resources

- **[ENGINEERING_STANDARDS.md](../ENGINEERING_STANDARDS.md)**: Quality standards
- **[CODING_STANDARDS.md](../CODING_STANDARDS.md)**: Coding practices
- **[ARCHITECTURE_GUIDELINES.md](../ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14
