- [`static Path of​(String first, String... more)`](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/Path.html#of(java.lang.String,java.lang.String...))
- [`static Path of​(URI uri)`](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/Path.html#of(java.net.URI))

---
### Особенности работы метода Path.of()

```java
  static Path of(String first, String... more)
```

Возвращает Path путем преобразования строки пути или последовательности строк, которые при соединении образуют строку пути. Если в параметре 'more' не указаны
какие-либо элементы, то значением первого параметра является строка пути для преобразования. Если 'more' указывает один или несколько элементов, то каждая непустая 
строка, включая первую, считается последовательностью элементов имени и объединяется для формирования строки пути.

Подробная информация о том, как соединяются строки, зависит от поставщика, но обычно они будут соединяться с использованием [разделителя имен](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/FileSystem.html#getSeparator()) в качестве разделителя.

Например, если разделителем имен является `/` и вызывается `getPath("/foo","bar","gus")`, то строка пути `/foo/bar/gus` преобразуется в путь - Path.

Path, представляющий пустой путь, возвращается, если first является пустой строкой, а 'more' не содержит непустых строк. 

Путь получается путем вызова [метода getPath](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/FileSystem.html#getPath(java.lang.String,java.lang.String...)) 
[файловой системы](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/FileSystem.html) по [умолчанию - default](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/FileSystems.html#getDefault()).

Обратите внимание, что, хотя этот метод очень удобен, его использование подразумевает
предполагаемую ссылку на файловую систему по умолчанию и ограничивает полезность
вызывающего кода. Следовательно, его не следует использовать в библиотечном коде,
предназначенном для гибкого повторного использования. Более гибкая альтернатива —
использовать существующий экземпляр Path в качестве привязки, например:

```java
  Path dir = ...
  Path path = dir.resolve("file");
```

**Параметры:**
- **first** - строка пути или начальная часть строки пути;
- **more** - дополнительные строки, которые нужно объединить, чтобы сформировать строку пути.

**Возвращает:** результирующий Path

*Исключения: [InvalidPathException](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/InvalidPathException.html) - если строка пути не может быть преобразована в путь;

**См. также:** [`FileSystem.getPath(java.lang.String, java.lang.String...)`](https://docs.oracle.com/en/java/javase/15/docs/api//java.base/java/nio/file/FileSystem.html#getPath(java.lang.String,java.lang.String...))

---
**Доп. материал:**
- [Interface Path (Java 21)](https://javadoc.scijava.org/Java21/java.base/java/nio/file/Path.html)
- [Java NIO Path: Path.of(), resolve() and relativize() Examples](https://howtodoinjava.com/java/nio/how-to-define-path-in-java-nio/)
- [Working with Paths](https://dev.java/learn/api/io/java-io/file-system/path/)
- [Java Path](https://zetcode.com/java/path/)
- [Java NIO2 Path API](https://www.baeldung.com/java-nio-2-path)
- [How To Work With Files In Java](https://www.marcobehler.com/guides/java-files)
- [Differences Between Paths.get and Path.of](https://www.baeldung.com/java-paths-get-path-of)
- [Interface java.nio.file.Path](https://docs.oracle.com/javase/8/docs/api/java/nio/file/class-use/Path.html)
- [File getPath() method in Java with Examples](https://www.geeksforgeeks.org/java/file-getpath-method-in-java-with-examples/)
- [Класс Java NIO Path](https://ru.w3docs.com/learn-java/java-nio-paths)
