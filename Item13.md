## Item13 重写clone是明智的

- 这个Cloneable接口(Item 20)标识的是这个是可以克隆的接口。不幸的是，它的期许是失败的。主要失败的原因是没有一个clone方法，并且Object的克隆方法也是protected的。你不能只因为它实现了一个Cloneable接口就对它进行调用放射方法，相对来说反射方法调用失败是因为你不能确保在调用clone方法时，它一定可以访问到(或已经进行重写？)。尽管它有一些瑕疵和其他问题，这种方法可以适当的进行使用。下面会告诉你一种更好的方式来进行使用。
- 那么Cloneable应该做什么，它里面应该包含什么方法？它确定对象实现行为：如果这个类实现了Cloneable, Obejct的clone对象返回所有字段的拷贝; 其他情况将会抛出CloneNotSupporedException。这是一种好的但是不典型的处理方式。通常，实现的接口说明应该对这个类做什么操作。在这个例子中，这种修改行为是对父类的一种保护。
- 尽管规范中不会说明，<font color="red">在实际的情况中实现Cloneable接口应该把clone方法进行正确的重写。 </font>为了达到这个目的，这个类和它全部的父类之间的关系应该是组合而不是强制在一起，是一种很薄的协议（or关联关系）。它返回的机制时易碎不稳定的。在语言之外创建会调用它的构造方法。
- 生成的clone方法时不稳定(软弱无力)的，在这里从Object指定复制：
- 创建并且返回当前复制的对象，它精确的意思是Object x的表示
	- x.clone() != x 应该返回true
	- x.clone().getClass() == x.getClass() 通常的情况都会将会返回true
	- x.clone().equals(x) 将返回true这个并不是绝对的需要
	- 在规定中，这个返回的对象需要在开始的时候进行克隆。所以有必要在之前调用super.clone。 

- 这个结构有些像构造链，除了它没有被强迫：这个类的clone方法并没有调用父类但是它调用了构造方法，它不会出现编译问题，但是当子类调用super.clone, 将会返回一个错误的类，它阻止子类进行正确的调用clone方法。如果一个类把clone更改成final的，是可以避免这种危险情况，子类也不会出现错误。final的类也不需要实现Cloneable。
- 假设你想实现一个正确clone方法在一个子类中，首先调用super.clone()。将会获得一个完全的源对象。如果参数中有不可更改的内容，可以对其进行一些特殊的处理，比如像在Item11中的PhoneNumber，<font color="red">需要注意的是不变的类不需要提供clone方法</font>因为它的拷贝不过是挥霍性能，在这里说的PhoneNumber clone方法就像下面：

```
// 克隆方法没有考虑可变状态
@Override
public phoneNumber clone() {
	try {
		return (PhoneNumber)super.clone();
	} catch(CloneNotSupportedException e) {
		throw new AssertionError(); // 不会发生
	}
}
```
- 为了让这个方法有效，PhoneNumber这个类应该重写Cloneable所提供的内容。虽然Object对象clone方法返回的是Object, 这个clone方法返回PhoneNumber。它应该是Java所提供的<font color="red">可改变的返回类型</font>, 如果是子类的话应该返回的是子类所重写的返回类型。返回应该并不是客户端所关注的。应该在返回super.clone返回子类重写的方法，这种才是正确的方式。
- 调用super.clone包含在try-catch代码块中，这是应为Object对象声明出它的clone方法会抛出CloneNotSupportedException, 它是一种被检查的异常，因为PhoneNumber实现了Cloneable接口，我们知道调用super.clone会返回正确的结果，它希望出现CloneNotSupportedException不会被检测到(Item71)。
- 如果对象中包含很多易变的字段，那clone方法提早放出是有灾难性的，举个例子，考虑Stack这个类Item7

```
public class Stack {

	private Object[] elements;
	
	private int size = 0;
	
	private static final int DEFAULT_INITIAL_CAPACITY = 16;
	
	public Stack {
		this.elements = new Object[DEFAULT_INITIAL_CAPACITY];
	}
	
	public void push(Object e) {
		ensureCapacity();
		elements[size++] = e; 
	}
	
	public Object pop() {
		if(size == 0) {
			throw new EmptyStackException();
		}
		Object result = elements[--size];
		elements[size] = null;
		return result;
	}
	
	// 确保不会是最后的元素
	private void ensureCapacity() {
		if(elements.length == size) {
			elements = Arrays.copyOf(elements, 2 * size + 1);
		}
	}
}	
```
- 假设你想给这个类实现Cloneable接口，那么直使用父类的super.clone方法，返回的Stack实例将会是成员变量合适的大小，但是该成员的大小和Stack中的数组大小有关。反之亦然修改时clone方法里和原内容应该是不变的。这时应当在返回的结果中抛出NullPointException。
- 这种情况像调用Stack的构造方法应当返回同一个对象。<font color="red">结果clone方法可以类比成Stack的构造方法；你必须确保它不会影响到原对象并且内部信息完全被克隆。</font> 为了使clone方法拥有Stack运行时一样的内容，它必须克隆其内部的参数，比较容易的方式就是去递归的拷贝内部信息。

```
// 克隆其易变的引用
@Override
public Stack clone() {
	try {
		Stack stack = (Stack) super.clone();
		result.elements = elements.clone();
		return result; 
	} catch (CloneNotSupportedException e) {
		throw new AssertionError();
	}
}
```

