+++
title="Swapping and Searching"
weight=2
[extra]
author="Kaiser Chan"
+++

<style>
    .element {
        padding: 5px;
        background-color: #072E33;
        border: 1px solid #00CCFF;
        border-radius: 2px;
        font-size: 30px;
    }
    .no {
        background-color: #330707;
        border-color: #ff0000;
    }
    .yes {
        background-color: #073311;
        border-color: #00ff3c;
    }
</style>

Here, we will go over some common algorithms used in handling data, namely swapping and searching.

## Swapping

Suppose we have two variables, `a` and `b`, which each contain a certain value, and we want to **swap** those values between the two variables. For example, if `a` contains `4` and `b` contains `5`, how do we make `a` equal to `5` and `b` equal to `4`? (This problem may feel simple, but this will be very useful when we discuss sorting.)

If we just try to make `b` equal to `a` and `a` equal to `b`...

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-1" rows="6" class="python-code">
a = 4
b = 5
b = a
a = b
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-1')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

we get that `a` and `b` are both `4`. This is because the fourth line (`a = b`) assigns `a` to the *new* value of `b`, which is `4` and not `5`.

### The easy solution

The easiest way to fix this is to add a temporary variable, which we will call `temp`, to store one of the original values for us. Once we assign a value to `temp`, we can proceed with changing the values of `a` and `b`:
<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-2" rows="6" class="python-code">
a = 4
b = 5
temp = a
a = b
b = temp   # assigns b to the original value of a
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-2')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

### Using arithmetic

Wait, but is there a way to swap the values, at least in some cases, that *doesn't* use another variable? It surely is possible for numbers, since we can instead opt to use operations like `+` and `-`.

Before proceeding, try to think about how to swap the (numerical) values of two variables `a` and `b` using only addition (`+`) and subtraction (`-`).

<button class="btn btn-primary" onclick="document.getElementById('part2').setAttribute('style','display:block')">I'm ready, show me how!</button>

<div id="part2" style="display:none">

Let's use our example again where `a == 4` and `b == 5`. The first step is to set `a` (setting `b` can work just as well, but make sure to interchange the variables in the next steps) to be equal to the sum of the two variables. This would make `a` equal to `4 + 5`, or `9`:
```
a = a + b
```
This works because `b` still has its original value of `5`, which we can use to retrieve the original value of `a` in the next step:
```
b = a - b
```
This would then make `b` contain `9 - 5`, or `4`. Since we still have the sum stored in `a`, we can finally retrieve the other missing value using subtraction:
```
a = a - b
```
This would make `a` contain `9 - 4`, or `5`.

Putting these all together gives us the following:
<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-3" rows="6" class="python-code">
a = 4
b = 5
a = a + b
b = a - b
a = a - b
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-3')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

Since this algorithm uses addition and subtraction, it can only work properly with `int`s and `float`s. One problem, however, is if the numbers are very large, which could cause the sum `a + b` too large for the computer to handle. If a number ends up being too large, **integer overflow** occurs, since there is not much space on the computer for the number.

Also, notice how a similar algorithm can be made using multiplication and division:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-4" rows="6" class="python-code">
a = 4
b = 5
a = a * b
b = a / b
a = a / b
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-4')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

Since division always outputs a `float`, we didn't *exactly* keep the original values of `a` and `b` here: instead of `5` and `4`, we got `5.0` and `4.0`. However, this is fine; if we know beforehand that `a` and `b` are integers, we can just convert the resulting values back to integers.

Additionally, integer overflow can become even more evident here, since the product of two numbers is typically way larger than the sum of two numbers. One more subtle problem, however, is if either `a` or `b` is equal to `0`, since this would cause division by zero. Hence, it is not advisable to use this algorithm for swapping values.

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-5" rows="6" class="python-code">
a = 0
b = 5
a = a * b
b = a / b
a = a / b
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-5')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

</div>

### The "easier" solution?

Notice how all of our swapping algorithms so far take three steps to do. Is it possible to swap values in fewer steps?

Here's one way that uses only one line of Python:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-6" rows="4" class="python-code">
a = 4
b = 5
a, b = b, a
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-6')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

