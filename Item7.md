### Item 7 消除废弃的对象引用
- 如果你使用的语言需要手工进行内存管理，就像C或C++, 对于Java这种有垃圾回收的语言，你的对象不需要时候得时候会自动被回收。当你第一次使用的时候，会觉得像魔术一样不可思议。你并不需要考虑如果对内存进行管理，这么说也并不是完全正确。
- 思想下面对stack简单的实现

```
// 你可以发现内存溢出么？
public class Stack {
	
	private Object[] elements;
	private int size = 0;
	private static final int DEFAULT_INITIAL_CAPACITY = 16;
	
	public Stack () {
		elements = new Object[DEFAULT_INITIAL_CAPACITY];
	}
	
	public void push (Object e) {
		ensureCapacity();
		elements[size++] = e;
	}
	
	public Object pop() {
		if (size == 0){
			throw new EmptyStackException();
		}
		return elements[--size];
	}
	
	/**
	 *  每次进行判断，如果是最后一个进行扩容
	 *
	 */
	 private void ensureCapacity () {
	 	if (elements.length == size) {
	 		elements = Arrays.copyOf(elements, 2 * size + 1);
	 	}
	 }
	 
}
```

- 对这个程序没有明显的错误(但是可以看Item29基本版本)。你可以全力进行测试，测试结果会通过运行，但是会存在一个潜在的问题，这个问题就是<font color="red">内存泄漏。</font>它的性能会因为垃圾回收机制多次运行而逐渐减少。极端的情况会产生OutOfMemoryError异常。
- 那么是怎么产生内存溢出的？如果栈在增长然后减少，栈会爆掉这样就无法进行垃圾回收，即使程序对堆栈没有更多的引用，那是因为栈中对象的引用过时了。数组的活动范围应该小于总长度。
- 修复这个问题的方法很简单：把引用置为null

```
public Object pop () {
	
	if(size == 0) {
		throw new EmptyStackException();
	}
	Object result = elements[--size];
	elements[size] = null; //消除废弃的依赖
	return result;
}
```

- 置为null的好处是取消了引用关系，程序会失败立即返回NullPointerException, 而不是静静的出错运行。它总能快速的检查出编译错误。
- 当程序员第一次遇见这种问题，他们可能会过度操作每次操作后都置为null。这种也是不可取的，没必要把程序弄得很乱。<font color="red">取消对象应当是异常而不是规范</font>好的办法是有变量记录是否超出范围。定义后会发现规定的范围(Item57)。
- 那么什么时候需要更改成null引用？它在什么时候可能会受到内存泄漏的影响? 有个储存池里面包含的所有的元素数组(里面存储的并不是对象而是引用关系)。这些元素的可用范围是在数组中分配，在数组外都是自由的。垃圾回收器并不知道这些；对于垃圾回收来说存在于元素数组中是有同等有效的，所以需要手动设置为null。
- 通常来说，<font color="red">不管类管理是否只是自己的内存，程序员都需要警惕内存溢出。</font>无论是否有效，对象引用都需要被置空。
- <font color="red">另一种内存溢出的情况是缓存。</font>一旦你把一个对象存入到缓存中，很容易在长时间不使用的情况忘记它，有几个方法能解决这种问题。如果你很幸运在外部有指向它操作的引用，那么可以将它进行删除。
- 更普遍的是，缓存的生命周期没有很好的定义，随着时间推移这种数据变得越来越没有意义。在这种情况下，应该偶尔进行清理。也可以使用后台线程来进行处理清理(比如使用ScheduledThreadPoolExecutor)或是重新进行更新。使用LinkedHashMap中的removeEldestEntry方法。你直接可以使用java.lang.ref <font color="blue">???</font>
- <font color="red">第三种内存溢出的来源是监听器和其他回调。</font>如果你实现api中有监听的方法，但是没有对长时间回调无响应进行设置，那么也会出现类似的问题。
- 内存溢出通常是对象丢弃失败，或是在系统中存在过长时间。它们通常需要仔细检查代码或是使用查看堆相关配置的工具才能发现。因此，可取的是先预测问题在它们产生之前阻止它们产生。