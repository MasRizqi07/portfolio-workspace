# 08_Game_Development

Game development projects including Unity, Unreal, Godot, Phaser, Three.js, and more.

## Purpose

This category houses all game development projects. Game development is a specialized field with unique tools and patterns.

## Goals

Projects in this category should:

- Create engaging games
- Use appropriate game engines
- Optimize for performance
- Handle game-specific features (physics, audio, graphics)
- Support multiple platforms
- Follow game design principles

## Recommended Tech Stack

### Engines

- **Unity**: Popular game engine, C# scripting
- **Unreal Engine**: High-fidelity engine, C++/Blueprints
- **Godot**: Open-source engine, GDScript
- **GameMaker**: 2D game engine

### Frameworks

- **Phaser**: HTML5 game framework
- **Three.js**: 3D library for web
- **Babylon.js**: 3D engine for web
- **PlayCanvas**: WebGL game engine

### Languages

- **C#**: Unity scripting
- **C++**: Unreal Engine
- **GDScript**: Godot scripting
- **JavaScript**: Web games

## Folder Convention

Organize by engine:

```
08_Game_Development/
├── unity/
├── unreal/
├── godot/
├── phaser/
├── threejs/
└── mobile-games/
```

## Naming Convention

Use kebab-case for project names:

- `unity-2d-platformer`
- `unreal-fps-game`
- `godot-rpg`
- `phaser-puzzle-game`
- `threejs-3d-game`

## Architecture Recommendation

### Game Architecture

```
src/
├── core/
├── gameplay/
├── ui/
├── audio/
├── graphics/
└── utils/
```

### Component-Based Architecture

```
src/
├── components/
├── systems/
├── entities/
└── managers/
```

## Best Practices

### Do's

- **Optimize performance**: Profile and optimize
- **Test on target platforms**: Test on actual devices
- **Handle different screen sizes**: Responsive design
- **Implement save system**: Save game progress
- **Add audio**: Sound effects and music
- **Polish UI**: Good user interface
- **Test thoroughly**: Test all game mechanics
- **Document**: Document game design

### Don'ts

- **Don't skip optimization**: Performance is critical
- **Don't skip testing**: Test on target platforms
- **Don't ignore audio**: Audio enhances experience
- **Don't skip polish**: Polish matters
- **Don't hardcode values**: Use configuration
- **Don't skip documentation**: Document design

## Future Expansion

As this category grows, consider:

- **Game engine**: Build custom game engine
- **Game framework**: Build reusable game framework
- **Multiplayer**: Add multiplayer support
- **VR/AR**: Explore VR/AR development

## Project Checklist

Before starting a game project:

- [ ] Choose game engine
- [ ] Design game mechanics
- [ ] Create game assets
- [ ] Implement core gameplay
- [ ] Add audio and UI
- [ ] Optimize performance
- [ ] Test on target platforms
- [ ] Prepare for distribution

## Resources

- **[ENGINEERING_STANDARDS.md](../ENGINEERING_STANDARDS.md)**: Quality standards
- **[CODING_STANDARDS.md](../CODING_STANDARDS.md)**: Coding practices
- **[ARCHITECTURE_GUIDELINES.md](../ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14
