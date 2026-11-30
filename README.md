# CN Ranked 排位算法数学说明

CN Ranked 的排位算法以**一场完整系列的终局比分**为观测。赛前，Central 用当前实力分布预测各种比分出现的概率，选对手和节点。赛后，再用实际比分反推长期实力。玩家看到的 Tier、晋级进度和 Overall，是在这套推断之上计算的业务结果。

以下按当前工作区的 Central 结算和调度代码说明。公式中的默认值来自源码，生产服可按模式覆盖。我核对了实现和已有测试用例，本次没有读取生产配置，也没有用真实赛季数据重新估计参数。

## 1. 每个模式怎样描述玩家实力

Sword、Axe 等八个模式分别维护一份联合高斯分布。对某一模式，记全部潜在变量为向量 $`x`$：

~~~math
x\sim\mathcal N(\boldsymbol\mu,\Sigma).
~~~

其中 $`\boldsymbol\mu`$ 是各变量当前的估计均值，$`\Sigma`$ 是协方差矩阵。对玩家 $`i`$ 的长期实力 $`\theta_i`$，系统保存的信息包括：

~~~math
\mu_i=E[\theta_i],\qquad
\sigma_i=\sqrt{\mathrm{Var}(\theta_i)},\qquad
\Sigma_{ij}=\mathrm{Cov}(\theta_i,\theta_j).
~~~

$`\sigma_i`$ 表示系统对该玩家实力还有多少不确定性。两名玩家均值相同，比赛证据更充分的一方可以有更小的 $`\sigma_i`$。协方差则回答另一个问题：如果后来发现 A 所处的对手群整体比原估计更强，这条信息在多大程度上也会改变对 B 的判断。

默认新玩家的模式先验为 $`\mathcal N(-2.125,1^2)`$。Sword 的战绩更新 Sword 的联合分布，Axe 保留自己的分布。默认赛制也按模式配置：

| 先胜目标 | 模式 |
|---|---|
| FT1 | Mace、SMP、NethOP、Vanilla |
| FT5 | Sword、BUHC |
| FT7 | Axe、Potion |

来源：[模式默认配置](E:/line/CNRanked/CNRanked.Application/Models/ModeConfiguration.cs) · [联合高斯状态](E:/line/CNRanked/CNRanked.Compute/Bayesian/Models/JointGaussianState.cs)

## 2. 一场比赛的胜率从哪里来

A 对 B 的系列优势由五项构成：

~~~math
D=\theta_A-\theta_B+f_A-f_B+h_{AB}.
~~~

| 变量 | 在这场比赛中的含义 | 默认处理 |
|---|---|---|
| $`\theta_A,\theta_B`$ | 两人的长期模式实力 | 跨系列保留 |
| $`f_A,f_B`$ | 两人在当前会话的临时表现 | 新会话各取 $`\mathcal N(0,0.5^2)`$；距上次比赛至少一小时后，旧会话项退出联合状态 |
| $`h_{AB}`$ | 这组对手特有的相对优势 | 初始取 $`\mathcal N(0,0.35^2)`$，交换双方时 $`h_{BA}=-h_{AB}`$ |

例如，A 平常与 B 接近，但今天连续击败 B。这同时支持三种解释：A 的长期实力提高、A 今天状态更好、A 对 B 有特别优势。模型让三种解释共同承担本场证据。A 隔天又击败不同对手时，长期实力解释才获得更多区分度。这里的“克制”是配对统计项，模型无法据此认定是哪种打法造成了优势。

给定本场优势 $`D=d`$，A 的**单局**胜率为：

~~~math
p(d)=\frac{1}{1+\exp(-d/\beta_{\rm eff})},
\qquad
\beta_{\rm eff}=\frac{\beta}{q}.
~~~

默认 $`\beta=1`$，$`q`$ 是本场网络质量。于是同样是 $`d=1`$：

| 网络质量 $`q`$ | $`\beta_{\rm eff}`$ | A 的条件单局胜率 |
|---:|---:|---:|
| 1.00 | 1 | 73.11% |
| 0.50 | 2 | 62.25% |
| 0.10 | 10 | 52.50% |

低质量比赛里，同样的实力差对结果的解释力变弱。这个公式对双方对称。它不会根据“谁的 ping 更高”直接给某一方增加实力。若现实中某种 KIT 对高延迟一方特别不利，当前公式也无法单独估出这种有方向的影响。[结算中五个变量及网络质量的实际用法](E:/line/CNRanked/CNRanked.Application/Services/RankedSettlementReducer.cs:93)

