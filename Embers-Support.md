# Embers 支持

### 余烬输入仓

- ##### 特性

  灰烬能量输入仓支持Embers的余烬能量

  和其他余烬的机械一样，你需要使用余烬的灰烬能量接收/发射器来为其提供能量

  同时你也可以使用灰烬能量计量表来显示其中存储的能量。~~这里各位作者可以给方块多留个面贴表（雾）~~

  灰烬能量输入仓应该拥有好多好多不同的等级，它们的容量依次为：

  400， 800， 1600，3200，6400，9600，12800，16000

  **对于强化（含）等级以上的灰烬能量输入仓，可以使用余烬的不稳定灰烬能量管道进行传输。**

  灰烬能量输入仓在挖掘之后可以保存其中储存的余烬能量。

- ##### Usage 用法

  魔力输入/输出只需要提供一个参数：ember，代表消耗的灰烬能量。**不支持** perTick消耗

- ##### Examples 范例

  JSON

  ```json
  {
    "type": "gugu-utils:ember",
    "io-type": "input",
    "ember": 3000
  }
  ```
  
  Crafttweaker 函数定义
  
  ```java
  @ZenMethod
  public static RecipePrimer addEmberInput(RecipePrimer primer, int ember);
  ```
  
  ZenScript
  
  ```zenscript
  val reci = RecipeBuilder.newBuilder(...);
  reci.addEmberInput(3000);
  reci.build();
  ```


- ##### 注意事项

  *听说你可以使用灰烬能量虹吸器把大号灰烬能量输入仓当成一个余烬电池？*

