### Item 18  推荐组成拒绝继承

- 对代码进行重用继承是一种强有力的方法，但通常它并不是最好的选择。如使用不恰当，会把整个软件构成变得脆弱。安全的使用继承最好在同一个包内，子类和超类由同一个程序员进行处理。安全的使用继承的情景是有明确的需要在原有内容进行拓展（Item 19）。继承没有普通类之间的边界，然而这么做是危险的。需要注意的是这里指的继承是（一个类继承另一个类），而不是使用接口的方式进行实现。
- **继承违反了类的封装性 【Snyder86】。**换句话说子类的实现依赖于父类所提供适合的方法。如果父类实现随着发布而改变，但是子类会破坏它的结构。所以子类必须随着父类更改而更改，除非设计中有拓展使用继承的目的。
- 为了变得更具体，会采用 HashSet 进行举例，下面是 HashSet 的变体。

```
// 破坏 - 不适合的继承
public class InstrumentedHashSet<E> extends HashSet<E> {
	// 添加元素的数量
	private int addCount = 0;
	
	public InstrumentedHashSet() {
	
	}

	public InstrumentedHashSet(int initCap, float loadFactor) {
		super(initCap, loadFactor);	
	}
	
	@Override
	public boolean add(E e) {
		addCount++;
		return super.add(e);
	}
	
	@Overrider
	public boolean addAll(Collection<? extends E> c) {
		addCount += c.size();
		return super.addAll(c);
	}
	
	public int getAddCount() {
		return addCount;
	}
}
```

- 这个类看起来是明智的，但是它并不能正常工作。假设我们使用 addAll 方法添加三个元素。我们创建的 list 采用 静态工厂方法 List.of 创建，它是 Java 9 中新增加的方法；如果你使用的是之前的版本，那么可以使用 Arrays.asList 方法：


```
InstrumentedHashSet<String> s = new InstrumentedHashSet<>();

s.addAll(List.of("Snap","Crackle","Pop"));
```

- 我们期望 getAddCount 方法在这时可以返回 3。但是它返回的是 6. 为什么会产生错误？在 HashSet 的 addAll 方法它是在父类方法的基础上进行覆盖实现，并在最后调用了 super 的方法，这样导致每一次添加的时候，都会在父类在一次增加一次数量，所以会返回 6。
- 我们可以修复子类实现 addAll 产生错误的方法。当它可以正常的工作，它会依赖合适的方式像在 HashSet addAll 方法中基于 add 方法一样。它自己使用实现的详细内容。不能保证每一个 Java 版本的实现都是相同的，所以得出 InstrumentedHashSet 是脆弱的。

- 想一种更好的方式实现 addAll 方法去迭代指定的集合，对每一个元素都调用 add 方法。这样就不会使用到 HashSet 的 addAll 方法，但是这并不能解决我们遇到的全部问题。因为这样可能会导致大量的子类都会使用自己的实现。因为它们是不同的，时间，错误的倾向和性能方面存在的问题。并且这些子类很难访问到父类私有的成员变量。

- 对于子类来说基类可能在后续的版本中更改方法也是导致其脆弱的原因。假设程序依赖的集合是安全的它们都插入到相同的集合中并且满足一些断言。需要在插入之前添加一些判断。直到父类添加新方法之前都可以很好的进行工作。因为有可能在调用时出现非法的操作，如果它在子类没有进行重写，那么就不会出现假设的问题。这种形式的安全漏洞一定要被修复，比如说集合框架中的 Hashtable 和 Vector 被重新使用时。

- 这两个问题都源于**重写方法**，你可能会想只继承方法并只会添加新的方法不会覆盖之前的方法是安全的。采用这种延长方案会更安全，但并不能说没有风险。如果在父类后续的版本中进行更新，你运气很差正好遇到名字相同，但是返回值不同的情况，你的子类将会被限制编译。如果你把你的方法更改成和父类相同的返回值，那么你现在就是将它重写了，所以前面说的问题也会随之而来。这时并不能保证两个方法对实现的期望是一样的。

- 幸运的是，这里有一个方法可以避免上面描述的全部问题。替换继承一个已存在的类，给听你一个新的类、一个私有的成员变量，用它来替代已存在的类。这个设计叫做组成，用组成新的一个实例来替换已存在的类。每一个实例会调用一直的方法来替代继承方法返回。这是一个转发，在方法中进行转发。这样处理程序很健康，并且不会依赖子类的实现。在添加新方法的时候，并不会冲撞已有的方法。下面是采用这种方式来替代 InstrumentedHashSet 中存在的情况。

