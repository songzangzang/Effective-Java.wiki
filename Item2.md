## Item2 考虑当拥有很多构造方法时使用构造器

- 静态工厂和构造方法都是有极限的：它们在拥有很多可选择的字段时不能很好的进行拓展。考虑类可以像包装的食品一样分类展示出营养指标。它们只需要很少一部分得成员-服务大小，服务都包含在内（这里说的应该是含有很多构造方法）并且有大于20的选择参数-过于肥胖，转换很肥大，转换很肥大，胆固醇超标，诸如此类。很多产品拥有的只拥有一小部分成员参数。

#### 可伸缩模式
- 怎么样排序构造方法或者静态工程来写我们的类文件？通常，程序设计需要使用<font size="3" color="red">可伸缩构造模式</font> ，当你提供一个一个构造器它只有必须的请求参数，其他拥有一个可选的参数，第三个拥有两个可选的参数，诸如此类，最后构造器含有全部可选参数，就像下面的练习一样，有四个可选参数

```
// 可伸缩模式 - 不能很好的进行拓展
public class NutritionFacts {
	
	private final int servingSize;
	
	private final int servings;   //required
	
	private final int calories;   //required
	
	private final int fat;  //optional
	
	private final int sodium;  //optional
	
	private final int carbohydrate; //optional
	
	public NutritionFacts(int servingSize, int servings){
		this(servingSize, servings, 0);
	}
	
	public NutritionFacts(int servingSize, int servings, int calories) {
		this(servingSize, servings, calories, 0);
	}
	
	public NutritionFacts(int servingSize, int servings, int calories, int fat){
		this(servingSize, servings, calories, fat, 0);
	}
	
	public NutritionFacts(int servingSize, int servings, int calories, int fat, int sodium){
		this(servingSize, servings, calories, fat, sodium, 0);
	}
	
	public NutritionFacts(int servingSize, int servings, int calories. int fat, int sodium, int carbohydrate) {
		this.servingSize = servingSize;
		this.servings = servings;
		this.calories = calories;
		this.fat - fat;
		this.sodium = sodium;
		this.carbohydrate = carbohydrate;
	}
}

```
- 当你想要创建一个实例，使用全部包含全部参数的构造方法来创建最短的写法：

```
	NutritionFacts cocaCola = new NutritionFacts(240, 8, 100, 0, 35, 27);
``` 

- 这种构造方式除了必要的请求参数还会有很多你不想添加的参数添加，但是你只能被迫的添加这些参数，下面这种方式跳过这些参数编程达成0脂肪。六个参数看不出很差劲，等到参数多了的时候就会明显的看出来。
- 在短的时候，使用可伸缩的构造模式工作，但是当参数多了的时候会对客户端阅读和使用造成困难。如果想知道每个参数的意思还需要一个一个小心的找出来。如果类型相同并且有很多参数很容易会造成bug。如果使用的人倒置了两个类型的相同的参数，那么编译会出现问题，在程序运行时会出错（Item51）。

#### Java Bean模式
- 当有很多可选参数时，我们也可以使用JavaBean的构造模式，使用无参构造函数进行构建，使用set方法传入需要的参数和不需要的参数。

```
// JavaBean模式 - 对可变性方面支持较好
public class NutritionFacts {
	// 参数初始化默认值
	private int servingSize = -1; // 需要没有默认值
	
	private int servings = -1; // 需要没有默认值
	
	private int calories = 0;
	
	private int fat = 0;
	
	private int sodium = 0;
	
	private int carbohydrate = 0;
	
	public NutritionFacts() {};
	
	// Setters
	......
}
```
- 这种模式没有可伸缩构造模式存在的缺点，它非常简单，但是有些啰嗦，并且很容易读取返回的值。

```
NutritionFacts cocaCola = new NutritionFacts();
cocaCola.setServingSize(240);
cocaCola.setServings(8);
cocaCola.setCalories(100);
cocaCola.setSodium(35);
cocaCola.setCarbohydrate(27);
```

- 很不幸，这种模式它自己存在一直很严重的问题。因为构造调用都是分离的，一个JavaBean在使用构造器构建后可能出现状态不一致。这是不能有效的检查内容一致性的问题，这种不好标记不可变(Iteam17),  在线程中很难保持一致性。
- 它应该减少自己的不利条件，在为完成时应该把它进行冻结，这种在现实中很少使用，而且在调用时不能保证初始化方法在它之前进行调用。

#### 构造者模式
- 幸运的是，还有第三种选择，它更有可读性并且在安全方面有保证，它来自构造者模式【Gamma95】。而不是直接制造想要的对象。<font size="3" color="red">客户端调用一个构造器（或静态工厂）包含全部需要的参数和获取builder对象。当客户端调用buidler对象去set每一个需要的可选参数就想调用set方法。最后，这个客户端调用一个无参数的构造方法去生成对象</font> 它典型是不变的，构造者是典型的静态内部类(Item24)。下面是具体构造方式

