+++
title="Recursion"
weight=1
[extra]
author="Kaiser Chan"
+++

<h2>Introduction: Terms in a sequence</h2>
<p>Consider the following problem.</p>
<div class="ex">
<div class="ex-header">Example 1</div>
<div class="ex-content" style="text-align: left;">
    <p>Let $a_n$ denote the $n$th term of a sequence for any nonnegative integer $n$. We define this sequence so that $a_0=1$ and $a_n=2a_{n-1}+n$ when $n$ is an integer greater than $0$.</p>
    <p>Write a program that outputs the value of $a_n$ when given the value of $n$.</p>
</div>
</div>

<p>To make things easier to understand, let's make a function <code>seq</code> that, when given a nonnegative integer $n$, returns the value of $a_n$. The easiest thing we can do is to first make it output the value of $a_0$: if <code>n == 0</code>, then <code>seq(n) = 1</code>.</p>

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-1" rows="6" class="python-code">
def seq(n):
    if n == 0:
        return 1

# testing the function
print(seq(0))</textarea><br /> 
<button type="button" onclick="runit('code-1')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

<p>Now, if <code>n > 0</code>, then the value of <code>seq(n)</code> is <code>2 * seq(n-1) + n</code> from the given formula for $a_n$. Let's put this in our code, and test a few values:</p>

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-2" class="python-code">
def seq(n):
    if n == 0:
        return 1
    if n > 0:
        return 2 * seq(n-1) + n

# testing the function
print(seq(0))
print(seq(4))
print(seq(-4))
print(seq("hello"))</textarea><br /> 
<button type="button" onclick="runit('code-2')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

<p>Okay, great; it computes $a_4=42$ correctly. However, notice that if we pass values into <code>seq</code> that are not nonnegative integers, we don't get the output we want (<code>None</code> for <code>seq(-4)</code> and a <code>TypeError</code> for <code>seq("hello")</code>). To fix this, we must add exception handling so that we get a custom <code>ValueError</code> for anything that is not a nonnegative integer:</p>

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-3" class="python-code">
def seq(n):
    if type(n) != int:
        raise TypeError("Invalid value; must be a nonnegative integer")
    if n < 0:
        raise ValueError("Invalid value; must be a nonnegative integer")
    if n == 0:
        return 1
    if n > 0:
        return 2 * seq(n-1) + n

# testing the function
print(seq(0))
print(seq(4))
print(seq(-4))
print(seq("hello"))</textarea><br /> 
<button type="button" onclick="runit('code-3')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

<h2>Parts of a recursion</h2>

<p>A <b>recursion</b> is a function that is defined in terms of itself, i.e., it calls itself at some time in its execution. For instance, in the previous example, the <code>seq</code> function calls itself when extracting the previous term. A recursion has four parts:
<ul>
    <li>the <b>base case/s</b>, the condition/s where the function <i>does not</i> call itself (and thus stops the function from going in an infinite loop);</li>
    <li>the <b>base definition</b>, the value of the function (which must not call itself) at the base case/s;</li>
    <li>the <b>recursive case/s</b>, the condition/s where the function calls itself; and</li>
    <li>the <b>recursive definition</b>, the value of the function (which must call itself) at the recursive case/s.</li>
</ul></p>

<p>So, for our sequence, we can define it by writing it as a piecewise-defined function, then determining the parts from there. (We use this notation because it is visually easier to understand.) In our definition below, the base case is colored $\textcolor{red}{\text{red}}$, the base definition is colored $\textcolor{orange}{\text{orange}}$, the recursive case is colored $\textcolor{lightgreen}{\text{green}}$, and the recursive definition is colored $\textcolor{lightblue}{\text{blue}}$.

\\[a_n=\begin{cases}\textcolor{orange}{1}&\textcolor{red}{\text{if $n=0$}}\\\\ \textcolor{lightblue}{2a_{n-1}+n}&\textcolor{lightgreen}{\text{if $n>0$ and $n$ is an integer}}\end{cases}.\\]
</p>

<p>Let's look at a different example, this time without the function being explicitly defined.</p>

<div class="ex">
<div class="ex-header">Example 2</div>
<div class="ex-content" style="text-align: left;">
    <p>Identify the parts of the recursion used to generate the box sizes in this meme, taken from Mayo (2024):</p>
    <p><center><img src="/images/recursion-meme.png" width="400"></center></p>
</div>
</div>
    
<p>Let's number the boxes according to size, with the largest being the $0$th box, the second largest being the $1$st box, and so on, and let $s(n)$ be the size of the $n$th box. Suppose the $0$th box has size $S$. Then, our base case is $n=0$, and our base definition is $s(n)=S$.</p>

<p>Now, since the size of each box is a constant multiplied to the size of the previous box, we have that $s(n)=c\cdot s(n-1)$ for some constant $c$ when $n$ is a integer greater than zero. So, our recursive case is $n>0$ and $n$ is an integer, and our recursive definition is $s(n)=c\cdot s(n-1)$.</p>

