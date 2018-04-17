## Inheritance

Inheritance is a reusability mechanism in object-oriented programming, The abstract and common properties are provided in the superclass , which is available to the more specialized subclasses.

For example, a color printer and a black-and-white printer are kinds of a printer (single inheritance); an all-in-one printer is a printer, scanner, and photocopier (multiple inheritance).

## Object composition

Individual abstractions offer certain functionalities that need to be combined with other objects to represent a bigger abstraction: a composite object that is made up of other smaller objects. 

By way of analogy, a computer is a composite object containing other objects such as CPU, memory, and a hard disk. In other words, the computer object shares a HAS-A relationship with other objects.

A rule of thumb is to use HAS-A and IS-A phrases for composition and inheritance, respectively. 
     For instance,

          A computer HAS-A CPU.

          A circle IS-A shape.
