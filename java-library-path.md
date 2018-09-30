## java library path

```
public class Test{

	public static void main(String[] args) {

		// TODO Auto-generated method stub

		System.out.println(System.getProperty("java.library.path"));

		System.out.print(System.getProperty("java.class.path"));

	}
} 
```



* Java常用的两个PATH：CLASSPATH和java.library.path
* CLASSPATH：指定JVM查找类文件的目录或jar
*  java.library.path：指定JVM查找动态连接库的目录（*.dll,*.so,*.dylib）