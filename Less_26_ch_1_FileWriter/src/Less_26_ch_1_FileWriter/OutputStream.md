[Class OutputStream (Java 8)](https://docs.oracle.com/javase/8/docs/api/index.html?java/io/OutputStream.html)

---
### Класс OutputStream

**Модуль:** [java.base](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/module-summary.html)

**Пакет:** [java.io](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/package-summary.html)

```
  java.lang.Object
    java.io.OutputStream
```

**Все реализованные интерфейся:**
[Closeable](https://docs.oracle.com/javase/8/docs/api/java/io/Closeable.html), 
[Flushable](https://docs.oracle.com/javase/8/docs/api/java/io/Flushable.html), 
[AutoCloseable](https://docs.oracle.com/javase/8/docs/api/java/lang/AutoCloseable.html)

**Прямые известные потомки:**
[ByteArrayOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayOutputStream.html), 
[FileOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FileOutputStream.html), 
[FilterOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FilterOutputStream.html), 
[ObjectOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ObjectOutputStream.html), 
[OutputStream](https://docs.oracle.com/javase/8/docs/api/org/omg/CORBA/portable/OutputStream.html), 
[PipedOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/PipedOutputStream.html)

```java
  public abstract class OutputStream
    extends Object
      implements Closeable, Flushable
```

Класс OutputStream - это абстрактный класс, определяющий потоковый байтовый вывод.
В этой категории находятся классы, определяющие, куда направляются ваши данные:
- в массив байтов (но не напрямую в String; предполагается что мы сможем создать это из массива байтов);
- в файл или канал.

**Для работы с указанными источниками используются подклассы:**
- [BufferedOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedOutputStream.html) - Буферизированный выходной поток.
- [ByteArrayOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayOutputStream.html) - Создает буфер в памяти. Все данные, посылаемые в этот поток, размещаются в созданном буфере.
- [DataOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/DataOutputStream.html) - Выходной поток, включающий методы для записи стандартных типов данных Java.
- [FileOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FilterOutputStream.html) - Отправка данных в файл на диске. Реализация класса OutputStream.
- [ObjectOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ObjectOutputStream.html) - Выходной поток для объектов.
- [PipedOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/PipedOutputStream.html) - Реализует понятие выходного канала.
- [FilterOutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FilterOutputStream.html) - Абстрактный класс, предоставляющий интерфейс для классов-надстроек, которые добавляют к существующим потокам полезные свойства.

**Методы класса:**
- `int close()` - закрывает выходной поток. Следующие попытки записи передадут исключение IOException;
- `void flush()` - финализирует выходное состояние, очищая все буферы вывода;
- `abstract void write (int oneByte)` - записывает единственный байт в выходной поток;
- `void write (byte[] buffer)` - записывает полный массив байтов в выходной поток;
- `void write (byte[] buffer, int offset, int count)` - записывает диапазон из count байт из массива, начиная со смещения offset;

---
**См. доп.:**
- [Class OutputStream (Java 17)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html)
- [Class OutputStream (Java 11)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/OutputStream.html)
- [Guide to Java OutputStream **(from baeldung.com)**](https://www.baeldung.com/java-outputstream)
- [Java OutputStream Class **(from programiz.com)**](https://www.programiz.com/java-programming/outputstream)
- [OutputStream Class in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/java-io-outputstream-class-java/)
- [Java OutputStream Class](https://zetcode.com/java/io-outputstream/)
- [Java OutputStream **(from jenkov.com)**](https://jenkov.com/tutorials/java-io/outputstream.html)
- [Java OutputStream Tutorial with Examples **(from o7planning.org)**](https://o7planning.org/13543/java-outputstream)
- [Java - OutputStream Class](https://www.tutorialspoint.com/java/io/java_io_outputstream.htm)
- [java.io.OutputStream Example](https://examples.javacodegeeks.com/java-development/core-java/io/outputstream/java-io-outputstream-example/)
- [Input and Output Streams **(from mit.edu)**](https://web.mit.edu/java_v1.0.2/www/tutorial/java/io/index.html)
- [OutputStream Classes](https://smartprogramming.in/tutorials/java/outputstream-classes-guide)
- [FileOutputStream in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/fileoutputstream-in-java/)
- [Using Input and Output Streams **(from princeton.edu)**](https://www.cs.princeton.edu/courses/archive/spr96/cs333/java/tutorial/java/io/streampairs.html)
- [Java FileOutputStream **(from w3schools.com)**](https://www.w3schools.com/java/java_fileoutputstream.asp)
