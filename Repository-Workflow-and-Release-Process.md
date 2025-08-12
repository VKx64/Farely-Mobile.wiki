# Repository Workflow and Release Process
**Last Updated:** 2025-08-12

**Maintainer:** VKx64


This guide explains the development and release workflow for the Farily project. Following this ensures code quality, stability, and a controlled path to production.

---

## The Branches

Our workflow uses three main types of branches, each with its own purpose:

- **`feature/*`** – Used for all new development, including features and bug fixes.  
  Example: `feature/user-login`  
  These branches are temporary and deleted after merging.

- **`staging`** – The integration and testing branch.  
  All features are merged here for review before release.  
  This branch is protected.

- **`main`** – The stable, production-ready branch.  
  Only changes from `staging` are merged here, ensuring stability.  
  This branch is highly protected.

### Repository Workflow Diagram
The diagram below shows how work moves through the branches:  
Development starts in a `feature/*` branch, is merged into `staging` for testing, and finally goes into `main` for release. This keeps the main branch clean and stable.

<p align="center">
  <img src="https://github.com/user-attachments/assets/27c17829-8656-4f5e-8901-f4988e455fa1" alt="Repository Workflow Diagram" width="650">
</p>


---

## Stage 1: Feature Development

This is the first step for making any changes to the codebase.

1. **Create a feature branch** – Before you start coding, make sure you create a new feature branch from the latest version of `staging`.  
   ```bash
   # Make sure your local staging branch is up to date
   git checkout staging
   git pull origin staging

   # Create your new feature branch
   git checkout -b feature/your-new-feature
    ```
2.  **Develop and Commit**: Do all your coding on this branch. Save your progress often by committing your changes with short and clear commit messages.
3.  **Push Your Branch**: When you’re done and your code is ready, push your branch to the remote repository so others can see it.
    ```bash
    git push origin feature/your-new-feature
    ```

---

## Stage 2: Merging into Staging

After your feature is finished, it needs to be combined with other changes in the `staging` branch.

1. **Open a pull request** – On GitHub, create a pull request from your feature branch (`feature/your-new-feature`) into the `staging` branch.

2. **Review and merge** –  
   - The pull request will be checked by the repository owner or assigned maintainers.  
   - The `staging` branch is protected, so it must go through a formal review before merging.  
   - Once it’s approved, the repository owner will merge it into `staging`. Your feature is now part of the testing environment.

---

## Stage 3: Promotion to Main (The Release Candidate)

This stage is tightly controlled to keep the production branch safe.

1. **Open a pull request to `main`** – When the `staging` branch is stable and ready for release, open a pull request from `staging` into `main`.

2. **Automated checks run** –  
   - The **`Enforce PR from Staging`** workflow will automatically check where the pull request came from.  
   - If it’s not from the `staging` branch, the check will **fail** and the merge will be **blocked**.  
   - Other required checks, like tests or build processes, must also pass before merging.

3. **Final approval and merge** –  
   - The branch protection rules on `main` require a final review from the Code Owner (repository owner).  
   - The owner reviews the pull request and merges it.  
   - In some cases, the owner may use **"Merge without waiting for requirements to be met (Bypass rules)"**, which is the correct process for an administrator.

---

## Stage 4: Versioning and Publishing the Release

This is the final step, where you give the new release an official version and make it public.

1. **Tag the release** – After merging into `main`, create a Git tag to mark the new version.  
   We use **Semantic Versioning (MAJOR.MINOR.PATCH)** format.  
   ```bash
   # Get the latest code from main
   git checkout main
   git pull origin main

   # Create a new annotated tag
   git tag -a v1.2.0 -m "Release version 1.2.0"

   # Push the tag to GitHub
   git push origin v1.2.0
    ```
2.  **Create a GitHub Release**:
    -   In your repository on GitHub, go to the **Releases** section.
    -   Click **"Draft a new release"**.
    -   Choose the tag you just pushed.
    -   Write detailed release notes outlining the new features and bug fixes.
    -   Click **"Publish release"**.

This creates a permanent, public-facing record of the new version of your project.