- 注意我们并不需要一直有elements.clone到Object[]的方法。它是在运行期进行克隆的，平时常用是进行拷贝副本，事实上它们是一个地址(或操作时操作的都是一个数组)。
- 如果一个成员变量是final的但被过早确定，那么后续将会被禁止对其更改，这是一个原则性的问题: 像是serialization, <font color="red">在Cloneable的构建中是不允许的，通常使用final修饰成员变量并且对可变对象不兼容，除了在例子中是安全的可变范围并可以将它克隆，为了使类可以被正常克隆，可能需要删除某些final修饰的成员变量。</font>
- 它并不是总可以满足所有情况它只是递归的去调用。比如你要写一个hash table的clone方法，hash table内部包含了一个桶里面是一个数组，每一个第一个entry的引用都是key - value 对。就像LinkedList实现的单列表

```
public class HashTable implements Cloneable {
	
	private Entry[] buckets = ... ;
		
	private static Class Entry {
		
		final Object key;
		
		Object value;
		
		Entry next;
		
		Entry(Object key, Object value, Entry next) {
			this.key = key;
			this.value = value;
			this.next = next;
		}
	}
	... // 剩余忽略
}
```

- 假设你只是递归克隆桶中内容，就像Stack做的一样

```
@Override
public HashTable clone() {
	try {
		HashTable result = (HashTable) super.clone();
		result.buckets = buckets.clone();
		result result;
	} catch (CloneNotSupportedException e) {
		throw new AssertionError();
	}
}
```

- 尽管这个clone方法有它自己的数组，和原内容由相同的链表，但是它们clone后的结果和原有内容的相同性是不确定的。去修复这个问题，你将要拷贝这个链表的每一个桶，这里就是基本方法：

```
// 对于多变的状态所采取的克隆方法
public class HashTable implements Cloneable {
	private Entry[] buckets = ...;
	
	private static class Entry {
		
		final Object key;
		
		Object value;
		
		Entry next;
		
		Entry (Object key, Object value, Entry next) {
			this.key = key;
			this.value = value;
			this.next = next;
		}
		
		// 递归的拷贝Entry的链表
		Entry deepCopy() {
			return new Entry(key, value, next == null ? null : next.deepCopy());
		}
	}
	
	@Override
	public HashTable clone() {
		try {
			HashTable result = (HashTable) super.clone();
			result.buckets = new Entry[buckets.length];
			for (int i = 0; i < buckets.length; i++) {
				result.buckets[i] = buckets[i].deepCopy();
			}
			return result;
		} catch (CloneNotSupportedException e) {
			throw new AssertionError();
		}
	}	
	... // 忽略
}

```

- HashTable的Entry内部类提供了递归拷贝的方法“deep copy”。这个克隆方法分配的大小和内容和源内容相同。每个Entry对象会递归的调用自身的拷贝方法。当时这种方法并不是最好的方法，因为如果列表过长的情况下会产生栈溢出，可以使用迭代的方式来代替。

```
// 把调用的Entry当做首个进行迭代拷贝
Entry deepCopy() {
	Entry result = new Entry(key, value, next);
	for (Entry p = result; p.next != null; p = p.next) {
		p.next = next Entry(p.next.key, p.next.value, p.next.next);
	}
}
```
- 最后确定的过程是先调用super.clone()方法拷贝初始的值，然后在按照内部的引用生成对应的对象。如果想HashTable那样，还需要初始化一个和源相同的桶，并使用一个方法将它们全部克隆。这种操作时一种明智高效的做法，它没有直接在对象内部进行克隆。它与Cloneable操作是有冲突的，因为它只是对对象中所有值进行了复制。
- 像是一个构造方法，clone重写时不能在下面调用构造方法(Item19)。如果克隆方法时在子类进行重写的，那么子类有可能在自己的clone方法中修复状态，所以对put(key, value)就没什么好说的了
- Object对象的clone方法会抛出CloneNotSupportedException, 但是重写方法并不是必须的，<font color="red">共有的clone方法应该忽略抛错，</font>就像方法不会检查异常一样进行使用(Item 71)。
- 当你要对一个类继承时你有两个选择（Item19）,无论你选择哪一个，这个将不会实现Cloneable。你可以模仿Object中的克隆方法声明抛出CloneNotSupportedException。这个由子类自由选择是否这样做，你也可以直接抛出异常像下面一样实现：

```
// 对这种情况不支持克隆
@Override
protected final Object clone() {
	throw new CloneNotSupportedException();
}
```
- 下面有几点需要注意的，如果写一个线程安全的类，那么它的clone方法一定要是synchronized, 就想一些其他的方法（Item78）。Object对象的clone方法不是synchronized的。如果想要安全的实现需要自己添加，并在方法中调用super.clone()
- 总结，当需要返回自己的情况类可以直接实现Cloneable接口。这个方法首先会调用super.clone, 然后修复一些需要被修复的字段（需要被克隆），通常，是对易变的属性从“内部”进行更换，还有对对象进行拷贝。它们会递归的进行调用，这里并不是总要这样做。如果对象中的基本成员都是不可改变的，那么它就并不需要修复。这里的异常规则主要是说，一个字段或者唯一的ID，它的基础字段是不需要改变的那就不需要进行修复。
- 这些繁琐的内容都是必要的么？如果你继承一个类并且准备实现Cloneable。你可以选择实现一个好的clone方法。其他更好的是直接提供对这个对象的拷贝。<font color="red">接近好写的方式是拷贝构造方法或是提供一个拷贝工厂。</font>拷贝构造时需要简单的携带一个参数这个类包含它的构造，下面是例子

```
// 拷贝构造
public Yum(Yum yum) {....};

拷贝工厂是一个静态工厂(Item1)类似拷贝一个构造方法
// 拷贝工厂
public static Yum newInstance(Yum yum) {...};

```
- 拷贝构造方法和静态工厂接近于Cloneable/clone：它们并没有风险。它们也不会收到clone方法的约束，也不会检查抛出异常。
- 而且，在构造方法和工厂传入参数时也可以传入接口类型，这样会变得更灵活，在不同情况有不同的选择。