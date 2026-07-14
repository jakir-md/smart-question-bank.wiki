# Essential JavaScript Coding Standards

> **Purpose**: A minimal, must-follow coding standard for JavaScript projects. Covers the critical rules that every developer MUST follow.

---

## Table of Contents

1. Naming Conventions
2. Layout Conventions
3. Member Order in Classes
4. Comments
5. ESLint Setup
6. VS Code Integration

---

## 1. Naming Conventions

### 1.1 Variables & Functions: `camelCase`

```javascript
// Good Practice
let userName = 'JohnDoe';
let totalPrice = 100;
function getUserData() {
  // function body
}
function calculateTotal() {
  // function body
}

// Bad Practice
let UserName = 'JohnDoe';        // Starts with uppercase
let total_price = 100;            // Uses underscores
function GetUserData() {}         // Starts with uppercase
function get_user_data() {}       // Uses underscores
```

**Rule**: Always use `camelCase` for variables and functions. Functions should use verbs (get, set, calculate, fetch).

---

### 1.2 Constants: `UPPER_SNAKE_CASE`

```javascript
// Good Practice
const MAX_LIMIT = 100;
const API_URL = 'https://api.example.com';
const DEFAULT_TIMEOUT = 5000;
const ERROR_MESSAGE = 'Something went wrong';

// Bad Practice
const MaxLimit = 100;              // Not all uppercase
const apiUrl = 'https://api.com';  // Not all uppercase
const default_timeout = 5000;      // Uses underscores instead of UPPER_SNAKE
```

**Rule**: Constants must be in uppercase with underscores between words.

---

### 1.3 Classes: `PascalCase`

```javascript
// Good Practice
class UserProfile {
  // class body
}

class DatabaseConnection {
  // class body
}

class ShoppingCart {
  // class body
}

// Bad Practice
class userProfile {}     // Starts with lowercase
class user_profile {}    // Uses underscores
class USER_PROFILE {}    // All uppercase
```

**Rule**: Class names must start with uppercase letter and use PascalCase.

---

### 1.4 Booleans: Start with `is`, `has`, or `should`

```javascript
// Good Practice
let isActive = true;
let hasPermission = false;
let shouldUpdate = true;
let isLoading = false;
let hasErrors = true;

// Bad Practice
let active = true;           // Doesn't start with is/has/should
let permission = false;      // Doesn't start with is/has/should
let a = true;                // Meaningless name
let flag = false;            // Not descriptive
```

**Rule**: Boolean variables must start with `is`, `has`, or `should` for clarity.

---

## 2. Layout Conventions

### 2.1 Indentation: 2 Spaces (NOT tabs, NOT 4 spaces)

```javascript
// Good Practice
function fetchData() {
  if (true) {
    console.log('Indented with 2 spaces');
    console.log('Every level adds 2 spaces');
  }
}

// Bad Practice
function fetchData() {
    if (true) {
        console.log('Indented with 4 spaces');  // WRONG!
    }
}

// Bad Practice
function fetchData() {
	if (true) {
		console.log('Using tabs');  // WRONG!
	}
}
```

**Rule**: Use exactly 2 spaces for each indentation level.

---

### 2.2 Semicolons: ALWAYS Required

```javascript
// Good Practice
let total = 0;
let count = 5;
function calculate() {
  return total + count;
}
const result = calculate();

// Bad Practice
let total = 0          // Missing semicolon
let count = 5          // Missing semicolon
function calculate() {
  return total + count   // Missing semicolon
}
const result = calculate()   // Missing semicolon
```

**Rule**: Every statement must end with a semicolon `;`.

---

### 2.3 Curly Braces: Opening on SAME LINE

```javascript
// Good Practice
for (let i = 0; i < 5; i++) {
  console.log(i);
}

function sayHello(name) {
  console.log(`Hello, ${name}`);
}

if (isValid) {
  proceed();
} else {
  halt();
}

// Bad Practice
function sayHello(name)   // WRONG! Opening brace on new line
{
  console.log(`Hello, ${name}`);
}

// Bad Practice
if (isValid) proceed();   // Missing braces

// Bad Practice
for (let i = 0; i < 5; i++) 
{
  console.log(i);   // Opening brace on wrong line
}
```

