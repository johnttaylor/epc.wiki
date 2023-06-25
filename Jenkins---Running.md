This page contains notes, comments, instructions, etc. when running Jenkins.

## Pull Requests
Due to how the GitHub Pull Request integration/plugin works, the pull requests description need to be _different_ between PRs that are merging to the `develop` branch vs the PRs that are merging to the `main` branch. 
* PR to `develop`: The description can be contain any text (typically the ticket/card/issue number and name), except for the keyword phrase below
* PR to `main`: The description **must** contain the keyword phrase: **`!MAIN`**

## CI Builds
1. You can not 'rebuild' a PR build once Jenkins has attempted to build it, i.e. do **not** use the `Build Now` button/menu selection to re-run a build that failed because something was _wrong_ with Jenkins.
   * When the CI Build is launched using `Build Now` - the `GitHub PR: Set PR Status` post build step fails with an [exception](https://github.com/KostyaSha/github-integration-plugin/issues/268).  
1. **HOWEVER** If you are waiting to Jenkins to detected a new PR/commit - you can use the `Build Now` button