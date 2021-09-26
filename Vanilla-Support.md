# 原版增强

### 能量输出端口

- ##### 特性

  能量输出端口实际上只是一个增强版的能源输出仓。

  它的传输没有上限（只取决于合成表和你的接受端），所以你可以用这个端口来制作一些发电量远大于模块化机械原版输出仓的机械。

  其实这个端口一开始只是因为某个版本的模块化机械能源输出仓有bug会占用大量服务器资源（不过后来这个bug好像被修了）

- ##### Usage 用法

  和原版能源输出仓一模一样！

  哦对了，它有个正面，只能从那边自动输出，需要对准输出的机器

  输出的机器可以距离能量端口最大两格，中间可以有透明方块遮挡，输出过程会有粒子效果。

- ##### Examples 范例

  略

### 环境传感器

- ##### 特性

  环境传感器可以让你的模块化机械在特定的环境下工作

  虽然，已普遍理性而论一台机器只要一个环境传感器，塞多个可能会导致各种意想不到的情况。

  但是有时候，塞多个输入仓可能会有意想不到的情况，比如……让一台机器只能在两个生物群系的交界处工作（雾

  "这种东西我们一般称之为特性.jpg"，只不过，我不推荐这种做法因为你无法指导玩家到底应该怎么放机器，生物群系的边界实际上也不好找

- ##### Usage 用法

  环境传感器支持很多中不同的输入类型，这些输入均可以使用一个环境传感器来处理，在json中，使用subType字段来指定这些输入的类型。

  - 天气(weather)：需要一个参数weather，指定机器工作时候的天气，天气有四个选项 sunny, raining, snowing, thundering.（顺便，参数是不区分大小写的）

  - 月相(moonphase): 需要一个参数moonphases，这是一个整数数组，数组内值的范围为0-7，分别代表mc的8个月相。

    （0=满月 1=亏凸月 2=下弦月 3=残月 4=新月 5=娥眉月 6=上弦月 7=盈凸月）

  - 维度(dimension)：需要一个参数dimensions，这是一个数组，数组内的值为一个整数，代码维度Id。

  - 生物群系(biome)：此种类型的输入有两种填写方式，两种都填写只会生效第一种

    - 提供一个参数 biomeType，表示生物群系的标签，有四个选项： dessert icy warm cool
    - 提供一个数组 biomes，表示可选的生物群系列表。

  - 海拔(altitude)：此种类型的输入需要提供两个参数，begin和end，实际上，这就是机器（传感器的方块）所在的y坐标的范围

    值得注意的是 begin 需要小于 end，且两个参数均不能省略

  - 时间(time)：此种类型的输入需要提供两个参数，begin和end，代表机器在 **一天内** 的工作时间。

    与海拔不同的是，这里的begin可以大于end，在这种情况下，代表从第一天的某个时间工作到第二天的某个时间。

- ##### Examples 范例

  JSON

  ```json
  //天气
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "weather",
    "weather": "snowing"
  },
  //月相
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "moonphase",
    "moonphases": [   // 0-7对应mc的8个月相
      1,
      3,
      5,
      6
    ]
  },
  //维度
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "dimension",
    "dimensions": [  //维度id
      0
    ]
  },
  //生物群系
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "biome",
    //"biomeType": "icy",   //此处的设置会覆盖下面的设置，可以填写4种生物群系标签 dessert icy warm cool
    "biomes": [
      "minecraft:extreme_hills",   //生物群系id
      "minecraft:plains"           
    ]
  },
  //海拔
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "altitude",
    "begin": 100,          //海拔
    "end": 256
  },
  //时间
  {
    "type": "gugu-utils:environment",
    "io-type": "input",
    "subType": "time",
    "begin": 10000,          //这里是只1天内的时间
    "end": 22000
  },
  ```

  Crafttweaker 函数定义

  ```
  @ZenMethod
  public static RecipePrimer setBiome(RecipePrimer primer, IBiome[] biomes);
  @ZenMethod
  public static RecipePrimer setAltitude(RecipePrimer primer, int min, int max);
  @ZenMethod
  public static RecipePrimer setTime(RecipePrimer primer, int min, int max);
  @ZenMethod
  public static RecipePrimer setDimension(RecipePrimer primer, int[] dimensions);
  @ZenMethod
  public static RecipePrimer setMoonPhase(RecipePrimer primer, int[] moonphases);
  @ZenMethod
  public static RecipePrimer setWeather(RecipePrimer primer, String weather);
  ```

  ZenScript

  ```zenscript
  val reci = RecipeBuilder.newBuilder(...);
  reci.setBiome([<biome:extreme_hills>, <biome:plains>]);
  reci.setAltitude(100, 256);
  reci.setTime(10000, 22000);
  reci.setDimension([0]);
  reci.setMoonPhase([1, 3, 5, 6]);
  reci.setWeather("snowing");
  reci.build();
  ```

  

- ##### 注意事项

  对于时间检测，一个Minecraft日的时间为24000 ticks，所以输入的时间请保证在这些范围内。

  同时值得注意的是，0代表的时间是早上 6:00，不要搞错了哦！

  
