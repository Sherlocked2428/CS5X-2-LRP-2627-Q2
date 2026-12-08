+++
title="Sorting Algorithms"
weight=3
[extra]
author="Ceph Sangalang"
+++
<caption>NOTE: all the images and code used in this study guide was taken from the GeeksForGeeks website</caption>  
<h1><p style = "text-align:center">Sorting Algorithms</p></h1>  
<p style = "text-align:justify">This section will discuss the different types of algorithms used to sort a given list of numbers and when to use them.   
For the sake of unity, all sorting algorithms will be discussed in terms of sorting numbers in <em></em>increasing order.<em></em></p>

<h2><p style = "text-align:center">Bubble Sort</p></h2>  
Bubble sort works by letting the larger numbers ‘float’ towards the end of the list. Here’s how it works:

Iteration 1
<ol>
    <li>
 Compare the first two numbers in the list. If the first number is greater than the second, swap them.  </li>
    <li>
 Compare the second and the third number in the list. Again, if the second number is greater, swap them.  </li>
    <li> Repeat until you reach the end of the list.  </li>
</ol>

- Repeat steps 1-3 until an iteration ends without swapping any two numbers.

<div>  
<img src="[https://media.geeksforgeeks.org/wp-content/uploads/20240925153535/bubble-sort-1.webp](https://media.geeksforgeeks.org/wp-content/uploads/20240925153535/bubble-sort-1.webp)">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240925153536/bubble-sort-2.webp">  
<img src="[https://media.geeksforgeeks.org/wp-content/uploads/20240925153536/bubble-sort-3.webp](https://media.geeksforgeeks.org/wp-content/uploads/20240925153536/bubble-sort-3.webp)">  
</div>

<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-0" class="python-code"># Optimized Python program for implementation of Bubble Sort  
def bubbleSort(arr):  
    n = len(arr)  
      
    # Traverse through all array elements  
    for i in range(n):  
        swapped = False

        # Last i elements are already in place  
        for j in range(0, n-i-1):

            # Traverse the array from 0 to n-i-1  
            # Swap if the element found is greater  
            # than the next element  
            if arr[j] > arr[j+1]:  
                arr[j], arr[j+1] = arr[j+1], arr[j]  
                swapped = True  
        if (swapped == False):  
            break

# Driver code to test above  
if __name__ == "__main__":  
    arr = [64, 34, 25, 12, 22, 11, 90]

    bubbleSort(arr)

    print("Sorted array:")  
    for i in range(len(arr)):  
        print("%d" % arr[i], end=" ") 
</textarea><br /> <button type="button" onclick="runit('code-0')" class="btn btn-success">Run</button> </form> </p>

This is one of the most inefficient sorting algorithms, running at $O({n}^{2})$. 

<h2><p style = "text-align:center">Selection Sort</p></h2>  
<p style = "text-align:justify">Selection sort works by first dividing the list into two: unsorted and sorted. At the start, the entire list will be unsorted and there will be no sorted part of the list. On every iteration, it “selects” the smallest number in the unsorted part of the list and appends it to the sorted part of the list by swapping it with the element after the most recently added element to the sorted part.</p>

Iteration 1
<ol>
    <li> Find the smallest number in the list  </li>
    <li> Swap it with the number at index 0</li>
</ol>



Iteration 2 

<ol>
    <li> Again, Find the smallest number in the list after index 0</li>
    <li> Swap it with the number at index 1</li>
</ol>
- Repeat for n iterations where n is the length of the list

<div>  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134343/Selection-Sort-Algorithm-1.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134343/Selection-Sort-Algorithm-2.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134344/Selection-Sort-Algorithm-3.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134345/Selection-Sort-Algorithm-4.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134345/Selection-Sort-Algorithm-5.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240926134346/Selection-Sort-Algorithm-6.webp">  
</div>  
<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-1" class="python-code">
# Python program for implementation of Selection  
# Sort

def selectionSort(arr):  
    n = len(arr)  
    for i in range(n - 1):  
        
        # Assume the current position holds  
        # the minimum element  
        min_idx = i  
          
        # Iterate through the unsorted portion  
        # to find the actual minimum  
        for j in range(i + 1, n):  
            if arr[j] < arr[min_idx]:  
                
                # Update min_idx if a smaller element is found  
                min_idx = j  
          
        # Move minimum element to its  
        # correct position  
        arr[i], arr[min_idx] = arr[min_idx], arr[i]

def printArray(arr):  
    for val in arr:  
        print(val, end=" ")  
    print()

if __name__ == "__main__":  
    arr = [64, 25, 12, 22, 11]  
      
    print("Original array: ", end="")  
    print_array(arr)  
      
    selection_sort(arr)  
      
    print("Sorted array: ", end="")  
    print_array(arr)
