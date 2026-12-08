+++
title="Linked Lists"
weight=1
[extra]
author="Madie Avante"
+++
<h1><strong>Linked Lists</strong></h1> 
<p style = "text-align:left-align"> A \_\_linear data structure\_\_ arranged in a \_\_non-adjacent\_\_ fashion, unlike arrays </p>  
<p style = "text-align:left-align"> Contains a \<em>\</em>head\<em>\</em> (start) and is followed by \<em>\</em>nodes\<em>\</em> that each contain data and a pointer to the next node </p>  
<p style = "text-align:left-align"> Pros: quicker \_\_insertion and deletion\_\_, \_\_dynamic\_\_ </p>  
<p style = "text-align:left-align"> Cons: cannot access by index, must traverse from the start </p>

<h3>Node</h3>  
<p style = "text-align:left-align"> Data: actual \<em>\</em>value\<em>\</em> stored inside the node </p>  
<p style = "text-align:left-align"> Pointer: \<em>\</em>reference\<em>\</em> to the next node in the linked list </p>

<h3>Head</h3>  
<p style = "text-align:left-align"> Points to the first node </p>  
<p style = "text-align:left-align"> head.next is the second node </p>

<h3>Tail</h3>  
<p style = "text-align:left-align"> NOT REQUIRED </p>  
<p style = "text-align:left-align"> Final node </p>  
<p style = "text-align:left-align"> Makes inserting at the end O(1) </p>  
<p style = "text-align:left-align"> tail.next is Null </p>

<h1><strong>Types of Linked Lists</strong></h1> 
<h3>Singly Linked Lists</h3>  
<p style = "text-align:left-align"> Each node points to the next node in a single direction </p>  
<p style = "text-align:left-align"> Most basic linked list </p>

<h3>Doubly Linked Lists</h3>  
<p style = "text-align:left-align"> Each node points to the next and previous nodes </p>  
<p style = "text-align:left-align"> Can go in both directions \-\> not forced to keep moving forward </p>

<h3>Circular Linked Lists</h3>  
<p style = "text-align:left-align"> Tail goes back to the head </p>  
<p style = "text-align:left-align"> Never encounters null </p>

<h3>Circular Doubly Linked Lists</h3>  
<p style = "text-align:left-align"> Each node points to the next and previous nodes </p>  
<p style = "text-align:left-align"> Tail goes back to the head </p>

<strong><h1>Singly Linked List Creation</h1></strong>  
<p><form> <label class="python-label">PYTHON CODE</label><textarea id="code-0" class="python-code"># constructor to initialize a new node with data  
class Node:  
    def __init__(self, new_data):  
        self.data = new_data  
        self.next = None

# Create the first node (head of the list)  
head = Node(10)

# Link the second node  
head.next = Node(20)

# Link the third node  
head.next.next = Node(30)

# Link the fourth node  
head.next.next.next = Node(40)

# printing linked list  
temp = head  
while temp is not None:  
    print(temp.data, end=" ")  
    temp = temp.next

#output: 10 20 30 40</textarea><br /> <button type="button" onclick="runit('code-0')" class="btn btn-success">Run</button> </form> </p>

<em></em><h1>Logic Flow of Simple Operations</h1><strong>  
<h3>Inserting at the head of a singly linked list</h3>  
<p style = "text-align:left-align"> 1\. Create \<em>\</em>newNode\<em>\</em> with data \= somedata and next \= NULL </p>  
<p style = "text-align:left-align"> 2\. If \<em>head\</em> \== NULL, \<em>head\</em> \= \<em>\</em>newNode\<em>\</em>; else… </p>  
<p style = "text-align:left-align"> 3\. \<em>\</em>newNode\<em>\</em> \-\> \_\_next\_\_ \= \<em>head\</em> </p>  
<p style = "text-align:left-align"> 4\. \<em>head\</em> \= \<em>\</em>newNode\<em>\</em> </p>

<h3>Deleting at the tail of a singly linked list</h3>  
<p style = "text-align:left-align"> 1\. If \<em>head\</em> \== NULL, there is nothing to delete; else… </p>  
<p style = "text-align:left-align"> 2\. If \<em>head\</em> \-\> \_\_next\_\_ \= NULL, \<em>head\</em> \= NULL; else… </p>  
<p style = "text-align:left-align"> 3\. Create \<em>\</em>tempPointer\<em>\</em> \= \<em>head\</em> </p>  
<p style = "text-align:left-align"> 4\. Traverse list with \<em>\</em>tempPointer\<em>\</em> \= \<em>\</em>tempPointer\<em>\</em> \-\> \_\_next\_\_ until \<em>\</em>tempPointer\<em>\</em> \-\> \_\_next\_\_ \-\> \_\_next\_\_ \= NULL </p>  
<p style = "text-align:left-align"> 5\. \<em>\</em>tempPointer\<em>\</em> \-\> \_\_next\_\_ \= NULL </p>

</strong><h1>References</h1><strong>  
<p class = "source" >" GeeksforGeeks. (2026, August 12). <em>Linked List data structure</em>. GeeksforGeeks. [https\://www\.geeksforgeeks.org/dsa/linked-list-data-structure/](https://www.geeksforgeeks.org/dsa/linked-list-data-structure/) </p>  
<p class = "source" >" Kumar, S. (2021, October 17). <em>Linked List Operations — Insertions and Deletions</em>. Medium. [https\://medium.com/@ksaurav0211/linked-list-operations-insertions-and-deletions-d42788946132](https://medium.com/@ksaurav0211/linked-list-operations-insertions-and-deletions-d42788946132) </p>
