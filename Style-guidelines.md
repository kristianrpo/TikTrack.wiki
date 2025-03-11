# Linters and Code Formatting
Our project is divided into two parts, and the linters used for static code analysis differ between them. Below, you will find details on how we have implemented linters and formatters in each part of our project.

# **TikTrack Implementation**
Our main application, **TikTrack**, is built with **Next.js**, which includes a built-in linter by default. This linter helps enforce code quality standards, such as ensuring that all declared variables are used (preventing unused variables) and other best practices. However, this linter only provides warnings, meaning that corrections must be made manually.

## **What is a Linter?**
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

## **What is Prettier?**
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

We have set it up to run and modify files with the following command:
```sh
npm run format
```

# **Influencers Management System Implementation**
Our secondary application, **Influencers Management System**, is developed using **Python**. For this project, we utilize **Black** as our formatter and **Ruff** as our linter.

## **What is Black?**
**Black** is an opinionated code formatter for Python that ensures consistent styling throughout the codebase. It follows the **PEP 8** and **PEP 257** guidelines but enforces stricter rules for formatting, making the codebase easier to read and maintain.

Black enforces rules such as:
- Indentation using 4 spaces (as per PEP 8)
- A maximum line length of 88 characters (by default, configurable to 79 for strict PEP 8 compliance)
- Use of double quotes for strings, unless a single quote avoids escaping
- Automatic conversion of function arguments and collections to follow a standardized wrapping style

Unlike traditional linters, which only detect issues, Black automatically **rewrites** the code following a strict set of formatting rules, reducing the need for manual styling adjustments.

We have configured Black to automatically format Python code with the following command:
```sh
black .
```

## **What is Ruff?**
**Ruff** is a fast and modern linter for Python designed to catch errors, enforce best practices, and improve code quality. It provides static analysis capabilities similar to ESLint but optimized for Python projects.

Ruff enforces coding conventions based on:
- **PEP 8** (Python style guide)
- **PEP 257** (Docstring conventions)
- **PEP 484** (Type hints and type checking)
- Additional best practices inspired by common Python linters like Flake8 and pylint

Ruff is significantly faster than traditional Python linters and can optionally apply **auto-fixes** to certain issues.

We have set it up with the following commands:
- To check for issues:
```sh
ruff check .
```
- To auto-format code where possible:
```sh
ruff format .
```

# **References**
- [Next.js ESLint documentation](https://nextjs.org/docs/basic-features/eslint)
- [ESLint Official Documentation](https://eslint.org/)
- [Black Official Documentation](https://black.readthedocs.io/en/stable/)
- [Ruff Official Documentation](https://beta.ruff.rs/docs/)
