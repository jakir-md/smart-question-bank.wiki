# Author:

---
 Md. Rakibul Islam  
 



# Introduction

## What is JSDoc?
JSDoc is an API documentation generator for JavaScript. It allows you to add documentation comments directly to your source code, right alongside the code itself. The JSDoc tool will then scan your source code and generate a complete HTML documentation website from those comments.

---

# Installation

---

## Prerequisites
 
* Before installing, ensure you have [Node.js](https://nodejs.org/) and  npm/yarn installed on your machine.

## Installation Steps

1. **Navigate to your project:**
   ```bash
   cd my-jsdoc-project
2. **Initialize package.json:**
   ```bash
    npm init -y
3. **Install JSDoc:**
   ```bash
    npm install --save-dev jsdoc
4. **Generate Documentation:**
   ```bash
    npx jsdoc example.js


5. **View Documentation:**
 Open out/index.html in a browser.

---


# Usage

 
1. **Function Example** JSDoc helps document function parameters, return values, and descriptions, improving code readability.

     ```javascript
     // =========================================================================
    // 1. FUNCTION EXAMPLE
    // =========================================================================

    /**
    * Multiplies three numbers together and returns the result.
    *
    * @param {number} a - The first number.
    * @param {number} b - The second number.
    * @param {number} c - The third number.
        * @returns {number} The product of a, b, and c.
      */
    function multiplyThreeNumbers(a, b, c) {
      return a * b * c;
    }


2. **Class Example** JSDoc can be used to document class definitions, constructors, and their internal methods.

   ```javascript
   // =========================================================================
   // 3. CLASS EXAMPLE
   // =========================================================================

   /**
   * Represents a Rectangle shape with area calculating capabilities.
   */
   class Rectangle {
    /**
     * Create a rectangle instance.
     * @param {number} height - The height of the rectangle.
     * @param {number} width - The width of the rectangle.
     */
    constructor(height, width) {
        this.height = height;
        this.width = width;
     }
 
     /**
      * Calculates the total surface area of the rectangle.
      * @returns {number} The area calculated as (height * width).
     */
     getArea() {
        return this.height * this.width;
      }
       }



 3. **Object Example (Using Typedef)** JSDoc can define custom object structures using typedef to ensure proper type checking for objects.

     ```javascript
      // =========================================================================
      // 2. OBJECT EXAMPLE (Using Typedef)
      // =========================================================================

      /**
     * Custom type definition for a User Profile object.
     * @typedef {Object} UserProfile
         * @property {number} id - The unique identifier for the user.
     * @property {string} username - The display name of the user.
      * @property {string} email - The user's email address.
      * @property {boolean} isActive - The status of the user's account.
      */

     /**
       * Stores the currently logged-in user details.
      * @type {UserProfile}
      */
            const currentUser = {
       id: 101,
      username: "Alex99",
      email: "alex@example.com",
      isActive: true
          };

  # Output:

   ## Function:


<img width="1128" height="600" alt="image" src="https://github.com/user-attachments/assets/636fc6fc-94a1-4d5e-a5bf-092b20f6d488" />

   ## Class:

<img width="1463" height="862" alt="image" src="https://github.com/user-attachments/assets/b875f209-3d60-43e6-82ee-af8973febb2b" />

## Object:

<img width="1487" height="884" alt="image" src="https://github.com/user-attachments/assets/41702936-d7ad-42d9-aaee-4d4a9f1b2390" />

## Pros and Cons of JSDoc

### Pros
* **Better Readability:** Clearly explains what a function does, its inputs (`@param`), and outputs (`@returns`).
* **Great IDE Support:** Enables auto-complete and type hints in editors like VS Code without using TypeScript.
* **Auto-Generated Docs:** Automatically generates a clean HTML documentation website from your comments.
* **No Build Step:** Since it is just regular comments, it runs directly in the browser without compilation.

---

### Cons
* **Cluttered Code:** Writing long JSDoc comments for small functions can make the codebase look bulky and messy.
* **Maintenance Overhead:** If you update the code but forget to update the JSDoc, the documentation becomes outdated and misleading.
* **No Strict Type Safety:** It only provides hints and warnings; it does not strictly block code errors like TypeScript does.

