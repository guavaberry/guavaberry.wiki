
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

Let's suppose we want to retry to the function call every time it return `null` and with an exponential waiting strategy with randomization factor (jitter) to zero and maximum waiting time 10 seconds:
```java
        Retryer<Boolean> retryer = RetryerBuilder.<Boolean>newBuilder()
                .retryIfResult(Predicates.isNull())
                .withWaitStrategy(WaitStrategies.exponentialJitterWait(Duration.ofSeconds(10), 0.0D))
                .build();

        retryer.call(callable);
```
The result would be a perfect exponential backoff strategy with waiting time capped to 10 seconds:
```
Last waiting time: 0 seconds
Last waiting time: 1 seconds
Last waiting time: 2 seconds
Last waiting time: 4 seconds
Last waiting time: 8 seconds
Last waiting time: 10 seconds
```