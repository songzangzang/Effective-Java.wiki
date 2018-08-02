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
- 为了让这个方法有效，PhoneNumber这个类应该重写Cloneable所提供的内容。虽然Object对象clone方法返回的是Object, 这个clone方法返回PhoneNumber。