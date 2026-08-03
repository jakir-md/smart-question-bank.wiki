# Essential TypeScript Coding Standards

> **Purpose**: A minimal, must-follow coding standard for TypeScript projects. Covers the critical rules that every developer MUST follow.

---

## Table of Contents

1. Naming Conventions
2. Type Annotations & Interfaces
3. Layout Conventions
4. Member Order in Classes
5. Comments
6. ESLint & TypeScript Setup
7. VS Code Integration

---

## 1. Naming Conventions

### 1.1 Variables & Functions: `camelCase`

```typescript
// Good Practice
let userName: string = 'JohnDoe';
let totalPrice: number = 100;
function getUserData(): void {
  // function body
}
function calculateTotal(): number {
  return 0;
}

// Bad Practice
let UserName: string = 'JohnDoe';        // Starts with uppercase
let total_price: number = 100;            // Uses underscores
function GetUserData(): void {}           // Starts with uppercase
function get_user_data(): void {}         // Uses underscores
```

**Rule**: Always use `camelCase` for variables and functions. Functions should use verbs (get, set, calculate, fetch).

---

### 1.2 Constants: `UPPER_SNAKE_CASE`

```typescript
// Good Practice
const MAX_LIMIT: number = 100;
const API_URL: string = 'https://api.example.com';
const DEFAULT_TIMEOUT: number = 5000;
const ERROR_MESSAGE: string = 'Something went wrong';

// Bad Practice
const MaxLimit = 100;              // Not all uppercase
const apiUrl = 'https://api.com';  // Not all uppercase
const default_timeout = 5000;      // Uses underscores instead of UPPER_SNAKE
```

**Rule**: Constants must be in uppercase with underscores between words.

---

### 1.3 Classes, Interfaces & Types: `PascalCase`

```typescript
// Good Practice
class UserProfile {
  // class body
}

interface DatabaseConnection {
  host: string;
  port: number;
}

type ShoppingCart = {
  items: string[];
  total: number;
};

// Bad Practice
class userProfile {}          // Starts with lowercase
interface database_connection // Uses underscores
{}
type shoppingCart = {};        // Starts with lowercase
```

**Rule**: Class, interface, and type names must start with an uppercase letter and use PascalCase. Do **not** prefix interfaces with `I` (use `User`, not `IUser`).

---

### 1.4 Booleans: Start with `is`, `has`, or `should`

```typescript
// Good Practice
let isActive: boolean = true;
let hasPermission: boolean = false;
let shouldUpdate: boolean = true;
let isLoading: boolean = false;
let hasErrors: boolean = true;

// Bad Practice
let active = true;           // Doesn't start with is/has/should
let permission = false;      // Doesn't start with is/has/should
let a = true;                // Meaningless name
let flag = false;            // Not descriptive
```

**Rule**: Boolean variables must start with `is`, `has`, or `should` for clarity.

---

### 1.5 Type Parameters (Generics): Single Uppercase Letter or `T`-prefixed

```typescript
// Good Practice
function identity<T>(value: T): T {
  return value;
}

interface ApiResponse<TData> {
  data: TData;
  success: boolean;
}

// Bad Practice
function identity<type>(value: type): type {  // lowercase, reserved-word-like
  return value;
}

interface ApiResponse<responsedata> {  // not PascalCase, not prefixed
  data: responsedata;
}
```

**Rule**: Use a single uppercase letter (`T`, `K`, `V`) for simple generics, or a descriptive `PascalCase` name prefixed with `T` (`TResponse`) for clarity in complex generics.

---

## 2. Type Annotations & Interfaces

### 2.1 No `any` — Use `unknown` or Proper Types

```typescript
// Good Practice
function parseInput(value: unknown): string {
  if (typeof value === 'string') {
    return value;
  }
  return String(value);
}

interface User {
  id: string;
  name: string;
}

function getUser(): User {
  return { id: '1', name: 'John' };
}

// Bad Practice
function parseInput(value: any): any {   // WRONG! No type safety
  return value;
}

function getUser(): any {                // WRONG! Defeats the purpose of TS
  return { id: '1', name: 'John' };
}
```

