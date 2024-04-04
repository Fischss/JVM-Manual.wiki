# Invocation types
When you invoke methods in Java, the instructions get compiled to four(*) types of instructions.

*: There is `invokedynamic`, but it isnt directly related to usual method calling and is quite the beast to explain.

The main instructions for invoking methods are `invokestatic`, `invokevirtual`, `invokeinterface `and `invokespecial`. Each of these basically do the same thing with some minor differences and restrictions.