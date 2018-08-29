## Item14 考虑实现Comparable（比较器）

- 和本章讨论的其他方法不同，compareTo方法并不是声明在Object中的。它存在在Comparable接口中的一个方法。它和Object对象中的equals方法有相似的地方，一般可包含顺序比较和简单比较，对实现Comparable的类实现排序非常简单，可以直接使用Arrays.sort(X)。

- 它可以很方便的进行搜索，计算处理值，并且Collections的sorted方法会自动调用对象的Comparable方法。举个例子，下面方法依靠String实现Comparable, 按照字母的顺序进行排列。

```
public class WordList {
	public static void main (String[] args) {
		Set<String> s = new TreeSet<>();
		Collections.addAll(s, args);
		System.out.println(s);
	}
}
```

- 通过实现Comparable, 你可以很容易与集合进行交互。花费小量的时间来带来巨大的收益，你可以进行实现Comparable接口：

```
public interface Comparable<T> {
	int compareTo (T t);
}
```

- 这个基本的结构和equals方法很相似：
	-  使用比较来更改成指定的顺序。返回否定的值，零或指定的值进行比较。

- 在下列的描述中，标记sgn(expression)指定数学的signum方法。定义返回-1，0或1，指定这个值是否是否定的、零、确定的。
	-  这个实现必须要满足sgn(x.compareTo(y)) == -sgn(y.compareTo(x))（否则应该抛出异常）。
	- 它们之间比较必须是可传递的(x.compareTo(y) > 0) && y.compareTo(z) > 0 那么x.compareTo(z) 也应该大于0。
	- 它们之间必须是相同的，x.compareTo(y) == 0, x.compareTo(z) == y.compareTo(z) z应该和x、y比较返回是相同的。
	- <font color="red">这里需要注意的是: </font> 如果不想比较方法有和equals方法有同样的效果，只存在比较的方法，应该直接注明。
- 不要将转换设计的想equals方法一样过于复杂，compareTo方法不需要拥有不同的类型，compareTo允许抛出ClassCastException异常。它通常会根据接口寻找到实现类进行内部指定类型的比较。
- 就像是依赖hash的类违反了hashCode的结构，一个需要比较的类违反了compareTo。需要比较的类会在TreeSet和TreeMap排序时需要并且通用Collections和Arrays也有用到，对容器的内容进行搜索和排序。
### 整理概念
- 让我们来总结下关于compareTo的约定，首先不能违反两个引用之间的规则，预计应该符合：如果第一个对象第二个，然后第二个必须要大于第一个；如果第一个等于第二个，然后第二个也必须等于第一个；如果第一个大于第二个，那么第二个必须小于第一个。第二个说明的是如果第一个对象大于第二个并且第二个大于第三个，那么第一个一定大于第三个。最后说的是对象比较的时候多次调用应该返回相同的结果。
- 这三个约定说明了：自反省（reflexivity）、对称性（symmetry）、传递性（transitivity）。所以，它也同样适用于：使用一个实现的compareTo的类进行比较，你需要放弃像使用对象equals（Item 10）一样进行使用。这是和它很相似的处理方式。如果你想要添加值组件需要实现Comparable接口。不是去继承它；它可以让你自由的选择方法内部你需要的实现。
- 最后是关于compareTo的最后一段，如果想让它变得更“强壮”那么需要只有它所需要的，简单的状态描述着和equals相似的返回。它们都可以使它进行排序。如果它违反了，那么它会和equals不一致。相比来说在集合中使用compareTo要多于equals方法。它不会一个大祸，但如果要不注意也会造成一些问题。
- 比如说，考虑BigDecimal这个类，它的compareTo和equals方法是前后矛盾的。如果你创建了一个空的HashSet实例并且向其中添加了一个new BigDecimal("0.1");和new BigDecimal("1.00"); 这个set会比较后进行插入，因为这两个BigDecimal实例并不同，它们比较时使用的是equals方法。然而你做相同的操作但是容器使用的是TreeSet来替换HashSet。那么添加的只有一个元素，因为BigDecimal实例比较时使用的是compareTo方法。（查看详情可以看关于BigDecimal的文档）。
- 写一个compareTo方法和写一个equals方法是相似的，但是他们有一些微弱的差别。因为Comparable接口是参数化的，compareTo的静态类型，所以你并需要检查它的参数。如果参数是错误的类型，那么编译都不会通过，如果参数是null, 会抛出空指针异常。
- 在一个compareTo方法中，用字段比较是否相等。比较字段引用字段，调用compareTo方法进行递归。如果这个字段没有实现Comparable或是实现的排序并不标准，使用一个Comparato实例。你可以写你自己的比较器或者直接使用一个已经存在的，就想下面在Item10中的CaseInsensitiveString

