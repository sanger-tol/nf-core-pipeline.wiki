Congratulations on starting a new pipeline. This guide should take you through the process of structuring, importing modules, writing new ones, and integrating it all together.

## Nf-core Template
1. Start a new local directory
2. Run `nf-core create` and answer the follow up questions
   * To load `nf-core/tools` in your path: 
     ```
     conda activate /software/treeoflife/miniconda3/envs/nf-core_dev
     ```

> For a brief description of the key folders and files in the pipeline repository, see below.

> To learn about editing the files in this repository, see the [next page]()

### Codebase

* `bin/` – store custom script
* `modules/local` – module files written for a certain pipeline only
    * files are named as `software_tool.nf` or similar and stored in a flat structure
* `modules/nf-core/modules` – modules are imported from either the `nf-core/modules` or `sanger-tol/nf-core-module` repository
    * to add nf-core modules, run `nf-core modules install` and similarly to remove/update existing modules, use `nf-core modules remove` and `nf-core modules update`, respectively
    * to add `sanger-tol` specific modules, run the same commands as above with addtional flags: 
      ```
      nf-core modules --github-repository sanger-tol/nf-core-modules --branch main install
      ```
* `subworkflows/local` – custom designed subworkflows which group modules by function within a pipeline
* `workflows/pipeline.nf` – modules and subworkflows are imported and integrated into a complete workflow
* `main.nf` – imports and executes the `workflows/pipeline.nf`
    * rarely needs to be modified

### Configuration

* `conf/` – configuration files
    * `base.config` – process resources grouped by labels
    * `modules.config` – custom modifications for modules, including publishing results
    * `test.config` – unit testing inputs and resources
    * `test_full.config` – full dataset testing input and resources
* `nextflow.config` – main configuration file that imports files from `conf/`
    * sets defaults for pipeline command line flags
    * defines global and local run profiles

### Documentation

* `assets/` – store files (`samplesheet.csv`) and databases (`vector.db`)
* `docs/` – pipeline documentation
    * `images/` – store images, including pipeline logos
        * template for `sanger-tol` pipeline logos with instructions available at `https://github.com/sanger-tol/nf-core-pipeline/docs/images`
    * `README.md` – pipeline documentation overview
    * `usage.md` – overview of how the pipeline works, how to run it and a description of all of the different command-line flags
* `CHANGELOG.md` – documentation of all notable changes for each release
* `CITATIONS.md` – extensive list of references for the tools used by the pipeline
* `README.md` – pipeline and respository overview
* `modules.json` – tracks nf-core and sanger-tol modules installed
    * automatically updated by `nf-core modules` command
* `nextflow_schema.json` – details pipeline parameters and generic options


