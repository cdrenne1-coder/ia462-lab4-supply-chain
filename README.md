  This repo is a supply chain that flows through Github, linux, windows and Docker, with basic protections for each included.

GitHub's Supply-Chain Defenses - GitHub Dependency Security Tools

Pinned dependencies - Pinning vs. Floating Dependencies

Automated Supply-Chain CI/CD Pipeline - Integrating Dependency Scanning into CI/CD + Securing Dependencies in GitHub Actions + GitHub's Dependency Review Action

Prove the Gate Works: Introduce a Vulnerable Dep - Dependency Confusion & Supply Chain Attacks + Dependency Review Action

Generate & Publish an SBOM Snapshot - Software Bill of Materials (SBOM)

How to reproduce the vulnerable-PR demo:
To recreate the pr demo, you have to create a new branch and change the requirements to require older versions of the pinned dependencies.
Then you regenerate the lock file, commit the branch and push it. Open a pull request and check the results, which should fail.
Then you just close the request instead of merging it with the main branch.
