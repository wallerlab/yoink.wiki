#Benchmark 

Benchmarks are carried out using the JMH micro benchmarking framework.

to run all benchmarks in yoink

```./gradlew clean jmh```

this takes a long long time to perform the benchmarks.

<img width="606" alt="screen shot 2016-06-22 at 13 42 28" src="https://cloud.githubusercontent.com/assets/13583117/16255760/3c691b4a-387f-11e6-8282-7adb331d09e9.png">

The parameters for the JMH benchmarks can be adjusted in the build.gradle file. They are inside the yoink-core-benchmark block:

```
jmh {
		include = 'org\\.wallerlab\\.yoink\\.benchmark\\.*'
		zip64 = true
		iterations = 5 // Number of measurement iterations to do.
		warmup = '1s' // Time to spend at each warmup iteration.
		warmupForks = 0 // How many warmup forks to make for a single benchmark. 0 to disable warmup forks.
		warmupIterations = 3 // Number of warmup iterations to do.
		warmupBatchSize = 5 // Warmup batch size: number of benchmark method calls per operation.
	}
```

The benchmarks can be used to select the most performant way to complete a task.