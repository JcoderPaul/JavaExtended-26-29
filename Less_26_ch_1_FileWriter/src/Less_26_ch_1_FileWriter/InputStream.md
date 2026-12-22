[Class InputStream (Java 8)](https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html)

---
### Класс InputStream

```
java.lang.Object
  java.io.InputStream
```

**Все реализованные интерфейсы:** [Closeable](https://docs.oracle.com/javase/8/docs/api/java/io/Closeable.html), [AutoCloseable](https://docs.oracle.com/javase/8/docs/api/java/lang/AutoCloseable.html)

**Прямые известные подклассы (потомки):**
[AudioInputStream](https://docs.oracle.com/javase/8/docs/api/javax/sound/sampled/AudioInputStream.html), 
[ByteArrayInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayInputStream.html), 
[FileInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FileInputStream.html), 
[FilterInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FilterInputStream.html), 
[InputStream](https://docs.oracle.com/javase/8/docs/api/org/omg/CORBA/portable/InputStream.html), 
[ObjectInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ObjectInputStream.html), 
[PipedInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/PipedInputStream.html), 
[SequenceInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/SequenceInputStream.html), 
[StringBufferInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/StringBufferInputStream.html)

```java
  public abstract class InputStream
    extends Object
      implements Closeable
```

Базовый класс InputStream представляет классы, которые получают данные из различных источников:
- массив байтов;
- строка (String);
- файл;
- канал (pipe): данные помещаются с одного конца и извлекаются с другого;
- последовательность различных потоков, которые можно объединить в одном потоке;
- другие источники (например, подключение к интернету).

**Для работы с указанными источниками используются подклассы базового класса InputStream:**
- BufferedInputStream - Буферизированный входной поток.
- ByteArrayInputStream - Позволяет использовать буфер в памяти (массив байтов) в качестве источника данных для входного потока.
- DataInputStream - Входной поток, включающий методы для чтения стандартных типов данных Java.
- FileInputStream - Для чтения информации из файла.
- FilterInputStream - Абстрактный класс, предоставляющий интерфейс для классов-надстроек, которые добавляют к существующим потокам полезные свойства.
- InputStream - Абстрактный класс, описывающий поток ввода.
- ObjectInputStream - Входной поток для объектов.
- StringBufferInputStream - Превращает строку (String) во входной поток данных InputStream.
- PipedInputStream - Реализует понятие входного канала.
- PushbackInputStream - Входной поток, поддерживающий однобайтовый возврат во входной поток.
- SequenceInputStream - Сливает два или более потока InputStream в единый поток.

**Методы класса:**
- `int available()` - возвращает количество байтов ввода, доступные в данный момент для чтения;
- `close()` - закрывает источник ввода. Следующие попытки чтения передадут исключение IOException;
- `void mark(int readlimit)` - помещает метку в текущую точку входного потока, которая остаётся корректной до тех пор, пока не будет прочитано readlimint байт;
- `boolean markSupported()` - возвращает true, если методы mark() и reset() поддерживаются потоком;
- `int read()` - возвращает целочисленное представление следующего доступного байта в потоке, при достижении конца файла возвращается значение -1;
- `int read(byte[] buffer)` - пытается читать байты в буфер, возвращая количество прочитанных байтов, при достижении конца файла возвращает значение -1;
- `int read(byte[] buffer, int byteOffset, int byteCount)` - пытается читать до byteCount байт в buffer, начиная с смещения byteOffset, по достижении конца файла возвращает -1;
- `reset()` - сбрасывает входной указатель в ранее установленную метку;
- `long skip(long byteCount)` - пропускает byteCount байт ввода, возвращая количество проигнорированных байтов;

---
**См. также:**
[BufferedInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedInputStream.html), 
[ByteArrayInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/ByteArrayInputStream.html), 
[DataInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/DataInputStream.html), 
[FilterInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/FilterInputStream.html), 
[read()](https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html#read--), 
[OutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/OutputStream.html), 
[PushbackInputStream](https://docs.oracle.com/javase/8/docs/api/java/io/PushbackInputStream.html)

---
**Доп. материал:**
- [Class InputStream (Java 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html)
- [Java InputStream Tutorial with Examples](https://o7planning.org/13527/java-inputstream)
- [Java InputStream Class](https://www.programiz.com/java-programming/inputstream)
- [Java.io.InputStream Class in Java](https://www.geeksforgeeks.org/java/java-io-inputstream-class-in-java/)
- [Java – Write an InputStream to a File](https://www.baeldung.com/convert-input-stream-to-a-file)
- [Java InputStream Class](https://zetcode.com/java/io-inputstream/)
- [Java I/O Streams](https://www.w3schools.com/java/java_io_streams.asp)
- [Java InputStream](https://jenkov.com/tutorials/java-io/inputstream.html)
- [Java InputStream vs. InputStreamReader](https://www.baeldung.com/java-inputstream-vs-inputstreamreader)
- [Input Streams in Java!](https://medium.com/@praveenraovp01/input-streams-in-java-613a953f730c)
- [InputStreamReader class in Java](https://www.geeksforgeeks.org/java/inputstreamreader-class-in-java/)
- [Java InputStream to String](https://www.baeldung.com/convert-input-stream-to-string)
- [java.io.InputStream – InputStream Java Example](https://examples.javacodegeeks.com/java-io-inputstream-inputstream-java-example/)
- [Java - java.io Package](https://www.tutorialspoint.com/java/io/index.htm)
- [Ввод-вывод в Java. Классы FileInputStream, FileOutputStream, BufferedInputStream](https://javarush.com/groups/posts/2020-vvod-vihvod-v-java-klassih-fileinputstream-fileoutputstream-bufferedinputstream)
- [Easy way to write contents of a Java InputStream to an OutputStream](https://stackoverflow.com/questions/43157/easy-way-to-write-contents-of-a-java-inputstream-to-an-outputstream)
- [Java FileInputStream](https://www.w3schools.com/java/java_fileinputstream.asp)
