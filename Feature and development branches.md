When you [set up the pipeline](https://github.com/sanger-tol/nf-core-pipeline/wiki/Setting-up-a-pipeline), it created a `main`, `dev` and `TEMPLATE` branch. Each branch has different purposes.
* `main` - hosting the stable release versions
* `dev` – major features are merged here in preparation for a release
* `TEMPLATE` - used to update the underlying nf-core template for pipelines
    * do not mess with this, no need to push this to remote
* `<feature_name>` – temporary branches created to develop either a module, or subworkflow or config
    * generally created from the `dev` branch
    * these features are pre-agreed within the team
    * the same feature branch is rarely re-used
    * used to create merge requests for code review

## Branch Protection

We strongly recommend you set up code protection for your `main` and `dev` branches. It is pretty straight forward on the GitHub website and prevents anyone from accidentally modifying the code or documentation.
1. In the pipeline repository, go to "Settings"
2. From the left hand menu, select "Branches"
3. In "Branch protection rules", click on "Add rule"
4. Under "Branch name pattern", fill "main"
5. Check the box for "Require a pull request before merging"
6. Click the green "Create" button at the bottom
7. Repeat steps 3 – 6 for "dev"

> Additional reading: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches

> If you need further help, message us on Slack (@ps22 or @mm49)