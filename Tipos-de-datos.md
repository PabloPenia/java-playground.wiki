# Tipos de datos Primitivos

| Tipo de Dato | Valores | Tamaño | Predeterminado | Min. | Max. | Asignar
| --- | --- | --- | --- | --- | --- | ---
| boolean | `true` o `false` |  1 bit | false | | | `boolean myBool = true;`
| byte | Un entero | 1 byte | 0 | -128 | 127 | `byte myByte = 99;`
| char | Un Caracter | 2 bytes | `\u0000` | `\u0000` (0) | `\uFFFF` (65535) | char myChar = 'C';
| short | Un entero | 2 bytes | 0 | -32,768 | 32,767 | `short myShort = 564;`
| int | Un entero | 4 bytes | 0 | -2<sup>31</sup> | 2<sup>31</sup> | `int myInt = 2346546;`
| long | Un entero | 8 bytes | 0 | -2<sup>63</sup> | -2<sup>63</sup>-1 | `long myLong = 567867646;`
| float | Un número real <br> <sup><sub>precisión simple</sub></sup> | 4 bytes | 0.0 | ~1.4e<sup>-45</sup> | ~3.4e<sup>38</sup> | `float myFloat = 6546.2f;`
| double | Un número real <br> <sup><sub>doble precisión</sub></sup> | 8 bytes | 0.0 | ~4.9e<sup>-324</sup> | ~1.8e<sup>308<sup> | `double myDouble = 6546.2;`

[Ejemplo](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)

# Tipos de datos No-Primitivos

### Cadenas de texto
Una cadena de texto en java es una secuencia de caracteres que existen como una instancia de la clase 'java.lang'. Las cadenas de texto en Java son creadas y manipuladas a través de la clase 'String'. Una vez creadas, las cadenas de texto son inmutables (su valor no se puede cambiar).

- **Cadenas de texto primitivas**: `String myString = "some text";`
Estas son cadenas de texto literales o llamadas de cadenas de texto desde un contexto no-constructor. Las primitivas **no son objetos** y no tienen ḿetodos o propiedades. Son representadas al más bajo nivel de implementación del lenguaje.
- **Cadenas de textoObjeto**: `String myString = new String("some text");`
Estas son cadenas de texto creadas usando el operador `new`. Crean 2 objetos mientras que las primitivas solo uno. Las cadenas de texto objeto crean la cadena de texto literal y la variable para referirse a ella. 

[Ejemplo](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)

### Array
[Ejemplo](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/ArrayDemo.java)
### class
[Ejemplo](https://github.com/PabloPenia/java-playground/blob/main/datatypes/src/main/DataTypesDemo.java)


## Declarar Constantes

```java
  final double PI = 3.14;
  final String FIRST_NAME = "Juan";
  final char OPTION_YES = 'Y';
```

[Proyecto con todos los ejemplos](https://github.com/PabloPenia/java-playground/tree/main/datatypes)