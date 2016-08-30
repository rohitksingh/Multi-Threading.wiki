# Working with Threads in JAVA
## Overview
### What is a Thread?      
"Definition" of Thread is that it is an independent path of execution within a program.Wait what?     
A program is nothing but a group of instructions.
eg. 
  
    somecode {
        line 1....
        line 2....
        line 3....
    }
Code runs sequentially one by one,first the line 1 executes.After finishing line 1 only line 2 can be executed.Pretty straightforward.     
But think of a situation when a code comes after a networking code(which might take few minutes eg downloading a file from internet).It is possible that the code which comes after the networking code has nothing to do with networking so why does it have to wait for the piece of code which is independent of it?That is where we need Threads. So the rule is simple Put networking code in the thread (in this case) Now both code will run side by side.This is what we mean when we say **"A thread is an independent path of execution within a program."**
### When go for threads?
When you want multiple tasks to run at the same time you should go with threads.Create a thread,put all your code inside a thread which you want to run **concurrently**,start the thread and you are done.
### How to create a Thread in JAVA?
There are 2 ways we can create a thread in java       
* Extending to Thread class 
* Implementing Runnable interface
 
In both approach you need to **override** run() method.
Before extending or implementing,the class is simple sequential code But when you add **extends Thread** or **implements Runnable** your class is now eligble to execute code concurrently.		
**KEY NOTE:** run() method is the place where you will be putting all your concurrent code.    
### 1)Extending Thread class   
syntax: 
```   
YourClass extends Thread{    
             
	@Override
	public void run()
	{
		//put all your code inside here which will be running parallel to other threads
	}      

}  
```        
### 2)Implementing Runnable interface     
syntax:     
```   
YourClass implements Runnable{
	
	@Override
	public void run()
	{
		//put all your code inside here which will be running parallel to other threads
	}
	
}
```   


  


