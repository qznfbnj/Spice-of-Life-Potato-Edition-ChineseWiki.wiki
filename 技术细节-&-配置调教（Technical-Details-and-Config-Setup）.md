Notation: names that are formatted `**like this**` refer to config values.

注释：像 `**这样**` 的格式的名字指代配置值。

### 食物队列（Food Queue）

This mod tracks the past `**queueSize**` foods that a player has eaten in a queue. Whenever a new food is eaten, a food is added to the queue. If the queue is overfilled, then the oldest food tracked is removed.

本模组会使用一个队列来追踪一位玩家过去食用的 `**queueSize**` 个食物。每次食用新食物，都会将该食物加入队列中。队列一旦装满，就会删除追踪到的最老食物。

### 多样性分数（Diversity Contribution）

Only the **most recent** of each type of food can count towards food diversity. That means only unique foods in the food queue can contribute to diversity. This is not configurable.

只有每种食物中**最近**的才能参与计算食物多样性。这意味着只有食物队列中独特的食物才能贡献多样性分数。这个设定无法配置。

For example, if I ate steak 1, potato, apple 1, steak 2, apple 2, in that order, the only foods that contribute to diversity are potato, steak 2, and apple 2.

例如，我吃了牛排 1、土豆、苹果 1、牛排 2、苹果 2，按照这个顺序，贡献多样性分数的食物仅包括土豆、牛排 2 和苹果 2。

For each of the unique foods in the food queue, they each contribute to the total food diversity score according to the formula `diversity contribution = base diversity * time penalty`.

食物队列中的每一种食物都能提供食物多样性分数，公式为 `多样性分数 = 基准多样性分数 * 时间惩罚`。

The base diversity is equal to the complexity defined in `**complexityUnparsed**` if defined, or equal to `**defaultContribution**` if not.

基准多样性分数等于 `**complexityUnparsed**` 中定义的复杂度，如果没有定义，则等于 `**defaultContribution**`。

The time penalty is a multiplier between 0 and 1 that penalizes the diversity contribution based on how far in the past you last consumed that type of food. 

时间惩罚是一个介于 0 和 1 之间的乘数，用于削弱某种食物贡献的多样性分数，削弱力度基于你上次食用它后所经过的时间。

Thus, the optimal strategy for increasing diversity is always to cycle between foods in a set order, like A -> B -> C -> D. The more foods you have in your cycle, the higher your diversity will be.

因此，增加多样性的最佳策略始终是按照固定顺序循环食用食物，例如 A -> B -> C -> D。循环中的食物越多，多样性分数就越高。

By default, this is just a linear function that starts at 1 for the most recent eaten food and goes to 0 for the last food in the queue. It looks like the following graph, where the x-axis represents the position in the queue, where 0 is the most recently eaten food.

默认情况下，时间惩罚就是一个线性函数，它的值从 1 开始代表最近吃的食物，到 0 代表队列中的最后一个食物。如下图所示，其中 x 轴表示队列中的位置，0 代表最近吃过的食物。

<img src="https://github.com/qznfbnj/Spice-of-Life-Potato-Edition-ChineseWiki/blob/1.16/GitHub/default.png" width="400" height="400" />

Again, this means that food diversity has **diminishing returns**. For example, say the queue size was 10. Say you eat three unique foods in a row, A, B, and C. A will add 1.0 to your diversity score, but B will only add a net of 0.9. This is because adding B will move A down in the food queue 1 slot, so the time penalty applied on A is 0.9. Thus, A's diversity contribution decreased 0.1 points from 1.0 to 0.9. Thus, the net increase from eating B is only 1.0 - 0.1 = 0.9, for a total diversity score of 1.9. Next, when you eat C, it will move both A and B down the queue. A will contribute 0.8, B will contribute 0.9, and C will contribute 1.0, for a total score of 2.7. This means that the marginal change in diversity from C is only 0.7. **Keep this in mind when defining custom benefit thresholds! High thresholds will be harder to reach because of diminishing returns!!**

同样，这意味着食物多样性具有**边际收益递减**。举个例子，假设队列大小为 10，你连续食用了三种独特的食物：A、B、C。A 会增加 1.0 的多样性分数，但 B 只净增加 0.9。这是因为添加 B 会使食物队列中的 A 移动 1 位，因此对 A 应用的时间惩罚为 0.9。因此，A 贡献的多样性分数降低了 0.1 分，从 1.0 变为 0.9。因此，食用 B 的净增加仅为 1.0 - 0.1 = 0.9，多样性分数总和为 1.9。接下来，当你食用 C 时，它会将队列中的 A 和 B 都移动 1 位。A贡献 0.8，B贡献 0.9，C贡献 1.0，分数总和为 2.7。 这意味着 C 的多样性分数的边际变动仅为 0.7。**定义自定义增益阈值时请牢记这一点！由于边际收益递减的存在，高阈值将更难达到！！**

However, the config file offers config options for `**minContribution**`, `**startDecay**`, and `**endDecay**`, which make the penalty function look like this:

但是，配置文件为 `**minContribution**` 、`**startDecay**` 和 `**endDecay**` 提供了配置选项，这使得时间惩罚函数如下图所示：

<img src="https://github.com/qznfbnj/Spice-of-Life-Potato-Edition-ChineseWiki/blob/1.16/GitHub/configured.png" width="700" height="500" />

