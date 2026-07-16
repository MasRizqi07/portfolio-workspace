# Git Workflow

Git workflow and commit conventions for this workspace.

## Table of Contents

- [Branch Strategy](#branch-strategy)
- [Commit Conventions](#commit-conventions)
- [Pull Request Process](#pull-request-process)
- [Release Process](#release-process)
- [Git Best Practices](#git-best-practices)

## Branch Strategy

### Main Branches

- **main**: Production-ready code
  - Always deployable
  - No direct commits
  - Protected branch

- **develop**: Integration branch
  - Latest development
  - Features merged here
  - No direct commits

### Supporting Branches

- **feature/**: New features
  - Branch off: develop
  - Merge back: develop
  - Naming: `feature/feature-name`

- **bugfix/**: Bug fixes
  - Branch off: develop
  - Merge back: develop
  - Naming: `bugfix/bug-description`

- **hotfix/**: Production hotfixes
  - Branch off: main
  - Merge back: main and develop
  - Naming: `hotfix/issue-description`

- **release/**: Release preparation
  - Branch off: develop
  - Merge back: main and develop
  - Naming: `release/vX.Y.Z`

### Branch Naming

Use kebab-case with descriptive names:

```
feature/user-authentication
feature/payment-gateway
bugfix/login-error
hotfix/security-patch
release/v1.0.0
```

Include issue number when applicable:

```
feature/123-user-authentication
bugfix/456-login-error
```

## Commit Conventions

### Conventional Commits

Use Conventional Commits specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

### Commit Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **test**: Test changes
- **chore**: Maintenance tasks
- **perf**: Performance improvements
- **ci**: CI/CD changes
- **build**: Build system changes
- **revert**: Revert previous commit

### Commit Examples

**Good**:
```
feat(auth): add JWT authentication
fix(api): resolve null pointer exception
docs(readme): update installation instructions
style(formatting): apply prettier formatting
refactor(user-service): extract user validation
test(auth): add authentication tests
chore(deps): update dependencies
```

**Bad**:
```
add auth
fix bug
update docs
format code
refactor
add tests
update deps
```

### Commit Message Format

```
feat(auth): add JWT authentication

Implement JWT-based authentication with access and refresh tokens.
Includes token validation, refresh logic, and error handling.

Closes #123
```

### Commit Body

- **What**: Describe what was changed
- **Why**: Explain why the change was made
- **How**: Explain how it was implemented (if complex)
- **References**: Link to issues or PRs

### Commit Footer

- **Breaking changes**: `BREAKING CHANGE: description`
- **Issue references**: `Closes #123`, `Fixes #456`
- **PR references**: `Pull request #789`

## Pull Request Process

### PR Creation

1. **Create feature branch**: `git checkout -b feature/feature-name`
2. **Make changes**: Implement feature or fix
3. **Commit changes**: Use conventional commits
4. **Push branch**: `git push origin feature/feature-name`
5. **Create PR**: Follow PR template

### PR Title

Use conventional commit format:

```
feat(auth): add JWT authentication
fix(api): resolve null pointer exception
```

### PR Description

Include:

- **Summary**: Brief description of changes
- **Motivation**: Why this change is needed
- **Changes**: List of changes made
- **Testing**: How changes were tested
- **Screenshots**: For UI changes (if applicable)
- **Breaking changes**: Any breaking changes
- **Checklist**: PR completion checklist

### PR Template

```markdown
## Summary
[Brief description of changes]

## Motivation
[Why this change is needed]

## Changes
- [Change 1]
- [Change 2]
- [Change 3]

## Testing
[How changes were tested]

## Screenshots
[For UI changes]

## Breaking Changes
[Any breaking changes]

## Checklist
- [ ] Code follows style guide
- [ ] Tests are included
- [ ] Documentation is updated
- [ ] No merge conflicts
- [ ] CI checks pass
```

### PR Review Process

1. **Self-review**: Review your own changes
2. **Request review**: Assign reviewers
3. **Address feedback**: Make requested changes
4. **Update PR**: Keep PR up-to-date
4. **Approval**: Get approval from reviewers
5. **Merge**: Merge to target branch

### PR Merge Strategy

- **Squash and merge**: For feature branches
- **Merge commit**: For release branches
- **Rebase and merge**: For hotfix branches (rare)

## Release Process

### Versioning

Use Semantic Versioning (SemVer):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backwards compatible)
- **PATCH**: Bug fixes (backwards compatible)

Format: `X.Y.Z`

Example: `1.0.0`, `1.2.3`, `2.0.0`

### Release Steps

1. **Create release branch**: `git checkout -b release/v1.0.0`
2. **Update version**: Update version in code
3. **Update CHANGELOG**: Document changes
4. **Test**: Run full test suite
5. **Merge to main**: Merge release branch to main
6. **Tag release**: `git tag -a v1.0.0 -m "Release v1.0.0"`
7. **Push tag**: `git push origin v1.0.0`
8. **Merge to develop**: Merge main back to develop
9. **Create GitHub release**: Create release on GitHub

### CHANGELOG Format

```markdown
## [1.0.0] - 2026-07-14

### Added
- User authentication
- Payment processing
- Email notifications

### Changed
- Updated API endpoints
- Improved error handling

### Fixed
- Fixed login bug
- Resolved memory leak

### Security
- Added input validation
- Fixed XSS vulnerability
```

## Git Best Practices

### Commit Frequency

- **Small commits**: Commit frequently with small changes
- **Atomic commits**: Each commit should be atomic
- **Logical grouping**: Group related changes in one commit
- **No WIP commits**: Avoid work-in-progress commits

### Commit Quality

- **Descriptive messages**: Use clear, descriptive messages
- **Conventional format**: Follow conventional commits
- **No merge commits**: Avoid merge commits in feature branches
- **No fixup commits**: Use `git commit --amend` instead

### Branch Management

- **Delete merged branches**: Delete branches after merge
- **Keep main clean**: Never commit directly to main
- **Use feature branches**: Always use feature branches for changes
- **Rebase regularly**: Rebase feature branches on develop

### Git Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.autocrlf true
git config --global core.eol lf
git config --global init.defaultbranch main
```

### Git Ignore

Always use `.gitignore` to exclude:

- Dependencies (node_modules, vendor, etc.)
- Build artifacts (dist, build, etc.)
- Environment files (.env, .env.local)
- IDE files (.vscode, .idea, etc.)
- OS files (.DS_Store, Thumbs.db, etc.)
- Logs and temporary files

### Git Hooks

Use git hooks for automation:

- **pre-commit**: Run linting and formatting
- **pre-push**: Run tests
- **commit-msg**: Validate commit messages
- **pre-rebase**: Prevent rebase on protected branches

### Git Aliases

Useful git aliases:

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --graph --oneline --all --decorate'
```

## Resources

- **[Conventional Commits](https://www.conventionalcommits.org/)**: Commit specification
- **[Semantic Versioning](https://semver.org/)**: Versioning specification
- **[GitHub Flow](https://guides.github.com/introduction/flow/)**: GitHub workflow
- **[Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)**: Git workflow model

---

**Last Updated**: 2026-07-14  
**Version**: 1.0.0
