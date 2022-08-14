# `bsub` fails, and Nextflow doesn't tell me why.

The Nextflow team are aware of this ([nextflow#3024](https://github.com/nextflow-io/nextflow/issues/3024)) and hopefully they will implement a solution. In the meantime, follow the instructions from the nf-co.re website: https://nf-co.re/docs/usage/troubleshooting#manual-debugging-on-clusters-using-schedulers

Essentially, go to the directory of the job that is failing, and run this:
```
bsub < .command.run
```
and you'll see the actual error

# My pipeline needs _many_ bespoke scripts. How do I put them into Nextflow ?

Nextflow's "channel" paradigm means that every step that has defined inputs and outputs (files) needs to have its own `process`, and we follow nf-core's guideline whereby each `process` is wrapped in a _module_.

The main question is about the scripts' dependencies. If they don't have any, put them in the `bin/` directory at the root of the repository, and use the basic `python` (or `perl`, etc) container images in your modules.

If they do have dependencies, there are two strategies:

1. Prepare a Docker image for _each_ of them, that includes the required dependencies *and* the script. This is equivalent to treating each script as a separate piece of software, that you bring into your pipeline via a container (like samtools !).
2. Prepare a _single_ Docker image that includes the dependencies of _all_ the scripts and use it in every module, and ship the scripts into the pipeline repository itself in the `bin` directory. This has the advantage of simplifying the maintenance of the pipeline as the runtime dependencies are in a single place, and the git history captures changes to the scripts and the workflows at the same time.

# What version should I advertise for my (unversioned) bespoke scripts ?

_In progress. Stay tuned !_