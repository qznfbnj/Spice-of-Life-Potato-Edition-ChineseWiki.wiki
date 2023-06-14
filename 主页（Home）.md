This wiki is mainly for learning about how the diversity/benefit system works in detail, so you can easily configure the mod to do whatever you want.

Some things to always keep in mind:
1. Diversity has diminishing returns.
    - Eating more unique foods has returns on improving your diversity. For example, if you are eating 4 different foods, and you have a diversity score of 4, it will take more than eating 8 different foods to get a diversity score of 8. Keep this in mind when setting diversity thresholds for benefits. For example, if you configure the mod to give benefits at a diversity score of 2, 4, and 6, it will be harder to reach a score of 6 from 4 than to get to 4 from 2. **With default behavior, the maximum diversity level is equal to `(queueSize - 1) / 2`**
2. Foods eaten further into the past will have less of an effect on your diversity.
    - One effect of this is that even if you have had a very diverse diet in the past, if your more recent diet is not as diverse, your diversity score will be penalized. This also means that when choosing what to eat, it is always better to eat the food you've eaten the *least recently*. You can use the Food Book to get more information about what foods you have eaten in the past. 

3. If you change the `queueSize` config option, make sure you update the `endDecay` option as well.

   - See the other wiki page for more details, but generally, if you increase `queueSize` to be some number, you'll want increase `endDecay` to the same number. Why increase `queueSize`? Well, the larger `queueSize` is, the more food diversity you can get and the more types of foods can be tracked. **You generally want `queueSize` and `endDecay` to be roughly equal to how many foods are available in the modpack.** 

4. Make sure you also install [Attribute Fix](https://www.curseforge.com/minecraft/mc-mods/attributefix) to make sure attribute modifiers work properly.

If you want to see what config options I recommend other than the default, go to the other page and go to the "What config options should I choose?" section at the end.

Alternatively, if you want to read the boring technical details about how diversity is calculated, and want to customize your experience, please go ahead. But note that it is not necessary at all to enjoy the mod. Even for modpack makers, you pretty much only need to touch `queueSize`/ `endDecay` and the custom benefits.