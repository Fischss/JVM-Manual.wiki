The JVM has simple single-character names for each primitive type.

Type      |    Descriptor
`long`    | `J`
`int`     | `I` 
`short`   | `S` 
`byte`    | `B` 
`boolean` | `Z` 
`float`   | `F` 
`double`  | `D` 
`void`    | `V`

## Method descriptors

In the JVM descriptors are used to describe both methods and fields. You can identify if a descriptor is a method descriptor if it for example contains parentheses. If not it is a field descriptor.

Here is a simple method:

    int add(int a, int b) {
       return a + b;
    }