**Rule**: Never use `any`. Use `unknown` when the type is genuinely not known, and narrow it with a type guard before use.

---

### 2.2 `interface` for Object Shapes, `type` for Unions/Intersections

```typescript
// Good Practice
interface Product {
  id: string;
  price: number;
}

type OrderStatus = 'pending' | 'shipped' | 'delivered';
type ProductWithDiscount = Product & { discount: number };

// Bad Practice
type Product = {          // Prefer `interface` for plain object shapes
  id: string;
  price: number;
};
```

**Rule**: Use `interface` for object shapes that may be extended/implemented. Use `type` for unions, intersections, and tuples.

---

### 2.3 Explicit Return Types on Exported Functions

```typescript
// Good Practice
export function calculateTotal(price: number, tax: number): number {
  return price + tax;
}

// Bad Practice
export function calculateTotal(price: number, tax: number) {  // Return type omitted
  return price + tax;
}
```

**Rule**: Always declare explicit return types on exported/public functions. Inference is acceptable only for small private helpers.

---

### 2.4 Avoid Non-Null Assertions (`!`)

```typescript
// Good Practice
function getFirstItem(items: string[]): string | undefined {
  return items[0];
}

const user = users.find((u) => u.id === userId);
if (!user) {
  throw new Error('User not found');
}

// Bad Practice
const user = users.find((u) => u.id === userId)!;  // WRONG! Hides a possible bug
```

**Rule**: Do not use `!` to bypass null/undefined checks. Handle the case explicitly.

---

## 3. Layout Conventions

### 3.1 Indentation: 2 Spaces (NOT tabs, NOT 4 spaces)

```typescript
// Good Practice
function fetchData(): void {
  if (true) {
    console.log('Indented with 2 spaces');
    console.log('Every level adds 2 spaces');
  }
}

// Bad Practice
function fetchData(): void {
    if (true) {
        console.log('Indented with 4 spaces');  // WRONG!
    }
}

// Bad Practice
function fetchData(): void {
	if (true) {
		console.log('Using tabs');  // WRONG!
	}
}
```

**Rule**: Use exactly 2 spaces for each indentation level.

---

### 3.2 Semicolons: ALWAYS Required

```typescript
// Good Practice
let total: number = 0;
let count: number = 5;
function calculate(): number {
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

### 3.3 Curly Braces: Opening on SAME LINE

```typescript
// Good Practice
for (let i = 0; i < 5; i++) {
  console.log(i);
}

function sayHello(name: string): void {
  console.log(`Hello, ${name}`);
}

if (isValid) {
  proceed();
} else {
  halt();
}

// Bad Practice
function sayHello(name: string): void   // WRONG! Opening brace on new line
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

### 3.4 Spaces: Around Operators and After Commas

```typescript
// Good Practice
let sum: number = a + b;
let result: number = (x * y) / z;
function multiply(x: number, y: number): number {
  return x * y;
}
const arr: number[] = [1, 2, 3, 4];
const obj = { name: 'John', age: 30 };

// Bad Practice
let sum=a+b;              // No spaces around operators
function multiply(x:number,y:number):number{   // No space after comma/colon
  return x*y;             // No spaces around operator
}
const arr=[1,2,3,4];      // No spaces after commas
```

**Rules**:
- One space before and after operators (`+`, `-`, `*`, `/`, `=`)
- One space after commas and after colons in type annotations (not before)

---

### 3.5 Line Length: Maximum 100 Characters

```typescript
// Good Practice
const userData = fetchUserData(userId, includeAddress);
const result = calculateTotalPrice(items, discount, taxRate);

// Bad Practice
const userData = fetchUserData(userId, includeAddress, includePreferences, additionalParam, anotherParam);  // Too long!
const result = calculateTotalPrice(items, discount, taxRate, shippingCost, handlingFee, insuranceAmount);  // Too long!
```

