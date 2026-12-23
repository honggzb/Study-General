[Lombok介绍、使用方法和总结](#top)

- Lombok能以简单的注解形式来简化java代码，提高开发人员的开发效率
- Lombok能通过注解的方式，在编译时自动为属性生成构造器、getter/setter、equals、hashcode、toString方法

||#|
|---|---|
|`@Data`|会为类的所有属性自动生成setter/getter、equals、canEqual、hashCode、toString方法，如为final属性，则不会为该属性生成setter方法|
|`@Getter`,`@Setter`|为相应的属性自动生成Getter/Setter方法|
|`@NonNull`|生成一个非空的声明，可用于校验参数，能帮助避免空指针|
|`@Cleanup`|自动调用`close()`方法|
|`@EqualsAndHashCode`|会使用所有非静态（non-static）和非瞬态（non-transient）属性来生成equals和hasCode，也能通过exclude注解来排除一些属性|
|`@ToString`|生成一个toString()方法，默认情况下，会输出类名、所有属性（会按照属性定义顺序），用逗号来分割<br>`includeFieldNames`参数设为`true`，就能明确的输出toString()属性|
|`@NoArgsConstructor`|无参构造器|
|`@RequiredArgsConstructor`|部分参数构造器|
| `@AllArgsConstructor`|全参构造器|


```java
@Data
public class DataExample {
  private final String name;
  @Setter(AccessLevel.PACKAGE)
  private int age;
  private double score;
  private String[] tags;

  @ToString(includeFieldNames=true)
  @Data(staticConstructor="of")
  public static class Exercise<T> {
    private final String name;
    private final T value;
  }
}
// GetterSetterExample
public class GetterSetterExample {
  @Getter
  @Setter
  private int age = 10;
  @Setter(AccessLevel.PROTECTED)
  private String name;
  @Override
  public String toString() {
    return String.format("%s (age: %d)", name, age);
  }
}
// NonNullExample
public class NonNullExample extends Something {
  private String name;
  public NonNullExample(@NonNull Person person) {
    super("Hello");
    this.name = person.getName();
  }
}
//CleanupExample
public class CleanupExample {
  public static void main(String[] args) throws IOException {
    @Cleanup
    InputStream in = new FileInputStream(args[0]);
    @Cleanup
    OutputStream out = new FileOutputStream(args[1]);
    byte[] b = new byte[10000];
    while (true) {
      int r = in.read(b);
      if (r == -1) break;
      out.write(b, 0, r);
    }
  }
}
//EqualsAndHashCode
@EqualsAndHashCode(exclude={"id", "shape"})
public class EqualsAndHashCodeExample {
  private transient int transientVar = 10;
  private String name;
  private double score;
  private Shape shape = new Square(5, 10);
  private String[] tags;
  private int id;
  public String getName() {
    return this.name;
  }
  @EqualsAndHashCode(callSuper=true)
  public static class Square extends Shape {
    private final int width, height;

    public Square(int width, int height) {
      this.width = width;
      this.height = height;
    }
  }
}
// ToString
@ToString(exclude="id")
public class ToStringExample {
  private static final int STATIC_VAR = 10;
  private String name;
  private Shape shape = new Square(5, 10);
  private String[] tags;
  private int id;

  public String getName() {
    return this.getName();
  }

  @ToString(callSuper=true, includeFieldNames=true)
  public static class Square extends Shape {
    private final int width, height;
    public Square(int width, int height) {
      this.width = width;
      this.height = height;
    }
  }
}
// @NoArgsConstructor, @RequiredArgsConstructor and @AllArgsConstructor
@RequiredArgsConstructor(staticName = "of")
@AllArgsConstructor(access = AccessLevel.PROTECTED)
public class ConstructorExample<T> {
  private int x, y;
  @NonNull
  private T description;

  @NoArgsConstructor
  public static class NoArgsExample {
    @NonNull
    private String field;
  }
}
```
