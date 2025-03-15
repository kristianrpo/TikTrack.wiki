# 1. Update of the architecture proposed in the previous sprint
Given the concrete implementation of the functionalities of the release, there were certain changes with respect to the architecture/diagrams of the previous release. Here you can find the complete updated diagrams.
## 1.1. Context Diagram
<div align="center">
<img src = "https://github.com/user-attachments/assets/2e8b04df-8b30-4190-b41f-729fb30e4991" alt= "Context Diagram"  width=1000/>
<br/>
<a href = "https://miro.com/app/board/uXjVIQ2tw6I=/"> If you want to see the chart with better quality, you can click here</a>
</div>

## 1.2. Flowchart Influencers Management System
<div align="center">
<img src = "https://github.com/user-attachments/assets/0aff90a1-bd7c-47d3-9bbd-965c72673010" alt= "Context Diagram"/ width=1000>
</div>
<div align="center">
<img src = "https://github.com/user-attachments/assets/35370f7f-a7c6-4f63-8f73-ee9a787c6e22" alt= "Context Diagram"  width=1000/>
</div>
<div align="center">
<img src = "https://github.com/user-attachments/assets/d7516725-5699-4326-895b-5601bdfc4228" alt= "Context Diagram"  width=1000/>
<br/>
<a href = "https://miro.com/app/board/uXjVIQ2tw6I=/"> If you want to see the chart with better quality, you can click here</a>
</div>

# 2. Backlog
# 3. Sprint ceremonies
# 4. Business Plan (first version)
# 5. Usability Test 


## **Functional Prototype**  
The functional prototype corresponds to the current version of the **TikTrack** platform.  

## **Usability Testing Report**  

### **Test Summary**  

**Objective:**  
Evaluate the user experience in the **TikTrack** platform, ensuring that the interface is intuitive, efficient, and meets the expected workflows.  

**Methodology:**  
- **Remote tests** were conducted using **ngrok** to expose the local server.  
- **6 users** were evaluated (team members and external participants).  
- A **feedback form** was used to collect structured responses.  
- **Execution time, errors, and usability perception** were measured.  

### **Evaluated Tasks**  
- Registration and login.  
- Viewing user profile information.  
- Browsing the list of influencers.  
- Viewing an influencer's profile.  
- Creating message templates.  

### **Test Results**  

| Task                          | Average Time  | Success (%) | Common Errors                                            |  
|--------------------------------|--------------|-------------|---------------------------------------------------------|  
| Registration and login        | 1m 30s       | 100%        | None                                                    |  
| Browsing influencers          | 45s          | 100%        | None                                                    |  
| Viewing profile               | 30s          | 100%        | None                                                    |  
| Creating templates            | 1m 10s       | 75%         | Personalization button not working, CRUD operations complexity in templates |  

### **Key User Feedback**  
- "The interface is intuitive and easy to use."  
- "I had trouble understanding how to edit a message template."  
- "I should not be able to register messages if I am not logged in."  

### **Areas for Improvement**  
- **Editing message templates:** Some users showed confusion when trying to modify an already created template.  
- **Role management:** Functionality restrictions based on roles should be included.  

## **Test Execution Evidence**  
Attached is evidence of the test execution, including form results and test session notes:  

- <a href="https://forms.office.com/r/UfKg6iCVpD">Survey conducted</a>  
- <a href="https://eafit-my.sharepoint.com/:x:/g/personal/asjimenezm_eafit_edu_co/Ecp9ynSand5Dhn6LbF272RMBKjUe6MiNdeBHnnZSi-mm3g?e=7bZXfr">Survey results</a>  
- <a href="https://eafit-my.sharepoint.com/:v:/g/personal/asjimenezm_eafit_edu_co/ETBKMBpbJ2lFkd32GLE8vfIBGeK2kq3zv7mi95_Fa0Sk9w?e=Lf5jqe&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">Evidence of completion of the test</a>

## **Action Plan**  

### **Critical Improvements (Next Sprint)**  
- Make template operation management more intuitive.  
- Include functionality restrictions based on roles.  

## **Conclusion**  
The usability tests for Sprint 1 demonstrated that the platform **is intuitive and functional** in its main features. However, **necessary improvements in message template editing** were identified, which will be implemented in the next sprint to optimize the user experience.  





# 6. Test cases
## **Functional Test Case: Viewing Influencer Details**  

### **Test Case ID:** TC-001  

### **Title:** Verify that influencer details are displayed correctly.  

### **Preconditions:**  
- The user must be logged into the application.  
- The influencer must have a valid profile with data.  
- The user must navigate to the influencer's detail page.  

### **Test Steps:**  
1. Open the application and log in.  
2. Search for an influencer and navigate to their detail page.  
3. Wait for the page to load.  
4. Verify that the following details are displayed:  
   - Username  
   - Profile name  
   - Profile picture  
   - Bio/Description  
   - Followers count  
   - Engagement visualization rate  
   - Average likes, comments, shares, and saves (based on the last 20 posts).  

