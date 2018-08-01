## Item12 大多数情况需要对toString方法进行重写
- 虽然Object已经提供了toString方法，但通常返回的东西并不是你想看到的。它有类型跟上@在跟上16进制的hash code组成的。就像这样：PhoneNumber@163b91。生成的信息读取相对过于简洁。所以最好的办法就是重写它。
- 虽然它并不需要像遵守equals和hashCode规则一样的遵守规则（Item10、Item11），<font color="red">提供一个好的toString方法不管读取更符合自己的意愿，调试也更加方便。</font> 当使用print或是println方法打印对象时会自动调用对象的toString方法，或是断言或是debug都会起到相同的效果，如果你复写的有问题可能看到的结果就不尽人意。
- 如果你给PhoneNumber提供一个好的toString方法, 输出方便找出问题的信息, 使用可以就像下面的方式进行使用

```
System.out.println("Failed to connect to" + phoneNumber);
```

- 不论是否重写toString程序员都应该输出类似上面方便调试的信息，尤其是在集合中打印尤为重要，在打印map时你更喜欢“{Jenny=PhoneNumber@163b91}”还是"{Jenny=707-867-5309}"?
- <font color="red">在实际使用中，toString方法应该返回全部的对象信息， </font>就像是直接展示出phone number的实例的全部信息。如果数量过多或是无用的信息重写内容可以不包含。
- 可以使用断言来判断预期和最后返回的结果是否一致
- 当你实现toString方法的时候你要就考虑如何实现，无论是格式化还是直接返回这个值。比较好的方式是指定一种规范，应该对于这个对象来说实现比较方便的阅读的方法。
- <font color="red">无论如何当你要去指定格式的时候，你都要输出对于你这个对象相对简洁的内容。 </font>

##### 下面是PhoneNumber在Item11中的例子
```
@Override
public String toString() {
	return String.format("%03d-%03d-%04d", areaCode, prefix, lineNum);
}
```
- 如果你不考虑进行格式化，看起来可能像下面这样

```
/**
* Returns a brief description of this potion. The exact details * of the representation are unspecified and subject to change, * but the following may be regarded as typical:
*
* "[Potion #9: type=love, smell=turpentine, look=india ink]" */
   @Override public String toString() { ... }
```

- 在生产如果输出没有格式化的内容，可能开发人员都会进行吐槽
- <font color="red">无论如何toString方法都应该返回重要的参数。 </font>
- 静态类和枚举不需要重写toString方法，静态因为不会使用到，枚举提供了更好的重写方式所以这两个都不需要重写方法。将toString方法重写在抽象类中子类会输出公共参数，就像集合一样，toString的实现写到了抽象类中。
- 谷歌开源的AutoValue设备，就想大多数IDE中的实现，它重写的toString方法会把全部字段进行重写输出，可能生成的方法不太适合PhoneNumber(像是在phone number中有标准的输出)。但是它会全部进行输出。
- 总结，在你的每一个都要重写Object对象的toString方法，除非父类已经解决了这个问题。它将会更有助于debugger。返回需要能简洁的描述出这个类中重要的信息，并给它进行按照舒适的结构进行输出。