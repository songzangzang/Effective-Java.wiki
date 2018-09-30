### Item17 减少可变性
- 一个终态的类它是不会被修改的。这个对象的全的信息都混合了它的全部信息，因此并需要关注更改。在 Java 平台中包含了一些不需要更改的类，包括 String, 带有包装类型基本类型类，还有 BigInteger 和 BigDecimal。

##### 这有一些好处：

- 对比总需要改变的类来说不可变的类方便设计、实现无需考虑安全性和错误等方面。

1. <b>不要提供修改对象状态的方法</b>
2. <b>确保类不会被继承。</b>避免别有用心的子类改变父类的状态。把类的修饰更改成 final 避免子类继承。还有别的办法我们稍后进行讨论。
3. <b>标记全部成员修饰符为 final。</b>这清楚的表明了意图，方法是由系统执行的。同样，如果从一个线程传递到另一个线程的引用如果没有进行同步，就需要保证正确的行为，正如内存模型。
4. <b>标记全部成员修饰符为 private。</b>它避免子类直接修改对象的行为和修改成员变量。如果修饰符为 public  和 final 并且是不可变的基本类型或是不可变的对象，也不需要设置成 private。
5. <b>确保可变组件的访问。</b>如果你的类中有一些成员涉及到易变的对象，那么应该确保客户端不能获取到这些引用。不要提供对这种对象的初始化入口。在构造器中标记复制（Item 50），访问方法和读取对象的方法（Item 80）。

- 先前提到了很多不可改变的类。像是在Item 11中的 PhoneNumber，它提供了所有方法的获取方法但没有提供对其修改的方法。

##### 这是一个综合的例子

```
// 不可改变的数字类
public final class Complex {
	private final double re;
	private final double im;
	
	public Complex(double re, double im) {
		this.re = re;
		this.im = im;
	}
	
	public double realPart() {
		return re;
	}
	
	public double imaginaryPart() {
		return im;
	}
	
	public Complex plus(Complex c) {
		return new Complex(re + c.re, im -c.im);
	}
	
	public Complex minus(Complex c) {
		return new Complex(re - c.re, im - c.im);
	}
	
	public Complex times(Complex c) {
		return new Complex(re * c.re - im * im *c.im, re * c.im + im * c.re);
	}
	
	public Complex dividedBy(Complex c) {
		double tmp = c.re * c.re + c.im * c.im;
		return new Complex((re * c.re + im * c.im) / tmp, (im* c. re - re * c.im) / tmp);	
	}
	
	@Override
	public boolean equals (Object o) {
		if (o == this) {
			return true;
		}
		if (!(o instanceof Complex)) {
			return false;
		}
			
		Complex c = (Complex) o;
		return Double.compare(c.re, re) == 0 && Double.compare(c.im, im) == 0; 		
	}
	
	@Override
	public int hashCode() {
		return 31 * Double.hashCode(re) + Double.hashCode(im);
	}
	
	@Override
	public String toString() {
		return "(" + re + "+" + im + "i)";
	}
}
```

- 这个类相当于一个复杂的运算（包含实数和虚数）。并且附加了 Object 中的方法，它对实数和叙述提供了访问入口有四个基本操作：添加，减少，相乘和分开。通知怎么处理创建并且返回一个 Complex 对象相当于修改它的实例。这种模式称为函数方法，它返回的是运算后的结果。运算的结果会影响到对象状态的改变。注意这类的方法名称像是 plus 或是 add。它需要表明的这个值不会更改对象的值。BigInteger 和 BigDecimal 没有按照遵守的名称进行设置，这样做增加了犯错的几率。

- 如果你并不熟悉这个方法，那可能会出现问题，除了不可改变的对象，肯定不会出现问题。<b>不可改变的对象相对简单。</b>不可改变的对象可以精确的知道状态，如果你确定都是不会改变的，那么在这个期间使用这个类时都是安全的。如果是一个可变的类，并且没有清晰的描述说明，那么想要安全使用是很困难的。

- <b>不可改变的对象内部是现成安全的；它们并不需要 synchronization。</b>多个线程中访问该对象不会出现问题。这无疑是实现线程安全最简单的方式。因为在多个线程中访问不可改变的内容得到的结果都是一样的，<b>不可改变的对象可以自由的被使用。</b>比较好的方式是直接提供一个修饰为 public 和 final 的成员变量。

```
public static final Complex ZERO = new Complex(0, 0);	
public static final Complex ONE = new Complex(1, 0);
public static final Complex I = new Complex(0, 1);
```

- 这种方式可以跟进一步，一个不可改变的类可以提供静态工厂（Item 1）当需要实例时进行缓存提供服务。基本类型的包装类型 BigInteger 就是使用的静态工厂，减少内存占用和垃圾回收的花费。在添加新类的时候，选择静态工厂而不是构造方法，这样方便在日后增加缓存。
- 它不需要使用拷贝方式提供（Item 50）, 它们可以自由的使用。你永远不需要拷贝的原因是：拷贝的内容永远和源内容是一样的。在不可变的类中因此你并不需要 clone 方法或是拷贝构造方法（Item 13）。在 String 类中包含了拷贝方法，但是最好不要这么做，推荐使用（Item 6）。

- <b>可以共享不可变的对象，但是要保证只提供一份。</b>比如说 BigInteger 内部使用的是一个。使用它相当于使用 int, 并且相当于一个 int 数组。它的取消方法提供了一个新的 BigInteger 就想是对立的一个对象。它不希望去拷贝数组尽管它是一个不可改变的对象。BigInteger 在内部创建了一个新的数组。

- <b>使用构造对象的方法构造不变的对象。</b>

