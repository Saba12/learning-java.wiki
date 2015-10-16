Welcome to the learning-java wiki!



Roll no:12
 What Is an Interface?
 Interface looks like class but it is not a class. An interface can have methods and variables just like the class but the methods declared in interface are by default abstract (only method signature, no body). Also, the variables declared in an interface are public, static & final by default.
\ What is the use of interfaces?
 As stated above they are used for abstraction. Since methods in interfaces does not have body, they have to be implemented by the class before you can access them. The class that implements interface must implement all the methods of that interface. Also, java programming language does not support multiple inheritance, using interfaces we can achieve this as a class can implement more than one interfaces, however it cannot extend more than one classes.
 Declaration:
 Interfaces are declared by specifying a keyword “interface”. E.g.:

 Interface MyInterface{ /* All methods are public abstract by default note down that these methods are not having body */
 Public void method1(); Public void method2();
 } *
What is abstract?**
 A class that is declared with abstract keyword, is known as abstract class in java. It can have abstract and non-abstract methods (method with body). An abstract class is a class that can't be instantiated. It's only purpose is for other classes to extend. Abstract methods are methods in the abstract class (have to be declared abstract) which means the extending concrete class must override them as they have no body.Following is the example of abstract class:
 Abstract class A{
} Abstract Method: Abstract void printstatus();
 Example: abstract class Bike{ abstract void run(); } class Honda4 extends Bike{ void run(); { System.out.println(“running safely”);} 
public static void main(string args[]){
 Bike obj=new Honda4();
 Obj.run();}}
 <------------------------------------------------------------------->
