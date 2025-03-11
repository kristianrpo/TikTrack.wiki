## Linters and Code Formatting in Our Project

Our project is divided into two parts, and the linters used for static code analysis differ between them. Below, you will find details on how we have implemented linters and formatters in each part of our project.

## **TikTrack Implementation**
Our main application, **TikTrack**, is built with **Next.js**, which includes a built-in linter by default. This linter helps enforce code quality standards, such as ensuring that all declared variables are used (preventing unused variables) and other best practices. However, this linter only provides warnings, meaning that corrections must be made manually. 

### **What is a Linter?**
A **linter** is a tool that analyzes source code to detect potential errors, code inconsistencies, and deviations from coding standards. Linters help maintain code quality by identifying issues such as:
- Unused variables
- Incorrect syntax
- Potential bugs
- Code that does not adhere to best practices

In our **Next.js** project, we use **ESLint**, which is configured based on **Next.js default rules**, incorporating recommendations from **Airbnb, JavaScript Standard Style, and Next.js-specific best practices**. This configuration enforces:
- Consistent use of React hooks where necessary
- Prevention of unused imports and variables
- Enforcing accessibility best practices (e.g., proper alt attributes in images)
- Discouraging direct modifications of function parameters

Linters typically provide warnings or errors but do **not** automatically fix the issues—they only point them out for developers to correct manually.

We have configured this linter to be executed with the following command:
```sh
npm run lint
```

### **What is Prettier?**
Prettier follows a well-defined set of formatting rules inspired by established style guides such as **Airbnb, StandardJS, and Prettier’s own opinionated style**. It enforces:
- Indentation with 2 spaces (default for JavaScript/TypeScript)
- A maximum line length of 80 characters
- Consistent use of single or double quotes (configured per project)
- Semicolon usage depending on project settings
- Wrapping of long objects, arrays, and function parameters for readability

Unlike linters, which focus on logic and best practices, Prettier is concerned with **code styling and formatting**, handling aspects such as:
- Indentation
- Line length
- Spacing and bracket positioning
- Quote styles (single vs. double quotes)

Prettier automatically **modifies** files to follow a defined style, ensuring consistency across the team without requiring manual formatting.
**Prettier** is a code formatter that ensures a consistent style across a codebase. Unlike linters, which focus on logic and best practices, Prettier is concerned with **code styling and formatting**, handling aspects such as:
- Indentation
- Line length
- Spacing and bracket positioning
- Quote styles (single vs. double quotes)

Prettier automatically **modifies** files to follow a defined style, ensuring consistency across the team without requiring manual formatting.

We have set it up to run and modify files with the following command:
```sh
npm run format
```

## **Influencers Management System Implementation**
Our secondary application, **Influencers Management System**, is developed using **Python**. For this project, we utilize **Black** as our formatter and static code analyzer.

### **What is Black?**
**Black** is an opinionated code formatter for Python that ensures consistent styling throughout the codebase. It follows the **PEP 8** and **PEP 257** guidelines but enforces stricter rules for formatting, making the codebase easier to read and maintain.

Black enforces rules such as:
- Indentation using 4 spaces (as per PEP 8)
- A maximum line length of 88 characters (by default, configurable to 79 for strict PEP 8 compliance)
- Use of double quotes for strings, unless a single quote avoids escaping
- Automatic conversion of function arguments and collections to follow a standardized wrapping style

Unlike traditional linters, which only detect issues, Black automatically **rewrites** the code following a strict set of formatting rules, reducing the need for manual styling adjustments.
**Black** is an opinionated code formatter for Python that ensures consistent styling throughout the codebase. Unlike traditional linters, which only detect issues, Black automatically **rewrites** the code following a strict set of formatting rules, reducing the need for manual styling adjustments.

Black enforces rules such as:
- Consistent indentation using spaces
- Line wrapping to ensure readability
- Standardized quote styles
- Removing unnecessary whitespace and enforcing proper spacing

### **Implementation in Influencers Management System**
In our project, we have configured Black to automatically format Python code, ensuring uniformity across all contributions. We use the following command to apply Black formatting:
```sh
black .
```
This setup guarantees that all code adheres to a single, consistent style, simplifying collaboration and maintaining code quality.

## **References**

1. **Next.js Linter (ESLint)**
   - [Next.js ESLint documentation](https://nextjs.org/docs/basic-features/eslint)
   - [ESLint Official Documentation](https://eslint.org/)
   - [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
   - [JavaScript Standard Style](https://standardjs.com/)

2. **Prettier**
   - [Prettier Official Documentation](https://prettier.io/)
   - [Prettier Configuration Options](https://prettier.io/docs/en/options.html)
   - [Prettier vs ESLint - Best Practices](https://prettier.io/docs/en/comparison.html)

3. **Black (Python Formatter)**
   - [Black Official Documentation](https://black.readthedocs.io/en/stable/)
   - [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/)
   - [PEP 257 - Docstring Conventions](https://peps.python.org/pep-0257/)
