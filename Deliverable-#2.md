# 1. Update of the architecture proposed in the previous sprint
# 2. Backlog
# 3. Sprint ceremonies
# 4. Business Plan (first version)
# 5. Usability test
# 6. Test cases
# 7. Bug report
# 8. Checklist software quality
## 8.1. Static code analyzers
## 8.2. Standards
### 8.2.1. Naming
### 8.2.2. Style guidelines
### 8.2.3. Programming rules
### 8.2.4. Branching, commits convention and development workflow
In our development workflow, we follow **branch-based workflow** and the **conventional naming strategy** for both branches and commits. This approach helps maintain code organization and improves the traceability of changes in the repository.

#### 8.2.4.1. **Branch Naming**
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

#### 8.2.4.2. **Commit Naming**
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

#### 8.2.4.3. **Justification for This Strategy**
We chose this methodology because our current stakeholder, **Magneto**, follows this strategy as a best practice for remote repositories. Additionally, it is an easy-to-adopt and widely used industry standard. This convention was previously implemented in projects within the innovation area, reinforcing its efficiency and consistency within the team.

#### 8.2.4.4. **Branch Workflow and Merge Rules**
Our branch workflow is based on three main levels:

1. **`main`** → Production branch.
2. **`staging`** → Pre-production branch where changes are tested before release.
3. **Development branches** → Used to implement new features, bug fixes, or other improvements.

#### 8.2.4.5. **Integration Process**
- All development is done in individual branches (`feature/`, `fix/`, `refactor/`, etc.).
- These branches are progressively merged into `staging`, where testing occurs.
- Once a stable version is achieved, `staging` is merged into `main` for production deployment.

This workflow aligns with **Magneto’s** structure, where `staging` functions as pre-production and `main` as production. This setup ensures an orderly and secure integration of new features into the system.

In addition, a review process was defined, an automation was created with power automate to notify reviewers what to review and some other aspects of these standards were detailed. If you want you can find this on the [development workflow](https://github.com/kristianrpo/TikTrack/wiki/Development-Workflow) page. 

Here, you can find some referents of this strategy:
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Branching and Commits Practices](https://medium.com/@shinjithkanhangad/git-good-best-practices-for-branch-naming-and-commit-messages-a903b9f08d68)

