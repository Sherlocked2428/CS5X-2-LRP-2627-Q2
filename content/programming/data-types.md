+++
title="Data Types and Expressions"
weight=4
[extra]
author="Ceph Sangalang"
+++

<h2>Data Types</h2>
<!--------------------------------Elementary data types-------------------------------->
<h3>Characters (<code>char</code>) and Strings (<code>str</code>)</h3>
<p>Strings are sequences of characters that can be used to 
    represent text. To make string literals, you can enclose
        a character sequence in either single quotes (<code>''</code>) or 
        double quotes (<code>""</code>). Individual character literals can be 
        made by enclosing a single character in single quotes (<code>''</code>).
</p>

<p>
    Escape Sequences are like inline commands that allow characters 
    to ‘escape’ their original meaning and perform new functions. An 
    example for this is <code>'\n'</code>, which is commonly used when you want to 
    start a new line in your string.
</p>

<h3>Integers (<code>int</code>)</h3>
<p>Integers are, well, integers. They 
    are data with infinite precision, 
    can either be positive or negative,
        but do not have decimal places. 
        E.g. 1, -2, 3
</p>

<h3>Floating-Point Numbers (<code>float</code>)</h3>
<p>Contrary to ints, float values can have decimal places. 
    Like ints, they can also have positive or negative values. 
    E.g. 1.0, -2.0, 3.0
</p>

<h3>Boolean (<code>bool</code>)</h3>
<p>Boolean values can either be <code>True</code> or <code>False</code>. Also, it is 
    actually a type of ints, where <code>False</code> is also representative 
    of the int value <code>0</code>, whilst <code>True</code> represents the int value 
    <code>1</code>. Later, we will also see that when a comparison expression
        is evaluated, the compiler outputs either <code>True</code> or <code>False</code>.
</p>

<!--------------------------------Collections-------------------------------->
<h3>Lists</h3>
<p>
    Lists are collections of data that are ordered, changeable, and allow duplicate values. Its elements can be referenced in the form ‘listName[index]’, where listName is the name of your list, and index is the element’s index. The indices for lists, (and for most other collections) start at 0 for the first element starting from the right, with the last element having an index one less than the list’s length (n-1).
</p>

<h3>Tuples</h3>
<p>
    Tuples are collections of data ordered and allow duplicate values. Unlike lists, a tuple’s elements are unchangeable; they cannot be modified, added to, or removed.
</p>
<h3>Sets</h3>
<p>
    Sets are collections of data unordered, unchangeable, and don’t allow duplicate values. They are similar to the sets we see in math
</p>
<h3>Dictionaries (dicts)</h3>
<p>
    Dictionaries are collections of data that are stored in key:value pairs. They are unordered, changeable, and allow duplicate values BUT not duplicate keys.
</p>
<h3>Range (<code>range()</code>)</h3>
<p>
    Range is a special kind of data type that represents an unchanging sequence of numbers. They can be instantiated similar to a function: range(start, stop, step). ‘start’ represents the first value of the sequence and from which the following numbers will be generated. ‘Step’ represents the value you iteratively add to the current value – starting from the ‘start’ value – to get the next number, which stops when the value is exactly on or beyond the ‘stop’ value. Additionally, range can also be instantiated with only the ‘start’ and ‘stop’ values, with the step being set to a default value of 1.
</p>

<!--------------------------------Operators-------------------------------->
<h2>Operators</h2>

<h3>Arithmetic Operators (<code>+ - * / // %</code>)</h3>
<p>The arithmetic operators are: <code>+ - * / // %</code>, which represent 
    addition, subtraction, multiplication, division, and modulo 
    separately.
</p>


<h3>Comparison Operators (<code>== != < > <= >=</code>)</h3>
<p>The comparison operators are used to compare two values, and 
    outputs either <code>True</code> or <code>False</code>. The comparison operators are: 
    <code>== != < > <= >=</code>, representing ‘is equal to’, ‘is not equal 
    to’, ‘is less than’, ‘is greater than’, ‘is less than or equal 
    to’, and ‘is greater than or equal to’, respectively. 
</p>


<h3>Logical Operators (<code>and</code>, <code>or</code>, <code>not</code>)</h3>
<p>The logical operators compare boolean values and output another 
    boolean value. The logical operators are: <code>and</code>, <code>or</code>, <code>not</code>. <code>and</code> will 
    output <code>True</code> if both values are <code>True</code>, and <code>False</code> if otherwise. <code>or</code> 
    will output <code>True</code> if at least one value is <code>True</code>, and <code>False</code> if 
    both are <code>False</code>. <code>not</code> negates the boolean; it outputs <code>True</code> if the 
    boolean is <code>False</code>, and vice versa.
</p>

<h3>Identity Operators (<code>is</code>, <code>is not</code>)</h3>
<p>Identity operators check if two values point to the same object in 
    memory. is outputs <code>True</code> if they are the same, <code>False</code> if not. is not 
    simply the negation of is.
</p>

<h3>Membership Operators (<code>in</code>, <code>not in</code>)</h3>
<p>Membership Operators check if a value or collection of values can be 
    found within another collection of values. in outputs <code>True</code> if the 
    value to its left is found in the value to its right, and <code>False</code> if 
    otherwise. not in is simply a negation of in.
</p>