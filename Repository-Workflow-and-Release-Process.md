# Repository Workflow and Release Process
## **Last Updated:** 2025-08-12
## **Maintainer:** VKx64

This document outlines the complete development and release workflow for the Farely project. Following this process ensures code quality, stability, and a controlled path to production.

---

## The Branches

Our workflow is centered around three key types of branches:

-   **`feature/*`**: All new development, including features and bug fixes, happens on branches with this prefix (e.g., `feature/user-login`). These are temporary and are deleted after being merged.
-   **`staging`**: This is our integration and pre-production environment. All features are merged here for testing before being considered for release. This branch is protected.
-   **`main`**: This branch represents the official, stable, production-ready codebase. It is highly protected, and code can only be merged into it from the `staging` branch.

---

## Stage 1: Feature Development

This is the starting point for any change to the codebase.

1.  **Create a Feature Branch**: Before writing any code, create a new feature branch from the latest version of `staging`.
    ```bash
    # Make sure your local staging branch is up to date
    git checkout staging
    git pull origin staging

    # Create your new feature branch
    git checkout -b feature/your-new-feature
    ```
2.  **Develop and Commit**: Make all your code changes on this branch. Commit your work regularly with clear, descriptive messages.
3.  **Push Your Branch**: Once your work is complete, push your feature branch to the remote repository.
    ```bash
    git push origin feature/your-new-feature
    ```

---

## Stage 2: Merging into Staging

Once your feature is complete, it needs to be integrated with other changes in the `staging` environment.

1.  **Open a Pull Request**: On GitHub, open a new pull request from your feature branch (`feature/your-new-feature`) to the `staging` branch.
2.  **Review and Merge**:
    -   The pull request will be reviewed by the repository owner or designated maintainers.
    -   Because the `staging` branch is protected, it must be formally reviewed.
    -   Once approved, the repository owner will merge the pull request. The feature is now integrated into the `staging` branch.

---

## Stage 3: Promotion to Main (The Release Candidate)

This stage is strictly controlled to protect the production branch.

1.  **Open a Pull Request to `main`**: When the `staging` branch is stable and ready for a new release, a pull request is opened from `staging` to `main`.
2.  **Automated Checks are Enforced**:
    -   The **`Enforce PR from Staging`** workflow automatically runs.
    -   It verifies that the pull request is coming from the `staging` branch. If a PR is opened from any other branch, this check will **fail**, and the merge will be **blocked**.
    -   Any other required status checks (like tests or builds) must also pass.
3.  **Final Approval and Merge**:
    -   The branch protection rules on `main` require a final review from the Code Owner (the repository owner).
    -   The owner reviews the pull request and merges it. As the author and owner, this may require using the **"Merge without waiting for requirements to be met (Bypass rules)"** option, which is the correct procedure for an administrator.

---

## Stage 4: Versioning and Publishing the Release

The final step is to formally version the new release.

1.  **Tag the Release**: After merging to `main`, create a Git tag on the `main` branch to mark the new version. We follow **Semantic Versioning (MAJOR.MINOR.PATCH)**.
    ```bash
    # Get the latest code on your local machine
    git checkout main
    git pull origin main

    # Create a new annotated tag
    git tag -a v1.2.0 -m "Release version 1.2.0"

    # Push the tag to GitHub
    git push origin v1.2.0
    ```
2.  **Create a GitHub Release**:
    -   In the repository on GitHub, navigate to the **Releases** section.
    -   Click **"Draft a new release"**.
    -   Select the tag you just pushed.
    -   Write detailed release notes outlining the new features and bug fixes.
    -   Click **"Publish release"**.

This creates a permanent, public-facing record of the new version of your project.