</textarea><br /> <button type="button" onclick="runit('code-1')" class="btn btn-success">Run</button> </form> </p>  
This is also inefficient, running at $O({n}^{2})$. But in comparison to Bubble Sort, it runs faster on average since the time to run an iteration decreases per iteration.

<h2><p style = "text-align:center">Insertion sort</p></h2>  
<p style = "text-align:justify">This algorithm works similar to Selection sort by having a sorted and unsorted part of the list. But instead of looking for the minimum value in the unsorted part of the list, it simply looks at the first element after the sorted part, and ‘inserts’ it properly into the sorted part of the list.</p>

Iteration 0
<ol>
    <li> Look at the first two elements and compare the two. If the first is greater, swap them.</li>
</ol>


Iteration 1 
<ol>
    <li> Look at the third element of the list and compare it with the element before it (the second element). If the former is less than the latter, move on. If not, move go through the next iteration.  </li>
    <li> Look at the element before that (the first element) and compare it with the third. If the latter is less than the former, insert it before the first element, Otherwise, insert it after.</li>
</ol>

- Repeat for n iterations where n is the length of the list

<div>  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250322120814021166/Insertion-Sort--1.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250322120813676040/Insertion-Sort--2.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250322120813423266/Insertion-Sort--3.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250322120812765435/Insertion-Sort--4.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250322120812115216/Insertion-Sort--5.webp">  
</div>  
<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-2" class="python-code">
def insertionSort(arr):  
    n = len(arr)  
    for i in range(1, n):  
        key = arr[i]  
        j = i - 1

        # Move elements of arr[0..i-1] that are greater than key ahead  
        while j >= 0 and arr[j] > key:  
            arr[j + 1] = arr[j]  
            j -= 1

        arr[j + 1] = key

if __name__ == "__main__":  
    arr = [12, 11, 13, 5, 6]

    insertionSort(arr)  
    print(*arr)
</textarea><br /> <button type="button" onclick="runit('code-2')" class="btn btn-success">Run</button> </form> </p>

<p style = "text-align:justify">This is the most efficient of the three sorting algorithms so far. Although in a worst case scenario (where the list is exactly in reverse order), it still runs at $O({n}^{2})$. However, on average, it runs faster than Selection Sort. Apart from running faster with each iteration, it also runs faster the closer the list is to the sorted list, approach linear time, $O(n)$.</p>

<h2><p style = "text-align:center">Merge Sort</p></h2>  
<p style = "text-align:justify">This is a “Divide and Conquer” algorithm. It works by subdividing the list into smaller and smaller sublists, then eventually working its way upward by combining sublists and sorting them until it recombines back into one large list.</p>

Iteration 0
<ol>
    <li> <em></em>Divide<em></em> the list into 2 sublists.  </li>
    <li> <em></em>Divide<em></em> the two sublists into two sublists each. Repeat until you have sublists of cardinality 1.  </li>
    <li> Look at the first pair of sublists. <em></em>Merge<em></em> the two sublists by comparing elements starting from the 0th index of each sublist and comparing elements in pairs. The number that is less than the other gets appended to the merged sublist.  </li>
    <li> <em></em>Recursively<em></em> do this until the sublists have merged back into one big list.</li>
</ol>


<div>  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250923102849301345/420046649.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250923102849111197/420046650.webp">  
<img src="[https://media.geeksforgeeks.org/wp-content/uploads/20250923102848872960/420046651.webp](https://media.geeksforgeeks.org/wp-content/uploads/20250923102848872960/420046651.webp)">  
<img src="[https://media.geeksforgeeks.org/wp-content/uploads/20250923102849544932/420046652.webp](https://media.geeksforgeeks.org/wp-content/uploads/20250923102849544932/420046652.webp)">  
</div>  
<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-3" class="python-code">
def merge(arr, left, mid, right):  
    n1 = mid - left + 1  
    n2 = right - mid

    # Create temp arrays  
    L = [0] * n1  
    R = [0] * n2

    # Copy data to temp arrays L[] and R[]  
    for i in range(n1):  
        L[i] = arr[left + i]  
    for j in range(n2):  
        R[j] = arr[mid + 1 + j]  
          
    i = 0    
    j = 0    
    k = left  

    # Merge the temp arrays back  
    # into arr[left..right]  
    while i < n1 and j < n2:  
        if L[i] <= R[j]:  
            arr[k] = L[i]  
            i += 1  
        else:  
            arr[k] = R[j]  
            j += 1  
        k += 1

    # Copy the remaining elements of L[],  
    # if there are any  
    while i < n1:  
        arr[k] = L[i]  
        i += 1  
        k += 1

    # Copy the remaining elements of R[],   
    # if there are any  
    while j < n2:  
        arr[k] = R[j]  
        j += 1  
        k += 1

def mergeSort(arr, left, right):  
    if left < right:  
        mid = (left + right) // 2

        mergeSort(arr, left, mid)  
        mergeSort(arr, mid + 1, right)  
        merge(arr, left, mid, right)

