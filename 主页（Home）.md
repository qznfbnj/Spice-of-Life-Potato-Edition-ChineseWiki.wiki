This wiki is mainly for learning about how the diversity/benefit system works in detail, so you can easily configure the mod to do whatever you want.

本 wiki 主要用于详细了解多样性/增益系统如何工作，这样你就可以轻松地配置本模组来实现你所想。

Some things to always keep in mind:

一些事情要时刻牢记：

1. 多样性有边际收益递减。（Diversity has diminishing returns.）

    - Eating more unique foods has returns on improving your diversity. For example, if you are eating 4 different foods, and you have a diversity score of 4, it will take more than eating 8 different foods to get a diversity score of 8. Keep this in mind when setting diversity thresholds for benefits. For example, if you configure the mod to give benefits at a diversity score of 2, 4, and 6, it will be harder to reach a score of 6 from 4 than to get to 4 from 2. **With default behavior, the maximum diversity level is equal to `(queueSize - 1) / 2`**

    - 多吃不同的食物时提升的多样性分数也是边际收益。举个例子，如果你吃 4 种不同食物，并且获得 4 分的多样性分数，那么要获得 8 分的多样性得分就需要食用多于 8 种的不同食物。在为增益设置多样性分数阈值时请记住这一点。例如，如果你将模组配置为在多样性分数为 2、4 和 6 时给予增益，则从 4 分到 6 分比从 2 分到 4 分更难。**使用默认行为时，最大多样性分数等于 `(queueSize - 1) / 2`**

2. 过去较久食用的食物对你的多样性分数影响较小。（Foods eaten further into the past will have less of an effect on your diversity.）
    - One effect of this is that even if you have had a very diverse diet in the past, if your more recent diet is not as diverse, your diversity score will be penalized. This also means that when choosing what to eat, it is always better to eat the food you've eaten the *least recently*. You can use the Food Book to get more information about what foods you have eaten in the past. 

    - 这个设定有一个影响，如果你的饮食最近不那么多样化了，即使过去非常多样化，你的多样性分数也会受到影响。这也意味着在选择吃什么时，最好吃*最近*（错误：应为“最不近”，也就是*最早*，当然是在食物队列中*最早*的）吃过的食物。你可以使用食物手册获取更多有关过去吃过哪些食物的信息。

3. 更改 `queueSize` 配置选项时，请确保同时更新 `endDecay` 项。（If you change the `queueSize` config option, make sure you update the `endDecay` option as well.）

   - See the other wiki page for more details, but generally, if you increase `queueSize` to be some number, you'll want increase `endDecay` to the same number. Why increase `queueSize`? Well, the larger `queueSize` is, the more food diversity you can get and the more types of foods can be tracked. **You generally want `queueSize` and `endDecay` to be roughly equal to how many foods are available in the modpack.**

   - 有关更多详细信息，请参阅另一个 wiki 页面，但通常地，将 `queueSize` 增加到某个数字时，你会希望将 `endDecay` 增加到相同的数字。为什么要增加 `queueSize`？好吧，是因为 `queueSize` 越大，你可以获得的食物多样性分数就越多，并且可以追踪的食物种类也越多。**你通常希望 `queueSize` 和 `endDecay` 大致等于整合包中可用的食物数量。**

4. 确保你还安装了 [属性修复(AttributeFix)](https://www.curseforge.com/minecraft/mc-mods/attributefix) （[MC百科链接](https://www.mcmod.cn/class/2264.html)） 以保证属性修饰符正常工作。（Make sure you also install [Attribute Fix](https://www.curseforge.com/minecraft/mc-mods/attributefix) to make sure attribute modifiers work properly.）

If you want to see what config options I recommend other than the default, go to the other page and go to the "What config options should I choose?" section at the end.

如果你想查看默认配置选项以外的我推荐的配置选项，请转到其他页面并跳到结尾的“我要选择什么配置呢？”部分。

Alternatively, if you want to read the boring technical details about how diversity is calculated, and want to customize your experience, please go ahead. But note that it is not necessary at all to enjoy the mod. Even for modpack makers, you pretty much only need to touch `queueSize`/ `endDecay` and the custom benefits.

或者，如果你想阅读有关如何计算多样性分数的枯燥技术细节，并想定制你的体验，请继续。但请注意，要享受这个模组是完全没有必要这么做的。即使对于整合包作者，也几乎只需要接触 `queueSize`/ `endDecay` 和自定义增益。