<h2>Memoization</h2>

<p>Okay, recursion is a great method of doing things, but it has some flaws as it is right now. Consider the following code:</p>

<div class="ex">
<div class="ex-header">Example 3</div>
<div class="ex-content" style="text-align: left;">
    <p>Define the sequence $b$ such that $b_0=0$, $b_1=1$, and for any integer $n$ greater than 1, we have $b_n=b_{n-2}+nb_{n-1}$. Then, the function <code>seqTwo</code> below returns the value of $b_n$ given a value of $n$.</p>

    <!--START CODE--------------------------------------------------------->
    <p>
    <form> 
    <label class="python-label">PYTHON CODE</label>
<textarea id="code-4" class="python-code">
def seqTwo(n):
    if type(n) != int:
        raise TypeError("Invalid value; must be a nonnegative integer")
    if n < 0:
        raise ValueError("Invalid value; must be a nonnegative integer")
    if n == 0:
        return 0
    if n == 1:
        return 1
    else:
        return seqTwo(n-2) + seqTwo(n-1) * n

# testing the function
print(seqTwo(100))</textarea><br /> 
            <button type="button" onclick="runit('code-4')" class="btn btn-success">Run</button> 
            </form>
            </p>
            <!--END CODE----------------------------------------------------------->
        </div>
        </div>

<p>Notice how the program ends up running for a very long time (and, in our web interpreter, does not finish due to the program running for more than 10 seconds). This is because many instances <code>seqTwo(m)</code> are called throughout the process even though their values have already been computed. For example:</p>
<blockquote>
    <p>Suppose we call <code>seqTwo(100)</code>. This, in turn, calls <code>seqTwo(99)</code> and <code>seqTwo(98)</code>. These two calls then result in computing <code>seqTwo(98)</code> and <code>seqTwo(97)</code>, and <code>seqTwo(97)</code> and <code>seqTwo(96)</code>, respectively, and so on.</p>
</blockquote>
<p>So, as a result, the number of times we call <code>seqTwo</code> grows exponentially, and thus we call it way more than 100 times. To fix this, we need to find a way to compute each term only once throughout the entire program.</p>

<p>One solution is to store all previously computed data; here, we will do so using a dictionary where the keys are the values of $n$ and the values are the return values of <code>seqTwo(n)</code>. Then, if $n$ is not already a key in the dictionary, we use the recursive definition to compute the value and store it in the dictionary. Then, we return the corresponding value in the dictionary. This process is called <b>memoization</b>. Notice how the program doesn't time out anymore when we use this solution:</p>

<!--START CODE--------------------------------------------------------->
<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-5" class="python-code">
data = {0: 0, 1: 1}

def seqTwo(n):
    if type(n) != int:
        raise TypeError("Invalid value; must be a nonnegative integer")
    if n < 0:
        raise ValueError("Invalid value; must be a nonnegative integer")
    if not (n in data):
        data[n] = seqTwo(n-2) + seqTwo(n-1) * n
    return data[n]

# testing the function
print(seqTwo(100))</textarea><br /> 
        <button type="button" onclick="runit('code-5')" class="btn btn-success">Run</button> 
</form>
</p>
<!--END CODE----------------------------------------------------------->

<h2>Call stacks</h2>

<p>Now, recursion (and even memoization, as it is a type of recursion) has another flaw. Try running this program, which contains our <code>seq</code> function from earlier:</p>

<p>
<form> 
<label class="python-label">PYTHON CODE</label>
<textarea id="code-6" class="python-code">
def seq(n):
    if type(n) != int:
        raise TypeError("Invalid value; must be a nonnegative integer")
    if n < 0:
        raise ValueError("Invalid value; must be a nonnegative integer")
    if n == 0:
        return 1
    if n > 0:
        return 2 * seq(n-1) + n

# testing the function
print(seq(9999))</textarea><br /> 
        <button type="button" onclick="runit('code-6')" class="btn btn-success">Run</button> 
        </form>
        </p>

<p>We end up getting a <code>RecursionError</code> that says <code>Maximum call stack size exceeded</code>. Why is that? Well, whenever our function calls itself, it adds another layer to what is called the <b>call stack</b>, which contains the function calls that are in progress, so that the currently running function can use it. However, the number of layers has a limit, so once this limit is reached, a <b>stack overflow</b> occurs, and the recursion cannot be completed. This means that we cannot use our <code>seq</code> function to calculate very large terms (our web interpreter breaks down starting with <code>seq(8193)</code>). Ultimately, this depends on the capacity of the call stack, which may vary, so it is important to take this into consideration when writing recursion programs.</p>

<h2>Reference</h2>
<p id="ref-mayo">Mayo, P. (2024). <i>What is recursion? An introduction and technical discussion</i>. Launch School Community. <a href="https://medium.com/launch-school/what-is-recursion-an-introduction-and-technical-discussion-3c81547d03f0">https://medium.com/launch-school/what-is-recursion-an-introduction-and-technical-discussion-3c81547d03f0</a></p>