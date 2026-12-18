[Interface Path (Java 8)](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html)

---
### Interface Path

```java
  public interface Path 
    extends Comparable<Path>, Iterable<Path>, Watchable
```

**Модуль:** [java.base](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/module-summary.html)

**Пакет:** [java.nio.file](https://docs.oracle.com/javase/8/docs/api/java/nio/file/package-summary.html)

**Супер-интерфейсы (предки):** 
[`Comparable<Path>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html), 
[`Iterable<Path>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html),
[`Watchable`](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Watchable.html)

Объект, который может использоваться для поиска файла в файловой системе. Обычно это путь к файлу, зависящий от системы.

Путь представляет собой иерархический путь, состоящий из последовательности элементов имени каталога и файла, разделенных специальным разделителем или
разделителем (в разных ОС они разные). Также может присутствовать корневой компонент, определяющий иерархию файловой системы. Элемент имени, наиболее
удаленный от корня иерархии каталогов, является именем файла или каталога. Другие элементы имени — это имена каталогов. Путь может представлять корень,
корень и последовательность имен или просто один или несколько элементов имени. Путь считается пустым путем, если он состоит только из одного пустого 
элемента имени. Доступ к файлу с использованием пустого пути эквивалентен доступу к каталогу файловой системы по умолчанию.

Путь определяется методами 
[getFileName](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#getFileName--), 
[getParent](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#getParent--), 
[getRoot](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#getRoot--) и 
[subpath](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#subpath-int-int-) 
для доступа к компонентам пути или подпоследовательности его элементов имени.

В дополнение к доступу к компонентам пути Path также определяет методы [resolve](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#resolve-java.nio.file.Path-) 
и [resolveSibling](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#resolveSibling-java.nio.file.Path-) для объединения путей. Метод [relativize](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#relativize-java.nio.file.Path-), который можно использовать для построения относительного 
пути между двумя путями. Пути можно сравнивать [compared](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#compareTo-java.nio.file.Path-) и 
тестировать друг с другом с помощью методов [startWith](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#startsWith-java.nio.file.Path-) и 
[endWith](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#endsWith-java.nio.file.Path-).

Этот интерфейс расширяет [интерфейс Watchable](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Watchable.html), так что каталог, расположенный по
пути, может быть зарегистрирован [registered](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#register-java.nio.file.WatchService-java.nio.file.WatchEvent.Kind:A-java.nio.file.WatchEvent.Modifier...-) с помощью [WatchService](https://docs.oracle.com/javase/8/docs/api/java/nio/file/WatchService.html), а записи в каталоге
отслеживаются.

**ПРЕДУПРЕЖДЕНИЕ.** Этот интерфейс предназначен только для тех, кто разрабатывает собственные реализации файловой системы. В будущих версиях к этому интерфейсу
могут быть добавлены методы.

#### Доступ к файлам:

Пути могут использоваться с классом [Files](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Files.html) для работы с файлами, каталогами и другими типами файлов. 
Например, предположим, что мы хотим, чтобы [BufferedReader](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedReader.html) считывал текст из файла «access.log». 
Файл находится в каталоге «logs» относительно текущего рабочего каталога и имеет кодировку UTF-8.

```java
  Path path = FileSystems.getDefault().getPath("logs", "access.log");
  BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8);
```

#### Совместимость:

Пути, связанные [с поставщиком по умолчанию](https://docs.oracle.com/javase/8/docs/api/java/nio/file/spi/FileSystemProvider.html), обычно совместимы с [классом java.io.File](https://docs.oracle.com/javase/8/docs/api/java/io/File.html). Пути, созданные другими поставщиками, вряд ли будут совместимы с абстрактными именами путей, представленными 
[java.io.File](https://docs.oracle.com/javase/8/docs/api/java/io/File.html). Метод [toPath](https://docs.oracle.com/javase/8/docs/api/java/io/File.html#toPath--) может 
использоваться для получения пути из абстрактного имени пути, представленного объектом java.io.File. Полученный путь можно использовать для работы с тем же файлом, что и 
объект java.io.File. Кроме того, метод [toFile](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Path.html#toFile--) полезен для создания файла из строкового 
представления пути.

#### Параллелизм:

Реализации этого интерфейса неизменяемы и безопасны для использования несколькими параллельными потоками.

#### МЕТОДЫ:
- `int compareTo(Path other)` - Лексикографически сравнивает два абстрактных пути.
- `default boolean endsWith(String other)` - Проверяет, заканчивается ли этот путь путем, созданным путем преобразования заданной строки пути точно так, как указано в методе endWith(Path).
- `boolean endsWith(Path other)` - Проверяет, заканчивается ли этот путь заданным путем.
- `boolean equals(Object other)` - Проверяет этот путь на равенство с заданным объектом.
- `Path getFileName()` - Возвращает имя файла или каталога, обозначенного этим путем, как объект пути.
- `FileSystem getFileSystem()` - Возвращает файловую систему, создавшую этот объект.
- `Path getName(int index)` - Возвращает элемент имени этого пути в виде объекта Path.
- `int getNameCount()` - Возвращает количество элементов имени в пути.
- `Path getParent()` - Возвращает родительский путь или null, если у этого пути нет родителя.
- `Path getRoot()` - Возвращает корневой компонент этого пути в виде объекта Path или null, если этот путь не имеет корневого компонента.
- `int hashCode()` - Вычисляет хэш-код для этого пути.
- `boolean isAbsolute()` - Сообщает, является ли этот путь абсолютным.
- `default Iterator<Path> iterator()` - Возвращает итератор по элементам имени этого пути.
- `Path normalize()` - Возвращает путь, который представляет собой этот путь с удаленными избыточными элементами имени.
- `static Path of(String first, String... more)` - Возвращает Path путем преобразования строки пути или последовательности строк, которые при соединении образуют строку пути.
- `static Path of(URI uri)` - Возвращает путь путем преобразования URI.
- `default WatchKey register(WatchService watcher, WatchEvent.Kind<?>... events)` - Регистрирует файл, расположенный по этому пути, в службе наблюдения.
- `WatchKey register(WatchService watcher, WatchEvent.Kind<?>[] events, WatchEvent.Modifier... modifiers)` - Регистрирует файл, расположенный по этому пути, в службе наблюдения.
- `Path relativize(Path other)` - Создает относительный путь между этим путем и заданным путем.
- `default Path resolve(String other)` - Преобразует заданную строку пути в путь и разрешает ее по этому пути точно так, как указано в методе разрешения.
- `Path resolve(Path other)` - Разрешить данный путь против этого пути.
- `default Path resolveSibling(String other)` - Преобразует заданную строку пути в путь и сопоставляет его с родительским путем этого пути точно так, как указано в методе resolveSibling.
- `default Path resolveSibling(Path other)` - Разрешает данный путь относительно родительского пути этого пути.
- `default boolean startsWith(String other)` - Проверяет, начинается ли этот путь с пути, созданного путем преобразования заданной строки пути точно так, как указано в методе startsWith(Path).
- `boolean startsWith(Path other)` - Проверяет, начинается ли этот путь с заданного пути.
- `Path subpath(int beginIndex, int endIndex)` - Возвращает относительный путь, являющийся подпоследовательностью элементов имени этого пути.
- `Path toAbsolutePath()` - Возвращает объект Path, представляющий абсолютный путь этого пути.
- `default File toFile()` - Возвращает объект File, представляющий этот путь.
- `Path toRealPath(LinkOption... options)` - Возвращает реальный путь к существующему файлу.
- `String toString()` - Возвращает строковое представление этого пути.
- `URI toUri()` - Возвращает URI для представления этого пути.

---
**Более подробно см.** 
- [Interface Path (java 11)](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/nio/file/Path.html)
- [Interface Path (java 17)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Path.html)

---
**Доп. материал:**
- [Path Operations (from The Java™ Tutorials)](https://docs.oracle.com/javase/tutorial/essential/io/pathOps.html)
- [Java – Path vs File](https://www.baeldung.com/java-path-vs-file)
- [Comparing getPath(), getAbsolutePath(), and getCanonicalPath() in Java](https://www.baeldung.com/java-path)
- [Working with Paths](https://dev.java/learn/api/io/java-io/file-system/path/)
- [Java NIO Path: Path.of(), resolve() and relativize() Examples](https://howtodoinjava.com/java/nio/how-to-define-path-in-java-nio/)
- [Java NIO - Path](https://www.tutorialspoint.com/java_nio/java_nio_path.htm)
- [Understanding the java.nio.file.Path Class in Java](https://medium.com/javarevisited/understanding-the-java-nio-file-path-class-in-java-ff1b149b2d65)
- [File and Directory Names in Java: File, Path, Paths](https://www.happycoders.eu/java/file-and-directory-names-file-path-paths/)
- [How to correct Path format for a file in Java using Path in Windows](https://stackoverflow.com/questions/79199294/how-to-correct-path-format-for-a-file-in-java-using-path-in-windows)
- [Java’s Path.relativize() Method Explained](https://medium.com/@AlexanderObregon/javas-path-relativize-method-explained-773c3dd6e181)
- [Path Interface](https://srikanthtechnologies.com/blog/java/java7_path.aspx)
- [Path getName(int) method in Java with Examples](https://www.geeksforgeeks.org/java/path-getnameint-method-in-java-with-examples/)
- [Path resolve() method in Java with Examples](https://www.geeksforgeeks.org/java/path-resolve-method-in-java-with-examples/)
- [Path toAbsolutePath() method in Java with Examples](https://www.geeksforgeeks.org/java/path-toabsolutepath-method-in-java-with-examples/)
- [Java Files, Path](https://javarush.com/groups/posts/2275-files-path)