**Rules**:
- Opening brace on same line as the statement
- Closing brace on a new line after the block
- Always use braces, even for single-line statements

---

### 2.4 Spaces: Around Operators and After Commas

```javascript
// Good Practice
let sum = a + b;
let result = (x * y) / z;
function multiply(x, y) {
  return x * y;
}
const arr = [1, 2, 3, 4];
const obj = { name: 'John', age: 30 };

// Bad Practice
let sum=a+b;              // No spaces around operators
function multiply(x,y){   // No space after comma
  return x*y;             // No spaces around operator
}
const arr=[1,2,3,4];      // No spaces after commas
```

**Rules**:
- One space before and after operators (`+`, `-`, `*`, `/`, `=`)
- One space after commas (not before)

---

### 2.5 Line Length: Maximum 100 Characters

```javascript
// Good Practice
const userData = fetchUserData(userId, includeAddress);
const result = calculateTotalPrice(items, discount, taxRate);

// Bad Practice
const userData = fetchUserData(userId, includeAddress, includePreferences, additionalParam, anotherParam, extraField);  // Too long!
const result = calculateTotalPrice(items, discount, taxRate, shippingCost, handlingFee, insuranceAmount, currency);  // Too long!
```

**Rule**: Keep lines under 100 characters. Break long lines into multiple lines.

---

## 3. Member Order in Classes

**MUST follow this exact order**:

1. Static properties
2. Instance properties
3. Constructor
4. Static methods
5. Public methods
6. Private methods (prefixed with `_`)

### Correct Example

```javascript
// Good Practice
class User {
  // 1. Static properties
  static maxUsers = 100;
  static defaultRole = 'guest';
  
  // 2. Instance properties
  name;
  age;
  email;
  
  // 3. Constructor
  constructor(name, age, email) {
    this.name = name;
    this.age = age;
    this.email = email;
  }
  
  // 4. Static methods
  static getMaxUsers() {
    return User.maxUsers;
  }
  
  static setDefaultRole(role) {
    User.defaultRole = role;
  }
  
  // 5. Public methods
  getName() {
    return this.name;
  }
  
  getAge() {
    return this.age;
  }
  
  updateEmail(newEmail) {
    this.email = newEmail;
  }
  
  // 6. Private methods (prefixed with _)
  _validateEmail() {
    return this.email.includes('@');
  }
  
  _calculateAge() {
    // private logic
  }
}
```

### Wrong Example

```javascript
// Bad Practice
class User {
  // WRONG ORDER!
  constructor(name, age) {  // Constructor should be AFTER properties
    this.name = name;
    this.age = age;
  }
  
  getName() {  // Public method before static? WRONG!
    return this.name;
  }
  
  static maxUsers = 100;  // Static should be FIRST!
  
  _validateEmail() {  // Private before public? WRONG!
    return true;
  }
  
  static getMaxUsers() {  // Static method after instance method? WRONG!
    return User.maxUsers;
  }
}
```

---

## 4. Comments

### 4.1 Single-line Comments: Space after `//`

```javascript
// Good Practice
// Initialize the application
initApp();

// Check if user is authenticated
if (isAuthenticated) {
  // Redirect to dashboard
  redirectToDashboard();
}

// Bad Practice
//Initialize the app    // No space after //
//Check authentication  // No space after //
```

**Rule**: Always put a space after `//`.

---

### 4.2 Multi-line Comments: Use with Aligned Asterisks

```javascript
// Good Practice
/*
 * This function processes user input and returns the result.
 * It handles various edge cases and ensures data integrity.
 * The function validates input before processing.
 */
function processInput(input) {
  // function body
}

// Bad Practice
/*
This comment doesn't follow the correct formatting.
Missing asterisk alignment.
Not properly formatted.
*/
function processInput(input) {
  // function body
}
```

**Rule**: Use `/*` and `*/` with aligned `*` on each line.

---

### 4.3 JSDoc Comments: Document Functions

