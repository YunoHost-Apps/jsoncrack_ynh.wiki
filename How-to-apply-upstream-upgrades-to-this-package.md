## Note for package maintainers

This package is compiled using Github infrastructure in order to remove most of the antifeatures from upstream app (ad for premium version, Google Analytics support, file size limitations) in accordance with its free license for personnal use.

That makes the package different to update from maintainer's perspective than other packages. Indeed, before merging any auto-update PR created by `yunobot` to master branch, note that Yunnorunner's greenlight is meaningless before you do the following:
1. Check upstream commits diffs and **make sure `/scripts/build` is still up to date**. If this is not the case or if you don't know, jump to step 2.
2. Check the [Actions tab](https://github.com/YunoHost-Apps/jsoncrack_ynh/wiki/_new) - a **build action triggered by `ynh-build-on-upstream-update.yml`** should be successful. If you were not sure for step 1, try to deploy this version to check whether it works as expected or whether changes must be made in the build script. In case the build encountered an error, you will have to investigate what was broken in the build script or in Github workflow file and fix it. Please note that you can have Github try building the app on every push to `testing` branch by enabling the workflow `ynh-build-on-push-to-testing.yml` and pushing desired changes to the `testing` branch.
3. Check [Release section](https://github.com/YunoHost-Apps/jsoncrack_ynh/releases) - a new release should be created with the built app archive attached. If it looks fine, give appropriate date tag and title to the release and **publish it as the latest release**. If not, you will have to create the release and/or attach the correct new archive manually.
4. Check the PR created by the autoupdater, a commit to **update `manifest.toml`** (`url` and `sha256` at `[resources.sources.ynh_build]`) should have been generated. If not, save the link to the new release's archive, download the latter, compute its SHA256 sum and udpate manually the manifest with those values.

**Then only you can test the PR with Yunorunner** (`!testme`), and eventually merge it to `master` branch on success.
