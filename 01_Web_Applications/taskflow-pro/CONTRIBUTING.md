# Contributing to TaskFlow Pro

Thank you for your interest in contributing to TaskFlow Pro! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

- Be respectful and inclusive
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 16+
- Redis 7+
- pnpm or npm

### Setup

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/your-username/taskflow-pro.git
   cd taskflow-pro
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Set up environment variables:
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your configuration
   ```

5. Set up the database:
   ```bash
   npx prisma migrate dev
   npx prisma generate
   npx prisma db seed
   ```

6. Start the development server:
   ```bash
   npm run dev
   ```

## Development Workflow

### Branching Strategy

- `main` - Production code
- `develop` - Integration branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Critical production fixes

### Commit Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Build process or auxiliary tool changes

**Example:**
```
feat(board): add drag and drop task reordering

Implement drag and drop functionality for task cards
within kanban columns using @dnd-kit/core library.

Closes #123
```

### Pull Request Process

1. Update documentation if needed
2. Add tests for new features
3. Ensure all tests pass
4. Update CHANGELOG.md
5. Submit a pull request with:
   - Clear title and description
   - Related issue number
   - Screenshots for UI changes
   - Testing instructions

## Coding Standards

### TypeScript

- Use strict mode
- Avoid `any` types
- Use interfaces for object shapes
- Use type aliases for unions
- Add JSDoc comments for complex functions

### React

- Use functional components
- Use hooks for state and side effects
- Follow React best practices
- Use TypeScript for props
- Add proper error boundaries

### Styling

- Use Tailwind CSS utility classes
- Follow the design system tokens
- Use responsive design patterns
- Ensure accessibility (ARIA labels, keyboard navigation)

### Testing

- Unit tests for utilities and services
- Integration tests for API routes
- E2E tests for critical user flows
- Aim for 80%+ code coverage

## Project Structure

```
src/
├── app/              # Next.js App Router
├── components/       # React components
│   ├── ui/          # Shared UI components
│   └── features/     # Feature-specific components
├── modules/          # Feature modules (DDD)
├── services/         # Business logic
├── repositories/     # Data access layer
├── utils/           # Utility functions
└── types/           # TypeScript types
```

## Reporting Issues

When reporting issues, please include:

- Clear description of the problem
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots if applicable
- Environment details (OS, browser, Node version)

## Feature Requests

For feature requests:

- Use the issue tracker
- Describe the use case
- Explain why it's valuable
- Consider if it fits the project vision
- Be open to discussion

## Questions

For questions:
- Check existing documentation
- Search existing issues
- Ask in discussions
- Be specific and provide context

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project documentation

Thank you for contributing to TaskFlow Pro!
