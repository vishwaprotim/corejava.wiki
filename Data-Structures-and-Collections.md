# Loops vs Streams - Performance

Here, we will measure the performance of Loops and Streams for a Task T1 - Calculating sum of first 60 million numbers. The dataset is stored into an array list. We need to iterate through this list and calculate the sum of the numbers. We will consider below operations

1. Loops - For Loop
2. Streams
3. Long Streams
4. Parallel Streams


### Large Dataset (~60 Million)
The dataset is large, i.e., 60M. Hence we need to consider below points of Array List:
- An array list can grow or shrink dynamically, unlike a traditional array. Array List is created with default size 10. If an array list is full, further add() operations will cause the array list to grow.
- To resize, a new array list is created with 50% greater than the current size.
- Once the memory is allocated, old elements are copied to this new list.
- To prevent frequent resizing and copy operations, it is always advisable to declare the initial size, in this case it is 60_000_000
 
```java
    static final int DATA_SIZE = 60_000_000;
    static List<Long> dataset = new ArrayList<>(DATA_SIZE);

    static {
        for(int i = 0; i < DATA_SIZE; i++){
            dataset.add((long) i);
        }
    }
```

Let us check the code here: [LoopVsStream.java](https://github.com/vishwaprotim/corejava/blob/main/com/protim/corejava/LoopVsStream.java)

**Performance Benchmark Output**

```shell
JVM is warming up...
JVM warmup completed...
Data Set Size: 60,000,000
Operation: Loop | Sum: 1,799,999,970,000,000 | Time Taken: 235,841,041 nano seconds
Operation: Stream | Sum: 1,799,999,970,000,000 | Time Taken: 682,666,917 nano seconds
Operation: Int Stream | Sum: 1,799,999,970,000,000 | Time Taken: 350,490,584 nano seconds
Operation: Parallel Stream | Sum: 1,799,999,970,000,000 | Time Taken: 88,704,875 nano seconds

Process finished with exit code 0
```

**Observation**
After running this N times, we can see that Parallel Stream is the winner here.

**Parallel Stream** works by dividing a complex task into N subtasks using the fork join thread pool, and processes them into multiple CPU cores at the same time. It is important to note that there is an overhead of creating threads and merging the results. However, as our data size is large, this overhead is negligible and we can see significant performance improvement with parallel streams.


### Medium to Small Dataset (~1000)

Let us repeat the same operation with data set size 1000.

```shell
JVM is warming up...
JVM warmup completed...
Data Set Size: 1,000
Operation: Loop | Sum: 499,500 | Time Taken: 39,208 nano seconds
Operation: Stream | Sum: 499,500 | Time Taken: 25,417 nano seconds
Operation: Int Stream | Sum: 499,500 | Time Taken: 14,667 nano seconds
Operation: Parallel Stream | Sum: 499,500 | Time Taken: 170,542 nano seconds

Process finished with exit code 0
```


As we can see here, the overhead of creating threads and merging results causes parallel stream to fall behind by 11.6 times.

### Very Small Dataset (~100)

In case of small datasets, below is the performance benchmark:

```shell
JVM is warming up...
JVM warmup completed...
Data Set Size: 100
Operation: Loop | Sum: 4,950 | Time Taken: 6,750 nano seconds
Operation: Stream | Sum: 4,950 | Time Taken: 23,375 nano seconds
Operation: Int Stream | Sum: 4,950 | Time Taken: 28,500 nano seconds
Operation: Parallel Stream | Sum: 4,950 | Time Taken: 134,750 nano seconds

Process finished with exit code 0
```

### Conclusion
1. Parallel Streams should be used only in case of large input size. For small data sets, streams and loops prove to be the winner.
2. For small data sets, loops excel. Streams have a small overhead (i.e., creation of the stream pipeline) compared to classic for loops and hence, for loops perform much better when the input size is comparatively small.
3. It is worth noting that streams start excelling as the data set increases. They also offer better readability and method chaining for intermediate operations.
