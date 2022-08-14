# `bsub` fails, and Nextflow doesn't tell me why.

This has already been raised ([nextflow#3024](https://github.com/nextflow-io/nextflow/issues/3024)) and hopefully they will act upon it. In the meantime, follow the instructions from the nf-co.re website: https://nf-co.re/docs/usage/troubleshooting#manual-debugging-on-clusters-using-schedulers
Essentially, go to the directory of the job that is failing, and run this:
```
bsub < .command.run
```
and you'll see the actual error