Repository initially captures all concepts related to new features in Java

# Key Features

![java8](https://dzone.com/storage/temp/8437303-java-8-features-vertical.png)
REF: https://dzone.com/articles/jλvλ-8-a-comprehensive-look


# Functional Interfaces
In one line, "**In functional programming, all computation is carried out through the execution of (mathematical) functions.**" These (mathematical) `functions have the characteristic property of not changing any state and only operating on inputs`, i.e there is `no side-effect` on their execution.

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

# Lambda Functions (also known as closures)

Lambdas enabled library writers to create parallel algorithms in the library to exploit inherent parallelism in the modern hardware

## Lambda Function Related Changes in Java 8
The introduction of lambdas required coordinated changes in the language, library, and the VM implementation:

* The arrow operator (“->”) for defining lambda functions, the double colon operator (“::”) used for method references, and the default keyword.

* The streams library and the integration of the collections library with streams.

* Lambda functions are implemented using the invokedynamic instruction introduced in Java 7.
* Type inference has also been strengthened in Java 8


### Lamda Function Defnition

A lambda function consists of optional parameters, the arrow token, and the body:

`LambdaParameters -> LambdaBody`

* LambdaParameters are `parameters to the lambda function `passed within opening parenthesis "(" and closing parenthesis ")". When more than one parameter is passed, they are separated by commas.

* To support lambdas, Java has introduced a `new operator “->”,` also known as lambda operator or arrow operator. This arrow operator is required because we need `to syntactically separate the parameter from the body`. 

* LambdaBody can be an expression or a block. The` body could consist of single statement` (in that case no explicit curly braces defining a block are required); such a lambda body is known as  an `"expression lambda."` If there are `many statements in a lambda body`, they need to be in a block of code; such a lambda body is known as `"block lambda."`

### Type Inference
The compiler performs type inference for lambda expressions:

* The `compiler infers the types of the parameters` if you do not specify the parameter types in a lambda function definition. When you specify the type of parameters, you need to `either specify all or none`, or else you will get a compiler error. `type will be inferred by the compiler from the formal params of the interface method`

* You can `omit the parenthesis if there is only one parameter`. But in this case, you cannot provide the type explicitly. You should leave it to the compiler to infer the type of that single parameter.

* The `return type of the lambda function is inferred from the bod`y. If any of the code in the lambda returns a value, then all the paths should return a value, or else you will get a compiler error.

* Empty parenthesis if no params () -> {methodBody};

EX: 
* `(int x) -> x + x`
* `x -> x % x`
* `() -> 7`
* `(int arg1, int arg2) -> (arg1 + arg2) / (arg1 – arg2)`


# How does the lambda expression relate to the functional interface LambdaFunction? 

<pre><code>
interface LambdaFunction {
    void call();
}
class FirstLambda {
    public static void main(String []args) {
        LambdaFunction lambdaFunction = () -> System.out.println("Hello world");
        lambdaFunction.call();
    }
}
</code></pre>

It is through the `single abstract method inside the LambdaFunction interface: **void call()**`. The _**signature of this abstract method and the lambda expression must match**_:

* The `lambda expression has ()` indicating it has no parameters—it matches with the `call method that takes no parameters`.

* The statement System.out.println("Hello world") is the `body of the lambda expression`. This body `serves as an implementation of the lambda function. `

* There is `no return statement in this lambda expression body` and hence the `compiler infers the return type of this expression as the void type`—that matches with the return type of the call method.

* The next statement `lambdaFunction.call(); invokes the lambda function`. As a result of this function call, “Hello world” is printed on the console.

# EXAMPLE CODE PATH

_**OLD STYLE**_
<pre><code>public class LambdaDemo {
    public void printSomething(String something) {
        System.out.println(something);
    }
    public static void main(String[] args) {
        LambdaDemo demo = new LambdaDemo();
        String something = "I am learning Lambda";
        demo.printSomething(something);
    }
} </code></pre>

_**INTERMEDIATE STYLE**_
<pre><code>public class LambdaDemo {
    interface Printer {
        void print(String val);
    }
    public void printSomething(String something, Printer printer) {
        printer.print(something);
    }
}

public static void main(String[] args) {
    LambdaDemo demo = new LambdaDemo();
    String something = "I am using a Functional interface";
    Printer printer = new Printer() {
        @Override
        public void print(String val) {
            System.out.println(val);
        }
    };
    demo.printSomething(something, printer);
}
 </code></pre>

_**LAMDA STYLE**_
<pre><code>public static void main(String[] args) {
    LambdaDemo demo = new LambdaDemo();
    String something = "I am learning Lambda";
    /**/
    Printer printer = (String toPrint)->{System.out.println(toPrint);};
    /**/
    demo.printSomething(something, printer);

    /**/ more concise
    // demo.printSomething(something, toPrint -> System.out.println(toPrint));
} 

</code></pre>



### Variants
Printer printer = (String toPrint)->{System.out.println(toPrint);};
Printer printer = (toPrint)->{System.out.println(toPrint);};
Printer printer = toPrint -> System.out.println(toPrint);
Printer printer = () -> System.out.println(anyThing);


***

**`> Lambda expressions are used primarily to define inline implementation of a functional interface.`**
***

# Why Use Lambda Expressions

* Lambda expressions enable us to have more compact code, easier to read and follow. 
* Improves performance with multi-core processing

# Inferring
* variable passing v/s behaviour passing
* calling already defined method v/s defining a method and passing it for calling

# CODE SNIPPETS (LAMDAS)
        ProcessHandle.allProcesses().filter(p - > p.info().command().isPresent()).limit(4).forEach((process) - > {
            System.out.println("Process id : " + process.pid());
            ///Rest of code implen here
        });
* .filter(p - > p.info().command().isPresent()).limit(4) - filters the processes (isPresent)
* .limit(4) - limits number of processes ??