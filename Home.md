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
### When should we use threads?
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
### Using join() method     
join() method waits for a thread to die.Its like you are a Hunter(thread) and you are out for hunting when you finish your job and JOIN the family back they do some work.     
eg.
```  
    System.out.println("Start");
    
       Thread t1=new Thread(new Yourclass);
       t1.start();
       t1.join();    /////wait until t1 finishes its job
	
    System.out.println("End");
```  
### Threads and shareable entites      
It is possible for multiple threads to access same entity,for eg multiple connectionThreads sharing a single messageQueue. Since the threads run concurrently there may be a chance of overriding one's data by another which may be a messed up situation.     
So we need some way to ensure that shareable entity is accessed only by one thread at a time.(CONCURRANCY).
### Synchronized block    
synchronized() block is a way to ensure concurrent access of shareable entity.   
**First,a small analogy**     
Suppose There are **two person P1,P2** (threads) a **Washbasin** (shareable entity) inside a washroom and there is **door** (lock).    
Now we want one person to use washbasin at a time.     
Approach is to lock the door by P1,when the door is locked P2 waits until p1 completes his work     
P1 unlocks the door     
then only p1 can use washbasin.   
syntax.
```
synchronized(this)
		{
		SHARED_ENTITY.....
		}
```
"this" provided the intrinsic lock associated with the class (Java developer designed Object class in such a way that each object can work as monitor).     
Above approach works fine when there is only one shared entity and multiple threads (1:N).   
### N shareable entities-M threads     
Now think of a situation when there are two washbasin inside a washroom and only one door.
If we are using the previous approach, only p1 can use one washbasin at a time while p2 will wait outside. It is wastage of resource as no one is using B2 (washbasin).        
A wiser approach would be to create a smaller rooms inside washroom and provide them one door per washbasin.
In this way P1 can access B1 and P2 can access B2 and vice-versa.     
Syntax.     
```
washbasin1
washbasin2

object lock1=new Object();
Object lock2=new Object();

synchronized(lock1)
{
     washbasin1
}

synchronized(lock2)
{
	washbasin2
}
```

 

