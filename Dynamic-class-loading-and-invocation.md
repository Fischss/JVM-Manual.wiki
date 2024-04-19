## Dynamic class loading

**FOR MORE DETAILED EXAMPLES AND EXPLANATIONS PLEASE REFER TO JSEC**

You can find JSec [here](https://github.com/WalmartSolutions/jsec).

You might find yourself in a situation where you need to load a class into the JVM at runtime.
To do this you need to use the `java.lang.ClassLoader` class (of course there are many ways to load classes in the JVM but this is the most common way).

Here's some example code on setting up a class loader: