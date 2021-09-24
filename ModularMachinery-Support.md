# ModularMachineary 支持

#### 概述

模块化机械支持emm，这算是这个mod的主要功能吧，这篇主要说明的是它对于模块化机械的一点小小的修改



#### 自定义机械 FailureAction

你现在在机械的json文件中，可以指定 failure-action字段

该字段可以有三个可能的取值：reset, still 和 decrease

通过该字段，你可以控制机器在进行某些 perTick 操作并且输入不足的时候（例如，机器跳电），控制机器合成进度。

- reset：机器在perTick输入不足的时候 **进度归零** （这也是Modular Machinery原版的做法）
- still：机器在perTick输入不足的时候 **进度停滞**
- decrease：机器在perTick输入不足的时候进度 **缓慢倒退**

同时，你可以在模组配置文件中指定全局默认的FailureAction

#### Examples 示例

```json
{
  "registryname": "test_machine",
  "localizedname": "测试机械",
  "failure-action": "decrease",
  "parts": []
}
```

