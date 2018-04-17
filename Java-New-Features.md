Repository initially captures all concepts related to new features in Java

## Functional Interfaces
A functional interface specifies only one abstract method. Since functional interfaces specify only one abstract method, they are sometimes known as Single Abstract Method (SAM) types or interfaces.

However, it may have any number of default or static methods defined in it

It is a recommended practice to provide @FunctionalInterface to functional interfaces because the compiler can give better errors/warnings when you have this annotation.

Note: Functional interfaces can take generic parameters, as in the Comparator<T> and Callable<T> interfaces in the above examples.

`@FunctionalInterface
  public interface IntConsumer {

     void accept(int value);

     default IntConsumer andThen(IntConsumer after) {

        Objects.requireNonNull(after);

        return (int t) -> { accept(t); after.accept(t); };

     }

}`