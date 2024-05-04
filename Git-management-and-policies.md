# 🌱 Branch Management and Development Strategy

Despite considering Git Flow, we opted against its adoption due to the potential increase in administrative overhead. Our current approach involves:
- **Feature Branch Development:** Developers create features on individual branches.
- **Main Branch Integration:** After thorough review, features are merged into the main branch.
- **CI Pipeline Checks:** Our robust CI pipeline identifies any issues during the pull request process.
- **Review Requirements:** According to our GitHub policy, each pull request requires at least one review before merging.

# 🏷️ Creating Releases

Releases are managed efficiently through the following process:
- **Commit Tagging:** We tag a specific commit on the main branch with a version number, such as `vX.X.X`.
- **Automated Release:** Post-tagging, our CI/CD pipeline automatically takes over to release Docker images.
  
This method integrates directly into our main branch, which currently holds both release and development commits. Initially chosen to handle extensive infrastructure setups, we recommend shifting towards Git Flow for future development to allow more flexible and organized practices.