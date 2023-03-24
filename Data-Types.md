# Primitive data types

| Data Type | Values | Size | Default | Min. | Max. | Asign
| --- | --- | --- | --- | --- | --- | ---
| boolean | `true` or `false` |  1 bit | false | | | `boolean myBool = true;`
| byte | An integer | 1 byte | 0 | -128 | 127 | `byte myByte = 99;`
| char | A single character | 2 bytes | `\u0000` | `\u0000` (0) | `\uFFFF` (65535) | char myChar = 'C';
| short | An integer | 2 bytes | 0 | -32,768 | 32,767 | `short myShort = 564;`
| int | An integer | 4 bytes | 0 | -2<sup>31</sup> | 2<sup>31</sup> | `int myInt = 2346546;`
| long | An integer | 8 bytes | 0 | -2<sup>63</sup> | -2<sup>63</sup>-1 | `long myLong = 567867646;`
| float | A real number <br> <sup><sub>single precision</sub></sup> | 4 bytes | 0.0 | ~1.4e<sup>-45</sup> | ~3.4e<sup>38</sup> | `float myFloat = 6546.2f;`
| double | A real number <br> <sup><sub>double precision</sub></sup> | 8 bytes | 0.0 | ~4.9e<sup>-324</sup> | ~1.8e<sup>308<sup> | `double myDouble = 6546.2;`

[Example](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)

# Non-Primitive data types

### String
A java string is a sequence of characters that exists as an instance of the class 'java.lang'. Java strings are created and manipulated through the String class. Once created, a string is immutable (its value cannot be changed).

- **Primitive strings**: `String myString = "some text";`
These are string literals or string calls from a non-constructor context. Primitives are not objects and have no methods or properties. They are represented at the lowest level of language implementation.
- **Object Strings**: `String myString = new String("some text");`
These are strings created using the new operator. Object strings create two objects, whereas primitives create just one. Object strings create the string literal and the variable to refer to it.

[Example](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)

### Array
[Example](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/ArrayDemo.java)
### class
[Example](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)


## Declaring Constants

```java
  final double PI = 3.14;
  final String FIRST_NAME = "Juan";
  final char OPTION_YES = 'Y';
```

[Project with all examples](https://github.com/PabloPenia/java-playground/tree/main/datatypes)