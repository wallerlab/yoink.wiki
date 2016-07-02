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

![pub_figure6_dori](https://cloud.githubusercontent.com/assets/13583117/16537878/d62c451a-4043-11e6-8518-70e3fefe875d.png)
![pub_figure5_dori](https://cloud.githubusercontent.com/assets/13583117/16537879/d62dabd0-4043-11e6-8cfa-e1eafcea615e.png)
![pub_figure4_dori](https://cloud.githubusercontent.com/assets/13583117/16537880/d66dba0e-4043-11e6-9c56-661402f4b166.png)
![pub_figure3_dori](https://cloud.githubusercontent.com/assets/13583117/16537881/d66eeb90-4043-11e6-9722-93b2654be61d.png)