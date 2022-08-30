# `bsub` fails, and Nextflow doesn't tell me why.

The Nextflow team are aware of this ([nextflow#3024](https://github.com/nextflow-io/nextflow/issues/3024)) and hopefully they will implement a solution. In the meantime, follow the instructions from the nf-co.re website: https://nf-co.re/docs/usage/troubleshooting#manual-debugging-on-clusters-using-schedulers

Essentially, go to the directory of the job that is failing, and run this:
```
bsub < .command.run
```
and you'll see the actual error

# My pipeline needs _many_ bespoke scripts. How do I put them into Nextflow ?

Nextflow's "channel" paradigm means that every step that has defined inputs and outputs (files) needs to have its own `process`, and we follow nf-core's guideline whereby each `process` is wrapped in a _module_.

The first thing to do is identify the scripts that can be used in other pipelines _as-is_. Package those in [Docker containers](https://gitlab.internal.sanger.ac.uk/tol-it/software/docker-images) and share their modules via [nf-core-modules](https://github.com/sanger-tol/nf-core-modules/wiki/Getting-started) .
Other scripts will live in _local_ modules, i.e. in `modules/local/` rather than `modules/nf-core/`.

Then, the next question is about the scripts' dependencies. If they don't have any, put them in the `bin/` directory at the root of the repository, and use the basic `python` (or `perl`, etc) container images in your modules.

If they do have dependencies, there are two strategies:

1. Prepare a Docker image for _each_ of them, that includes the required dependencies *and* the script. This is equivalent to treating each script as a separate piece of software, that you bring into your pipeline via a container (like samtools !).
2. Prepare a _single_ Docker image that includes the dependencies of _all_ the scripts and use it in every module, and ship the scripts into the pipeline repository itself in the `bin` directory. This has the advantage of simplifying the maintenance of the pipeline as the runtime dependencies are in a single place, and the git history captures changes to the scripts and the workflows at the same time.

# What version should I report for my bespoke scripts ?

Assign a version to each script independently, the simplest scheme being to start with 1.0 and incrementing it each time you change the script.
To simplify maintenance of the script, the module, and the pipeline, we recommend implementing in each script a way of printing a short usage message and a version number. This will also help you remember what the script is for and what arguments to pass !

Here is an example one-liner you can plug at the top of bash scripts
```bash
if [ $# -ne 2 ]; then echo -e "Script to extract a sequence from a Fasta file.\nUsage: $0 <fasta_path> <seq_name>\nVersion 1.0"; exit 1; fi
```

In Python, you can do the same with `sys.argv` directly, or use "argparse" like in [check_samplesheet.py#L18](https://github.com/sanger-tol/nf-core-pipeline/blob/main/subworkflows/automate_input/bin/check_samplesheet.py#L18)

# Data flow: in channels or over files ?

Channels are processed by the Nextflow manager, which executes `flatten()` and other similar functions. If you pass a lot of data through channels, the memory requirements of the manager could become unusually large. If possible, do all the data processing in subprocesses, and pass data over files.

# Two processes or a UNIX pipe ?

Say you want to run three tools, `A`, `B`, and `C`, in succession, and the output from one tool is the input of the next one. You could implement a single Nextflow process that runs `A | B | C` or three Nextflow processes, connected via channels. Both approaches have their pros and cons:

  | Pros | Cons
-- | -- | --
Pipe | No intermediate files.<br/>Possibly shorter wall-time, as the three processes have the chance of running in parallel as streams. | Resource usage (CPU + memory) harder to estimate, e.g. should we sum the resource requirements of the three processes or not ?<br/>Debugging, e.g. when facing a samtools error in samtools \| ... \| samtools : which samtools raised it ?<br/>Need to get a container that has all three tools intstalled
Nextflow channels | Independent processes, each with their own container and resource requirements.<br/>Easier to debug. | Additional files get created, potentially large.<br/>Can take longer to execute.