### **Expected Result:**  
All influencer details mentioned above should be correctly displayed.  

### **Actual Result:**  
✅ The test was successfully executed. The influencer details were displayed as expected without any issues.  

### **Status:**  
✅ **Pass**  

### **Evidences:**  
<img src="https://github.com/user-attachments/assets/02019c24-9cfe-4a04-a3e3-e6f47298efe3" width="300"/>

# 7. Bug report
# 8. Checklist software quality
### 8.1. Naming

This section describes the recommended naming conventions in both **TypeScript (TikTrack Application)** and **Python (Influencer Management Application)** to ensure consistency and code readability.

#### 8.1.1. TypeScript Naming Conventions (TikTrack Application)

**camelCase**

- Variables and functions.

**Example:**
```typescript
let fullName = "John Doe";
function getAge() { /* ... */ }
```

**PascalCase**

- Classes and interfaces.
- Types and enumerations.

**Example:**
```typescript
class User { /* ... */ }
interface Service { /* ... */ }

type Coordinate = { x: number; y: number; };
enum Status { Active, Inactive, Pending }
```

**UPPER_CASE (Snake Case)**

- Global constants.

**Example:**
```typescript
const MAX_TIME = 30;
```

#### 8.1.2. Python Naming Conventions (Influencer Management Application)

**snake_case**

- Variables and functions.

**Example:**
```python
full_name = "John Doe"
def get_age():
    pass
```

** PascalCase **

- Class names.

**Example:**
```python
class User:
    pass
```

**UPPER_SNAKE_CASE**

- Global constants.

**Example:**
```python
MAX_TIME = 30
```

Following these naming conventions ensures clarity, maintainability, and adherence to best practices in both projects.



#### 8.1.4. References
- [TypeScript Naming Conventions - Andreea Anichiti](https://gist.github.com/anichitiandreea/e1d466022d772ea22db56399a7af576b)
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)





