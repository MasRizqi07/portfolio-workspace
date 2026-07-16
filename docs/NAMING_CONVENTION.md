# Naming Convention

Comprehensive naming conventions for files, folders, variables, and more.

## Table of Contents

- [General Principles](#general-principles)
- [Folder Naming](#folder-naming)
- [File Naming](#file-naming)
- [Variable Naming](#variable-naming)
- [Function Naming](#function-naming)
- [Class Naming](#class-naming)
- [Constant Naming](#constant-naming)
- [Component Naming](#component-naming)
- [Git Branch Naming](#git-branch-naming)
- [Environment Variable Naming](#environment-variable-naming)
- [Database Naming](#database-naming)
- [API Naming](#api-naming)

## General Principles

### Core Rules

1. **Be descriptive**: Names should describe purpose
2. **Be consistent**: Use same convention throughout
3. **Avoid abbreviations**: Unless widely known
4. **No magic numbers**: Use named constants
5. **No single letters**: Except for loop counters
6. **Use English**: English is the universal language

### Length Guidelines

- **Minimum**: 3 characters
- **Optimal**: 10-20 characters
- **Maximum**: 50 characters
- **If longer**: Consider splitting or abbreviation

### Clarity Over Brevity

- **Good**: `userAuthenticationService`
- **Bad**: `uas`
- **Good**: `calculateTotalPrice`
- **Bad**: `calc`

## Folder Naming

### Convention

- **Use kebab-case**: `user-authentication` not `userAuthentication`
- **Use lowercase**: `user-authentication` not `User-Authentication`
- **No spaces**: `user-authentication` not `user authentication`
- **Be descriptive**: `user-authentication` not `auth`

### Examples

**Good**:
```
user-authentication/
order-processing/
payment-gateway/
data-pipeline/
```

**Bad**:
```
UserAuthentication/
user_authentication/
auth/
UserAuth/
```

### Category Folders

Category folders use numbered prefix:

```
01_Web_Applications/
02_Mobile_Applications/
03_Desktop_Applications/
```

### Sub-folders

Sub-folders follow same convention:

```
user-authentication/
├── components/
├── services/
├── types/
└── tests/
```

## File Naming

### Convention

- **Use kebab-case**: `user-service.ts` not `UserService.ts`
- **Match purpose**: File name should describe content
- **No spaces**: `user-service.ts` not `user service.ts`
- **Use extensions**: Always include file extensions

### Examples by Language

**TypeScript/JavaScript**:
```
user-service.ts
user-controller.ts
user-types.ts
user-utils.ts
```

**Python**:
```
user_service.py
user_controller.py
user_types.py
user_utils.py
```

**Java**:
```
UserService.java
UserController.java
UserTypes.java
UserUtils.java
```

**Go**:
```
user_service.go
user_controller.go
user_types.go
user_utils.go
```

### Component Files

React/Vue/Angular components:

```
user-profile.component.tsx
user-profile.component.ts
user-profile.component.html
user-profile.component.css
```

### Test Files

Test files should mirror source files:

```
user-service.ts
user-service.test.ts
user-service.spec.ts
```

### Configuration Files

Configuration files:

```
webpack.config.js
jest.config.js
eslint.config.js
tsconfig.json
```

## Variable Naming

### Convention

- **Use camelCase**: `userName` not `user_name`
- **Start lowercase**: `userName` not `UserName`
- **Be descriptive**: `userAuthenticationService` not `service`
- **No abbreviations**: `authentication` not `auth` (unless widely known)

### Examples

**Good**:
```javascript
const userName = 'John';
const isAuthenticated = true;
const userAuthenticationService = new AuthService();
const maxRetryAttempts = 3;
```

**Bad**:
```javascript
const user_name = 'John';
const is_auth = true;
const service = new AuthService();
const max = 3;
```

### Boolean Variables

Boolean variables should start with `is`, `has`, `can`, `should`:

```javascript
const isAuthenticated = true;
const hasPermission = false;
const canEdit = true;
const shouldRetry = false;
```

### Array Variables

Array variables should be plural:

```javascript
const users = [];
const orders = [];
const products = [];
```

### Object Variables

Object variables should be singular:

```javascript
const user = {};
const order = {};
const product = {};
```

### Function Variables

Function variables should start with verb:

```javascript
const getUser = () => {};
const calculateTotal = () => {};
const validateInput = () => {};
```

## Function Naming

### Convention

- **Use camelCase**: `getUserById` not `get_user_by_id`
- **Start with verb**: `getUser` not `user`
- **Be descriptive**: `getUserById` not `get`
- **No abbreviations**: `authentication` not `auth`

### Verb Prefixes

Common verb prefixes:

- **get**: Retrieve data
- **set**: Set data
- **create**: Create new resource
- **update**: Update existing resource
- **delete**: Delete resource
- **is**: Return boolean
- **has**: Return boolean
- **can**: Return boolean
- **should**: Return boolean
- **calculate**: Perform calculation
- **validate**: Validate input
- **process**: Process data
- **handle**: Handle event
- **render**: Render UI

### Examples

**Good**:
```javascript
function getUserById(id) {}
function createUser(userData) {}
function updateUser(id, userData) {}
function deleteUser(id) {}
function isAuthenticated() {}
function calculateTotalPrice(items) {}
function validateEmail(email) {}
function handleSubmit(event) {}
```

**Bad**:
```javascript
function user(id) {}
function create(data) {}
function update(id, data) {}
function delete(id) {}
function check() {}
function calc(items) {}
function valid(email) {}
function submit(e) {}
```

### Async Functions

Async functions should use `async` prefix or be clear from context:

```javascript
async function fetchUserById(id) {}
async function createUserAsync(userData) {}
```

## Class Naming

### Convention

- **Use PascalCase**: `UserService` not `userService`
- **Start uppercase**: `UserService` not `userService`
- **Be descriptive**: `UserAuthenticationService` not `Service`
- **No abbreviations**: `Authentication` not `Auth`

### Examples

**Good**:
```javascript
class UserService {}
class UserAuthenticationService {}
class OrderProcessingService {}
class PaymentGateway {}
```

**Bad**:
```javascript
class userService {}
class UserAuthService {}
class OrderService {}
class Payment {}
```

### Interface Naming

Interfaces should start with `I` (TypeScript) or be clear from context:

```typescript
interface IUserService {}
interface IUserRepository {}
interface IOrderService {}
```

Or without `I` prefix:

```typescript
interface UserService {}
interface UserRepository {}
interface OrderService {}
```

### Abstract Classes

Abstract classes should start with `Abstract`:

```javascript
class AbstractUserService {}
class AbstractRepository {}
class AbstractController {}
```

## Constant Naming

### Convention

- **Use SCREAMING_SNAKE_CASE**: `MAX_RETRY_ATTEMPTS` not `maxRetryAttempts`
- **Be descriptive**: `MAX_RETRY_ATTEMPTS` not `MAX`
- **No magic numbers**: Use named constants

### Examples

**Good**:
```javascript
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_PAGE_SIZE = 20;
const API_BASE_URL = 'https://api.example.com';
const TIMEOUT_MS = 5000;
```

**Bad**:
```javascript
const MAX = 3;
const SIZE = 20;
const URL = 'https://api.example.com';
const TIMEOUT = 5000;
```

### Enum Naming

Enums should use PascalCase:

```typescript
enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
  GUEST = 'guest',
}
```

## Component Naming

### React Components

- **Use PascalCase**: `UserProfile` not `userProfile`
- **Be descriptive**: `UserProfile` not `Profile`
- **Match file name**: Component name should match file name

**Good**:
```javascript
// UserProfile.tsx
export function UserProfile() {}
```

**Bad**:
```javascript
// UserProfile.tsx
export function profile() {}
```

### Vue Components

- **Use PascalCase**: `UserProfile.vue` not `userProfile.vue`
- **Multi-word**: Always use multi-word names

**Good**:
```
UserProfile.vue
UserAuthentication.vue
OrderProcessing.vue
```

**Bad**:
```
Profile.vue
Auth.vue
Order.vue
```

### Angular Components

- **Use PascalCase**: `UserProfileComponent` not `userProfileComponent`
- **End with Component**: `UserProfileComponent` not `UserProfile`

**Good**:
```typescript
@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
})
export class UserProfileComponent {}
```

**Bad**:
```typescript
@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
})
export class UserProfile {}
```

## Git Branch Naming

### Convention

- **Use kebab-case**: `feature/user-authentication` not `feature/userAuthentication`
- **Use prefixes**: `feature/`, `bugfix/`, `hotfix/`
- **Be descriptive**: `feature/user-authentication` not `feature/auth`

### Branch Types

- **feature/**: New features
- **bugfix/**: Bug fixes
- **hotfix/**: Production hotfixes
- **release/**: Release preparation
- **refactor/**: Code refactoring

### Examples

**Good**:
```
feature/user-authentication
feature/payment-gateway
bugfix/login-error
hotfix/security-patch
release/v1.0.0
refactor/user-service
```

**Bad**:
```
user-authentication
auth
fix-login
security
v1.0.0
refactor
```

### Issue Numbers

Include issue number in branch name:

```
feature/123-user-authentication
bugfix/456-login-error
```

## Environment Variable Naming

### Convention

- **Use SCREAMING_SNAKE_CASE**: `API_BASE_URL` not `apiBaseUrl`
- **Group by prefix**: `APP_`, `DB_`, `API_`
- **Be descriptive**: `API_BASE_URL` not `URL`

### Common Prefixes

- **APP_**: Application configuration
- **DB_**: Database configuration
- **API_**: API configuration
- **AUTH_**: Authentication configuration
- **LOG_**: Logging configuration

### Examples

**Good**:
```bash
APP_NAME=my-app
APP_ENV=production
APP_PORT=3000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=mydb
DB_USER=user
DB_PASSWORD=password

API_BASE_URL=https://api.example.com
API_TIMEOUT=5000

AUTH_SECRET=secret
AUTH_EXPIRATION=3600

LOG_LEVEL=info
LOG_FORMAT=json
```

**Bad**:
```bash
name=my-app
env=production
port=3000

host=localhost
port=5432
name=mydb
user=user
password=password

url=https://api.example.com
timeout=5000

secret=secret
expiration=3600

level=info
format=json
```

## Database Naming

### Table Naming

- **Use snake_case**: `user_profiles` not `userProfiles`
- **Use plural**: `users` not `user`
- **Be descriptive**: `user_profiles` not `profiles`

### Examples

**Good**:
```sql
users
user_profiles
orders
order_items
products
```

**Bad**:
```sql
user
userProfile
order
orderItem
product
```

### Column Naming

- **Use snake_case**: `user_id` not `userId`
- **Be descriptive**: `created_at` not `date`
- **Foreign keys**: End with `_id`

### Examples

**Good**:
```sql
users
├── id
├── user_name
├── email
├── created_at
└── updated_at

orders
├── id
├── user_id
├── total_amount
├── created_at
└── updated_at
```

**Bad**:
```sql
users
├── id
├── userName
├── email
├── date
└── updated

orders
├── id
├── userId
├── amount
├── date
└── updated
```

### Index Naming

- **Prefix with `idx_`**: `idx_users_email` not `users_email`
- **Include table name**: `idx_users_email` not `idx_email`

### Examples

**Good**:
```sql
idx_users_email
idx_orders_user_id
idx_products_category
```

**Bad**:
```sql
users_email
order_user
product_category
```

## API Naming

### Endpoint Naming

- **Use kebab-case**: `/user-profiles` not `/userProfiles`
- **Use plural**: `/users` not `/user`
- **Use nouns**: `/users` not `/getUsers`

### Examples

**Good**:
```
GET    /users
GET    /users/:id
POST   /users
PUT    /users/:id
DELETE /users/:id

GET    /user-profiles
GET    /user-profiles/:id
POST   /user-profiles
PUT    /user-profiles/:id
DELETE /user-profiles/:id
```

**Bad**:
```
GET    /user
GET    /user/:id
POST   /user
PUT    /user/:id
DELETE /user/:id

GET    /getUser
GET    /getUserById
POST   /createUser
PUT    /updateUser
DELETE /deleteUser
```

### Query Parameters

- **Use snake_case**: `user_id` not `userId`
- **Be descriptive**: `page_size` not `size`

### Examples

**Good**:
```
GET /users?page=1&page_size=20&sort_by=created_at
GET /orders?user_id=123&status=completed
```

**Bad**:
```
GET /users?page=1&size=20&sort=createdAt
GET /orders?userId=123&status=completed
```

## Resources

- **[CODING_STANDARDS.md](./CODING_STANDARDS.md)**: Coding practices
- **[ENGINEERING_STANDARDS.md](./ENGINEERING_STANDARDS.md)**: Quality standards
- **[GIT_WORKFLOW.md](./GIT_WORKFLOW.md)**: Git conventions

---

**Last Updated**: 2026-07-14  
**Version**: 1.0.0