Does this really use one step, though? Note that this algorithm is the same as:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-6" rows="4" class="python-code">
a = 4
b = 5
(a, b) = (b, a)
print("a =", a, "; b =", b)</textarea><br /> 
<button type="button" onclick="runit('code-6')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

This means that we're using tuples to exchange the values. Since there needs to be an extra step to store previous values, this also takes at least three steps.

However, what's important is that all of these take **constant time**, since they do not loop over lists of variable size.

## Searching

Now we move on to **searching**: how do we find a certain value in an array (or list)? For example, given the list `[3, 4, 7, 10, 6, 2]`, can we programmatically locate `10` (formally, find the index of `10` in the list)?

<div class="ex noprint">
    <div class="ex-header">
    Notes
    </div>
    <div class="ex-content">

- This part of the page contains visualizations that are better viewed horizontally.
    - If you're on a phone or tablet, we recommend you rotate your device to landscape orientation.
    - If you're on a laptop or desktop, we recommend you make your browser window wider than it is tall.
- We will be mentioning **time complexity** throughout this part. To learn more about time complexity, visit [Algorithms 2: Analyzing Algorithms](@/algo2/_index.md).

    </div>
</div>

### Linear search

The easiest way to do this, called **linear search**, is to go over each element one-by-one and see if it matches the value we want to find:

<div class="ex">
<div class="ex-header">
Example: Linear search
</div>
<div class="ex-content">
<div class="row" style="text-align:center">
    <div class="col-sm-2"><span class="element no">3</span></div>
    <div class="col-sm-2"><span class="element no">4</span></div>
    <div class="col-sm-2"><span class="element no">7</span></div>
    <div class="col-sm-2"><span class="element yes">10</span></div>
    <div class="col-sm-2"><span class="element">6</span></div>
    <div class="col-sm-2"><span class="element">2</span></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-2">Nope!</div>
    <div class="col-sm-2">Nope!</div>
    <div class="col-sm-2">Nope!</div>
    <div class="col-sm-2">Here!</div>
</div>
</div>
</div>

This one is pretty straightforward to implement:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-7" rows="13" class="python-code">
lst = [3, 4, 7, 10, 6, 2]
to_find = 10
index = None   # we'll fill this up with the index of to_find... if we find it
length = len(lst)
# linear search -------------------------------------------------------
for i in range(length):
    if lst[i] == 10:
        index = i
        break
# printing ------------------------------------------------------------
if index is None:
    print("Not found :(")
else:
    print("Found! :) It's at index " + str(index))</textarea><br /> 
<button type="button" onclick="runit('code-7')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

If the list is not sorted (arranged in increasing order), this is unfortunately probably the only way to search the list. Yes, it is pretty slow if the list is long (the time complexity is $O(n)$, if the length of the list is $n$, since we have a loop that goes through at most all elements).

### Jump search

We intuitively know that if a list is sorted, then it's easier to find things since we can skip some elements that we probably know are not what we're looking for. This is the motivation behind **jump search**: we look at every $m$th element starting with the first one, and once we find two elements $a$ and $b$ that we know our target is between, we do linear search between $a$ and $b$. (If our target is larger than the largest element we find, then we search among the last few elements.)

Ideally, if we have $n$ elements in the list, then we look at every $\lfloor\sqrt{n}\rfloor$th element. For example, the list below has $12$ elements, so we look at every $\lfloor\sqrt{12}\rfloor=3$rd element. If we want to find $18$, we proceed as follows:

<div class="ex">
<div class="ex-header">
Example: Jump search
</div>
<div class="ex-content">
<div class="row" style="text-align:center">
    <div class="col-sm-1"><span class="element no">3</span></div>
    <div class="col-sm-1"><span class="element">4</span></div>
    <div class="col-sm-1"><span class="element">7</span></div>
    <div class="col-sm-1"><span class="element no">10</span></div>
    <div class="col-sm-1"><span class="element">12</span></div>
    <div class="col-sm-1"><span class="element">14</span></div>
    <div class="col-sm-1"><span class="element no">15</span></div>
    <div class="col-sm-1"><span class="element no">16</span></div>
    <div class="col-sm-1"><span class="element yes">18</span></div>
    <div class="col-sm-1"><span class="element no">21</span></div>
    <div class="col-sm-1"><span class="element">23</span></div>
    <div class="col-sm-1"><span class="element">24</span></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1">Larger...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Larger...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Larger...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Smaller...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Nope!</div>
    <div class="col-sm-1">Here!</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