```
// 包装类 - 使用组成替代继承
public class InstrumentedHashSet<E> extends ForwardingSet<E> {
	
	private int addCount = 0;

	public InstrumentedSet(Set<E> s) {
		super(s);
	}

	@Override
	public boolean add(E e) {
		addCount++;
		return super.add(e);
	} 

	@Override
	public boolean addAll(Collection<? extends E> s) {
		addCount += c.size();
		return super.addAll(c);
	}

	public int getAddCount() {
		return addCount;
	}

}

// 可重复使用的转发类
public class ForwardingSet<E> implementd Set<E> {
	
	private final Set<E> s;

	public ForwardingSet(Set<E> s) {
		return this.s = s;
	}

	public void clear() {
		s.clear();
	}

	public boolean contains(Object o) {
		return s.contains(o);
	}

	public boolean isEmpty() {
		return s.isEmpty();
	}

	public int size() {
		return s.size();
	}

	public Iterator<E> iterator() {
		return s.iterator;
	}

	public boolean add(E e) {
		return s.add(e);
	}

	public boolean remove(Object o) {
		return s.remove(o);
	}

	public boolean containsAll(Collection<?> c) {
		return s.containsAll(c);
	}

	public boolean addAll(Collection<? extends E> c) {
		return a.addAll(c);
	}

	public boolean removeAll(Collection<?> c) {
		return s.removeAll(c);
	}

	public boolean retainAll(Collection<?> c) {
		return s.retainAll(c);
	}

	public Object[] toArray() {
		return s.toArray();
	}

	public <T> T[] toArray(T[] a) {
		return s.toArray(a);
	}

	@Override
	public boolean equals(Object o) {
		return s.equals(o);
	}

	@Override
	public int hashCode() {
		return s.hashCode();
	}

	@Override
	public String toString() {
		return s.toString();
	}

}

```

- 这样设计 InstrumentedSet 可以拓展使用 Set 接口，它使用的是 HashSet 类。这种设计代码很健壮，并且灵活性较高。 InstrumentedSet 类有一个构造方法，可以指明 Set 的类型。这种是可以避免像继承存在多个相同的方法，但功能相似的替代方案。

**实现例子**

```
Set<Instant> times = new InstrumentedSet<>(new Tree<>(cmp));
Set<E> s = new InstrumentedSet<>(new HashSet<>(INIT_CAPACITY));	 
```

- 这个方法可以使用临时方法来进行替换

```
static void walk(Set<Dog> dogs) {
	InstrumentedSet<Dog> iDogs = new InstrumentedSet<>(dogs);
	... // 使用iDogs 替换 dogs
}
```

- InstrumentedSet 知道它是一个包装类，因为该类中都存在 Set 实例。它就像装饰器模式【Gamma95】, 因为它装饰了一个 Set 到类中。有时会将组合和转发进行松散的委托。从技术上来讲，它并不是委托，除非包装通过他自己去包装对象。

- 包装类很少是一种不利条件。像是包装类并不适合使用**回调框架**。因为一个类并不知道它的包装类是哪一个。这就想 SELF 问题。 有些人会担心包装类的使用。每一次都需要些一个包装类很麻烦，但是 Guava 已经提供了有关集合的所有包装类。

 
- 继承只是对于子类来说提供合适的方法，但真正的实现还是在子类。 B 继承于 A 它们是有关联的两个类。如果你有一个 B 继承于 A，问你自己一个问题：每一个 B 都是 A 么？如果你不能准确的回答这个问题，那么 B 就不应该继承与 A。如果这个问题是否定的，那么 B 应该是一个私有的成员变量放到 A，并且暴露出不一样的 API : A 并不是 B 一定需要的部分，只是实现和其有关。

- 这里对于 Java 平台来说已经违反规则了。举个例子，stack 它不是一个 vector，因此 Stack 不应该继承 Vector。同理，propertry 列表它并不是一个 hash 列表，所以 Properties 不能继承 Hashtable。在这两种情况里组合更可取。

- 如果你使用继承，那么组合也是合适的。你不需要暴露实现的详细信息。由此产生的 API 和原有的方法进行关联，永远不要忽视使用你类中方法所产生的性能问题。通过慎重考虑暴露内部组件，从而让客户端直接进行访问。这样做可以避免一部分误导的情况。如果 p 不使用 Properties 实例，那么 p.getProperty(key) 可以从 p.get(key) 中返回不同的结果：前一种方法考虑了默认值，后面的方法来自 Hashtable, 如果子类进行重写有可能腐蚀不变量。在这里的 Properties，设计的是字符串的 key value 结构，因为直接访问下面的 Hashtable 允许它不变并进行验证。因为不能保证 Proerties 中的值不会进行改变，所以会造成问题。


##### 总结

- 继承是强力的，但是它会产生一些问题。只有当子类和父类真正相同类型时，才是适合使用的时候。要不然，子类如果和父类在不同的包，会出现很多不可控的情况。想要解决上述问题，使用组合和转发来替代继承，尤其是采用合适的接口去实现包装类的实现。包装类不仅比使用子类更健壮，也更强大。
