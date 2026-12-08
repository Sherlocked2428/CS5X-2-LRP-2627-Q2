+++
title="Asymptotic Analysis"
weight=2
[extra]
author="Maxene Tano"
+++
<h1>Introduction to Algorithms</h1>  
<h3> Algorithm vs. Program </h3>  
<p style = "text-align:left-align"> <em></em>Algorithm<em></em> - finite and language-independent sequence of step-by-step instructions to solve a problem </p>  
<p style = "text-align:left-align"> <em></em>Program<em></em> - implementation of an algorithm in a specific language, which has syntax, compilers, etc.

<h3> Characteristics of an Algorithm </h3>  
</p> <em></em>1. Input<em></em> - can have 0 or more inputs <p style = "text-align:left-align">  
</p> <em></em>2. Output<em></em> - must have <em>at least</em> one output <p style = "text-align:left-align">  
</p> <em></em>3. Finiteness<em></em> - must terminate in finite time for all valid inputs <p style = "text-align:left-align">  
</p> <em></em>4. Definiteness<em></em> - must contain clear and unambiguous instructions<p style = "text-align:left-align">  
</p> <em></em>5. Effectiveness<em></em> - must optimize to take less time and space to run <p style = "text-align:left-align">

</p> Analysis of algorithms is based on <em></em>time<em></em> and <em></em>memory space<em></em> consumption… but why? <p style = "text-align:left-align">  
</p> There can be a multitude of algorithms that can solve a problem. However, resources like time and memory space are limited, thus an efficient algorithm is preferred. Hence, analysis of algorithms is crucial. 

<h3> Evaluating Algorithms </h3>  
<p style = "text-align:left-align"> 1. <em></em>Prior<em></em><em>i</em> - Theoretical evaluation of an algorithm's time and space requirements before running it on a machine, independent of hardware, OS, or compiler </p>

<p style = "text-align:left-align"> 2. <em></em>Post<em></em><em>eriori</em> - Empirical measurement of actual execution time (wall-clock/CPU time) and memory usage after coding and running the algorithm on specific hardware and test datasets </p>

<h1>Introduction to Growth Rate</h1>  
<p style = "text-align:left-align"> Evaluating an algorithm on a single input size is not enough, because performance can shift significantly as input size scales. </p>
<table>
    <thead>
        <tr>
            <th>Complexity Class</th>
            <th>Name</th>
        </tr>
        
    </thead>
    <tr>
        <td>1</td>
        <td>Constant</td>
    </tr>
    <tr>
        <td>$log n$</td>
        <td>Logarithmic </td>
    </tr>
    <tr>
        <td>$n$</td>
        <td>Linear</td>
    </tr>
    <tr>
        <td>$n \log n$</td>
        <td>Linearithmic</td>
    </tr>
    <tr>
        <td>$n^2$</td>
        <td>Quadratic</td>
    </tr>
    <tr>
        <td>$2^n$</td>
        <td>Exponential</td>
    </tr>
    <tr>
        <td>$n!$</td>
        <td>Factorial</td>
    </tr>
</table>



<h1>(Tentative header cuz idrk what to classify these as (?)) Resource Metrics, Input Scenarios & Cost-Averaging Methods</h1>  
<h3> Time and Space Complexity </h3>  
<p style = "text-align:left-align"> <em></em>Time Complexity<em></em> - time it takes an algorithm’s operations (assignments, comparisons, arithmetic, array accesses, etc.) to run as a function of the length of the input $n$ </p>  
<p style = "text-align:left-align"> <em></em>Space Complexity<em></em> - memory required by the algorithm to solve given problem, which has a <em></em>fixed part<em></em>, which is independent of the input size, and a <em></em>variable part<em></em>, which is dependent on the input size </p>

<h3> Input Scenarios </h3>  
<p style = "text-align:left-align"> 1. Worst Case Analysis - <em></em>upper bound<em></em> on the running time of an algorithm; maximum steps across all inputs of size $n$. <em>most commonly used method</em> </p>  
<p style = "text-align:left-align"> 2. Best Case Analysis: <em></em>lower bound<em></em> on the running time of an algorithm; minimum steps across all inputs of size $n$; often an idealized case that rarely represents typical runs </p>   
<p style = "text-align:left-align"> 3. Average Case Analysis: expected steps across inputs of size $n$ weighted by a probability distribution over possible inputs </p>

<h3> Amortized Analysis </h3>  
<p style = "text-align:left-align"> focused on the average cost; useful for dynamic data structures  
</p> 1. Aggregate Method - total worst-case cost for $m$ operations ($T(m)$) and divides by $m$  
<p style = "text-align:left-align"> 2. Accounting Method - assigns an amortized cost to each operation; excess over actual cost is stored as credit on elements to pay for later expensive operations (keeping credit non-negative)  
</p> 3. Potential Method - potential $\Phi(D_i)$ of data structure state $D_i$, with amortized cost $\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1})$.

<h1>References</h1>  
<p class = "source" > GeeksforGeeks. (2026, January 29). Worst, average and best case analysis of algorithms. GeeksforGeeks. https://www.geeksforgeeks.org/dsa/worst-average-and-best-case-analysis-of-algorithms/ </p>  
<p class = "source" > GeeksforGeeks. (2026b, February 25). Introduction to amortized analysis. GeeksforGeeks. https://www.geeksforgeeks.org/dsa/introduction-to-amortized-analysis/ </p>  
<p class = "source" > GeeksforGeeks. (2025, July 31). Time and space complexity. GeeksforGeeks. https://www.geeksforgeeks.org/dsa/time-complexity-and-space-complexity/ </p>  
<p class = "source" > Neso Academy. (2025, October). Design and Analysis of Algorithms [Video]. Youtube. https://www.youtube.com/playlist?list=PLBlnK6fEyqRhoF3cPp0mgOZPuXeu84nAd </p>