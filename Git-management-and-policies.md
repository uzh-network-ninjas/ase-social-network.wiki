# Branch Management and Development Strategy

Despite our initial plan, we decided against adopting Git Flow as it would introduce additional administrative overhead in managing the application. Instead, we develop features on feature branches and merge them into the main branch following a review. Our robust CI pipeline, focused on testing, helps identify any issues during the pull request process. According to our GitHub policy, at least one person must review the pull request before it can be merged into the main branch.

# Creating Releases

- To create a version, we simply tag a specific commit with a version number to generate a release.

While our main branch currently contains both releases and development commits, this approach was primarily due to the extensive infrastructure setup required during the initial weeks of the repository. For future development, we recommend adopting Git Flow methods to enable more versatile practices.
