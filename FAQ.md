# `bsub` fails, and Nextflow doesn't tell me why.

The Nextflow team are aware of this ([nextflow#3024](https://github.com/nextflow-io/nextflow/issues/3024)) and hopefully they will implement a solution. In the meantime, follow the instructions from the nf-co.re website: https://nf-co.re/docs/usage/troubleshooting#manual-debugging-on-clusters-using-schedulers
Essentially, go to the directory of the job that is failing, and run this:
```
bsub < .command.run
```
and you'll see the actual error

# My pipeline includes _many_ bespoke scripts. How do I put them into Nextflow ?

Nextflow's "channel" paradigm means that every step that has defined inputs and outputs (files) needs to have its own `process`. We follow nf-core's guideline whereby each `process` is wrapped in a _module_.