```
// 构造者模式
public class NutritionFacts {

	private final int servingSize;
	
	private final int servings;
	
	private final int calories;
	
	private final int fat;
	
	private final int sodium;
	
	private final int carbohydrate;
	
	public static class Builder {
		// 需要的参数
		private int servingSize;
		private int servings;
		
		// 可选参数设置默认值
		private int calories = 0;
		private int fat = 0;
		private int sodium = 0;
		private int carbohydrate = 0;		
		
		public Builder (int servingSize, int servings){
			this.servingSize = servingSize;
			this.servings = servings;
		}
		
		public Builder calories (int val) {
			calories = val;
			return this;
		}
		public Builder fat (int val) {
			fat = val;
			return this;
		}
		public Builder sodium(int val){
			sodium = val;
			return this;
		}
		
		public NutritionFacts build() {
			return new NutritionFacts(this);
		}

	}
	
	private NutritionFacts (Builder builder) {
		servingSize = builder.servingSize;
		servings = builder.servings;
		calories = builder.calories;
		fat = builder.fat;
		sodium = builder.sodium;
		carbohydrate = niolder
	}
	
}
```

- NutritionFacts 这个类是不变的，所有参数的默认值都管理在一个位置，这个builder方法添加的时候会返回它自己是一个调用链，看着是一个流畅的的api，下面的客户端调用时的例子

```
NutritionFacts cocaCola = new NutritionFacts.Builder（240，8).calories(100).sodium(35).carbohydrate(27).build();
```
- 这种方法很容易进行添加，很容易阅读，这种方式和Python和Scala很像。
- 这种方式很容易进行对代码进行检查不管是添加方法还是最后的构建方法，要注意对非必填参数进行过滤，还要确保参数都应该来自Builder（Item50), 如果检查失败应该抛出IllegalArgumentException(Item72)详情进行描述具体信息（Item75）。
- 构造者模式很适合有层阶的类。使用平行层阶进行构建，每一次都相当一此嵌套。抽象类拥有抽象的构造者;具体的类有具体的构造者。举个例子，考虑一个抽象类提供底层获取各种pizza的方法。

```
// 符合类层阶的构造者模式
public abstract class Pizza {
	
	public enum Topping {HAM, MUSHROOM, ONION, PEPPER, SAUSAGE}
	
	final Set<Topping> toppings;
	
	abstract static class Builder<T extends Builder<T>> {
		EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
		public T addTopping(Topping topping) {
			toppings.add(Objects.requireNonNull(topping));
			return self();
		}
		abstract Pizza build();
		// 子类型必须复写这个方法返回“this”
		protected abstract T self();
	}
	Pizza(Builder<?> builder) {
		toppings = builder.toppings.clone(); // Item50	
	}
}
```
- 抽象类只是保证可以链式调用，下面是子类真正的实现

```
public class NyPizza extends Pizza {
	
	public enum Size{SMALL, MEDIUM, LARGE}
	
	private final Size size;
	
	public static class Builder extends Pizza.Builder<Builder> {
		private final Size size;
		
		public Builder(Size size){
			this.size = Objects.requireNonNull(size);
		}
		
		@Override 
		public NyPizza build() {
			return new NyPizza(this);
		}
		
		@Override
		protected Builder self() {
			return this;
		}
		
	}
	private NyPizza (Builder builder){
		super(builder);
		size = builder.size;
	}
}

public Calzone extends Pizza {
	
	private final boolean sauceInside;
	
	public static class Builder extends Pizza.Builder<Builder> {
		
		public Builder sauceInside() {
			sauceInside = true;
			return this;
		}
	
		@Override
		public Calzone build () {
			return new Calzone(this);	
		}
	
		@Override
		protected Builder self() {
			return this;
		}
	
	}
	
	private Calzone(Builder builder) {
		super(builder);
		sauceInside = builder.sauceInside;
	}

}

```
- 调用示例

```
NyPizza pizza = new NyPizza.Builder(SMALL).addTopping(SAUSAGE).addTopping(ONION).build();

Calzone calzone = new Calzone.Builder().addTopping(HAM).sauceInside().build();
```

- 我们可以根据传入的类型来返回，这么做代码很灵活，构造者模式并不是没有缺点，它的缺点是每次创建对象都需要创建Builder对象，这么做会影响性能，但是在多个参数的情况下，构造者模式对代码的维护会更加清晰，注意在可伸缩模式的情况下如对性能没有过分要求，构造者也不失为是一种更好的选择
- 构造者模式相比JavaBean来说也更加安全(对于数据同步的时候)




