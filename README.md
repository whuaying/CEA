# Cognitive Expectation Alignment (CEA) | 认知预期适配原则

**A proposed design framework for AI companions, social robots, and emotionally interactive products.**

**面向 AI 陪伴硬件、社交机器人与情感交互产品的设计框架。**

Proposed by / 提出者：[@whuaying](https://github.com/whuaying)  
Version / 版本：v0.1 — conceptual framework / 概念框架  
Date / 日期：2026-12-06

[English](#english) · [简体中文](#简体中文) · [References / 参考文献](#references--参考文献)

> **Do not pursue unlimited intelligence. Pursue intelligence appropriate to the relationship.**  
> 不追求无限智能，而追求与关系恰当适配的智能。

---

## English

### 1. Origin and motivation

Why can a relatively simple robotic companion feel emotionally convincing, while a more sophisticated humanoid may feel artificial? The central observation behind CEA is that people evaluate intelligence and behavior relative to the kind of entity they believe they are interacting with.

A human-like companion may be expected to understand language, context, social conventions and subtle emotions. A pet-like or fictional creature may be judged against a different behavioral repertoire. The very same limited response can be interpreted as a failure in one role and as a natural expression in another.

This is not an argument for deceiving users or for treating biological animal cognition as universally simple. It is an argument for choosing a role and interaction vocabulary that current technology can fulfill reliably, while delivering meaningful human value.

### 2. Definition

**Cognitive Expectation Alignment (CEA)** is the proposed principle that intelligent products should align the expectations induced by their morphology, identity, communication, behavior and promises with the capabilities they can reliably deliver in context, while meeting users' substantive needs and preserving informed trust.

The objective is not to minimize expectations or maximize intelligence independently. It is to achieve a sustainable fit among user needs, expectations, actual capabilities, perceived performance and experienced value.

### 3. Conceptual model

| Construct | Symbol | Meaning |
|---|---|---|
| Needs | N | Outcomes the user actually values |
| Expectations | E | Performance or behaviors the user expects before an interaction |
| Actual capability | C | Reliably demonstrated system performance under specified conditions |
| Perceived performance | P | The user's experienced or perceived performance after interaction |
| Emotional value | V | Comfort, enjoyment, connection or other experienced benefits |
| Trust | T | Appropriately calibrated confidence in the system |
| Burden | B | Attention, maintenance, effort, and unwanted interruption |
| Attachment | A | Affective bond that may develop over time |

```mermaid
flowchart TD
    X["Morphology, role, claims and behavior"] --> E["User expectations"]
    C["Actual capabilities"] --> P["Perceived performance"]
    E --> G["Expectation gap"]
    P --> G
    N["User needs"] --> V["Experienced value"]
    P --> V
    G --> V
    V --> L["Long-term experience"]
    L --> E
```

For capability dimension *i*, define a signed expectation-disconfirmation score:

$$G_i=P_i-E_i$$

A negative score represents a perceived shortfall; a positive score represents performance beyond expectations. These outcomes do not guarantee dissatisfaction or delight.

A provisional weighted shortfall index is:

$$D=\sum_{i=1}^{n} w_i\max(0,E_i-P_i),\qquad w_i\geq0,\quad \sum_iw_i=1.$$

The measures must use commensurable scales and weights derived from target-user research. Separately assess the calibration discrepancy between perceived and demonstrated capability (P versus C) where meaningful common measures can be established. Overconfidence can be harmful even when the user is satisfied.

A candidate decision model is:

$$U=\alpha V+\beta A+\gamma T-\delta D-\eta B.$$

This is a conceptual operationalization, not an empirically fitted law. Its coefficients, constructs, functional form and predictive validity require testing. The optimization is subject to minimum need fulfillment, safety, privacy, transparency and user autonomy; greater attachment is not automatically preferable.

### 4. Six theoretical propositions

1. **Relative perceived intelligence.** Perceived intelligence depends on performance, role-induced expectations and context, not on raw model capacity alone.
2. **Morphology as implicit promise.** Appearance and identity convey expectations before use, including capabilities never explicitly advertised.
3. **Interaction-channel fit.** Different channels invite different inferences and evaluation standards. Open-ended speech can create commitments a nonverbal companion need not make.
4. **Behavioral coherence.** Consistent, context-sensitive behavior may be more valuable than a large repertoire of inconsistent behaviors, particularly for nonverbal companionship.
5. **Affective openness.** Emotionally legible yet interpretively open behaviors may support benign imagination without misrepresenting capabilities or sentience.
6. **Dynamic alignment.** Expectations, familiarity, relationships and needs may evolve during use; appropriate adaptation and stable behavior matter beyond initial novelty.

### 5. Ten design rules

| Rule | Practical implication |
|---|---|
| Morphology Promise | Audit what the physical form implicitly promises. |
| Role Boundary | Define the relationship and intended capabilities before adding features. |
| Minimum Sufficient Intelligence | Meet core needs reliably before expanding general intelligence. |
| Interaction Complexity Matching | Choose channels appropriate to the role and technology. |
| Behavioral Coherence | Preserve consistent state, personality and contextual behavior. |
| Affective Openness | Leave room for interpretation without concealing functional limitations. |
| Bounded Agency | Provide appropriate initiative, predictability and user control. |
| Error Tolerance | Design graceful recovery; do not disguise defects as personality. |
| Co-evolution | Adapt to user preferences over time, with meaningful consent. |
| Authentic Trust | Clearly disclose artificial identity, capabilities and limitations. |

### 6. Application: AI companion hardware

| Role | Typical induced expectations | Priority capabilities |
|---|---|---|
| Human-like companion | Language, context, memory, social intelligence | Robust communication, coherence and boundaries |
| Familiar animal-inspired companion | Species-appropriate behavior, recognition, touch response | Reliable sensory feedback and believable behavior |
| Fictional companion creature | Defined personality, expressive cues, coherent behavior | Unique motion, sound, state and interaction vocabulary |
| Ambient companion | Responsive presence, low interruption | Predictable sensory feedback and user control |

These are design hypotheses, not a market-ranking claim. Fictional or abstract morphology may reduce some assumptions, but it can also make emotions harder to interpret. Human-like interaction may be the best option when dialogue is itself the core value.

**Example:** A fictional desk companion can respond to touch with a gentle motion and nonverbal sound, maintain consistent preferences, and adapt its interaction timing. It need not answer encyclopedic questions unless that is part of its value proposition.

### 7. Testable hypotheses and research plan

- **H1:** Holding demonstrated capability constant, role cues change pre-interaction expectations.
- **H2:** Larger perceived shortfalls on important dimensions predict lower satisfaction, controlling for need fulfillment.
- **H3:** For limited-capability nonverbal companions, moderately abstract forms may improve perceived behavioral fit compared with highly realistic forms.
- **H4:** Contextually coherent behavior may improve emotional value compared with an equally varied but inconsistent repertoire.
- **H5:** Expectation alignment may affect willingness to use or purchase through satisfaction and appropriately calibrated trust.
- **H6:** Stable personality and consensual adaptation may support longer-term value after novelty subsides.
- **H7:** Excessively low expectations may reduce initial perceived value and adoption.

A suggested program is a randomized factorial study crossing role cues (e.g., human-like versus fictional) with objectively measured capability (e.g., limited versus enhanced). Use identical tasks and comparable aesthetics, price and disclosure where possible, and pilot-test cue strength and attractiveness. A complementary study can isolate coherence from behavior variety. Measure expectations before exposure, demonstrated capability via scripted scenarios, perceived performance after interaction, emotional value, calibrated trust and voluntary continued use over weeks. Preregister the hypotheses, primary outcomes, exclusions and analysis; estimate sample sizes from pilot effects; report null and contrary results. Analyze relevant individual differences and distinguish initial interest from retention or actual purchasing.

### 8. Scope and limitations

CEA is a proposed synthesis, not an established scientific law, proof of novelty or explanation of all commercial success. Pricing, industrial design, marketing, availability, reliability and target-user preferences also affect adoption. Users may revise expectations downward or upward over time; there is no universal trajectory. This framework is not a justification for making AI appear sentient, obscuring risks, manipulating attachment, or substituting an AI product for qualified medical care.

### 9. Product-development workflow

1. Identify the desired user outcome and relationship.
2. Define the role and its implied promises.
3. Measure expectations and prioritize capability gaps.
4. Choose the minimum sufficient, reliable interaction repertoire.
5. Test for need fulfillment, usability, trust and miscalibration.
6. Validate sustained value, not just first-use delight.
7. Iterate the role, features and honest communication jointly.

---

## 简体中文

### 1. 理论起源与问题

为什么一些智能水平并不高的陪伴机器人能够带来真实的情感体验，而某些更先进的仿人机器人却令人感到生硬？

CEA 的出发点是：人对智能及行为的评价，会受到其对交互对象身份的认知预期影响。人类型伴侣往往使用户期待语言理解、社会规范、情境判断和复杂情绪；动物型或虚构生命体则可能诱发不同的行为预期。同一个有限的反馈，在一种角色中可能被视为能力不足，在另一种角色中却可能符合其行为设定。

这一判断并不意味着动物认知普遍简单，也不是为了欺骗人类，而是为了选择技术能够可靠实现、同时能够创造用户价值的角色和交互方式。

### 2. 核心定义

**认知预期适配原则（Cognitive Expectation Alignment，CEA）** 是指：智能产品应通过形态、身份、表达方式、行为及能力承诺的设计，促使用户形成与系统在特定情境下能够稳定交付的能力相适配的认知预期，并在满足用户真实需求的同时，维持知情、可信的使用关系。

其目标既不是一味降低预期，也不是盲目提高人工智能水平，而是使用户需求、认知预期、实际能力、感知表现和体验价值形成长期可持续的适配关系。

### 3. 概念模型与量化表达

| 概念 | 符号 | 含义 |
|---|---|---|
| 真实需求 | N | 用户真正重视的结果 |
| 认知预期 | E | 交互前预期系统能实现的表现 |
| 实际能力 | C | 在明确条件下可稳定验证的系统能力 |
| 感知表现 | P | 用户在交互后实际感受到的表现 |
| 情感价值 | V | 舒适、愉悦、联结等体验收益 |
| 信任 | T | 与真实能力相匹配的信任 |
| 交互负担 | B | 注意力、维护、操作及干扰成本 |
| 情感依恋 | A | 长期互动可能形成的情感联结 |

```mermaid
flowchart TD
    X["形态、角色、承诺与行为"] --> E["用户认知预期"]
    C["系统实际能力"] --> P["用户感知表现"]
    E --> G["预期差值"]
    P --> G
    N["用户真实需求"] --> V["体验价值"]
    P --> V
    G --> V
    V --> L["长期使用体验"]
    L --> E
```

对第 *i* 个能力维度，定义有方向的预期差值：

$$G_i=P_i-E_i$$

负值表示感知表现低于预期，正值表示超出预期；它并不必然等于失望或惊喜。

加权预期不足指标：

$$D=\sum_{i=1}^{n} w_i\max(0,E_i-P_i),\qquad w_i\geq0,\quad \sum_iw_i=1.$$

量表需要具有可比性，权重应由目标用户研究确定。在具有共同测量标准时，还应单独评价感知表现 P 与实际能力 C 的偏差，防止满意度较高却误判系统能力。

候选综合价值模型：

$$U=\alpha V+\beta A+\gamma T-\delta D-\eta B.$$

上述公式是待验证的操作化模型，并非经过实证拟合的定律。系数、变量测量和函数形式均需检验。优化必须受到核心需求满足、安全、隐私、透明度和用户自主性的约束，情感依恋并不是越高越好。

### 4. 六项理论命题

1. **感知智能相对性。** 智能评价取决于表现、角色预期与使用情境，而不只取决于绝对模型能力。
2. **形态隐性承诺。** 外观与身份会在使用之前形成对能力的推断，即使营销没有明示。
3. **交互渠道适配。** 不同渠道引发不同能力预期。开放式语言可能引入非语言伴侣无需承担的承诺。
4. **行为自洽优先。** 对非语言陪伴而言，稳定、符合情境的行为可能比丰富但不一致的行为更有价值。
5. **情感表达留白。** 可读但具有合理解释空间的行为，可能支持良性情感想象，不应误导用户相信机器具有真实意识。
6. **动态预期适配。** 用户预期、熟悉程度、关系和需求可能随时间改变，需要在新鲜感之外建立稳定价值。

### 5. 十项产品设计法则

| 法则 | 设计要求 |
|---|---|
| 形态承诺 | 检验外观所暗示的能力是否能够兑现。 |
| 角色边界 | 先定义陪伴关系与能力边界，再决定功能。 |
| 最小充分智能 | 优先稳定实现核心需求，再扩展通用智能。 |
| 交互复杂度适配 | 选择适合角色及技术水平的表达渠道。 |
| 行为自洽 | 维持状态、个性和情境反应的一致性。 |
| 情感留白 | 提供合理想象空间，但不掩盖真实功能限制。 |
| 有限自主性 | 兼顾主动性、可预测性与用户控制。 |
| 缺陷容忍 | 设计合理的错误恢复，不把故障包装成个性。 |
| 共同成长 | 经用户知情同意，随相处时间适应其偏好。 |
| 真实信任 | 明确披露机器身份、能力范围及限制。 |

### 6. AI 陪伴硬件中的应用

| 角色定位 | 可能形成的预期 | 优先能力 |
|---|---|---|
| 人类型伴侣 | 语言、情境、记忆、社会智能 | 稳健沟通、行为一致性、边界 |
| 常见动物型 | 动物行为、主人识别、触摸反馈 | 可靠感知与可信行为 |
| 原创虚构生命体 | 独特个性、表达线索、自洽逻辑 | 独有动作、声音、状态与交互规则 |
| 环境型陪伴 | 持续存在、适度响应、低打扰 | 稳定感官反馈及主动控制 |

这些是设计假设，不是市场销量排名。原创或抽象形态有可能减少部分预设，也可能使情绪不易识别；如果对话本身是用户的核心需求，类人交互完全可能是更好的选择。

例如，一款原创桌面陪伴生物可以通过抚摸感知、柔和动作、非语言声音、稳定个性和互动节奏适应提供陪伴，而不必在此定位之外实现百科问答。

### 7. 可证伪假设与研究计划

- **H1：** 在系统实际能力相同的条件下，角色线索会改变交互前的认知预期。
- **H2：** 控制核心需求满足后，重要维度上的预期不足越大，满意度可能越低。
- **H3：** 对能力有限的非语言陪伴机器人，适度抽象形态可能比高度拟真形态得到更高的行为适配评价。
- **H4：** 在行为丰富度相近的条件下，具有情境连续性的行为可能产生更高的情感价值。
- **H5：** 预期适配可能通过满意度及适当信任影响使用或购买意愿。
- **H6：** 稳定个性及征得同意的适应机制可能在新鲜感消退后继续创造价值。
- **H7：** 过低的初始预期可能降低感知价值和采用意愿。

建议开展随机析因实验，交叉操纵角色线索（如类人、虚构生命体）与实际能力（有限、增强）。尽量控制外观吸引力、价格信息、披露及其他体验条件，并通过预实验验证操纵是否有效；另设实验将行为一致性与丰富度分离。于交互前测量预期，通过标准情景验证能力，交互后测量感知表现、情感价值、满意度和信任校准；纵向记录自愿使用及实际付费行为。预注册主要假设、指标、排除规则和分析方法，依据预实验效应量确定样本量，报告不支持假设的结果及个体差异。

### 8. 适用范围与理论边界

CEA 是一个提议中的综合框架，不是已证实的普遍科学定律，也不是对商业成功的唯一解释或原创性证明。产品采用还受到价格、工业设计、营销、供应、可靠性和用户偏好影响。长期预期可能上升，也可能随熟悉而降低。CEA 不应用于虚构机器意识、隐瞒风险、操纵用户依恋或替代专业医疗照护。

### 9. 产品开发流程

1. 识别用户真实需求及希望建立的关系。
2. 定义产品角色及隐性能力承诺。
3. 测量用户预期并确定重要能力缺口。
4. 选择满足需求的最小充分、可靠的交互能力。
5. 验证需求满足、可用性、信任及能力误判。
6. 验证长期使用价值，而非只关注首次惊喜。
7. 同步迭代角色、能力及真实的产品沟通。

---

## References / 参考文献

These works provide foundations and related evidence; they do not establish CEA itself. 以下文献为理论基础与相关证据，不代表 CEA 已获得独立实证验证。

1. Fong, T., Nourbakhsh, I., & Dautenhahn, K. (2003). A survey of socially interactive robots. *Robotics and Autonomous Systems*, 42(3–4), 143–166. [Paper / 原文](https://www-2.cs.cmu.edu/~illah/PAPERS/socialroboticssurvey.pdf).
2. Goetz, J., Kiesler, S., & Powers, A. (2003). Matching robot appearance and behavior to tasks to improve human-robot cooperation. *IEEE RO-MAN*. [DOI](https://doi.org/10.1109/ROMAN.2003.1251796).
3. Paepcke, S., & Takayama, L. (2010). Judging a bot by its cover: An experiment on expectation setting for personal robots. *ACM/IEEE HRI*. [DOI](https://doi.org/10.1109/HRI.2010.5453268).
4. Kwon, M., Jung, M. F., & Knepper, R. A. (2016). Human expectations of social robots. [Paper / 原文](https://rpal.cs.cornell.edu/docs/KwoEtal_WS_HRI_2016.pdf).
5. Novelty experience in prolonged interaction: A qualitative study of socially-isolated college students' in-home use of a robot companion animal. (2022). *Frontiers in Robotics and AI*. [DOI](https://doi.org/10.3389/frobt.2022.733078).
6. From pets to robots: MojiKit as a data-informed toolkit for affective HRI design. (2026). *ACM CHI*. [DOI](https://doi.org/10.1145/3772318.3790830).
7. Nagoya University. Meet Paro, the robot baby seal. [Interview / 发明者访谈](https://en.nagoya-u.ac.jp/news/articles/voice_034/).

## License / 许可协议

This work is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**. See the [LICENSE](LICENSE) file for the full terms.

本作品采用 **知识共享署名 4.0 国际许可协议（CC BY 4.0）** 进行许可，完整条款见 [LICENSE](LICENSE) 文件。他人可在署名的前提下自由共享、复制、改编和传播本作品。

## Citation / 引用建议

whuaying. (2026). *Cognitive Expectation Alignment (CEA): A proposed design framework for AI companionship* (v0.1). https://github.com/whuaying/CEA

This repository documents a proposed framework for further discussion and empirical evaluation. Publication here does not constitute peer review.

本仓库用于记录理论框架，供进一步讨论和实证验证；公开发布不等于学术同行评审。