```
// 单个关于对象引用字段的比较器
public final class CaseInsensitiveString implements Comparable<CaseInsensitiveString> {
	public int compareTo(CaseInsensitiveString cis) {
		return String.CASE_INSENSITIVE_ORDER.compare(s, cis.s);
	}
}
```

- 注意在这里CaseInsensitiveString 实现了 Comparable<CaseInsensitiveString>。这个意思是CaseInsensitiveString可以转换其他的CaseInsensitiveString引用，通常的使用方式是需要使用的类去实现Comparable。
- 在这本书早先的版本中使用compareTo方法比较基本类型使用与之相关的"<" 、">", 并且浮动点的变量使用Java7中的Double.compare和Float.compare, 静态装换方法中添加的是封装的基本类型。<font color="red">在compareTo方法中使用与之相关的操作<和>会显得冗余，并不推荐这么做。 </font>
- 如果类有很多的字段需要比较，那么你应该先比较重要的。直到比较出结果，如果比较的结果不是0那么就应该结束，下面是Item11中的PhoneNumber，它示范了操作方法。

```
// 多个字段比较基本类型
public int compareTo (PhoneNumber pn) {
	int result = Short.compare(areaCode, pn.areaCode);
	if (result == 0) {
		result = Short.compare(prefix, pn.prefix);
		if (result == 0) {
			result = Short.compare(lineNum, pn.lineNum);
		}
	}
	return result;
}
```

- 在Java8中你可以使用静态工厂来书写比较器，一些开发者更喜欢这种简洁的方式，尽管它有一些性能的代价，在我的机器上性能慢了10%，下面是compareTo在PhoneNumber类中的应用示例

```
// 比较器构造方法
private static final Comparator<PhoneNumber> COMPARATOR = comparingInt((PhoneNumber pn) -> pn.areaCode)
.thenComparingInt(pn -> pn.prefix)
.thenComparingInt(pn -> pn.lineNum);

public int compareTo (PhoneNumber pn) {
	return COMPARTOR.compare(this, pn);
}
```
- 首先会比较areaCode，如果返回的结果是0会继续进行比较。
- 这个Comparator涵盖了全部的构造方法。comparingInt和thenComparingInt模拟了基本类型long和double。但是int只能描述有限的类型，就像是在我们PhoneNumber实例中的short。这个double版本只能使用float。它提供的是Java所提供的基本类型。
- 这里同样是对象引用类型的比较构造方法。它是静态方法，名字是comparing, 有两个重载，一个取出的key并且使用自然顺序。第二个携带的key是和比较的key相比较的。thenComparing有三个重载，一个携带的是比较的值，第二个是次要的排序需要的值，最后是和次要的值相比对。
- 事实上你可以看到compareTo或是compare方法会将两个值进行比较，如果第一个值小于第二个，如果两个值相等会返回0，并且会确定第一个值确定比二个大。下面是实现的例子

```
// 违反传递性
static Comparator<Object> hashCodeOrder = new Comparator<>() {
	public int compare(Object o1, Object o2) {
		return o1.hashCode() - o2.hashCode();
	}
}
```

- 不要使用这种方式。这种会造成溢出的风险并且在执行效率上并没有很大的提升，推荐下面这种静态方法的实现：

```
// 比较器使用静态的compareTo方法进行比较
static Comparator<Object> hashCodeOrder = new Comparator<>() {
	public int compare(Object o1, Object o2) {
		return Integer.compare(o1.hashCode(), o2.hashCode());
	}
}
```

##### 或是使用静态构造方法

```
static Comparator<Object> hashCoderOrder = Comparator.comparingInt(o -> o.hashCode());
```
### <font color="red">总结</font>
- 最后，无论何时当你需要对一个类中值操作时，实现Comparable接口都可以更为容易的实现排序，查找，并且可以在Collections进行使用。compareTo中比较的逻辑避免使用大于或小于符号，应该采用compare静态放来来替代或是使用Comparator中的静态构造方法进行处理;