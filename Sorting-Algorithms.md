# 1. Bubble Sort


        The approach is simple. Let us consider this array
        [4,3,2,1,0]
        We start with the first element, and we keep comparing this with the next element
        If needed, we swap them.
        So, our iteration looks like this:
            [4,3,2,1,0]  --- Current State
         --------------------
            [3,4,2,1,0]  --- i = 0
            [3,2,4,1,0]  --- i = 1
            [3,2,1,4,0]  --- i = 2
            [3,2,1,0,4]  --- i = 3

        Notice that we do not need i = 4, i.e., the fifth iteration, as the current element
        has been moved to its destination.

        In the next iteration, we will continue the process
            [3,2,1,0,4]  --- Current State
         --------------------
            [2,3,1,0,4]  --- i = 0
            [2,1,3,0,4]  --- i = 1
            [2,1,0,3,4]  --- i = 2
            [2,1,0,3,4]  --- i = 3 ----> Do we really need this?

        Notice that our sorting for the current iteration is complete at i = 2.
        As 3 has been pushed to the desired place already, we do not need i = 3 iteration.

        Let's move to the next pass.
            [2,1,0,3,4]  --- Current State
         --------------------
            [1,2,0,3,4]  --- i = 0
            [1,0,2,3,4]  --- i = 1
            [1,0,2,3,4]  --- i = 2 ----> Do we really need this?
            [1,0,2,3,4]  --- i = 3 ----> Do we really need this?

        Let's move to the next pass.
            [1,0,2,3,4]  --- Current State
         --------------------
            [0,1,2,3,4]  --- i = 0
            [0,1,2,3,4]  --- i = 1 ----> Do we really need this?
            [0,1,2,3,4]  --- i = 2 ----> Do we really need this?
            [0,1,2,3,4]  --- i = 3 ----> Do we really need this?


         We have deliberately assumed a worst case scenario where all elements in
         the test data are in descending order. Now we can see that we needed
         4 major iterations, and each iteration contains 4 minor iterations (i = 0 to i = 3)

         Let us denote the major (outer) iterations by j. We have the test data size as 5
         Then, we see that given test data size as n, we need n-1 outer iterations.
         Also, we see that inner iterations are also n-1.

         Therefore, we can conclude that the limits for j (outer) and i (inner) iterations are
         0 <= j < arr.length - 1  ( 0 <= j < 4, i.e, j = 0,1,2,3)
         0 <= i < arr.length - 1  ( 0 <= i < 4, i.e, j = 0,1,2,3)

         Improvements in Bubble Sort:
         [*] Limiting inner iterations
                Let us focus on the inner iterations, i.e., i
                We found that i can range from 0 to n-1, where n is the last index of the array
                However, in Bubble sort, with each outer iteration, the largest element gets placed
                at the correct place, i.e., Bubble Sort sorts the array from the end.
    
                And, with each such iteration, there is no need for completing all inner iterations
                (Notice the "Do we really need this?" marks above), as they are redundant.
    
                Hence we can confirm that when
                j = 0, i = 0,1,2,3
                j = 1, i = 0,1,2
                j = 2, i = 0,1
                j = 3, i = 0
    
                The above iteration should suffice. Therefore, we can confirm below limits for i and j,
                given our arr.length is 5
    
                0 <= j < 4   (j = 0,1,2,3)
                    0 <= i < 4 - j  (i=0,1,2,3 | i=0,1,2 | i=0,1 | i=0)
    
                Hence, below limits can be concluded:
                0 <= j < arr.length - 1
                    0 <= i < arr.length - 1 - j

         [*] Swapped Flag
                Worst Case scenario implies there is a swap in every iteration
                In case there is no swap in an iteration, the array is already swapped. Hence
                we can end the loops.


         Time and Space Complexity:
         [*] Time Complexity - As we have nested loops, time complexity is O(n^2)
         [*] Space Complexity - Space complexity is O(1)