# Driver code  
if __name__ == "__main__":  
    arr = [38, 27, 43, 10]  
     
    mergeSort(arr, 0, len(arr) - 1)  
    for i in arr:  
        print(i, end=" ")  
    print()
</textarea><br /> <button type="button" onclick="runit('code-3')" class="btn btn-success">Run</button> </form> </p>

<p style = "text-align:justify">Regardless of best-case or worst-case scenarios, this algorithm runs at $O(nlog n)$, making it especially efficient for sorting larger lists.</p>

<h2><p style = "text-align:center">Quick Sor</p>t</h2>  
<p style = "text-align:justify">Like Merge Sort, this is also a “Divide and Conquer” algorithm. But unlike Merge Sort where they simply divide the list at the center, Quick Sort chooses a <strong>pivot</strong> and reorders the list such that all numbers that are greater than the pivot are moved to the right of the pivot, and all numbers less than the pivot are moved to the left. This same process is then repeated to the two partitions recursively until the list is sorted.</p>

Iteration 0
<ol>
    <li> Choose any element of the list as a <em></em>pivot<em></em>, which can be selected at random<strong>. (</strong>There are multiple ways to choose this, which are done by <em></em>Partition Algorithms<em></em> which will no longer be discussed here.)  </li>
    <li> Arrange all other elements of the list such that all numbers greater than the pivot are placed to its right, and all lesser numbers to its left.  </li>
    <li> Do this <em></em>recursively<em></em> for each partition until you are left with sublists of one element.
</li>
</ol>

<div>  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20241111171208918304/quick-sort-1.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20241111171209045220/quick-sort-2.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20241220154252629076/quick-sort-3-1.png">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20241111171209255614/quick-sort-4.webp">  
<img src="https://media.geeksforgeeks.org/wp-content/uploads/20241213175652062597/quick-sort.png">  
<img src="[https://media.geeksforgeeks.org/wp-content/uploads/20241111171209465155/quick-sort-6.webp](https://media.geeksforgeeks.org/wp-content/uploads/20241111171209465155/quick-sort-6.webp)">  
</div>  
<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-4" class="python-code">
# partition function  
def partition(arr, low, high):  
      
    # choose the pivot  
    pivot = arr[high]  
      
    # index of smaller element and indicates   
    # the right position of pivot found so far  
    i = low - 1  
      
    # traverse arr[low..high] and move all smaller  
    # elements to the left side. Elements from low to   
    # i are smaller after every iteration  
    for j in range(low, high):  
        if arr[j] < pivot:  
            i += 1  
            swap(arr, i, j)  
      
    # move pivot after smaller elements and  
    # return its position  
    swap(arr, i + 1, high)  
    return i + 1

# swap function  
def swap(arr, i, j):  
    arr[i], arr[j] = arr[j], arr[i]

# the QuickSort function implementation  
def quickSort(arr, low, high):  
    if low < high:  
          
        # pi is the partition return index of pivot  
        pi = partition(arr, low, high)  
          
        # recursion calls for smaller elements  
        # and greater or equals elements  
        quickSort(arr, low, pi - 1)  
        quickSort(arr, pi + 1, high)

if __name__ == "__main__":  
    arr = [10, 7, 8, 9, 1, 5]  
    n = len(arr)

    quickSort(arr, 0, n - 1)  
      
    for val in arr:  
        print(val, end=" ")
</textarea><br /> <button type="button" onclick="runit('code-4')" class="btn btn-success">Run</button> </form> </p>

<p style = "text-align:justify">On average this algorithm runs at $O(nlog n)$ time complexity. On the best-case scenario, where each pivot chosen divides each sublist perfectly in half, it still runs $O(nlog n)$. For the worst case scenario, where each pivot chosen for a sublist is either the least or the greatest in the sublist, the algorithm will act like a Selection Sort algorithm and run at $O({n}^{2})$ time.</p>

<h2><p style = "text-align:center">Timsort</p></h2>  
<p style = "text-align:justify">This is one of the most optimal algorithms in the list. It sorts lists by combining two sorting algorithms: for smaller lists, it will use the Insertion Sort algorithm, whilst for larger lists, it will use Merge Sort. </p>

<p style = "text-align:justify">The reasoning behind this is found in the time complexity of the two Sorting Algorithms it combines. Insertion Sort runs at $O(n)$ on average, which for smaller lists work well, but tend to run much slower as the list size increases. Merge Sort on the other hand, although generally slower for sorting smaller lists, the rate at which its time complexity increases as the lists grow larger decreases, making it more and more efficient as the list size increases compared to other algorithms. </p>


<h3>Sources</h3>  
<p class = "source" >"[Sorting Algorithms - GeeksforGeeks](https://www.geeksforgeeks.org/dsa/sorting-algorithms/)</p>