Basically, foods won't have a time penalty until they are at least `**startDecay**` positions in the queue. Then, foods after `**endDecay**` in the queue won't have an increasing time penalty. Between `**startDecay**` and `**endDecay**`, the penalty is linear. Finally, as the name suggests, the time penalty is at minimum `**minContribution**` (note that `**minContribution**` is a value between 0 and 1). As you can see, the default settings for `**startDecay** = 0`, `**endDecay** = 32`, `**minContribution** = 0`, and `**queueSize** = 32` result in the strictly linear function above.

总的来说，食物在队列中处于 **startDecay** 之前不会有时间惩罚。然后，食物在队列中处于 **endDecay** 之后不会继续增加时间惩罚。 在 **startDecay** 和 **endDecay** 之间，惩罚是线性的。最后，顾名思义，时间惩罚的下限为 `**minContribution**`（注意 `**minContribution**` 是一个介于 0 和 1 之间的值）。正如你所预料的，`**startDecay** = 0` 、`**endDecay** = 32` 、`**minContribution** = 0` 和 `**queueSize** = 32` 的默认设置等价于产生上面那个严格线性函数。

Finally, there is the `**shouldForbiddenCount**` option. This makes it so that blacklisted foods (which do not add to food diversity) still take up a spot in the food queue. If this is set to false, once a player gets a higher enough diversity, they can just eat only blacklisted foods, and their diversity will never decrease. Thus, I'd suggest setting this to true, unless if you specifically want an option to "lock in" your diversity and not worry about food diversity anymore.

最后，还有 `**shouldForbiddenCount**` 选项。它使得列入黑名单的食物（不会增加食物多样性）仍然能进入食物队列中。如果设为false，一旦玩家获得足够高的多样性分数，他们就只食用黑名单上的食物，多样性分数永远不会降低。 因此，我建议将此设置为 true，除非您特别想要一个选项来“锁定”你的多样性分数并且不再为食物多样性而担忧。

So you might ask, why does any of this matter? Why would I configure this at all? Well, normally you wouldn't need to tweak any of the values, but I've found that the exact diversity calculation method can have a pretty large impact on gameplay experience. And with everyone playing with a different mod list, which may add a different amount of foods, I thought I'd make this all configurable.

所以你可能会问，为什么这很重要？我为什么要配置这个？好吧，你通常不需要调整任何值，但我发现确切的多样性分数计算方法会对游戏体验产生相当大的影响。每个人都在使用不同的模组列表游玩，可能会添加不同数量的食物，我想我应该让本模组的一切都可以配置。

# 那么我选择什么配置呢？（So what configs do I choose?）

All that info is great and all, but how do you decide on what values you want?

所有这些信息都很棒，但是如何决定自己想要的值呢？

Basically, changing the time penalty function allows you to control for the **effect of diminishing returns**. The steeper your penalty function is, the greater the effect of diminishing returns. The greater the diminishing returns, you need to eat relatively more types of foods to get to higher diversity levels. If you are a modpack maker, you can go and tweak everything to your heart's content. But if you just want some quick settings I recommend, here's some premade configuration suggestions (not necessarily mutually exclusive):

总的来说，修改时间惩罚函数可以让你控制**边际收益递减的影响**。惩罚函数越陡峭，边际收益递减的影响就越大。边际收益递减影响越大，你就需要吃越多种类的食物才能达到更高的多样性分数。如果你是整合包作者，那你可以根据自己的喜好调整所有内容。但如果你只是想要一些我推荐的快速设置，这里有一些预制的配置建议（不一定相互排斥）：

1. Set `**queueSize** = X` and `**endDecay** = X`, where `X` is the total number of foods in your modpack.

1. 设置 `**queueSize** = X` 和 `**endDecay** = X`，其中 `X` 是整合包中的食物总数。

- This makes it so that the maximum diversity is achieved only when you rotate between every single food in your modpack. That means there is no ceiling for the amount of foods you are incentivized to automate, which is the spirit of this mod.

- 这使你必须在整合包中的每一种食物之间轮换，才能拿到最高的多样性分数。这意味着你被激励自动化的食物数量没有上限，这就是这个模组的精神。

2. Set `**minContribution** = 1.0`. 

2. 设置 `**minContribution** = 1.0`。

- This basically eliminates diminishing returns by getting rid of the time penalty. Enable this if you want every single unique food you eat to boost your diversity by the same amount always. This makes creating custom benefit thresholds very easy. However, one side effect is that it can take a long time for diversity to decrease once you stop diversifying and start eating the same foods again.

- 这项总的来说通过避免时间惩罚消除了边际收益递减。如果你希望食用的每种食物始终以相同的量增加多样性分数，可以启用此功能。这使得创建自定义增益阈值变得非常容易。然而，一个副作用是当你停止多样化饮食并再次开始食用同种食物时，多样性分数可能需要很长时间才能减少。

# 负面影响（Negative Effects）

It is possible to add penalties for low food diversity by adding negative attribute modifiers or negative potion effects at low diversity thresholds. 

通过对多样性低分阈值添加负面属性修饰符或负面状态效果，可以增加对较低的食物多样性分数的惩罚力度。

Note that players start with 0 food diversity, so if you add a negative potion effect at a threshold of 0, players will get that effect instantly upon creating a new world. To stop effects from kicking in immediately, modify the `**minFoodsToActivate**` config option, which will make it so that the player needs to eat `**minFoodsToActivate**` times before *any* benefit activates, regardless of diversity. 

请注意，玩家的初始食物多样性分数为 0，因此如果你为 0 的阈值添加负面状态效果，玩家将在创建新世界时立即获得该效果。要阻止效果立即生效，请修改 `**minFoodsToActivate**` 配置选项，这将使玩家激活*任何*增益前需要进食 `**minFoodsToActivate**` 次，不管多样性分数是多少。