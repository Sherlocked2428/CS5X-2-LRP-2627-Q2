+++
title="Stacks and Queues"
weight=1
[extra]
author="Byron Bautista"
+++
<h1>Stacks, Queues, and How to Use Them</h1>  
<h3>Written by: Byron Mikhail O. Bautista</h3>

<h1>Stacks</h1>

<ul>
 <li><h2> <p style = "text-align:left-align"> Last In, First Out (**LIFO**) </h2>: <em>Last</em> element inserted into stack is the <em>first</em> to be removed. </p>  </li>
 <li><h2> <p style = "text-align:left-align"> Methods </p> </h2>  </li>
 <li>  <h3> <p style = "text-align:left-align"> push()</h3>: adds a new element into stack on top </p>  </li>
 <li>  <h3> <p style = "text-align:left-align"> pop()</h3>: removes top element from stack </p>  </li>
 <li>  <h3> <p style = "text-align:left-align"> peek()</h3>: views the top element of a stack </p>  </li>
 <li>  <h3> <p style = "text-align:left-align"> isEmpty()</h3>: reviews if a stack is empty </p>  </li>
 <li>  <h3> <p style = "text-align:left-align"> size()</h3>: gets the number of elements in a stack </p>  </li>
 <li>  <h3> <p style = "text-align:left-align"> search(\_)</h3>: searches for a specific element </p></li>
</ul>
<h1>Queues</h1>

<ul>
 <li><h2> <p style = "text-align:left-align"> First In, First Out (**FIFO**) </h2>: <em>First</em> element inserted into queue is <em>first</em> to be removed </p>  </li>
 <li><h2> <p style = "text-align:left-align"> Methods </p> </h2>  </li>
   <li><h3> <p style = "text-align:left-align"> enqueue()</h3>: Adds a new element to queue’s end </p>  </li>
   <li><h3> <p style = "text-align:left-align"> dequeue()</h3>: Removes *front/first* element from queue </p>  </li>
   <li><h3> <p style = "text-align:left-align"> front()</h3>: Views the *first* element in a queue </p>  </li>
   <li><h3> <p style = "text-align:left-align"> rear()</h3>: Views the *last* element in a queue </p>  </li>
   <li><h3> <p style = "text-align:left-align"> isEmpty()</h3>: reviews if a stack is empty </p>  </li>
   <li><h3> <p style = "text-align:left-align"> size()</h3>: gets the number of elements in a stack </p>  </li>
   <li><h3> <p style = "text-align:left-align"> search(\_)</h3>: searches for a specific element </p></li>
</ul>

<h1><strong>Differences</strong></h1>

<table>
  <thead>
    <tr>
      <th>Stack</th>
      <th>Queue</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><h3>LIFO</h3> (Last In, First Out)</td>
      <td><h3>FIFO</h3> (First In, First Out)</td>
    </tr>
    <tr>
      <td>To insert elements: <h3>push()</h3></td>
      <td>To insert elements: <h3>enqueue()</h3></td>
    </tr>
    <tr>
      <td>To remove elements: <h3>pop()</h3></td>
      <td>To remove elements: <h3>dequeue()</h3></td>
    </tr>
    <tr>
      <td>Remove from <h3>top</h3> of list</td>
      <td>Remove from <h3>front</h3> of list</td>
    </tr>
  </tbody>
</table>



<h1> <p style = "text-align:left-align"> Code </p> </h1>

