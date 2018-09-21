### Item 16 在公共类中，提供访问字段的方法，不要把属性设置成public

- 在某些情况可能遇到一些充满坏味道的代码

```
// 坏味道类中的属性不要修饰成 public
class Point {
	public double x;
	public double y;
}
```
- 因为这些成员变量会被直接访问，这（Item 15）中提到的封装不会有什么好处。不要不修改，把提供出方法并且修改时直接修改方法。获取方法更改成 getter ，赋值方法更改成 setter。

```
// 封装数据的获取和调整
class Point {
	private double x;
	private double y;
	
	public Point(double x, double y) {
		this.x = x;
		this.y = y;
	}
	
	public double getX() {
		return x;
	}
	
	public double getY() {
		return y;
	}
	
	public void setX(double x) {
		this.x = x;
	}
	
	public setY(double y) {
		this.y = y;
	}
}
```
- 无疑这样可以正确的进行访问：<b>如果一个类想在外面的包中进行访问，提供访问访问无疑是一种更好的选择。</b>因为这样可以保证方法在修改内部实现的灵活性。如果使用 public 修饰成员变量，在更改时就会过于依赖客户端全部进行修改，因为它需要更改所有分步在被客户端调用的地方。
- 然而，在类如果是 package - private 或是 内部 private 修饰的类时，对成员变量并没有特殊的要求 - 假设在抽象类中已经做了一些适当的工作。使用存储方法来提供获取会显得不那么乱，都在提供的类中定义在客户端需要的地方进行调用。这么做的主要原因是要把更改限制到一个较小的范围，提供方法访问主要是为了把更改限制在提供类中，在内部的 private 修饰的类也会被限制到外部类中。
- 在 Java 平台中有几个类对成员变量提供的直接访问。比较突出的是在 java.awt 包中的 Point 和 Dimension。不应该盲目的进行模仿，它们应该考虑这么做产生不好结果的警告。就像是 Item 67, 它揭示了 Dimension 目前还存在的问题。
- 在类中直接提供对成员变量的访问无论何时都不是一个好想法，如果成员变量不是不可变的会产生副作用。你不能更改内部，这样的类外部不能修改它的 API , 并且当有人使用时不能添加一些辅助操作，但是你可以强迫它不改变。比如说这个类提供时间：

```
// 提供不可改变的成员变量 - 不可靠
public final class Time {
	private static final int HOURS_PER_DAY = 24;
	private static final int MINUTES_PRE_HOUR = 60;
	
	public final int hour;
	public final int minute;
	
	public Time() {
		if(hour < 0 || hour >= HOURS_PRE_DAY) {
			throw new IllegalArgumentException("Hour: " + hour);
		}
		if(minute < 0 || minute >= MINUTES_PRE_HOUR) {
			throw new IllegalArgumentException("Min: " + minute);
		}
		this.hour = hour;
		this.minute = minute;
	}
	
	... // 其它内容
}

```

总结，在公开的类中永远也不要直接暴露出成员变量。对于提供不可改变的成员变量它有较少的伤害尽管仍然有问题。有时我们在类是 package - private 或内部类是 private 修饰级别的时候，应该根据是否可变动态进行决定是否提供公开的成员变量。