- <b>不可改变的对象要保证原子性和自由（Item 76）</b>
- <b>不可变对象不利的是它需要对象有明确的值。</b创建对象可能是昂贵的，尤其是创建对象很大的情况下。比如说，你需要的是一个百万比特的 BigInteger 并且你想改变它的低阶位。

```
BigInteger moby = ...;
moby = moby.flipBit(0);
```

- 这个flipBit方法会创建一个新的 BigInteger 实例，同样它也会创建一个百万比特的大小，它和源对象拥有相同的大小。这个操作需要时间和空间。它和 java.util.BitSet 之间的差异是 BitSet 是可变的，它允许你在任何时间更改状态，这样保证了是同一块大小。

```
BitSet moby = ...;
moby.flip(0);	
```

- 如果处理一个对象需要进行多步，每一步都需要创建一个对象，丢弃先前创建的全部对象，只需要最后的返回。这样对性能会造成影响。有两种方法可以解决这个问题：第一首先猜测需要哪些步操作，并将它们提供成原始操作。如果提供成原始操作，那不可变对象每次执行每一步就不需要多次进行创建。 BigInteger 拥有一个包内的可变类 “companion” 它会使用可变操作像是幂运算。相比 BigInteger 来说使用它很繁琐。很幸运，你不会使用它：因为 BigInteger 的实现者把复杂为你进行了隐藏。

- 如果你想客户端可以正常的操作你可变的类，那么需要良好的预测默认包访问级别中运行的内容。如果没有那么你打赌没有提供出公开的可变类。这里主要可以说明的是 Java 中的 String 类，它的可变类是 StringBuilder(或是之前提供的 StringBuffer)。

- 在这里你应该知道了不可变类和你也知道了它们之间的差别，让我们讨论一些实现方案。为了保证不变性，这个类首先应该不允许有子类。可以把类修饰级别更改成 final，但是也有其他的方式，来灵活的使用。如果想创建一个不可变的类，你可以对它构造方法的修饰级别设置成 private 或是 不设置级别默认的包内访问 并且提供一个公开的静态方法（Item 1）来提供。

##### 像是下面你看到的样子：

```
// 不可变类提供静态工厂方法来获取构造
public class Complex {
	private final double re;
	private final double im;

	private Complex(double re, double im) {
		this.re = re;	
		this.im = im;	
	}

	public static Complex valueOf(double re, double im) {
		return new Complex(re, im);
	}

	// ... 其他内容
}
```

- 这通常是比较的方式。使用后者更为灵活，可以动态使用实现的方式。提供静态工厂缓存对象也是不错的选择。

- 当 BigInteger 和 BigDecimal 进行写入时，并没有明白不可变的类最高效的是不可改变的，因此导致所有方法都可以进行重写。但是这样并不能保证在保存后的处理都是正确的。如果你提供一个方法传入一个 BigInteger 或是 BigDecimal 参数并返回一个实例。首先需要判断是否真的是该类型，如果不是需要把值赋到正确的类型上进行返回（Item 50）。

```
public static BigInteger safeInstance(BigInteger val) {
	return val.getClass() == BigInteger.class ? val : new BigInteger(val.toByteArray());
}
```

- 这里的规则主要说的是方法需要明确是不能更改的和成员变量修饰级别是 final 的。事实情况里因为需要对性能的提升所导致对一些规则的违背。一个不可改变的类中或多或少都需要几个可以改变的方法。主要的情景是对对象的创建和计算的成本过大，所以提供缓存，下次访问时直接进行返回。

- 比如说 PhoneNumber 的 hashCode 方法（Item 11, page 53）首先会调用缓存计算 hashCode。这里主要是懒加载（Item 83）。它们通常使用在 String。

- 关于序列化应该添加注意事项，如果你选择在你不可变的类上实现 Serializable 并且 内部包含了一个或多个可变的对象，你必须提供一个明确的 readObject 或是 readResolve 方法，或是使用 ObjectOutputStream.writeUnshared 和 ObjectInputStream.readUnshared 方法，提供默认的访问序列化方法。或者攻击者会创建一个可变的对象。这个话题主要在 Item 88 进行讨论。


#### 总结

- 不要没个 getter 都提供 setter 方法。<b>类最好要设置成不可变的除非成为可变的有什么更好的理由。</b>不可变的类有很多优势，但是它也有下面一些不好的条件。你总是创建小的值对象。像是不可改变的 PhoneNumber 和 Complex（在 Java 提供的类中 java.util.Date、java.awt.Point它们都应该的是不变的，但是目前它们不是）。面对大的值对象应该慎重考虑，像是 String 和 BigInteger，它们是不变的。你可以提供一个公开的可变操作类来提供不可变类的静态工厂操作方法（Item 67）。

- <b>如果一个类不能线程成为可变的，那么就尽可能限制它的可变性。</b>减少对象存在的状态，可以减少发生错误的几率。因此，创建每一个成员变量是 final 的，除非有更充分的理由将它更改成不是 final的。考虑 Item 15 中的内容，<b>没有其他理由成员变量都应该修饰成 private 和 final 的。</b>

- <b>构造器是用于初始对象全部不变量。</b>不要提供一个公开的构造方法，分开构造器或是提供一个静态工厂方法，除非有必须的这么做的理由。同样，也不需提供一个重置的方法，如果提供不同的初始状态会让对象重复使用。


- CountDownLatch 是一个典型的例子。它是可变的，但是它的状态设计的很简单。你创建一个它的实例，如果计数到 0 进行处理，但是你并不能重复使用它。

- 最后需要说明的是，本文中的 Complex 并不适合在工业实际场景中进行使用，因为它处理四舍五入一些操作上并不严谨，只是起到举例说明的作用。