<h2> Stacks </h2>  
<p style = "text-align:left-align"> Stacks and queues further differ by the way you can use the aforementioned methods in making an algorithm. For example, creating a stack of the four most-watched animated films on Letterboxd would be written like </p>  
<p style = "text-align:center"> push(“Grave of the Fireflies”) </p>  
<p style = "text-align:center"> push(“Spirited Away”) </p>  
<p style = "text-align:center"> push(“Spider-Man: Across the Spider-Verse”) </p>  
<p style = "text-align:center"> push(“Princess Mononoke”) </p>  
<p style = "text-align:left-align"> This stack would return as \[Grave of the Fireflies, Spirited Away, Spider-Man: Across the Spider-Verse, Princess Mononoke\] . If we wanted to remove an element from the stack using the pop operation, it would look like this: </p>  
<p style = "text-align:center"> pop() </p>  
<p style = "text-align:left-align"> With stacks following a last in, first out order, the most recently added element, Princess Mononoke, would get removed, and so on, and so forth. </p>  
<p style = "text-align:left-align"> The peek operator allows you to view the most recently added element in the stack without removing it. Therefore, if you used: </p>  
<p style = "text-align:center"> peek() </p>  
<p style = "text-align:left-align"> This would return as “Princess Mononoke”. </p>  
<p style = "text-align:left-align"> Moving onto the next operator, isEmpty(), it returns only a boolean value of either true or false. It checks the whether a stack contains <h3>any</h3> elements, and so when written like: </p>  
<p style = "text-align:center"> isEmpty() </p>  
<p style = "text-align:left-align"> It would return a false value as this stack contains the four animated films. </p>  
<p style = "text-align:left-align"> The penultimate method, size(), determines the total number of elements in a stack. For example, with the current code we have, if we use it as: </p>  
<p style = "text-align:center"> size() </p>  
<p style = "text-align:left-align"> There would be a returned value of 4, that being the four animated films in the stack. </p>  
<p style = "text-align:left-align"> As the name suggests, the next operator, search(), <h3>searches</h3> for a specific element in a stack. If used like: </p>  
<p style = "text-align:center"> search(“Spirited Away”) </p>  
<p style = "text-align:left-align"> there would be a returned value of true, meaning that the element <em>Spirited Away</em> exists in the stack. </p>

<h2> Queues </h2>  
<p style = "text-align:left-align"> The commands for queues are very similar to stacks, however with queues following a first in, first out order, some operators work differently. This can be most seen in the dequeue command, however before we get to that we must first discuss the enqueue command. </p>  
<p style = "text-align:left-align"> Creating a queue of the highest-grossing films would be written as: </p>  
<p style = "text-align:center"> enqueue(“Avengers: Endgame”) </p>  
<p style = "text-align:center"> enqueue(“Avatar”) </p>  
<p style = "text-align:center"> enqueue(“Spider-Man: Brand New Day”) </p>  
<p style = "text-align:center"> enqueue(“Avatar: The Way of Water”) </p>  
<p style = "text-align:center"> enqueue(“Titanic”) </p>  
<p style = "text-align:left-align"> This would then return a queue of \[Avengers: Endgame, Avatar, Spider-Man: Brand New Day, Avatar: The Way of Water, Titanic\]. Now, we return to the dequeue command. </p>  
<p style = "text-align:left-align"> Like the stack’s <h3>push()</h3>, the dequeue command removes an element from the queue. However, it removes the <h3>first</h3> element added in the queue, <h3>not</h3> the most recently added element. So, when written without a specific element, or as: </p>  
<p style = "text-align:center"> dequeue() </p>  
<p style = "text-align:left-align"> The element of “Avengers: Endgame” would be <h3>removed</h3> from the queue. </p>  
<p style = "text-align:left-align"> Moving into the next command, front(), it shows the first element <h3>without</h3> removing it from the queue. Therefore, when used like: </p>  
<p style = "text-align:center"> front() </p>  
<p style = "text-align:left-align"> This would now return “Avatar” as the earliest element still in the queue. </p>  
<p style = "text-align:left-align"> However, the rear() command returns the latest added element without removing it from the queue. Therefore, when used like: </p>  
<p style = "text-align:center"> rear() </p>  
<p style = "text-align:left-align"> The returned element is “Titanic”. </p>  
<p style = "text-align:left-align"> The last three commands, isEmpty, size(), and search(), work the exact same way as their stack alternatives. isEmpty returns a boolean value checking whether the queue is empty, size() returns the number of current elements in a queue, and search() looks for whether a specific element is in a queue.

<h2>References</h2>  
<p class = "source" ></p> GeeksforGeeks. (2026, June 6). *Difference Between Stack and Queue Data Structures*. [https\://www\.geeksforgeeks.org/dsa/difference-between-stack-and-queue-data-structures/](https://www.geeksforgeeks.org/dsa/difference-between-stack-and-queue-data-structures/)