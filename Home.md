# Cracking The Coding Interview

These are my solutions to the Cracking the Coding Interview 6th edition by Gayle Laakmann McDowell.  The solutions are in C# and there are test cases provided as well.  There are also a few other misc questions that I found/answered along the way that aren't in the book.

## Chapter List

### Data Structures
[Chapter 1](#chapter-1---arrays-and-strings): Arrays and Strings

[Chapter 2](#chapter-2---linked-lists): Linked Lists

[Chapter 3](#chapter-3---stacks-and-queues): Stacks and Queues

Chapter 4: Trees and Graphs

### Concepts and Algorithms
Chapter 5: Bit Manipulation

Chapter 6: Math and Logic Puzzles

Chapter 7: Object-Oriented Design

Chapter 8: Recursion and Dynamic Programming

Chapter 9: System Design and Scalability

Chapter 10: Sorting and Searching

Chapter 11: Testing

### Knowledge Based
Chapter 12: C and C++

Chapter 13: Java

Chapter 14: Databases

Chapter 15: Threads and Locks

### Additional Review Problems
Chapter 16: Moderate

Chapter 17: Hard

### Chapter 3 - Stacks and Queues

3.1 **Three in One:** Describe how you could use a single array to implement three stacks.

3.2 **Stack Min:** How would you design a stack which, in addition to push and pop, has a function min which returns the minimum element?  Push, pop, and min should all operate in O(1) time.

3.3 **Stack of Plates:** Imagine a (literal) stack of plates.  If the stack gets too high, it might topple.  Therefore, in real life, we would likely start a new stack when the previous stack exceeds some threshold.  Implement a data structure SetOfStacks that mimics this.  SetOfStacks should be composed of several stacks and should create a new stack once the previous one exceeds capacity.  SetOfStacks.push() and SetOfStacks.pop() should behave identically to a single stack (that is, pop() should return the same values as it would if there were just a single stack).

FOLLOW UP

Implement a function popAt(int index) which performans a pop operation on a specific sub-stack.

3.4 **Queue via Stacks:** Implement a MyQueue class which implements a queue using two stacks.

3.5 **Sort Stack:** Write a program to sort a stack such that the smallest items are on the top.  You can use an additional temporary stack, but you may not copy the elements into any other data structure (such as an array).  The stack supports the following operations: push, pop, peek, and isEmpty.

3.6 **Animal Shelter:** An animal shelter, which holds only dogs and cats, operates on a strictly "first in, first out" basis.  People must adopt either the "oldest" (based on arrival time) of all animals at the shelter, or they can select whether they would prefer a dog or a cat (and will receive the oldest animal of that type).  They cannot select which specific animal they would like.  Create the data structures to maintain this system and implement operations such as enqueue, dequeueAny, dequeueDog, and dequeueCat.  You may use the built-in LinkedList data structure.