**Rule**: Keep lines under 100 characters. Break long lines into multiple lines.

---

## 4. Member Order in Classes

**MUST follow this exact order**:

1. Static properties
2. Instance properties
3. Constructor
4. Static methods
5. Public methods
6. Private methods (prefixed with `_`, marked with `private` keyword)

### Correct Example

```typescript
// Good Practice
class User {
  // 1. Static properties
  static maxUsers: number = 100;
  static defaultRole: string = 'guest';

  // 2. Instance properties
  name: string;
  age: number;
  email: string;

  // 3. Constructor
  constructor(name: string, age: number, email: string) {
    this.name = name;
    this.age = age;
    this.email = email;
  }

  // 4. Static methods
  static getMaxUsers(): number {
    return User.maxUsers;
  }

  static setDefaultRole(role: string): void {
    User.defaultRole = role;
  }

  // 5. Public methods
  getName(): string {
    return this.name;
  }

  getAge(): number {
    return this.age;
  }

  updateEmail(newEmail: string): void {
    this.email = newEmail;
  }

  // 6. Private methods (prefixed with _ and marked private)
  private _validateEmail(): boolean {
    return this.email.includes('@');
  }

  private _calculateAge(): number {
    return this.age;
  }
}
```

### Wrong Example

```typescript
// Bad Practice
class User {
  // WRONG ORDER!
  constructor(name: string, age: number) {  // Constructor should be AFTER properties
    this.name = name;
    this.age = age;
  }

  getName(): string {  // Public method before static? WRONG!
    return this.name;
  }

  static maxUsers: number = 100;  // Static should be FIRST!

  private _validateEmail(): boolean {  // Private before public? WRONG!
    return true;
  }

  static getMaxUsers(): number {  // Static method after instance method? WRONG!
    return User.maxUsers;
  }
}
```

---

## 5. Comments

### 5.1 Single-line Comments: Space after `//`

```typescript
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

### 5.2 Multi-line Comments: Use with Aligned Asterisks

```typescript
// Good Practice
/*
 * This function processes user input and returns the result.
 * It handles various edge cases and ensures data integrity.
 * The function validates input before processing.
 */
function processInput(input: string): string {
  return input.trim();
}

// Bad Practice
/*
This comment doesn't follow the correct formatting.
Missing asterisk alignment.
Not properly formatted.
*/
function processInput(input: string): string {
  return input.trim();
}
```

**Rule**: Use `/*` and `*/` with aligned `*` on each line.

---

### 5.3 TSDoc Comments: Document Functions

```typescript
// Good Practice
/**
 * Calculates the area of a rectangle.
 *
 * @param width - The width of the rectangle
 * @param height - The height of the rectangle
 * @returns The area of the rectangle
 */
function calculateArea(width: number, height: number): number {
  return width * height;
}

/**
 * Fetches user data from the API.
 *
 * @param userId - The user's unique identifier
 * @param includeAddress - Whether to include address
 * @returns A promise resolving to the user data object
 */
async function fetchUser(userId: string, includeAddress: boolean): Promise<User> {
  // function body
  return {} as User;
}

// Bad Practice
/**
 * Calculates area.
 * Missing parameter and return descriptions.
 */
function calculateArea(width: number, height: number): number {
  return width * height;
}
```

**Rule**: Every function must have TSDoc comments with `@param` and `@returns`. Since types are already declared in the signature, TSDoc omits the `{type}` annotations used in plain JSDoc.

---

## 6. ESLint & TypeScript Setup

### Step 1: Install TypeScript and ESLint

```bash
# Using pnpm
pnpm install typescript eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin --save-dev
```

---

### Step 2: Initialize TypeScript

```bash
npx tsc --init
```

In the generated `tsconfig.json`, ensure the following are set:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "target": "ES2021",
    "module": "ESNext",
    "moduleResolution": "node"
  }
}
```

---

### Step 3: Initialize ESLint

```bash
npx eslint --init
```

Select these options:
- To check syntax and find problems
- JavaScript modules (import/export)
- None of these (for framework)
- **Yes** (for TypeScript)
- Browser
- Yes to install
- Yarn (package manager)

