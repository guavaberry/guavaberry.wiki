
# Example
The following creates a `Callable` that returns always null and print to standard output the last waiting time:
```java
        Callable<Boolean> callable = new Callable<Boolean>() {
            private long start = System.currentTimeMillis()/1000;
            public Boolean call() throws Exception {
                long end = System.currentTimeMillis()/1000;
                System.out.println("Last waiting time: " + (end - start) + " seconds");
                start = end;
                return null; // do something else useful here
            }
        };
```

Let's suppose we want to retry to the function call every time it return `null` and with an exponential waiting strategy with randomization factor (jitter) to zero and maximum waiting time 15 seconds:
```java
        Retryer<Boolean> retryer = RetryerBuilder.<Boolean>newBuilder()
                .retryIfResult(Predicates.isNull())
                .withWaitStrategy(WaitStrategies.exponentialJitterWait(Duration.ofSeconds(15), 0.0D))
                .build();

        retryer.call(callable);
```
The result would be a perfect exponential backoff strategy with waiting time capped to 15 seconds:
```
Last waiting time: 0 seconds
Last waiting time: 1 seconds
Last waiting time: 2 seconds
Last waiting time: 4 seconds
Last waiting time: 8 seconds
Last waiting time: 15 seconds
```

Increasing the randomization factor by 0.5, allow to have a random interval between `[exp/2, exp]` for each retry attempt, where `exp` will be the actual exponential wait time:
```java
...
.withWaitStrategy(WaitStrategies.exponentialJitterWait(Duration.ofSeconds(15), 0.5D))
...
```
The result will be:
```
Last waiting time: 0 seconds
Last waiting time: 1 seconds
Last waiting time: 2 seconds
Last waiting time: 2 seconds
Last waiting time: 7 seconds
Last waiting time: 13 seconds