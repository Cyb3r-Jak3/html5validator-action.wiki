## Picking Version

The version that you are using should be one of the tagged versions as those have confirmed to be stable. To find the version you can check the action on the marketplace [here](https://github.com/marketplace/actions/html5-validator). To get alerted to new version then check out dependabot.


### Dependabot

To be alerted to new updates then you can set up dependabot. Create a file at `.github/dependabot.yml` with the following code and everyday your repo will be checked and if a new version is detected a pull request will be created with it.
```yaml
# Set update schedule for GitHub Actions

version: 2
updates:

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      # Check for updates to GitHub Actions every weekday
      interval: "daily"
```

## Advanced Configurations

If you are looking to deploy this action with a repo that has a lot of ignores or other arguments then I would recommend looking at the `--config` flag. To see examples of config files then check out [this directory](https://github.com/svenkreiss/html5validator/tree/master/html5validator/tests/config_files)

## Note About Paths

Because this action is a [docker container action](https://docs.github.com/en/actions/creating-actions/creating-a-docker-container-action) it means that only certain paths of the workflow space are made available to the action. Because of this all code that you want to be used by this action must be placed in the directory `GITHUB_WORKSPACE` environment variable is pointed (Defaults to `/home/runner/work/my-repo-name/my-repo-name`. For more information checkout [WORKDIR documentation](https://docs.github.com/en/actions/creating-actions/dockerfile-support-for-github-actions#workdir) or [#25](https://github.com/Cyb3r-Jak3/html5validator-action/issues/25)