There are two mysterious folders in your pipeline directory. Lets look more into those and demystify them.

## Assets

This is where templates and logos are stored. Use this folder to store input sample sheet or pipeline associated databases. Anything stored here should meet with [GitHub file size limitations](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## Libraries

These are `groovy` libraries written by nf-core contributors. These libraries are embedded in every aspect of the pipeline. Be extremely careful modifying or disabling any piece of code associated with workflows. Please test extensively if you do modify or disable library code, as it can cause unexpected issues.