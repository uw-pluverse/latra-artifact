# Artifact for "Latra: A Template-Based Language-Agnostic Transformation Framework for Effective Program Reduction"

## Introduction

Thank you for evaluating this artifact.

To evaluate this artifact, a Linux machine with [docker](https://docs.docker.com/get-docker/) is needed.

## Note

Since all experiments take a long time to complete, it is recommended to use session management tools like Screen or tmux when running them on a remote server to ensure uninterrupted execution.

## Docker Environment Setup

1. If Docker is not installed, follow the [instructions](https://docs.docker.com/get-docker/) to set it up.
2. Pull the Docker image:
   ```
   docker pull cancel/latra-artifact:latest
   ```
3. Start a container:
   ```
   docker container run --cap-add SYS_PTRACE --interactive --tty cancel/latra-artifact
   ```
   Then, navigate to the benchmark directory:
   ```
   cd /tmp/benchmark/
   ```

## Benchmark Suites

Under the `benchmark` directory of the project, the benchmarks are located in:
- `./c_benchmarks`: benchmark-C which consists of 20 C programs;
- `./smt_benchmarks`: benchmark-SMTLIB which consists of 205 SMTLIB programs.

## Implementation
We implemented all the algorithms discussed in this paper using [Perses](https://github.com/uw-pluverse/perses). To run the evaluation, Vulcan, Latra, C-Reduce, and ddSMT are required. For convenience, we have pre-built these tools and placed them in `/tmp/binaries/` within the Docker image, as well as in the `binaries` directory of this repository. Additionally, three JAR files are required for the evaluation:
```
/tmp/binaries/
|-- atn_perses_main_deploy.jar
|-- latra_2025.jar
`-- token_counter_deploy.jar
```

## Run Experiments with C Benchmarks

First, navigate to the benchmark directory:
```
cd /tmp/benchmark/
```
Then, launch the experiment using the following command:
```
./run_exp_parallel.py -s <benchmarks> -r <reducer> -o <output_dir> -j <number_of_cpus>
```
Note: It is important to choose an appropriate <number_of_cpus>. If the system is overloaded, the timeout command in the property test script is likely to be triggered, which may impair the effectiveness of the reduction.

For example, to run the experiment on C benchmarks using Vulcan and C-Reduce with 20 CPU cores, use:
```
./run_exp_parallel.py -s c_benchmarks/*/ -r trec_vulcan creduce -o c_results/ -j 20
```
Once the experiment is complete, convert the results to CSV files:
```
./convert_result_to_csv.py -d c_results/trec_vulcan_0/*  -o vulcan_c.csv
./convert_result_to_csv.py -d c_results/creduce_0/*  -o creduce_c.csv
```

To reproduce the latra results shown in Table 2, run the following commands, which invoke latra and vulcan in an alternating manner:
```
./run_alternating.py -s c_benchmarks/*/ -r latra vulcan -o latra_c_results -j 20
```
To convert the final results to CSV:
```
./parse_alternating_result.py -d latra_c_results > latra_c.csv
```


## Run Experiments with SMT Benchmarks
To run the SMT benchmark experiments on Vulcan and Latra, move into the benchmark directory first.
```
cd /tmp/benchmark/
```
Then, launch the experiment using the following command:
```
./run_exp_parallel.py -s <benchmarks> -r <reducer> -o <output_dir> -j <number_of_cpus>
```
For example, to run the experiment on SMT benchmarks using Vulcan, Latra, and ddsmt with 20 CPU cores, use:
```
./run_exp_parallel.py -s smt_benchmarks/benchmarks/*/ -r trec_vulcan ddsmt -o smt_results/ -j 20
```
```
./run_alternating.py -s smt_benchmarks/benchmarks/*/ -r latra vulcan -o latra_smt_results -j 20
```
Once the experiment is completed, the results can be converted into CSV format for analysis. Use the following commands:
```
./convert_result_to_csv.py -d smt_results/trec_vulcan_0/*  -o vulcan_smt.csv
./convert_result_to_csv.py -d smt_results/ddsmt_0/*  -o ddsmt_smt.csv
./parse_alternating_result.py -d latra_smt_results > latra_smt.csv
```


## RQ1 & 2: Effectiveness and Efficiency of Latra

Finding 1: Latra improves the reduction performance of language-agnostic reducers, reducing 33.77% and 9.17% more tokens on average than Vulcan in C and SMTLIB benchmarks.

Finding 2: Latra demonstrates comparable reduction performance to language-specific reducers. It outperforms ddSMT and achieves a reduction capability similar to C-Reduce. The slight advantage of C-Reduce in token reduction is not statistically significant.

Finding 3: Latra outperforms Vulcan in terms of reduction efficiency in SMT. However, it runs slower than the language-specific reducer ddSMT in both C and SMTLIB benchmarks.

To reproduce Table 2 in the paper, follow the instructions in:
- [Docker Environment Setup](#docker-environment-setup)
- [Run Experiments with C Benchmarks](#run-experiments-with-c-benchmarks)
- [Run Experiments with SMT Benchmarks](#run-experiments-with-smt-benchmarks)

Once the experiments are completed, combine the data from the three generated CSV files obtained from running experiments on C Benchmarks to produce Table 2, which presents the performance of reducers on C benchmarks.

To reproduce Figure 4, store the token size, query amount, and execution time of the three reducers in each CSV file, as obtained from the experiment results. Then, use the script located in the `benchmark` directory of this repository and run the following command:
```
python ./boxplot-smt.py
```
This script will generate the figures as well as the statistical summaries for each metric.

To compute the p-value, run the command:
```
python ./p-value.py
```