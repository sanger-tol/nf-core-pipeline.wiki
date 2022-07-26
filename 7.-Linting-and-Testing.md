## [Linting](https://nf-co.re/tools/#linting-a-workflow)

Linting helps solve stylistic and programmatic errors. To check your workflow, load `nf-core` conda environment, and run `prettier` and `nf-core lint` from within your pipeline.

## Run tests

To ensure the pipeline is robust for the diversity that we see in terms of size and taxon, we recommend you run all four tests on your pipeline – unit, small, medium and large – as described above. Please run your tests using different parameter options and with the `singularity` profile turned on.

Once the testing has successfully completed, set the default resources as whichever is greater:
* (Resources for small) + 20%
* (Resources for large % 3) + 20%