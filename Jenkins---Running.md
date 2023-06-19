This page contains notes, comments, instructions, etc. when running Jenkins.

## CI Builds
1. CI Builds need to be triggered from GitHub, i.e. do not use the `Build Now` button/menu selection.
   * When the CI Build is launched using `Build Now` - the `GitHub PR: Set PR Status` post build step fails with an [exception](https://github.com/KostyaSha/github-integration-plugin/issues/268).  