# Workflow Configuration Notes

These GitHub Actions workflows are configured for a standard Android project structure where:
- The project root is at the repository root.
- The main module is named `app`.

If your project structure differs, you will need to adjust the workflow files (`.github/workflows/build-debug-apk.yml` and `.github/workflows/build-release-apk.yml`).

## 1. Changing the Module Name

If your application module is named something other than `app` (e.g., `mobile`):

1.  **Update Gradle Task:**
    Change `./gradlew :app:assembleDebug` (or `assembleRelease`) to `./gradlew :mobile:assembleDebug`.

2.  **Update Artifact Path:**
    Change `app/build/outputs/apk/debug/*.apk` to `mobile/build/outputs/apk/debug/*.apk`.

## 2. Changing the Project Root

If your Android project is located in a subdirectory (e.g., `android-project/`):

1.  **Set Working Directory:**
    Add `defaults.run.working-directory` to the job configuration.

    Example:
    ```yaml
    jobs:
      build:
        runs-on: ubuntu-latest
        defaults:
          run:
            working-directory: ./android-project
    ```

2.  **Update Artifact Path:**
    Update the path to include the subdirectory, as `upload-artifact` looks for paths relative to the repository root.

    Example:
    `android-project/app/build/outputs/apk/debug/*.apk`

## 3. Artifact Paths

Ensure the `path` under `actions/upload-artifact` matches exactly where your build outputs the APKs. You can verify this by running `./gradlew assembleDebug` locally and checking the output directory.

## 4. When a Push to Main Cuts a Release

`Auto Version Bump & Release` does not release on every push to `main`. It releases in these cases only:

- **App code changed.** The `push` trigger has a `paths` filter for `app/src/**`, so GitHub starts the workflow only when a file under `app/src` changed. A change that touches only build files, docs or workflows never starts it, so there is no version bump and no release.
- **A manual run.** `workflow_dispatch` always releases, because a person asked for it.

Dependency and build-file changes (`app/build.gradle.kts`, the root `build.gradle.kts`, `gradle.properties`, the Gradle wrapper) do not cut a release. Merge them, then start the workflow by hand with `workflow_dispatch` to publish them.

GitHub does not allow `paths` and `paths-ignore` on the same event, so the old ignore list is gone. The `paths` filter covers those cases.

## 5. Branch Deletion After a Merge

This repository has "Automatically delete head branches" turned on (Settings → General → Pull requests). GitHub deletes the head branch when a pull request is **merged**.

GitHub does not delete it when a pull request is only **closed**. An abandoned branch stays on the remote until someone deletes it, with the **Delete branch** button on the pull request page or with `git push origin --delete <branch>`.

### Why the commit message cannot decide this

The gatekeeper also skips messages that start with `chore(deps)` or `chore(ci)`, which keeps Dependabot and tooling commits from releasing. That filter cannot cover merges: GitHub writes `Merge pull request #42 from ...` as the message of a merge commit, and that text never matches those prefixes. A comment-only pull request therefore released v1.9.1. The `paths` filter replaces guessing from the message.