```javascript
// Good Practice
/**
 * Calculates the area of a rectangle.
 * 
 * @param {number} width - The width of the rectangle
 * @param {number} height - The height of the rectangle
 * @returns {number} The area of the rectangle
 */
function calculateArea(width, height) {
  return width * height;
}

/**
 * Fetches user data from the API.
 * 
 * @param {string} userId - The user's unique identifier
 * @param {boolean} includeAddress - Whether to include address
 * @returns {Promise<Object>} User data object
 */
async function fetchUser(userId, includeAddress) {
  // function body
}

// Bad Practice
/**
 * Calculates area.
 * Missing parameter and return descriptions.
 */
function calculateArea(width, height) {
  return width * height;
}
```

**Rule**: Every function must have JSDoc comments with `@param` and `@returns`.

---

## 5. ESLint Setup

### Step 1: Install ESLint

```bash
# Using Yarn (recommended)
yarn add eslint --dev

# Using npm
npm install eslint --save-dev
```

---

### Step 2: Initialize ESLint

```bash
# Using Yarn
yarn run eslint --init

# Using npm
npx eslint --init
```

Select these options:
- To check syntax and find problems
- JavaScript modules (import/export)
- None of these (for framework)
- No (for TypeScript)
- Browser
- Yes to install
- Yarn (package manager)

---

### Step 3: Create ESLint Configuration

Create `eslint.config.mjs` in your project root:

```javascript
// eslint.config.mjs

export default [
  {
    // Ignore these directories
    ignores: ['node_modules/**', 'dist/**', 'build/**'],
  },
  {
    languageOptions: {
      ecmaVersion: 2021,
      sourceType: 'module',
    },
    rules: {
      // ----- NAMING CONVENTIONS -----
      'camelcase': ['error', { properties: 'always' }],
      'new-cap': ['error', { newIsCap: true }],
      
      // ----- LAYOUT CONVENTIONS -----
      'indent': ['error', 2],
      'max-len': ['error', { code: 100 }],
      'semi': ['error', 'always'],
      'brace-style': ['error', '1tbs', { allowSingleLine: false }],
      'curly': ['error', 'all'],
      'space-infix-ops': ['error'],
      'comma-spacing': ['error', { before: false, after: true }],
      'eol-last': ['error', 'always'],
      
      // ----- COMMENTS -----
      'spaced-comment': ['error', 'always', { exceptions: ['-', '+'] }],
    },
  },
];
```

---

### Step 4: Add Scripts to package.json

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

---

### Step 5: Run ESLint

```bash
# Check for errors
yarn lint

# Auto-fix errors
yarn lint:fix
```

---

## 6. VS Code Integration

### Step 1: Install ESLint Extension

1. Open VS Code
2. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac)
3. Search for "ESLint"
4. Install the official ESLint extension by Microsoft

---

### Step 2: Configure VS Code Settings

Create `.vscode/settings.json` in your project:

```json
{
  // Enable ESLint for these file types
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  
  // Auto-fix on save
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  
  // Show ESLint errors as you type
  "eslint.run": "onType",
  
  // Use the project's ESLint version
  "eslint.useFlatConfig": true
}
```

---

### Step 3: See ESLint in Action

When you write code that violates the rules:
- Red squiggly lines appear under errors
- Problems appear in the Problems tab (`Ctrl+Shift+M`)
- Save file to auto-fix issues

---

## Quick Reference Card

| Category | Rule | Good | Bad |
|----------|------|------|-----|
| Variables | camelCase | userName | UserName |
| Constants | UPPER_SNAKE | MAX_LIMIT | maxLimit |
| Classes | PascalCase | UserProfile | userProfile |
| Booleans | is/has/should | isActive | active |
| Indentation | 2 spaces | 2 spaces | 4 spaces |
| Semicolons | Always | x = 5; | x = 5 |
| Brace Style | Same line | if () { | if ()\n{ |
| Spaces | Around ops | a + b | a+b |
| Line Length | 100 chars | short line | very long line |

---

## TL;DR - Minimum Requirements

If you only remember these 10 rules:

1. Variables = `camelCase`
2. Constants = `UPPER_SNAKE_CASE`
3. Classes = `PascalCase`
4. Booleans = start with `is`/`has`/`should`
5. Use 2 spaces for indentation
6. Always use semicolons `;`
7. Opening brace on same line
8. Spaces around operators and after commas
9. Max 100 characters per line
10. Document functions with JSDoc