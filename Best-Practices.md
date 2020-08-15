## Picking version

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