## 3. 为什么同样赢一场，5–0 和 5–4 给出的证据不同

设系列采用 FT$`N`$，A 以 $`N:L`$ 获胜。最后一局必须由 A 赢。在之前的 $`N+L-1`$ 局中，A 已赢 $`N-1`$ 局，B 已赢 $`L`$ 局。因此：

~~~math
P(N:L\mid p)
=\binom{N+L-1}{L}p^N(1-p)^L,\qquad 0\le L<N.
~~~

B 获胜的概率交换 $`p`$ 与 $`1-p`$ 即可。一个 FT$`N`$ 总共有 $`2N`$ 种合法终局比分。

以 Sword 的 FT5 为例，比较两个假设：A 的单局胜率是 70%，或双方单局胜率各为 50%。

| 实际比分 | 假设 $`p=0.7`$ 时的概率 | 假设 $`p=0.5`$ 时的概率 | 两个假设的似然比 |
|---|---:|---:|---:|
| A 以 5–0 获胜 | 16.81% | 3.13% | 5.38 |
| A 以 5–4 获胜 | 9.53% | 13.67% | 0.70 |

所以 **5–0 明显支持“A 更强”；5–4 虽然也是 A 赢，却更支持“两人接近”**。已有测试专门覆盖一种结果：一位赛前被认为大幅领先的玩家，以 7–6 险胜后，长期实力均值可以下降。其数学原因可以直接从对数似然的导数看出。设比分为 $`a:b`$，忽略与 $`d`$ 无关的组合系数：

~~~math
\frac{\partial\log L}{\partial d}
=\frac{a-(a+b)p(d)}{\beta_{\rm eff}}.
~~~

当赛前估计 $`p=0.9`$，结果为 7–6 时，分子是 $`7-13\times0.9=-4.7`$。在这个优势值附近，比分提供的是向下修正优势的证据。最后实际改动多少，还取决于先验、异常混合和移动预算。[终局比分似然](E:/line/CNRanked/CNRanked.Compute/Bayesian/Numerics/FirstToLikelihood.cs) · [险胜与重复交手测试](E:/line/CNRanked/CNRanked.Compute.Tests/Bayesian/BayesianRatingTests.cs)

## 4. 怎样从比分反推两人的实力

**第一步，把整张联合分布投影到本场优势。** 令 $`w`$ 为第 2 节五项对应的系数向量，其余位置取零。则：

~~~math
D=w^\top x,\qquad
m=w^\top\boldsymbol\mu,\qquad
v=w^\top\Sigma w,\qquad
D\sim\mathcal N(m,v).
~~~

赛前既不知道真实的 $`D`$，也不知道真实的小局胜率。预测一个终局比分 $`s`$，需要对所有可能的 $`d`$ 积分。同一系列的各小局共享这个 $`d`$。先取平均单局胜率再连乘，会丢失这种相关性。

**第二步，为极端赛果保留一个异常分支。** 默认 $`\epsilon=0.05`$，系列似然为：

~~~math
L_s(d)=(1-\epsilon)P(s\mid p(d))+\epsilon P(s\mid 0.5).
~~~

这是一次**系列级**混合。第二项允许一场未被实力模型解释的系列产生近似五五开的比分分布。它的后验权重取决于所见比分；默认 5% 也不能解释为“这个玩家有 5% 概率作弊”。

**第三步，计算比分出现的概率以及观测后的优势分布。** 记 $`\phi(d;m,v)`$ 为先验正态密度：

~~~math
Z_s=\int L_s(d)\phi(d;m,v)\,\mathrm dd,\qquad
\pi(d\mid s)=\frac{L_s(d)\phi(d;m,v)}{Z_s}.
~~~

$`Z_s`$ 是赛前对该比分给出的预测概率。代码用一维自适应数值积分取得后验均值 $`m'`$ 和方差 $`v'`$，再将这两个矩还原到联合状态。令 $`c=\Sigma w`$，候选更新为：

