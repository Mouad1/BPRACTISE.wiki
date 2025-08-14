
# Branching Guidelines

## 1. Git Configuration Setup

Before starting work, ensure you have the following configuration settings:

### Git Global Configuration
```bash
# Set rebase as the default pull strategy instead of merge
git config --global pull.rebase true

# Automatically stash and reapply local changes during rebase operations
git config --global rebase.autoStash true
```

### VS Code Settings
Add these to your VS Code settings.json:
```json
{
  "git.enableSmartCommit": true,
  "git.confirmSync": true,
  "git.fetchOnPull": true,
  "git.autofetch": true
}
```
## 2. Commit Message Guidelines

Our project follows a specific commit message format to maintain meaningful commit history.

### Commit Message Format

Use one of these two formats for your commit messages:

#### For commits related to a ticket:
```
CPQ-1234: Your commit message here
```
(Where 1234 is a 3-4 digit ticket number)

#### For commits not tied to a specific ticket:
```
TYPE: Your commit message here
```

### Commit Types

| Type | Description |
|------|-------------|
| **FIX** | Bug fixes and error corrections |
| **TEST** | Adding or modifying tests |
| **CI** | CI/CD pipeline and automation changes |
| **REFACTOR** | Code refactoring without changing functionality |
| **UI** | UI-specific changes, components and visual improvements |
| **CONFIG** | Project configuration changes (tsconfig, eslint, commitlint, etc.) |
| **DOC** | Documentation updates or improvements |


### Examples of Valid Commit Messages

```
CPQ-123: Implement new feature
CPQ-1234: Fix authentication bug
FIX: Resolve production issue
DOC: Update API documentation
TEST: Add unit tests for auth module
CI: Update GitHub Actions workflow
REFACTOR: Simplify login process
UI: Redesign dashboard components
CONFIG: Update commitlint configuration
```

### Commit Rules
- Always include a space after the colon (CPQ-123: Subject)
- The commit message should be descriptive and clear
- Minimum length: 15 characters
- Maximum length: 100 characters

If your commit message doesn't follow this format, the pre-commit hook will reject your commit with detailed information about what went wrong.

## 3. Ensure the Local Develop Branch is Up-to-Date with the Latest Changes from Remote

Before starting work on a new feature or bug fix, ensure that your local `develop` branch is up-to-date. Follow these steps to rebase your feature or bug fix branch with `develop`:

### Step 1: Update Your Local Develop Branch

#### Rebase Process

1. **Checkout the `develop` branch**:
   ```bash
   git checkout develop
   ```

2. **Pull the latest changes** from the remote `develop` branch:
   ```bash
   git pull origin develop
   ```

3. **Checkout your feature/bug fix branch**:
   ```bash
   git checkout <your-branch-name>
   ```

4. **Rebase your branch** onto the updated `develop` branch:
   ```bash
   git rebase develop
   ```

5. **Resolve any conflicts** that may arise during the rebase process:
   - Use `git status` to check for conflicts and resolve them.
   - Once resolved, continue the rebase process:
     ```bash
     git rebase --continue
     ```

6. **Update** remote branch with rewritten history:
   ```bash
   git push --force-with-lease  origin <your-branch-name>
   ```
---
### When to Use Force Push
- **ALWAYS use `--force-with-lease` instead of `--force`**
- Only use force push after rebasing or history rewriting
- Regular commits should use standard `git push`

****This practice prevents unwanted commits from other branches appearing in your PR, ensuring a clean history.****

### Pre-Push Verification
Always check your git log to verify the correct commits are present before pushing:
```bash
# Check which commits differ from develop
git log --oneline develop..HEAD
```

## 3. Pull Request Guidelines

- Provide a **clear description** of the changes introduced in the pull request.
- The pull request should be **reviewed and approved** by at least one other developer.
- Once reviewed and approved, the branch can be **merged into the `develop` branch**.

## 4. Branching Strategy

- Each new feature or bug fix should be developed in its own **branch**, branched off from the `develop` branch.
- Branches are allowed to be merged after a pull request only if **CI checks pass**.

## 5. Main Branch

- The `main` branch represents the **stable, production-ready code**.
- Changes are merged here only after successful **release preparation**.

## 6. Troubleshooting: Unwanted Commits in PR

If your PR includes unwanted commits from other branches:

1. **Identify the commit before the problematic rebase**
   ```bash
   git reflog
   ```

2. **Reset to that commit**
   ```bash
   git reset --hard <commit-hash>
   ```

3. **Properly rebase onto develop**
   ```bash
   git fetch origin develop
   git rebase develop
   git push --force-with-lease origin <your-branch-name>
   ```

## Remember
- Rebase frequently to stay in sync with develop
- Only use `--force-with-lease` after rebasing
- Check your git log to verify the correct commits are present before pushing