---

### Step 4: Create ESLint Configuration

Create `eslint.config.mjs` in your project root:

```javascript
// eslint.config.mjs
import tseslint from '@typescript-eslint/eslint-plugin';
import tsparser from '@typescript-eslint/parser';

export default [
  {
    // Ignore these directories
    ignores: ['node_modules/**', 'dist/**', 'build/**'],
  },
  {
    files: ['**/*.ts'],
    languageOptions: {
      parser: tsparser,
      parserOptions: {
        ecmaVersion: 2021,
        sourceType: 'module',
        project: './tsconfig.json',
      },
    },
    plugins: {
      '@typescript-eslint': tseslint,
    },
    rules: {
      // ----- TYPE SAFETY -----
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-non-null-assertion': 'error',
      '@typescript-eslint/explicit-function-return-type': ['error', {
        allowExpressions: true,
      }],
      '@typescript-eslint/no-floating-promises': 'error',

      // ----- NAMING CONVENTIONS -----
      '@typescript-eslint/naming-convention': [
        'error',
        { selector: 'variable', format: ['camelCase', 'UPPER_CASE'] },
        { selector: 'function', format: ['camelCase'] },
        { selector: 'typeLike', format: ['PascalCase'] },
      ],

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

### Step 5: Add Scripts to package.json

```json
{
  "scripts": {
    "build": "tsc --noEmit",
    "lint": "eslint . --ext .ts",
    "lint:fix": "eslint . --ext .ts --fix"
  }
}
```

---

### Step 6: Run Type-Check and Lint

```bash
# Check for type errors
pnpm build

# Check for lint errors
pnpm lint

# Auto-fix lint errors
pnpm lint:fix
```

---

## 7. VS Code Integration

### Step 1: Install ESLint Extension

1. Open VS Code
2. Press `Ctrl+Shift+X` (Windows/Linux)
3. Search for "ESLint"
4. Install the official ESLint extension by Microsoft

---

### Step 2: Configure VS Code Settings

Create `.vscode/settings.json` in your project:

```json
{
  // Enable ESLint for these file types
  "eslint.validate": [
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
  "eslint.useFlatConfig": true,

  // Use the workspace TypeScript version instead of VS Code's bundled one
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

---

### Step 3: See ESLint & TypeScript in Action

When you write code that violates the rules:
- Red squiggly lines appear under errors (type errors and lint errors both show)
- Problems appear in the Problems tab (`Ctrl+Shift+M`)
- Save file to auto-fix lint issues (type errors must be fixed manually)

---

## Quick Reference Card

| Category | Rule | Good | Bad |
|----------|------|------|-----|
| Variables | camelCase | userName | UserName |
| Constants | UPPER_SNAKE | MAX_LIMIT | maxLimit |
| Classes/Interfaces/Types | PascalCase | UserProfile | userProfile |
| Booleans | is/has/should | isActive | active |
| `any` type | Never use it | unknown | any |
| Indentation | 2 spaces | 2 spaces | 4 spaces |
| Semicolons | Always | x = 5; | x = 5 |
| Brace Style | Same line | if () { | if ()\n{ |
| Spaces | Around ops | a + b | a+b |
| Line Length | 100 chars | short line | very long line |
| Return types | Explicit on exports | function f(): number | function f() |

---

## TL;DR - Minimum Requirements

If you only remember these 12 rules:

1. Variables = `camelCase`
2. Constants = `UPPER_SNAKE_CASE`
3. Classes/Interfaces/Types = `PascalCase` (no `I` prefix on interfaces)
4. Booleans = start with `is`/`has`/`should`
5. Never use `any` — use `unknown` and narrow it
6. Declare explicit return types on exported functions
7. Use 2 spaces for indentation
8. Always use semicolons `;`
9. Opening brace on same line
10. Spaces around operators and after commas
11. Max 100 characters per line
12. Document functions with TSDoc (`@param`, `@returns`)
