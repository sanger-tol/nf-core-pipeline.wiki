When you [set up the pipeline](https://github.com/sanger-tol/nf-core-pipeline/wiki/Setting-up-a-pipeline), it created a `master`, `dev` and `TEMPLATE` branch. Each branch has different purposes.
* `main` - hosting the stable release versions
* `dev` – major features are merged here in preparation for a release
* `TEMPLATE` - used to update the underlying nf-core template for pipelines
    * do not mess with this, no need to push this to remote
* `<feature_name>` – temporary branches created to develop either a module, or subworkflow or config
    * generally created from the `dev` branch
    * these features are pre-agreed within the team
    * the same feature branch is rarely re-used
    * used to create merge requests for code review

## Push to GitHub

* Create an empty repository on `https://github.com/sanger-tol`
  * Make sure the pipeline name is the same as used with `nf-core create`
  * This repository must be completely empty - not even README or LICENSE
* Go back to your `local` repository and push to the `remote` repository
  * From inside the pipeline folder
  ```
  git remote add origin git@github.com:sanger-tol/<pipeline_name>.git
  git push --all origin
  ```
  * If you don't have GitHub `ssh` access enabled, try
  ```
  git remote add origin https://github.com/sanger-tol/<pipeline_name>.git
  git branch -M main
  git push -u origin main
  git branch -M dev
  git push -u origin dev
  ```
  * Some Sanger farm/tol nodes do not have `https` access enabled, do this first before pushing your repository
  ```
  export https_proxy=http://wwwcache.sanger.ac.uk:3128/
  ```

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