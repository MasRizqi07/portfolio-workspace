# Coding Standards

Coding standards and best practices for all projects in this workspace.

## Table of Contents

- [General Principles](#general-principles)
- [Language-Specific Standards](#language-specific-standards)
- [Code Organization](#code-organization)
- [Error Handling](#error-handling)
- [Logging](#logging)
- [Code Review](#code-review)

## General Principles

### Readability

- **Self-documenting code**: Code should explain itself
- **Meaningful names**: Use descriptive names
- **Consistent style**: Follow consistent style
- **Avoid magic numbers**: Use named constants
- **Avoid deep nesting**: Max 3-4 levels deep

### Maintainability

- **Small functions**: Functions should do one thing
- **Small files**: Files should be focused
- **DRY**: Don't repeat yourself
- **SOLID**: Follow SOLID principles
- **Testable**: Write testable code

### Performance

- **Optimize when needed**: Don't premature optimize
- **Measure before optimizing**: Profile first
- **Consider trade-offs**: Balance performance vs maintainability
- **Use appropriate data structures**: Choose right data structure

## Language-Specific Standards

### TypeScript/JavaScript

#### Naming

- **Variables**: camelCase
- **Functions**: camelCase
- **Classes**: PascalCase
- **Constants**: SCREAMING_SNAKE_CASE
- **Interfaces**: PascalCase (with or without I prefix)
- **Types**: PascalCase

#### Code Style

```typescript
// Good
const userName = 'John';
function getUserById(id: string): User {
  return users.find(user => user.id === id);
}
class UserService {
  private readonly repository: UserRepository;
  constructor(repository: UserRepository) {
    this.repository = repository;
  }
}
const MAX_RETRY_ATTEMPTS = 3;

// Bad
const user_name = 'John';
function get_user(id) {
  return users.find(u => u.id === id);
}
class userService {
  constructor(repo) {
    this.repo = repo;
  }
}
const MAX = 3;
```

#### Best Practices

- **Use TypeScript**: Always use TypeScript for type safety
- **Avoid any**: Avoid using `any` type
- **Use const**: Use const by default, let when needed
- **Arrow functions**: Use arrow functions for callbacks
- **Template literals**: Use template literals for strings
- **Destructuring**: Use destructuring for objects/arrays
- **Async/await**: Use async/await over promises

### Python

#### Naming

- **Variables**: snake_case
- **Functions**: snake_case
- **Classes**: PascalCase
- **Constants**: SCREAMING_SNAKE_CASE
- **Modules**: snake_case
- **Packages**: snake_case

#### Code Style

```python
# Good
user_name = 'John'
def get_user_by_id(user_id: str) -> User:
    return next(user for user in users if user.id == user_id)
class UserService:
    def __init__(self, repository: UserRepository):
        self.repository = repository
MAX_RETRY_ATTEMPTS = 3

# Bad
userName = 'John'
def getUserById(id):
    return next(u for u in users if u.id == id)
class userService:
    def __init__(self, repo):
        self.repo = repo
MAX = 3
```

#### Best Practices

- **Follow PEP 8**: Follow Python style guide
- **Use type hints**: Use type hints for clarity
- **Docstrings**: Use docstrings for documentation
- **List comprehensions**: Use when appropriate
- **Context managers**: Use for resource management
- **F-strings**: Use f-strings for string formatting

### Java

#### Naming

- **Variables**: camelCase
- **Methods**: camelCase
- **Classes**: PascalCase
- **Constants**: SCREAMING_SNAKE_CASE
- **Packages**: lowercase

#### Code Style

```java
// Good
private String userName;
public User getUserById(String id) {
    return users.stream()
        .filter(user -> user.getId().equals(id))
        .findFirst()
        .orElse(null);
}
public class UserService {
    private final UserRepository repository;
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
private static final int MAX_RETRY_ATTEMPTS = 3;

// Bad
private String user_name;
public User getUser(String id) {
    for (User user : users) {
        if (user.getId().equals(id)) {
            return user;
        }
    }
    return null;
}
public class userService {
    private UserRepository repo;
    public userService(UserRepository repo) {
        this.repo = repo;
    }
}
private static final int MAX = 3;
```

#### Best Practices

- **Follow Java conventions**: Follow standard Java conventions
- **Use interfaces**: Program to interfaces
- **Immutable objects**: Make objects immutable when possible
- **Optional**: Use Optional for nullable values
- **Streams**: Use streams for collections
- **Try-with-resources**: Use for resource management

### Go

#### Naming

- **Variables**: camelCase (exported: PascalCase)
- **Functions**: camelCase (exported: PascalCase)
- **Types**: PascalCase
- **Constants**: camelCase (exported: PascalCase)
- **Interfaces**: PascalCase
- **Packages**: lowercase

#### Code Style

```go
// Good
var userName string
func getUserByID(id string) *User {
    for _, user := range users {
        if user.ID == id {
            return &user
        }
    }
    return nil
}
type UserService struct {
    repository UserRepository
}
func NewUserService(repository UserRepository) *UserService {
    return &UserService{repository: repository}
}
const maxRetryAttempts = 3

// Bad
var user_name string
func GetUser(id string) *User {
    return users[id]
}
type userService struct {
    repo UserRepository
}
const MAX = 3
```

#### Best Practices

- **Follow Go conventions**: Follow effective Go guidelines
- **Error handling**: Always handle errors
- **Interfaces**: Use small interfaces
- **Goroutines**: Use goroutines for concurrency
- **Context**: Use context for cancellation
- **Defer**: Use defer for cleanup

## Code Organization

### File Structure

Organize files by feature, not technical layer:

```
src/
├── features/
│   ├── user-authentication/
│   │   ├── components/
│   │   ├── services/
│   │   ├── types/
│   │   └── tests/
│   └── user-profile/
│       ├── components/
│       ├── services/
│       ├── types/
│       └── tests/
└── shared/
    ├── components/
    ├── services/
    └── types/
```

### Import Organization

Organize imports in groups:

```typescript
// 1. External libraries
import React from 'react';
import { useState } from 'react';

// 2. Internal modules
import { UserService } from './services/user-service';
import { User } from './types/user';

// 3. Relative imports
import { Button } from './components/button';
```

### Function Organization

Organize functions in logical order:

```typescript
class UserService {
  // 1. Constructor
  constructor(private repository: UserRepository) {}

  // 2. Public methods
  public async getUserById(id: string): Promise<User> {
    return this.repository.findById(id);
  }

  // 3. Private methods
  private validateUser(user: User): boolean {
    return user.email !== null;
  }
}
```

## Error Handling

### Principles

- **Handle errors explicitly**: Don't ignore errors
- **Provide context**: Include context in error messages
- **Log errors**: Log errors for debugging
- **Graceful degradation**: Fail gracefully when possible
- **User-friendly messages**: Show user-friendly error messages

### TypeScript/JavaScript

```typescript
// Good
async function getUserById(id: string): Promise<User> {
  try {
    const user = await userRepository.findById(id);
    if (!user) {
      throw new Error(`User not found: ${id}`);
    }
    return user;
  } catch (error) {
    logger.error('Failed to get user', { id, error });
    throw new Error('Failed to retrieve user');
  }
}

// Bad
async function getUser(id) {
  return userRepository.findById(id);
}
```

### Python

```python
# Good
def get_user_by_id(user_id: str) -> User:
    try:
        user = user_repository.find_by_id(user_id)
        if not user:
            raise ValueError(f"User not found: {user_id}")
        return user
    except Exception as error:
        logger.error("Failed to get user", {"user_id": user_id, "error": error})
        raise RuntimeError("Failed to retrieve user")

# Bad
def get_user(user_id):
    return user_repository.find_by_id(user_id)
```

### Java

```java
// Good
public User getUserById(String id) {
    try {
        User user = userRepository.findById(id);
        if (user == null) {
            throw new UserNotFoundException("User not found: " + id);
        }
        return user;
    } catch (Exception e) {
        logger.error("Failed to get user", Map.of("id", id, "error", e));
        throw new RuntimeException("Failed to retrieve user", e);
    }
}

// Bad
public User getUser(String id) {
    return userRepository.findById(id);
}
```

## Logging

### Principles

- **Log at appropriate levels**: Use appropriate log levels
- **Include context**: Include relevant context
- **Structured logging**: Use structured logging
- **Don't log sensitive data**: Avoid logging passwords, tokens
- **Performance consideration**: Don't log in hot paths

### Log Levels

- **ERROR**: Errors that need attention
- **WARN**: Warning messages
- **INFO**: Informational messages
- **DEBUG**: Debug messages (development only)

### TypeScript/JavaScript

```typescript
logger.error('User creation failed', { userId, error });
logger.warn('Rate limit approaching', { userId, requests });
logger.info('User created successfully', { userId });
logger.debug('User validation passed', { userId });
```

### Python

```python
logger.error("User creation failed", {"user_id": user_id, "error": error})
logger.warning("Rate limit approaching", {"user_id": user_id, "requests": requests})
logger.info("User created successfully", {"user_id": user_id})
logger.debug("User validation passed", {"user_id": user_id})
```

### Java

```java
logger.error("User creation failed", Map.of("userId", userId, "error", error));
logger.warn("Rate limit approaching", Map.of("userId", userId, "requests", requests));
logger.info("User created successfully", Map.of("userId", userId));
logger.debug("User validation passed", Map.of("userId", userId));
```

## Code Review

### Review Checklist

- [ ] Code follows style guide
- [ ] Code is readable and understandable
- [ ] No magic numbers or strings
- [ ] Error handling is appropriate
- [ ] No security vulnerabilities
- [ ] Performance is acceptable
- [ ] Tests are included
- [ ] Documentation is updated
- [ ] No commented-out code
- [ ] No debug code

### Review Process

1. **Self-review**: Review your own code first
2. **Peer review**: Have peers review your code
3. **Address feedback**: Make requested changes
4. **Final review**: Final review before merge

### Review Guidelines

- **Be constructive**: Provide constructive feedback
- **Be specific**: Be specific about issues
- **Explain why**: Explain why changes are needed
- **Suggest improvements**: Suggest improvements
- **Be respectful**: Be respectful and professional

## Resources

- **[ENGINEERING_STANDARDS.md](./ENGINEERING_STANDARDS.md)**: Quality standards
- **[ARCHITECTURE_GUIDELINES.md](./ARCHITECTURE_GUIDELINES.md)**: Architecture patterns
- **[NAMING_CONVENTION.md](./NAMING_CONVENTION.md)**: Naming rules

---

**Last Updated**: 2026-07-14  
**Version**: 1.0.0
