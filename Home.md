# Working with Threads in JAVA
## Overview
### 1) What is a Thread?      
"Definition" of Thread is that it is an independent path of execution within a program.Wait what?     
A program is nothing but a group of instructions.
eg. 
  
    somecode {
        line 1....
        line 2....
        line 3....
    }
Code runs sequentially one by one,first the line 1 executes.After finishing line 1 only line 2 can be executed.Pretty straightforward.     
But think of a situation when a code comes after a networking code(which might take few minutes eg downloading a file from internet).It is possible that the code which comes after the networking code has nothing to do with networking so why does it have to wait for the piece of code which is independent of it?That is where we need Threads. So the rule is simple Put networking code in the thread (in this case) Now both code will run side by side.This is what we mean 