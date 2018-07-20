### Item9 - 推荐使用try-with-resource替代try-finally
- Java类库中存在很多需要关闭的方法。比如InputStream, OutputStream 还有 java.sql.Connection。关闭资源常常被客户端所忽视，主要会性能产生损耗。不要依赖finalizers来做这个事，因为它是不可靠的(Item 8)。
- 之前使用try-finally语句来对资源进行关闭，即使是产生异常或者返回。

```
// try-finally - 目前来说不是最好的关闭方式
static String firstLineOfFile(String path) throws IOException {
	BufferedReader br = new BufferedReader(new FileReader(path));
	try {
		return br.readLine();
	} finally {
		br.close();
	}
}
```

- 上面那样还不是很差，如果像下面引入两个资源：

```
// try-finally - 使用一个一上的资源时代码是很丑陋的
static void copy (String src, String dst) throws IOException{
	InputStream in = new FileInputStream(src);
	try {
		OutputStream out = new FileOutputStream(dst);
		try {
			byte[] buf = new byte[BUFFER_SIZE];
			int n;
			while((n = in.read(buf)) >= 0) {
				out.write(buf, 0, n);
			}
		} finally {
			out.close();
		}
	} finally {
		in.close();
	}
}
```

- 很难有人愿意这么做，但是程序员犯这种错只是时间的问题，我在 Java Puzzlers 88页上写的是错误的，但是多年来没有人注意到这点。事实上在第二个、第三个使用close方法是2007年Java类库中的问题。
- 使用try-finally方式来关闭语句是正确的，就像说明中提供的那个实例一样，有一个微妙的不足。try和finally	块中都可以抛出异常。调用firstLineOfFile中的br.readLine底层可能会抛出异常，调用close失败也会出现同样的结果，第二个错误会覆盖第一个错误。第一次的异常会存储在stack trace中。在实际情况中调试会变得异常复杂 - 可以在列表中找到。虽然可以镇压第二个一样提供第一个异常，实际上没有人会这样做，因为这样会很啰嗦。
- 在Java7中提供了try-with-resource语句的方式。应用后会产生上面说的效果，资源必须实现AutoCloseable接口，里面有一个没有返回值的方法。大多数Java提供的连接方法和第三方提供的连接方法都对其进行了实现，如果你实现的连接必须要被关闭，那么同样也可以实现AutoCloseable。
- 下面是使用try-with-resource来实现第二种实例

```
// try-with-resource  - 连接不同的资源，阅读起来比较简洁友善
static void copy (String src, String dst) throws IOException{
	try (InputStream in = new FileInputStream(src); OutputStream out = new FileOutputStream(dst)) {
		byte[] buf = new byte[BUFFER_SIZE];
		int n;
		while((n = in.read(buf)) > = 0) {
			out.write(buf, 0, n);
		}
	}
}
```
- 这种实现方式不仅看起来更短，而且也能更好的排除问题。如果readLine()和close方法同时抛错，那么它会镇压第二个错误，并可以使用getSuppressed来获取，这个是在Java7被添加的。
- 你可以像常规使用try-catch一样来使用try-with-resource, 下面是使用的实例

```
// try-with-resource的字句
static String firstLineOfFile (String path, String defaultValue) {
	try (BufferedReader br = new BufferedReader(new FileReader(path))) {
		return br.readLine();
	} catch (IOException e) {
		return defaultVal;
	}
}
```

- 最后，当资源必须要被关闭时相对于try-finally推荐使用try-with-resource。产生的代码会很短很整洁，并且对异常处理的方式很有用（镇压异常）。try-with-resource的方式可以正确关闭资源，相比来说try-finally就差了一些。


