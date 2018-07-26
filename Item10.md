## Item10 重写equals方法时要服从基本原则
- 重写equals方法好像很简单，但是大多数的处理方法都会出现问题，最简单避免出问题的方法就是不重写它，使用它默认的。
- 如果是下面的情况那么重写就变得有必要了 ：
	- <font color="red">相同实例所对应的类一致的。</font> equals的实现会确保两个实例是否相同。
	-  <font color="red">不需要对class提供“逻辑相等”的判断。</font>比如说，java.util.regex.Pattern可以重写equals方法，用来检查两个模式实例的正则表达式是否相同，但是设计并不希望每个客户端都要写一次，所以放入到Object类中是最好的办法。
	- <font color="red">如果有父类，由父类实现equals相比较来说是最适合的。</font>比如说Set使用AbstractSet所提供固有的equals方法，以此类推List实现AbstractList, Map实现AbstractMap。
	- 这个类或包是私有的，需要确定它们的equals方法将不会调用。如果你想要规避风险，你按照下面代码重写equals方法确保不会因为意外情况被调用。
	
	```
		@Override
		public boolean equals(Object o) {
			throw new AssertionError(); // 方法从来不会被调用	
		}
	```
	
- 那么什么时候才需要重写equals方法? 当需要“逻辑相同”时需要进行重写，单单的对象比较和逻辑相同不是同的，后者不需要进行重写。通常这种情况是值比较(value classes), 一个值对象简单提供一个值，就像Interger或是String, 程序员会使用类的equals方法来判断它们是否逻辑相等，是否是相同的对象。不单单需要重写预期需要重写的equlas方法，它还可以让map的所有key和set进行比较，通常这么做是一种可取的行为。
- 像Item1那种的值对象并不需要重写equals,  枚举类型归属于这一类。逻辑相等和Object提供的相同，所以这时是否重写是等价的。
- 如果你需要重写equals方法，需要遵守以下基本原则:
	- Reflexive（自省）：当一个值x不为空，那么x.equals(x) 一定返回的是true
	- Symmetric（对称）: 必须x.equals(y)返回是true，那么y.equals(x)也必须返回true
	- Transitive（关联性）：x.equals(y) 返回true, y.equals(z) 返回true, 那么x.equals(z) 一定返回的也是true
	- Consistent（一致性）：x.equals(y) 返回true, 那么不管调用多少次返回结果都应该是true
	- 对一个非空的值x, x.equals(null)必须返回为null

- 除非你对数学有倾向，这看起来有点可怕，但是不要忽略它！如果你违反它，你需要找到程序中不稳或有碰撞的位置<font color="blue"> ?疑问</font>。 每个类都不是孤立的，一个类的实例经常会被传给另一个类。包括集合类也是依靠传入的equals约定进行判断。
- 现在你应当意识到不能忽略equals实现的基本原则了，我们在详细看一下原则的内部详情，庆幸的是它并不复杂，我们坚持这些规则并不困难。
	- 那什么又是等价关系呢？简单说就是把一个set的每一个元素分散到另一个子set中，这些子元素集合认为是相等的。
- Reflexivity (自释性) - 首要原则是比较者必须和其本身相同。这项原则非故意的情况下很难违反。如果你想验证它并在之后放入到调用类的集合中，通常集合容器会验证如果不存在会把它添加进去。
- Symmetry (对称性) - 第二个原则，是两个对象, 有可能在不注意时发生，下面的代码，提供了一个不区分大小的字符串，toString方法被保留，但是对比时会被忽略：

```
// 打破 - 违反对称
public final class CaseInsensitiveString {
	private final String s;
	
	public CaseInsensitiveString(String s) {
		this.s = Objects.requireNonNull(s);	
	}
	
	// 打破 - 违反对称
	@Override
	public boolean equals(Object o) {
		if (o instanceof CaseInsensitiveString) {
			return s.equalsIgnoreCase(((CaseInsensitiveString)o).s);
		}
		if (o instanceof String) {
			return s.equalsIgnoreCase((String) o);
		}
		
		return false;
	}
}
```
- 上面例子简单的想法是对字符串进行比较，它认为这是不区分大小的字符串

