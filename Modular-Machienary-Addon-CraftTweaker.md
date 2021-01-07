# CraftTweaker支持

更多详细内容请查看 [ModularMachinery Wiki# ](https://github.com/HellFirePvP/ModularMachinery/wiki/12.-Crafttweaker-Recipe-definitions-%5BAdvanced%5D) 和 [CraftTweaker 中文文档](https://docs.blamejared.com/1.12/zh/Mods/ModularMachinery/ModularMachinery/)  ~~谁说中文的~~

各个参数的意义可以看Json版的wiki

    // mana
    addManaInput(int mana)
    addManaOutput(int mana)
    addManaPerTickInput(int mana)
    addManaPerTickOutput(int mana)
    // ember
    addEmberInput(int ember)
    // aura
    addAuraInput(int aura, boolean forceDeain)
    addAuraInput(int aura)
    // starlight
    addStarlightInput(int starlight, String constellationName)
    // environment
    setBiome(IBiome[] biomes) 
    setAltitude(int min, int max) 
    setTime(int min, int max) 
    setDimension(int[] dimensions) 
    setMoonPhase(int[] moonphases)
    setWeather(String weather) 