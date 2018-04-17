Repository initially captures all concepts related to new features in Java

# Functional Interfaces
A functional interface specifies only one abstract method. Since functional interfaces specify only one abstract method, they are sometimes known as Single Abstract Method (SAM) types or interfaces.

However, it may have any number of default or static methods defined in it

It is a recommended practice to provide @FunctionalInterface to functional interfaces because the compiler can give better errors/warnings when you have this annotation.

Note: Functional interfaces can take generic parameters, as in the Comparator<T> and Callable<T> interfaces in the above examples.

<pre><code>@FunctionalInterface
    public interface IntConsumer {
      void accept(int value);
      default IntConsumer andThen(IntConsumer after) {
         Objects.requireNonNull(after);
         return (int t) -> { accept(t); after.accept(t); };
      }
   }
</code></pre>  

## Methods From Object Class in Functional Interfaces
According to the Java Language Specification (version 8.0), “interfaces do not inherit from Object, but rather implicitly declare many of the same methods as Object.” If you provide an abstract method from Object class in the interface, it still remains a functional interface.
For example, consider the Comparator interface that declares two abstract methods:
<pre><code>//Valid
@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj);
    // other methods are default methods or static methods and are elided
}
</code></pre>  

<pre><code>  
How about this interface definition?
//Error, “EqualsInterface is not a functional interface: no abstract method found in interface EqualsInterface”
@FunctionalInterface
interface EqualsInterface {
   boolean equals(Object obj);
}
</code></pre>

# Lambda Functions (also known as closures)

Lambdas enabled library writers to create parallel algorithms in the library to exploit inherent parallelism in the modern hardware

## Lambda Function Related Changes in Java 8
The introduction of lambdas required coordinated changes in the language, library, and the VM implementation:

* The arrow operator (“->”) for defining lambda functions, the double colon operator (“::”) used for method references, and the default keyword.

* The streams library and the integration of the collections library with streams.

* Lambda functions are implemented using the invokedynamic instruction introduced in Java 7.
* Type inference has also been strengthened in Java 8

EX: 
<pre><code>
@FunctionalInterface
interface LambdaFunction {
   default void call(int a) {
    	//default implementation goes here
    }
    void tmp(int a); //abstract method 
}
</code></pre>

// Functional interface has one abstract method which is implemented as lamda function and assgined below, and invoked.
<pre><code>
   public static void lamda() {
        LambdaFunction lambdaFunction = (int a) -> System.out.println("Hello world: "+ a);
        //LambdaFunction lambdaFunction = () -> System.out.println("Hello world");
        lambdaFunction.call(2);
    }
</code></pre>
