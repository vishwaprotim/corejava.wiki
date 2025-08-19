# Performance of Loops vs Streams

Here, we will measure the performance of Loops and Streams for a Task T1 - Calculating sum of first 60 million numbers. The dataset is stored into an array list. We need to iterate through this list and calculate the sum of the numbers. We will consider below operations

1. Loops - For Loop
2. Streams
3. Long Streams
4. Parallel Streams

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
Operation: Loop | Sum: 1,799,999,970,000,000 | Time Taken: 222ms
Operation: Stream | Sum: 1,799,999,970,000,000 | Time Taken: 930ms
Operation: Int Stream | Sum: 1,799,999,970,000,000 | Time Taken: 520ms
Operation: Parallel Stream | Sum: 1,799,999,970,000,000 | Time Taken: 91ms

Process finished with exit code 0
```

**Observation**

