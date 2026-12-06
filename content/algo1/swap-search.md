+++
title="Swapping and Searching"
weight=2
[extra]
author="Kaiser Chan"
+++

## Swapping

Suppose we have two variables, `a` and `b`, which each contain a certain value, and we want to swap those values between the two variables. For example, if `a` contains `4` and `b` contains `5`, how do we make `a` equal to `5` and `b` equal to `4`?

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
<textarea id="code-6" rows="6" class="python-code">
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
<textarea id="code-6" rows="6" class="python-code">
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