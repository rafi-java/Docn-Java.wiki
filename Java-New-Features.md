Repository initially captures all concepts related to new features in Java

## Functional Interfaces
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
<code><pre></code></pre>    

<code><pre>
//Valid
@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj);
    // other methods are default methods or static methods and are elided
}
</code></pre>  
<code><pre>  
How about this interface definition?
//Error, “EqualsInterface is not a functional interface: no abstract method found in interface EqualsInterface”
@FunctionalInterface
interface EqualsInterface {
   boolean equals(Object obj);
}
</code></pre>

## Lambda Functions