</div>
</div>
</div>

Here's a code implementation of jump search:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-8" class="python-code">
import math
lst = [3, 4, 7, 10, 12, 14, 15, 16, 18, 21, 23, 24]
to_find = 18
index = None   # we'll fill this up with the index of to_find... if we find it
length = len(lst)
# jump search ---------------------------------------------------------
curr = 0                               # current index to look at
prev = None                            # lower bound; we will assign this once we find an upper bound
jump = math.floor(math.sqrt(length))   # increment
# find bounds
while curr < length:
    if lst[curr] == to_find:
        index = curr
        break
    if lst[curr] > to_find:
        if curr == 0:
            break
        else:
            prev = curr - jump
            break
    if lst[curr] < to_find:
        curr += jump
# do linear search within bounds
if not (prev is None):
    for i in range(prev+1, curr):
        if lst[i] == to_find:
           index = i
           break
# printing ------------------------------------------------------------
if index is None:
    print("Not found :(")
else:
    print("Found! :) It's at index " + str(index))</textarea><br /> 
<button type="button" onclick="runit('code-8')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

Since we look at every $\lfloor\sqrt{n}\rfloor$th element, the time complexity of jump search is $O(\sqrt{n})$.

### Binary search

There is a solution for sorted arrays that checks even fewer elements (well... for longer inputs)! This is called **binary search**, and goes as follows:
1. Bound the set of elements to check to be from index $a$ to index $b$.
2. Repeat until found:
    1. Check the middle element (suppose this has index $i$; if not exact, this can be rounded down).
    2. If the target is lower, set the upper bound to be index $i$.
    3. If the target is higher, set the lower bound to be index $i$.

For example, if we were to look for $21$ in our previous array, the binary search would look like this:
<div class="ex">
<div class="ex-header">
Example: Binary search
</div>
<div class="ex-content">
<div class="row" style="text-align:center">
    <div class="col-sm-1"><span class="element">3</span></div>
    <div class="col-sm-1"><span class="element">4</span></div>
    <div class="col-sm-1"><span class="element">7</span></div>
    <div class="col-sm-1"><span class="element">10</span></div>
    <div class="col-sm-1"><span class="element">12</span></div>
    <div class="col-sm-1"><span class="element no">14</span></div>
    <div class="col-sm-1"><span class="element">15</span></div>
    <div class="col-sm-1"><span class="element">16</span></div>
    <div class="col-sm-1"><span class="element no">18</span></div>
    <div class="col-sm-1"><span class="element yes">21</span></div>
    <div class="col-sm-1"><span class="element no">23</span></div>
    <div class="col-sm-1"><span class="element">24</span></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Larger...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Larger...</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Smaller...</div>
    <div class="col-sm-1"></div>
</div>
<div class="row" style="text-align:center">
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1">Here!</div>
    <div class="col-sm-1"></div>
    <div class="col-sm-1"></div>
</div>
</div>
</div>

Here's an implementation of binary search:

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-9" rows="13" class="python-code">
import math
lst = [3, 4, 7, 10, 12, 14, 15, 16, 18, 21, 23, 24]
to_find = 21
index = None   # we'll fill this up with the index of to_find... if we find it
# binary search -------------------------------------------------------
lower_bound = 0
upper_bound = len(lst)
while index is None:
    if lower_bound == upper_bound != to_find:
        # we failed if the bounds are equal and are not the value we want
        break
    to_check = math.floor((lower_bound + upper_bound) / 2)   # get the middle element
    if to_find == lst[to_check]:
        index = to_check
        break
    if to_find < lst[to_check]:
        upper_bound = to_check
    if to_find > lst[to_check]:
        lower_bound = to_check
# printing ------------------------------------------------------------
if index is None:
    print("Not found :(")
else:
    print("Found! :) It's at index " + str(index))</textarea><br /> 
<button type="button" onclick="runit('code-9')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

Since we halve the list every time, the time complexity of binary search is $O(\log n)$.