```
CaseInsensitiveString cis = new CaseInsensitiveString("Polish");
```
- 正如预期，cis.equals(s) 返回true。这里的问题是CaseInsensitiveString知道会忽视大小写，但是String类的equals方法是不会进行忽略的，所以s.equals(cis)会返回false。这违反了对称原则。
- 把忽略大小的字符串放入到下面集合中:

```
List<CaseInsensitiveString> list = new ArrayList<>();
list.add(cis);
```

- 在这里list.contains(s)会返回什么？在当前OpenJDK实现它会返回false, 这只是人为操作的，在其它实现中，它很容易返回true或抛出RuntimeException，<font color="red">一旦你违反了约定，那么就不知道其它对象调用你的对象时会怎么处理。</font>
- 只需要去掉使用字符创方法互相操作的语句，就像下面这样：

```
@Override
public boolean equals(Object o) {
	return o instanceof CaseInsensitiveString && ((CaseInsensitiveString) o).s.equalsIngnoreCase(s);
}
```
- Transitivity - 第三个原则是如果第一个对象与第二个对象相等，第二个与第三个对象相等，那么第一个对象和第三个一定相等。这项规则不难理解。考虑一种情况一个子类在自身添加一个自己特有的字段，也就是说子类添加了一块信息会影响equals方法的比较。下面是拥有两个不可更改字段类型是Integer的类：

```
public class Point {
	private final int x;
	
	private final int y;
	
	public Point(int x, int y) {
		this.x = x;
		this.y = y;
	}
	
	@Override
	public boolean equals (Object o) {
		if (!(o instanceof Point)) {
			return false;
		}
		Point p = (Point)o;
		return p.x == x && p.y == y;
	}
}
```
- 下面ColorPoint类继承了Point，并添加了一个颜色的字段

```
public class ColorPoint extend Point {
	private final Color color;	

	public ColorPoint (int x, int y, Color color) {
		super(x, y);
		this.color = color;
	}	
	
	....
}
```
- equals方法应该如何书写？如果放弃不考虑它只集成Point的方法和Color的信息，仔细想一下如果是一个带有颜色的ColorPoint进行比较而且颜色颜色不同，比较结果会是错误的，所以应该将color和其他参数同等对待。

```
@Override
public boolean equals (Object o) {
	if (!(o instanceof ColorPoint)) {
		return false;
	}
	return super.equals(o) && ((ColorPoint)o).color == color;
}
```
- 这样写如果Point和ColorPoint向比较也会出现问题，Point.equals(ColorPoint)时会返回true，反之会返回false。那么应该如何修复这个问题呢？下面是改造后的代码：

```
@Override 
public boolean equals (Object o) {
	if (!(o instanceof Point)) {
		return false;
	}
	
	// 如果o是普通的Point, 使用基本比较
	if (!(o instanceof ColorPoint)) {
		return o.equals(this);
	} 
	
	// 如果o是ColorPoint, 执行color的比较
	return super.equlas(o) && ((ColorPoint) o).color == color;
}
``` 
- 这么写虽然解决了对称原则，在下面情况下又会不满足传递原则

```
ColorPoint p1 = new ColorPoint(1, 2, Color.RED);
Point p2 = new Point(1, 2);
ColorPoint p3 = new ColorPoint(1, 2, Color.Blue);
```
- 此时p1和p3相等，p2和p3相等，但p1和p3不相等。因为前两种比较是屏蔽color的而最后一种是包含color的。
- 那应该如何解决，这个问题是面向对象语言中等价关系的基本问题。<font color="red">在保留原则的同时，无法继承一个新的实例和添加一个新的值。</font>除非你愿意放弃抽象（继承）。
- 也可以使用getClass方法替代instanceof这样也会出现每次只能相同类进行比较。最后作者把结构更改成了聚合的方式，一个类中传递两个对象进行比较。
- 最后在重写equals方法的时候要问自己三个问题，是否对称？是否关联？是否多次验证结果一致。