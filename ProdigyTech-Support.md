# Prodigy Tech 支持

### 热空气输入仓

- ##### 特性

  热空气输入仓支持输入奇才妙械的热空气。

  与其他机器一样从下方输入，并且会将没消耗完的热空气从上面输出。

  在输入热空气的时候材质会变化。

- ##### Usage 用法

  热空气输入仓可以提供三个参数：消耗量 consume、最低温度 minTemperature 和最高温度 maxTemperature

  消耗量是一个整数，他输入仓消耗的热空气量，输出热空气的温度=输入热空气温度-消耗量

  最低温度和最高温度指定机器工作的温度范围，不指定（或者指定为0）则为不限制。

- ##### Examples 范例

  JSON

  ```json
  {
    "type": "hot_air",
    "io-type": "input",
    "consume": 80,
    "minTemperature": 100
  }
  ```

  Crafttweaker 函数定义

  ```java
  @ZenMethod
  public static RecipePrimer addHotAirInput(RecipePrimer primer, int consume, int minTemperature, int maxTemperature);
  ```

  ZenScript

  ```zenscript
  val reci = RecipeBuilder.newBuilder(...);
  reci.addHotAirInput(80, 100);
  reci.build();
  ```


- ##### 注意事项

  机器只能从下面输入，所以记得留下足够的空间

  不建议指定最高温度，因为昨晚玩家来说，这样意味着不能使用更高级的产热设备。