### 8.2. Style guidelines -  Static code analyzers
Our project uses different **linters and formatters** depending on the technology stack. Below is a brief summary of the tools implemented in each part of the project. For detailed information and references, please refer to the [Style guidelines](https://github.com/kristianrpo/TikTrack/wiki/Style-guidelines) full documentation.

#### 8.2.1. **TikTrack (Next.js)**
- **Linter: ESLint** (configured with Next.js defaults, Airbnb style guide, and JavaScript Standard Style)
  - Detects issues such as unused variables, incorrect syntax, and accessibility best practices.
  - Provides warnings but does not auto-correct issues.
  - Execution: `npm run lint`
- **Formatter: Prettier** (follows Airbnb, StandardJS, and Prettier's default styles)
  - Automatically formats code for indentation, spacing, line wrapping, and quotes.
  - Execution: `npm run format`

#### 8.2.2. **Influencers Management System (Fast API)**
- **Formatter: Black** (follows PEP 8 and PEP 257)
  - Strictly enforces Python formatting rules.
  - Automatically reformats code for consistency.
  - Execution: `black .`
- **Linter: Ruff** (fast and modern linter for Python)
  - Detects potential errors, unused imports, and style inconsistencies.
  - Offers both linting and optional code formatting.
  - Follows conventions from `PEP 8`, `PEP 257`, and `PEP 484` (type hints), along with common Python best practices.
  - Execution: `ruff check .`
  - To auto-format: `ruff format .`

For more details and reference links, visit the [Style guidelines](https://github.com/kristianrpo/TikTrack/wiki/Style-guidelines) page.

#### 8.2.3. **Why We Chose These Formatters**
We selected these linters and formatters to ensure **code quality, consistency, and maintainability** across our projects. Each tool was chosen based on:
- **Industry standards and best practices**: ESLint follows JavaScript standards, Prettier enforces widely accepted formatting rules, and Black adheres to PEP 8 for Python. Ruff extends this with additional static analysis capabilities.
- **Automation and efficiency**: Prettier and Black allow automatic formatting, reducing the cognitive load on developers and maintaining a uniform style, while Ruff offers fast linting and optional formatting in a single tool.
- **Improved collaboration**: Consistent formatting and linting help developers work together without unnecessary code style disputes.
- **Error prevention**: ESLint helps detect and prevent bugs early, enforcing coding best practices in our Next.js project. Ruff enhances Python code quality with fast and accurate linting, detecting deeper issues such as unused variables, type errors, and performance concerns.

### 8.3. Programming Rules

This project follows Clean Architecture in both **Next.js (TikTrack Application)** and **Python (Influencer Management Application)**, ensuring a structured, maintainable, and scalable codebase. Below is a high-level overview of the key principles for each application.

#### 8.3.1. Core Principles
- **TikTrack Application (Next.js)**
  - **TypeScript Best Practices**: Follows naming conventions and avoids `any`. Types must be explicitly defined for all variables, function parameters, and return values.
  - **Class-Based Methodology**: Use cases, controllers, utilities, and entities are structured as classes.
  - **Encapsulation**: Use getters and setters instead of direct attribute access.

- **Influencer Management Application (Python)**
  - **Python Best Practices**: Follows [PEP 8](https://peps.python.org/pep-0008/) naming conventions.
  - **Structured Layers**: Clear separation between database, routes, schemas, services, use cases, and utilities.
  - **Minimal Dependency**: Schemas and use cases should not have unnecessary dependencies on other layers.

#### 8.3.2. Architecture Layers

- **TikTrack Application (Next.js)**
  - **Application**: Implements use cases, which interact only with repository and service interfaces, not directly with the database.
  - **Domain**: Defines entities, which are independent and contain their attributes, getters, setters, and methods.
  - **Infrastructure**: Handles database connections, schemas, and concrete implementations of repositories and services.
  - **Interface Adapters**: Contains controllers that handle requests, invoke use cases, and return structured responses.
  - **Shared**: Stores utility functions and reusable helper classes.

- **Influencer Management Application (Python)**
  - **Databases**: Manages Redis and JSON storage.
  - **Routes**: Defines API endpoints that delegate execution to use cases.
  - **Schemas**: Defines application models (e.g., Influencers) with no dependencies.
  - **Services**: Manages external service integrations.
  - **Use Cases**: Handles business logic and database interactions.
  - **Utils**: Stores general helper functions.

#### 8.3.3. Frontend Structure (TikTrack Application - Next.js)
- Pages are in `/app`, using internationalization for dynamic text.
- Controllers fetch and return data; pages only render this data.
- Business logic must not reside in frontend pages.

For a detailed breakdown of each rule and its implementation, refer to the full [Programming Rules](https://github.com/kristianrpo/TikTrack/wiki/Programming-rules) document.




### 8.4. Branching, commits convention and development workflow
In our development workflow, we follow **branch-based workflow** and the **conventional naming strategy** for both branches and commits. This approach helps maintain code organization and improves the traceability of changes in the repository.

#### 8.4.1. **Branch Naming**
Proper branch naming is essential to easily identify its purpose. The naming structure is based on the **type of work being performed** (e.g., `feat`, `fix`, `refactor`), followed by a brief description indicating its function.

**Format:**  
```plaintext
<work-type>/<brief-description>
```
**Examples:**  
```plaintext
feat/user-authentication
fix/login-redirect
refactor/database-structure
```
For more details on branch naming, refer to the [development workflow](https://github.com/kristianrpo/TikTrack/wiki/Development-Workflow) section in this wiki.

#### 8.4.2. **Commit Naming**
We follow the **conventional commits** standard, which provides clear rules for naming commits, making it easier to navigate the repository history. The structure follows the same pattern as branch naming:

**Format:**  
```plaintext
<commit-type>: <description>
```
**Examples:**  
```plaintext
feat: implement user authentication
fix: resolve login redirect issue
refactor: update database structure
```
For more information on how to apply this convention, refer to the [development workflow](https://github.com/kristianrpo/TikTrack/wiki/Development-Workflow) section.

#### 8.4.3. **Justification for This Strategy**
We chose this methodology because our current stakeholder, **Magneto**, follows this strategy as a best practice for remote repositories. Additionally, it is an easy-to-adopt and widely used industry standard. This convention was previously implemented in projects within the innovation area, reinforcing its efficiency and consistency within the team.

#### 8.4.4. **Branch Workflow and Merge Rules**
Our branch workflow is based on three main levels:

1. **`main`** → Production branch.
2. **`staging`** → Pre-production branch where changes are tested before release.
3. **Development branches** → Used to implement new features, bug fixes, or other improvements.

#### 8.4.5. **Integration Process**
- All development is done in individual branches (`feat/`, `fix/`, `refactor/`, etc.).
- These branches are progressively merged into `staging`, where testing occurs.
- Once a stable version is achieved, `staging` is merged into `main` for production deployment.

This workflow aligns with **Magneto’s** structure, where `staging` functions as pre-production and `main` as production. This setup ensures an orderly and secure integration of new features into the system.

In addition, a review process was defined, an automation was created with power automate to notify reviewers what to review and some other aspects of these standards were detailed. If you want you can find this on the [development workflow](https://github.com/kristianrpo/TikTrack/wiki/Development-Workflow) page. 

In the detailed page, you can find some references, and here you can find others related to this strategy:
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Branching and Commits Practices](https://medium.com/@shinjithkanhangad/git-good-best-practices-for-branch-naming-and-commit-messages-a903b9f08d68)

