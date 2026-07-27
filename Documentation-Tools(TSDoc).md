# Author

Md. Rakibul Islam

---

# Introduction

## What is TSDoc?

TSDoc is an open-source standard for doc comments used in TypeScript source code. It allows developers to write rich, structured documentation directly inside TypeScript files. Using documentation generators like **TypeDoc**, these TSDoc comments can be scanned to automatically generate a complete, searchable HTML documentation website.

Unlike JSDoc, TSDoc leverages TypeScript's native type system, eliminating the need to manually declare types inside comments.

---

# Installation

## Prerequisites

* Ensure you have [[Node.js](https://nodejs.org/)](https://nodejs.org/) and `npm`  installed.
* Your project should already have **TypeScript** set up (`tsconfig.json`).

## Installation Steps

1. **Navigate to your project:**

   ```bash
   cd my-tsdoc-project
   ```

2. **Initialize TypeScript (if not already done):**

   ```bash
   npx tsc --init
   ```

3. **Install TypeDoc (The TSDoc tool for generating HTML docs):**

   ```bash
   npm install --save-dev typedoc typescript
   ```

4. **Generate Documentation:**

   ```bash
   npx typedoc --out docs src/index.ts
   ```

5. **View Documentation:**

   Open `docs/index.html` in your browser.

---

# Usage

## 1. Function Example

TSDoc helps document function parameters, return values, edge cases, and code usage without needing to duplicate parameter types in the comments.

```typescript
// =========================================================================
// 1. FUNCTION EXAMPLE
// =========================================================================

/**
 * Multiplies three numbers together and returns the result.
 *
 * @param a - The first number to multiply.
 * @param b - The second number to multiply.
 * @param c - The third number to multiply.
 * @returns The product of `a`, `b`, and `c`.
 *
 * @example
 * ```typescript
 * const result = multiplyThreeNumbers(2, 3, 4); // Returns 24
 * ```
 */
function multiplyThreeNumbers(a: number, b: number, c: number): number {
  return a * b * c;
}
```

## 2. Class Example

TSDoc can be used to document class definitions, constructors, internal methods, and member modifiers (like `@readonly` or `@private`).

```typescript
// =========================================================================
// 2. CLASS EXAMPLE
// =========================================================================

/**
 * Represents a Rectangle shape with surface area calculation capabilities.
 */
class Rectangle {
  /** The height of the rectangle. */
  public readonly height: number;

  /** The width of the rectangle. */
  public readonly width: number;

  /**
   * Creates a new `Rectangle` instance.
   *
   * @param height - The height of the rectangle.
   * @param width - The width of the rectangle.
   */
  constructor(height: number, width: number) {
    this.height = height;
    this.width = width;
  }

  /**
   * Calculates the total surface area of the rectangle.
   *
   * @returns The area calculated as `height * width`.
   */
  public getArea(): number {
    return this.height * this.width;
  }
}
```

## 3. Interface & Type Alias Example

Instead of JSDoc's `@typedef`, TSDoc natively documents TypeScript `interface` and `type` structures for strict object definition.

```typescript
// =========================================================================
// 3. INTERFACE / OBJECT EXAMPLE
// =========================================================================

/**
 * Custom structure for a User Profile object.
 */
interface UserProfile {
  /** The unique identifier for the user. */
  id: number;

  /** The display name of the user. */
  username: string;

  /** The user's registered email address. */
  email: string;

  /** The current status of the user's account. */
  isActive: boolean;
}

/**
 * Stores the currently logged-in user details.
 */
const currentUser: UserProfile = {
  id: 101,
  username: "Alex99",
  email: "alex@example.com",
  isActive: true,
};
```

---

# Output

When TypeDoc processes your TSDoc comments, it produces clean, categorized pages for:

* **Functions:** Displaying argument descriptions, default values, return types, and markdown examples.
* **Classes:** Showing hierarchy, properties, constructor arguments, and access control.

<img src="https://github.com/user-attachments/assets/2099b92d-c98f-48f7-b9d1-9df3431758e1" width="598" height="547" alt="VS Code Hover Documentation Example" />
 
<img width="1026" height="915" alt="image" src="https://github.com/user-attachments/assets/500deb5b-e935-4579-b089-d179acc3336a" width="598" height="547" />

<img width="1026" height="915" alt="image" src="https://github.com/user-attachments/assets/c00e5bc5-168a-4d9d-bff2-eed735ba4a9c" />



* **Interfaces & Types:** Providing clean tabular summaries of properties, nested types, and optional flags.
---

## Pros and Cons of TSDoc

### Pros

* **No Type Redundancy:** You don't need to write `@param {number} a`—TypeScript already knows the type, keeping comments DRY (Don't Repeat Yourself).
* **Strict Type Safety:** Combined with TypeScript, errors in your code or documentation types are caught during compilation.
* **Standardized Tagging:** TSDoc enforces strict grammar rules across projects and teams, avoiding inconsistent custom tags.
* **Rich IDE Support:** VS Code natively parses TSDoc comments to render markdown-formatted tooltips, deprecation warnings, and inline code samples.

### Cons

* **TypeScript Dependency:** TSDoc cannot be used standalone in plain JavaScript projects without a build step or TypeScript setup.
* **Cluttered Codebase:** Detailed comments with `@remarks` and `@example` blocks can significantly lengthen your `.ts` source files.
* **Maintenance Overhead:** Developers must remember to update doc comments whenever function signatures or interface properties change.