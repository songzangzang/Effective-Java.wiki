### Item5 - 推荐依赖注入资源
- 一些类依赖一个或多个资源。举个例子，拼写检查时需要依赖字典 。

##### 静态工具类(Item 4)这种不是通用的。

```
// 不恰当的是由静态公共方法 -  不能更改&不能验证
public class SpellChecker {
	
	private static final Lexicon dictionary = ...;
		
	private SpellChecker() {}; // 不需要实例化
	
	public static boolean isValid(String word){...};
	
	public static List<String> suggestions(String typo){...};
}
```
##### 同样，使用单例模式也不是通用的(Item 3)

```
// 不恰当使用单例 - 不能更改&不能验证
public class SpellChecker {
	
	private final Lexicon dictionary = ...;
	
	private SpellChecker(...){};
	public static INSTANCE = new SpellChecker(...);
	
	public boolean isValid(String word){...};
	public List<String> suggestions(String typo){...};
}	

```
- 这两种实现方式都不尽人意，因为它们假设的都是一个词典进行使用。在实践中，每一种语言都有它对应的字典，并且制定的词汇也会有指定的词典。同时，也需要一个特定的词典进行测试。这是一厢情愿的想法大多数时间中一本词典就够了。
- 你可以尝试在拼写检查中添加一个词典的字段来对应多个词典并提供方法来对它进行更改。但是这样操作容易产生错误，在并发时会出现问题。<font color="red">静态工具类和单例都是不合适的，应该在底层来维护需要的资源，</font>这种操作叫做依赖注入：词典是拼写检查的依赖，在创建拼写检查的时候会将它注入。

```
// 依赖注入提供灵活性和可测试性
public class SpellChecker{
	
	private final Lexicon dictionary;
	
	public SpellChecker(Lexicon dictionary) {
		this.dictionary = Objects.requireNonNull(dictionary);
	}

	public boolean isValid(String word){...};
	public List<String> suggestions(String typo){...};
}
```

- 依赖注入很简单，但是有很多程序员使用多年都不知道它的名称。当拼写检查类只有一个资源时（一个词典），对应任意的资源这种结构可以使用图表来进行表示。保持不变性(item 17), 所以多个客户端可以分享依赖的对象(建设客户端需要的是相同的资源)。依赖注入适用于构造器，静态工厂（Item 1）和构造者(Item 2)。
- 可以使用资源工厂来资源传递给构造器。一个工厂多次根据类型创建实例。这类工厂叫做工厂方法模式【Gamma95】。在Java8中提供了Supplier<T>接口，它很好提供了工厂方法。方法在使用时会强迫Supplier<T>使用统配类型（item 31）去允许客户端通过工厂来创建其他子类或指定类型。举个例子，这个方法携带一个马赛克使用客户端提供的工厂去创建。

```
Mosaic create(Supplier<? extends Tile> tileFactory){...}	
```

- 虽然依赖注入大大增强了灵活性和可测试性，但是它会使大的项目结构变混乱。可以通过依赖注入框架来解决这种问题。
- 就想是Dagger, Guice,或是Spring。使用这些框架远远早于这本书所讲的这部分内容，但是这些琐碎的点很适合来设计这些框架的API。
- 简单说，不要使用单例或静态工具类去实现一个类它依赖一个或多个资源这样会有不好的影响，并且不要创建一些资源词典。通过资源，或是工厂来创建它们，在构造器（或是静态工厂或是构造者)。对类来说依赖注入会非常大的提供灵活性和可测试性。