~~~math
\boldsymbol\mu^*=\boldsymbol\mu+\frac{c}{v}(m'-m),
\qquad
\Sigma^*=\Sigma+\frac{cc^\top}{v^2}(v'-v).
~~~

这里 $`c_i=\mathrm{Cov}(x_i,D)`$。与本场优势关联越强的变量，承担的更新越多；若 $`c_i=0`$，该变量的均值不动。模型保存的是匹配后验均值、协方差的高斯近似，所以正式系统能逐场更新，不必保存随比赛数增长的完整后验密度。[一维后验积分](E:/line/CNRanked/CNRanked.Compute/Bayesian/Inference/SeriesPosteriorCalculator.cs) · [联合状态更新](E:/line/CNRanked/CNRanked.Compute/Bayesian/Engines/BayesianRatingEngine.cs)

**这对小社区有一个具体影响。** 假设只有 A、B，两人初始独立、方差同为 1。取共同水平 $`U=(\theta_A+\theta_B)/2`$，实力差 $`V=\theta_A-\theta_B`$。两者初始协方差为零，而两人互打只观测到与 $`V`$ 有关的量。因此：

~~~math
\mathrm{Var}(U\mid\text{两人的互打记录})=\tfrac12.
~~~

哪怕打了 100 场，系统也不能单凭这两人互打，断定“两人都是高手”或“两人都是新手”。代码的重复交手测试就检查了这个不变量。[共同方向方差测试](E:/line/CNRanked/CNRanked.Compute.Tests/Bayesian/BayesianRatingTests.cs)

## 5. 为什么算出后验后，还要限制实际改分

系统同时约束两个量：

~~~math
\mu_i,\qquad M_i=\mu_i-3\sigma_i.
~~~

$`M_i`$ 是用于判定 Tier 的保守分。它会因均值上升而提高，也会因不确定性下降而提高。例如从 $`(\mu,\sigma)=(1,0.5)`$ 变成 $`(1,0.4)`$，均值未动，保守分却从 $`-0.5`$ 上升到 $`-0.2`$。所以系统给两者分别记账。

令 $`G`$ 为 LT3 至 HT1 相邻阈值的最小间距，默认 $`G=1`$。源码默认预算如下：

| 玩家状态 | 单系列上限 | 滚动 24 小时上限 |
|---|---:|---:|
| 新玩家 | $`0.50G`$ | $`1.50G`$ |
| 成熟玩家 | $`0.05G`$ | $`0.15G`$ |
| 回归玩家 | $`0.20G`$ | $`0.60G`$ |

以成熟玩家的均值为例，如果 24 小时内先涨 $`0.05G`$，再跌 $`0.04G`$，已使用预算为 $`0.09G`$。剩余日预算 $`0.06G`$，下一场还要服从单场 $`0.05G`$ 上限。保守分另算一份账。新玩家默认在完成 20 场或首场后满 21 天时结束新手预算，取较早者。

具体实现采用高斯自然参数。令 $`J=\Sigma^{-1}`$、$`\eta=J\boldsymbol\mu`$，在旧状态与候选状态之间取：

~~~math
J_\alpha=(1-\alpha)J_0+\alpha J_*,
\qquad \eta_\alpha=(1-\alpha)\eta_0+\alpha\eta_*,
~~~
~~~math
\Sigma_\alpha=J_\alpha^{-1},\qquad
\boldsymbol\mu_\alpha=\Sigma_\alpha\eta_\alpha.
~~~

令 $`e=\min(e_A,e_B)`$ 为双方风险策略允许的证据比例，从 $`\alpha=e,e/2,e/4,\ldots`$ 依次检查，使用首个满足全部移动约束的结果。搜索耗尽时取 $`\alpha=0`$。**网络质量 $`q`$** 在第 2 节改变比分似然，**证据比例 $`e`$** 在这里限制候选后验能写入多少，两者有不同的数学作用。[自然参数限幅](E:/line/CNRanked/CNRanked.Compute/Bayesian/Policies/NaturalGaussianMovementPolicy.cs) · [预算默认值](E:/line/CNRanked/CNRanked.Application/Models/BusinessOptions.cs)

## 6. 如何选对手

对一个候选组合，Central 枚举全部 $`2N`$ 种终局比分。设 $`Z_s`$ 为第 4 节得到的比分概率，A 的**系列**胜率为：

~~~math
P_A=\sum_{s:\,A\text{ 获胜}} Z_s.
~~~

匹配器还计算长期实力的预期信息增益。取两名玩家长期实力对应的 $`2\times2`$ 协方差子矩阵 $`C`$，并取假如出现比分 $`s`$ 后的候选矩阵 $`C_s^*`$：

~~~math
I=\max\left(0,\sum_s Z_s\cdot
\frac12\log\frac{\det C}{\det C_s^*}\right).
~~~

二维高斯的熵与 $`\tfrac12\log\det C`$ 成正比。所以 $`I`$ 衡量打一场后，对**这两人的长期实力**预计能少掉多少不确定性。只弄清两人今天的临时状态，对这个目标贡献有限。这里用的是限幅前候选分布，故预计信息增益与最后写入评级的变化可以不同。

定义均衡程度 $`B=1-|2P_A-1|`$。五五开时 $`B=1`$，八二开时 $`B=0.4`$。一般候选的基础效用为：

~~~math
U=q(I+0.1B).
~~~

每逢全局第五次分配，系统优先考虑均衡对局，对满足条件的候选改用 $`U=qB`$。调度还会乘上双方风险优先级中的较小值，以及双方退出处罚优先级中的较小值。

默认要求弱方系列胜率 $`\min(P_A,1-P_A)\ge0.30`$。双方都已等待至少 60 秒后可放宽；若预计的弱方已经连续两次处于明显劣势，仍会拒绝该组合。默认每轮最多考察 32 张票、执行 48 次预测，计算预算 1000 毫秒。因此它在实际考察到的候选里选择，一次成功预约会同时消费双方跨模式的整张票。[信息增益与效用](E:/line/CNRanked/CNRanked.Compute/Matchmaking/Policies/InformationMatchEvaluator.cs) · [实际调度顺序](E:/line/CNRanked/CNRanked.Application/Services/MatchmakingService.cs:196)

## 7. 如何选节点，以及网络有多大影响

### 7.1 节点比较的真实顺序

对给定的两名排位玩家，候选节点先通过模式就绪、健康心跳、容量、资源压力及双方有效 RTT 等检查。默认 RTT 分档为：

~~~math
[0,40),\ [40,55),\ [55,80),\ [80,100),\ [100,\infty)\ \mathrm{ms}.
~~~

两人都低于 55 ms 时，同档优先于跨档。其余情形先比较慢一方的档，再比较快一方的档。档位组合相同后，正式 Ranked 调度依次比较**稳定性、节点负载、节点 ID**。源码另有加权 RTT 成本，但正式路径的最终同档排序没有使用这个成本。

这会产生两个容易被忽略的结果：

- 两个节点分别是 **41/44 ms** 和 **18/42 ms**。默认规则优先前者，因为双方同在第二档。虽然后者对两名玩家各自都更快，规则优先满足了低延迟下的同档偏好。
- 两个节点分别是 **41/42 ms** 和 **41/54 ms**。它们的档位组合相同。若稳定性也相同，负载可以决定胜负，双方相差 1 ms 的节点没有自动优先权。

所以就你关心的“都尽量低、双方差距小且稳定”而言，**当前实现保证的是分档优先级，没有在每一个档内继续最小化实际 RTT 或双方差值**。这是正式调度行为与连续数值最优化之间一个可复现的区别。[分档计算](E:/line/CNRanked/CNRanked.Compute/Matchmaking/Policies/NodeRoutingPolicy.cs) · [Ranked 最终排序](E:/line/CNRanked/CNRanked.Application/Services/MatchmakingService.cs:250)

### 7.2 赛前质量曲线

取慢一方的 RTT 为 $`r=\max(r_A,r_B)`$，单位毫秒。默认质量函数为：

~~~math
q_0(r)=
\begin{cases}
1,&r<40,\\
1-0.05(r-40)/15,&40\le r<55,\\
0.95-0.85(r-55)/15,&55\le r<70,\\
0.10,&r\ge70.
\end{cases}
~~~

| 慢一方 RTT | 40 ms | 55 ms | 60 ms | 65 ms | 70 ms |
|---|---:|---:|---:|---:|---:|
| $`q_0`$ | 1.000 | 0.950 | 0.667 | 0.383 | 0.100 |

在 55–70 ms 区间，每增加 1 ms，质量约下降 0.0567。这条曲线同时影响对手预测和本场证据强度。对于一组“玩家 A、玩家 B、模式”，若本轮找到的合格候选全部达到 70 ms，Ranked 默认从发现该组合起等待 20 秒并复评。这个计时与放宽实力差所用的 60 秒分别计算。[质量曲线](E:/line/CNRanked/CNRanked.Application/Models/LatencyQualityOptions.cs) · [组合等待计时](E:/line/CNRanked/CNRanked.Application/Services/MatchmakingService.cs:226)

### 7.3 丢包、重传、乱序怎样进入决策

赛前每条玩家路径得到稳定性等级 $`s\in\{0,1,2\}`$。节点取双方较差者 $`s_{\rm node}=\max(s_A,s_B)`$。当前 Ranked 筛掉等级 2。下面是有效窗口中的默认规则，任一指标达到严重阈值就取 2。

| 指标 | 等级 1 的触发条件 | 等级 2 的触发条件 |
|---|---:|---:|
| RTT 的 P95−P50，或有效 TCP RTT 波动 | ≥20 ms | ≥50 ms |
| 应用请求超时率 | >0 | ≥10% |
| 有真实发包分母的丢包率 | >0 | ≥2% |
| TCP 重传率或乱序率 | ≥1% | ≥2% |

实现还检查样本量和路段。常规窗口至少 30 秒，P95−P50 至少 10 个样本，超时率至少 20 个请求。真实丢包、TCP 重传、TCP 乱序分别要求对应方向至少 200 个包或数据段。超过两分钟的稳定性观测回到等级 1；完全缺少可用稳定性指标也是 1。因此，**仍可用于选服的一条 RTT 记录，可能已经无法证明这条路径稳定**。游戏请求超时与 TCP 重传分别计量，也不足以单独定位玩家 Wi-Fi 或跨国链路故障。[路径与分母检查](E:/line/CNRanked/CNRanked.Application/Latency/Policies/RoutingLatencyPolicy.cs) · [独立站点与广泛故障判断](E:/line/CNRanked/CNRanked.Application/Network/StationRouteMeasurements.cs)

比赛中，持续异常默认要达到 30 秒，且连续样本间隔不能超过 15 秒。记 RTT 漂移为 $`d`$，游戏抖动与 TCP 波动中较大者为 $`j`$，有效丢包率为 $`\ell`$，重传与乱序率中的较大者为 $`t`$。在触发降质时，乘数为：

~~~math
k=e^{-d/100}\,e^{-j/50}\max(0.05,1-2\ell)\,e^{-4t}.
~~~

设 $`q_{\rm RTT}`$ 为最新 RTT 所得质量；若有可用的直接 TCP RTT，代码还会取其质量与当前值中较低者。随后：

~~~math
q_{\rm new}=\min\left(q_{\rm old},\max(0.05,q_{\rm RTT}k)\right).
~~~

所以一场结束前恢复正常的网络，不会抹掉这场已经出现过的持续异常。这个 $`q`$ 衡量的是“应当多大程度信任本场比分能说明实力”，并不提供故障责任归属。[赛中质量更新](E:/line/CNRanked/CNRanked.Application/Services/MatchNetworkPolicy.cs)

## 8. Tier、进度、HT1、Peak 与 Overall

当前正式结算传入 Tier 策略的量是 $`M=\mu-3\sigma`$。设计资料提到的辅助加分 $`b`$ 没有出现在这条结算调用中。默认候选段位由以下下界决定：

| Tier | LT5 | HT5 | LT4 | HT4 | LT3 | HT3 | LT2 | HT2 | LT1 | HT1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $`M`$ 下界 | 无 | −6 | −3 | −1.25 | 0 | 1 | 2 | 3 | 4 | 5 |
| Overall 对应分值 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

例如默认新玩家的 $`M=-2.125-3=-5.125`$，数值落在 HT5 区间，初始确认段位仍可为 LT5。**实力估计达到门槛**和**已有足够比赛证据确认晋升**是两个独立条件。

普通晋升默认检查近 14 天至少 5 场有效系列、2 名不同对手、2 个比赛日。升到 LT3 及以上时，少于 4 名不同对手需要人工复核。设距下一段的归一化进度为 $`u`$，证据完成度为：

~~~math
e_{\rm tier}=\min\left(1,\frac{\text{场数}}5,
\frac{\text{不同对手数}}2,\frac{\text{比赛日数}}2\right).
~~~

在普通未人工批准情形，显示进度为：

~~~math
\text{进度}=5\left\lfloor20\min(u,e_{\rm tier})\right\rfloor\%.
~~~

例如分数已走完本段的 83%，证据完成度只有 60%，玩家看到 60%。待高段复核时，代码还会把证据完成度封顶在 95%。HT1 另行决出：达到 HT1 下界的最高分玩家须具备资格，并以超过默认 $`10^{-10}`$ 的差距领先第二人。最高分者资格不足或最高分并列时，席位空缺。[Tier、显示进度与 HT1](E:/line/CNRanked/CNRanked.Compute/Tiers/Policies/TierPolicy.cs) · [实际传入的保守分](E:/line/CNRanked/CNRanked.Application/Services/RankedSettlementReducer.cs:135)

**赛季与永久 Peak。** 默认每季 60 天。赛季资格涉及至少 20 场、5 个比赛日、7 个达标日；对手数要求随可用人口调整。若赛季内实际可匹配对手数为 $`D`$，默认要求 $`\min(8,\max(2,D))`$ 名不同对手。连续三个合格赛季取得的共同最高档次，是三个赛季资格的最低值。永久 Peak 再取它和旧 Peak 的较高者。例如连续获得 HT3、LT2、HT3，这三季共同支持的 Peak 为 HT3。[赛季资格与 Peak](E:/line/CNRanked/CNRanked.Compute/Seasons/Policies/SeasonPolicy.cs)

**Overall。** 对各模式取当前确认段位和永久 Peak 对应分值的较高者，再求和：

~~~math
\mathrm{Overall}_i=\sum_m
\max\bigl(\mathrm{points}(T_{im}),
          \mathrm{points}(\mathrm{Peak}_{im})\bigr).
~~~

缺失模式按 LT5 的 1 分计。举例，Sword 当前 HT3、永久 LT2，Axe 当前 HT4，其余六个模式均无记录，则 Overall 为 $`7+4+6=17`$。这个 17 用于榜单展示，后续 Sword 胜率仍取 Sword 自己的联合分布。[Overall 汇总实现](E:/line/CNRanked/CNRanked.Application/Services/CompetitionMaintenanceService.cs:98)

## 9. 时间和风险怎样影响结果

**长期未参赛。** 默认离开 21 天后，按 7 天周期增加长期实力方差，每周期默认增加 $`0.1`$，标准差上限参数为 3。均值保持时，方差变大就会降低 $`M=\mu-3\sigma`$。例如 $`\mu=2,\sigma=0.5`$，增加一次 $`0.1`$ 方差后，$`\sigma'=\sqrt{0.25+0.1}\approx0.592`$，保守分由 $`0.50`$ 降至约 $`0.225`$。这个变化表达“近期证据变旧”；模型没有观测到玩家实际输掉任何一场。回归预算默认到完成 5 场且跨至少 2 个会话，或回归满 14 天时结束。[时间与预算默认值](E:/line/CNRanked/CNRanked.Application/Models/BusinessOptions.cs) · [周期维护](E:/line/CNRanked/CNRanked.Application/Services/CompetitionMaintenanceService.cs)

**异常对局与风险。** 图分析会参照当时实际有机会匹配的对手集合。若同一时段只有 A、B 两人可配，重复交手本身提供的异常证据很弱。当前聚合公式为：

~~~math
R=0.55G_{\rm graph}+0.45A_{\rm plugin}.
~~~

$`G_{\rm graph}`$ 来自比赛关系证据，$`A_{\rm plugin}`$ 来自插件证据。默认阶段阈值依次为 0.55、0.65、0.75、0.90，较高阶段还检查持续时长和证据充分性。$`R=0.75`$ 的业务含义是达到某个风险阈值；要解释成“75% 的违规概率”，还需要有标签样本上的概率校准。[风险聚合实现](E:/line/CNRanked/CNRanked.Compute/Moderation/Policies/PopulationAwareGraphAnalyzer.cs) · [阶段参数](E:/line/CNRanked/CNRanked.Compute/Moderation/Models/RiskOptions.cs)

从数学上看，现在有两类结论可以明确区分。**可以直接从代码推出的**，包括一个 FT5 有 10 种终局比分、重复交手不能识别共同实力、质量 0.1 会把默认噪声尺度放大到 10，以及同档节点最终按稳定性和负载排序。**需要真实比赛数据回答的**，则包括默认 5% 异常混合是否合适、60 ms 的比赛是否确实只应获得当前程度的信任，以及预测胜率为 70% 的玩家最终是否约赢七成。前者描述系统如何运行，后者决定这套算法对 CN Ranked 玩家究竟有多准。
