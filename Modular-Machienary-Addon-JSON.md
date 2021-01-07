# 增加的几个模块化仓室用法

    // 魔力输入输出
    {
      "type": "gugu-utils:mana",
      "io-type": "input",
      "mana": 10000
    },
    {
      "type": "gugu-utils:mana",
      "io-type": "output",
      "mana": 10000
    },
    {
      "type": "gugu-utils:mana_pertick",
      "io-type": "input",
      "time": 200,   //用于计算总消耗
      "mana": 10000
    },
    {
      "type": "gugu-utils:mana_pertick",
      "io-type": "output",
      "time": 200,   //用于计算总产出
      "mana": 10000
    },
    //星辉输入
    {
      "type": "gugu-utils:starlight",
      "io-type": "input",
      "starlight": 7000,
      "constellation": "astralsorcery.constellation.pelotrio"   //这个是可选参数，表示只接受特定星座水晶的星能
    },
    //自然灵气输入
    {
      "type": "gugu-utils:aura",
      "io-type": "input",
      "aura": 300,
      "force": true,  //可选，当添加此参数时及时区块灵气消耗完仍然会继续抽
      "time": 200  
    },
    //余烬输入
    {
      "type": "gugu-utils:ember",
      "io-type": "input",
      "ember": 3000
    },
    //环境检测器
    //天气
    {
      "type": "gugu-utils:environment",
      "io-type": "input",
      "subType": "weather",
      "weather": "snowing"   //天气有四个选项 sunny, raining, snowing, thundering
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

    {
      "type": "modularmachinery:energy",   //没错能源仓和原版的通用
      "io-type": "output",
      "energyPerTick": 6000
    }
 