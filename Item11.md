## Item11 当重写equals方法时通常也需要重写hashCode

- <font color="red">你要在每个重写equals方法类的重写hashCode。</font> 如果忘记做这一步，你的类将会违反hashCode的普遍规则，预防使用HashMap和HashSet时出现判断和预期结果不一样的情况。

##### 从对象规则中适配它们的规则：
- 当对一个对象反复的调用hashCode方法，应该返回相同的值，主要提供给equals方法来判断不同，如果是两个应用之间判断无需保证相同。
- 如果两个对象调用equals(Object)是相同的，在之后调用hashCode两个结果也必须是相同的数字。
- 如果两个对象调用equals(Object)不相同，那么两个对象调用hashCode方法会返回不同的值，程序员需要知道返回两个数字不同是因为它们不是同一个对象。

- <font color="red"> 当没有实现hashCode的方法也会带来相同的对象有可能不会返回相同的hashCode。 </font>两个不同对象的equals方法在逻辑上可能相同，但是对象的hashCode方法，它们是不同的个体。所以它们两个的hashCode看起来像两个不同的随机数这是基本规则。
- 比如像下面那样创建PhoneNumber的实例当做key存入到Map中

```
Map<PhoneNumber, String> m = new HashMap<>();
m.put(new PhoneNumber(707, 867, 5309), "Jenny");
```
-这个实例中，你可能会用m.get(new PhoneNumber(707, 867, 5309))来获取value Jenny, 但是实际上，它会返回null, 注意这两个PhoneNumber实例的情况相对比较复杂：首先它被存入到HashMap中，其次它会在存在的实例中进行检索。PhoneNumber调用失败的原因是它对hashCode进行重写从而导致获取时hashCode不相同，违反了hashCode的基本原则。get方法会从put到Map的不同的池子中去获取所以不会找到，即使两个实例在一个桶中，get方法大多数的情况下也会返回null，因为HashMap会对访问过的hash code进行缓存，如果没有匹配也不会再次进行检查。
- 修理这种情况最主要的就是重写PhoneNumber的hashCode方法。那hashCode应该如何实现呢？下面是反例，它不符合hashCode的基本原则不要考虑用这种方式实现。

```
@Override
public int hashCode() {
	return 42;
}
```
- 因为需要让hashCode返回相同, 所以粗暴的返回了相同的值。这会把对象放到一个桶中搞得一团糟，这样会使hash表退化成链表。程序运行时间会变得复杂，这在大型散列表中存在的是工作和不工作的区别。（因为那就只剩下链表结构没有了原有桶的设计）
- 好的实现对每一个不同的对象提供不同的hash code。有三部分关于hash code的规则。理想的情况下hash code都应该是不同的（相较于不同的对象）。
	- 1. 声明一个int类型的变量，并且初始化一个有意义的值c
	- 2. 在每个剩余有意义的字段中需要做以下内容
		- 该hash code和 c进行比较
			- 如果该字段是基本类型，计算Type.hashCode(f), 如果是包装类型就会返回f的类型
			- 如果字段是对象引用，那么会使用递归进行调用比对，递归调用hashCode,  如果比对很复杂也可以使用正则进行比对，就是值为空，那么会使用0或其他值(0相对来说更通用)
			-  如果字段是数组，应该遍历计算没一个元素的hash code,  如果没有元素是有效的使用Arrays.hashCode。
		- hash code c在第二步计算大概会返回：<font color="red">result = 31 * result + c </font>
	- 3. 返回结果 
- 当你完成对hashCode方法的重写，试着问一下自己是否每一个实例都拥有自己的hashCode。写单元测试去验证你的猜想(除非你使用自动的值来生成你的equals和hashCode, 这种情况下可以省略测试)。如果相同的实例有不同的hash code，那应该注意并修复这个问题。
- 你可以尝试从hash code的计算中获取参数。你可能忽略了某些字段。你必须要排除一些不需要使用的字段，或者你要承担违反hash code原则的风险。
- 在第二步中的乘法运算依赖字段的顺序，有很多处理乘法更好的方式。比如说，乘法会忽略掉String的hashCode方法，变换顺序后获得相等的hash code。选择31是因为它是一个奇素数，如果做乘法溢出的部分会进行丢失。因为乘法等于移位2位。它的好处是更简洁，31这个属性就可以很好的替换成移位和减少，这样的结构对日常运行更友好：<font color="red">31 * i == (i << 5) - i 。</font>现代虚拟机会自动进行优化。

```
// 常规hashCode方法
@Override
public int hashCode() {
	int result = Short.hashCode(areaCode);
	result = 31 * result + Short.hashCode(prefix);
	result = 31 * result + Short.hashCode(lineNum);
	return result;
}
```
- 因为上面说的是一个简单计算，只是在PhoneNumber实例中添加三个字段，它会保证相同的实例拥有相同的hash code, 在Java标准中这是一个很好的实现方式，并且也是一个消除不同的phone number在同一个桶中的好办法。
- 可以查看 Guava’s com.google.common.hash.Hashing [Guava].中更好的方式。
- Object类中提供了一个静态方法可以传入任意的参数并返回其hashCode，这种方式和正常的比较不会更快，因为它会创建一个数组并还要考虑装箱和拆箱的问题，写法类型下面这种

```
// 一行写完hashCode方法 - 平常的方法
@Override
public int hashCode () {
	return Objects.hash(lineNum, prefix, areaCode);
}
```
- 如果一个类是不可变的那么应该注意对这种类的hash code的处理方式，你可以考虑缓存hash code来解决每次调用都对它重新计算。如果你相信这个对象会大量使用hash code，那么你可以选择在创建的时候对hash code进行计算，或是对选择对它的创建使用<font color="red">懒加载。</font>来避免不必要的创建。大部分情况下懒加载的数据都是线程安全的（Item 83）。我们的PhoneNumber并不需要这么做，下面只是进行展示在字段是0时进行初始化

```
// hashCode方法在调用时进行缓存
private int hashCode;

@Override
public int hashCode() {
	int result = hashCode;
	if(result == 0) {
		result = Short.hashCode(areaCode);
		result = 31 * result + Short.hashCode(prefix);
		result = 31 * result + Short.hashCode(lineNum);
		hashCode = result;
	}
	return hashCode;
}
```
- <font color="red">不要试图移除重要的字段来提升hashCode方法的性能。</font>使用这种方式加快会导致维护它的 hash table 变得质量低下，你可能会遇到在一个集合中包含大量和你类中忽略的字段进行比对的情况。在这种情况下只会映射一部分 hash code，这也会使运行的时间变得更复杂。
- 这并不是一个假想的问题。在 Java2, String 的 hash 方法使用的是最多使用 16 个字符的空间，从第一个字符开始。对于拥有层级的名称集合，像是 URLS，这个方法就会展示出问题。
- <font color="red">不要具体指定出需要返回的 hashCode , 客户端不会依赖它，这样才会有更大的拓展空间。</font>很多在 Java 包中的类，像是 String 和 Integer , 会准确的指定返回的 hashCode 方法，这并不是一种很好的方式但被强加给了我们，它阻碍了在未来版本中对 hash 
 方法进行提升。如果你不进行指定 hash 方法、找到 hash 方法的漏洞或是找到更好的实现方式，可以在下个版本进行修改。
- 总结：在你重写 equals 方法时，hashCode 方法也要一并进行修改，或让你程序存在隐患不正常运行，你重写的 hashCode 方法必须符合 Object 
 所指定的基本原则，并且对不同的实例返回不同的 hashCode。只要稍加注意就可以很容易的完成，使用在 51页 的方法，一般 IDE 都会提供出符合规范的方法。
