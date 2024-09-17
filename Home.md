# Git

## 🌊 Git Flow

**Git Flow** is a popular branching model that provides a robust framework for managing releases and development work. It is designed to support a scalable and efficient workflow for development teams, especially in projects with multiple contributors or long-term projects.

### Main Branches

- **`master` (or `main`)**:  
  Contains only production-ready code. Each commit in the `master` branch represents a new production release.

- **`develop`**:  
  Contains the latest delivered development changes for the next release. It serves as the integration branch for new features.

### Supporting Branches

- **`feature/*`**:  
  Created off the `develop` branch for new features, enhancements, or bug fixes. After development and testing, feature branches are merged back into `develop`.

- **`release/*`**:  
  Created from the `develop` branch when preparing for a new release. The `release` branch is used for final testing, bug fixes, and preparing the version for deployment. Once the release is complete, it is merged into both `master` and `develop`.

- **`hotfix/*`**:  
  Created from the `master` branch to address critical bugs in production. After the fix is applied, the hotfix branch is merged back into both `master` and `develop`.

### 👍 Pros

- **Clear Structure**: Provides a well-defined structure for managing feature development, releases, and hotfixes.
- **Separation of Concerns**: Keeps long-term development separate from production-ready code.

### 👎 Cons

- **Complexity**: Can be overly complex for smaller teams or projects with rapid, continuous deployment needs.

---

## Cloning all remote branches
`for branch in $(git branch -r); do git checkout -t $branch; done`