Code: [BubbleSort](https://github.com/vishwaprotim/corejava/blob/main/com/protim/corejava/sort/BubbleSort.java)


# 2. Selection Sort


        Another simple sorting approach. This works by finding the minimum
        of the unsorted elements and placing them first.

        Say our test data is [2,4,1,0,3]

        [2,4,1,0,3]  Starting Position, j = 0. We consider 0th element, i.e., 2 as minimum.
        --------------------
        [2,4,1,0,3]  minIndex = 0th = j
         *
        [2,4,1,0,3]  i = 1, minIndex = 0th
           *
        [2,4,1,0,3]  i = 2, minIndex = 2nd
             *
        [2,4,1,0,3]  i = 3, minIndex = 3rd
               *
        [2,4,1,0,3]  i = 4, minIndex = 3rd
                 *
        At the end of iteration, we found our minimum is 0, from the unsorted elements. Hence,
        0 moves to the first, and our unsorted elements narrow down.

        We do this by swapping the minIndex element with the 0th element.
        So, we get [0,4,1,2,3] (Notice we swapped 0th index with the 3rd index)

        [0,| 4,1,2,3]  Next iteration, j = 1. We consider first element, i.e., 4 as minimum.
        --------------------
        [0,| 4,1,2,3]  minIndex = 1st = j
        [0,| 4,1,2,3]  i = 2, minIndex = 2nd
        [0,| 4,1,2,3]  i = 3, minIndex = 2nd
        [0,| 4,1,2,3]  i = 4, minIndex = 2nd

        After swapping minIndex with first element, we get [0,1,4,2,3]

        [0,1,4,2,3]  Next iteration, j = 2. We consider second element, i.e., 4 as minimum.
        --------------------
        [0,1,| 4,2,3]  minIndex = 2nd = j
        [0,1,| 4,2,3]  i = 3, minIndex = 3rd
        [0,1,| 4,2,3]  i = 4, minIndex = 3rd

        After swapping minIndex with second element, we get [0,1,2,4,3]

        [0,1,2,4,3]  Next iteration, j = 3. We consider third element, i.e., 4 as minimum.
        --------------------
        [0,1,2,| 4,3]  minIndex = 3rd = j
        [0,1,2,| 4,3]  i = 4, minIndex = 4th

        After swapping minIndex with fourth element, we get [0,1,2,3,4]

        Hence, after j=0,1,2,3, our array is now sorted.
        We can infer that the outer loop ranges from 0 <= j < l, where l is the last index
        We can write l as arr.length - 1
        So range of j is 0 <= j < arr.length - 1

        Similarly, we see that the inner loop, i, ranges from j + 1 <= i <= l, where l is the last index
        So range of i is j + 1 <= i < arr.length


        Time and Space Complexity
        Due to nested loops, and no separate storage space being used, we can infer that
        [*] Time Complexity is O(n^2)
        [*] Space Complexity is O(1)



Code: [SelectionSort](https://github.com/vishwaprotim/corejava/blob/main/com/protim/corejava/sort/SelectionSort.java)


# 3. Insertion Sort

    Let us say you have a deck of cards
    You pick one, and keep it aside in the "Sorted Section".
    Now you pick another and put it in the sorted section. While putting,
    you compare and arrange it properly to maintain the order.

    Repeat this process till all cards from the deck are moved to the "Sorted Section"
    Now you have your cards sorted.

    The line separates the sorted and unsorted sections
    3,2,1,4,0 -> Test Data, Unsorted Array

    3|2,1,4,0   j = 1, key = 2 Start operation
      *
    2,3|1,4,0   j = 2, key = 1
        *
    1,2,3|4,0   j = 3, key = 4
          *
    1,2,3,4|0   j = 4, key = 0
            *
    0,1,2,3,4   j = 5-> Sorted Array

    As you can see, the outer loop is in range 1 <= j < arr.length
    The inner loop is where we check and insert the element in its correct position.
    To do this,
    1. Select the key
    2. In the Sorted Section of array, i.e., from 0 to j-1
       From the last index (j-1), keep shifting all the elements
       which are greater than the key to the right
    3. Now insert the key at the correct index

        Let's say array is 1,2,4,5|3, where 1,2,4,5 is the sorted section and key is 3
        So from the sorted section's last index, we keep shifting the elements
        to the right unless we encounter element smaller than the key

            Start of the iteration key = 3, array = 1,2,4,5,3
            Iteration 1: key = 3, array = 1,2,4,5,5
            Iteration 2: key = 3, array = 1,2,4,4,5
            Iteration 3: Now we see that 2 is less than the key. So we stop here
            Now we insert 3 at this position
            1,2,4,4,5 -> 1,2,3,4,5
                *
            Thus, we complete our sorting for the inner loop.


    Time and Space Complexity
    [*] Time Complexity = O(n^2), as we have nested loops
    [*] Space Complexity = O(1), as we have not used any additional memory


Code: [InsertionSort](https://github.com/vishwaprotim/corejava/blob/main/com/protim/corejava/sort/InsertionSort.java)