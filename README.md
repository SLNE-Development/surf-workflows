# surf-workflows

## build-publish-release-gradle.yml

Builds the Gradle modules, publishes the Maven publications and creates a GitHub release.

A push builds and publishes only when the project version changed. The version is `version` in the
root `gradle.properties`, plus `-SNAPSHOT` when `snapshot=true`, compared between the pushed commit
and the commit before the push (`github.event.before`). The run proceeds in every case that cannot
prove an unchanged version:

- a manual run (`workflow_dispatch`) or any other event than a push;
- a new branch (all-zero `before`) or a force push whose previous commit is gone;
- a `gradle.properties` without `version`, at either commit;
- a SNAPSHOT version, which every push republishes.

Set `require-version-change: false` to run on every trigger. The workflow outputs
`version-changed` and `ran`.
