<!-- generated:series-index -->
# AI 长期记忆实战

用经过本地验证的 POC，逐步搭建可分层、可检索、可治理、可恢复的 AI 长期记忆系统。

1. [只用文件夹和 Markdown，怎么搭一个最小可用的三层 AI 记忆系统？](https://github.com/ExDevilLee/ai-work-system/wiki/16-%E5%8F%AA%E7%94%A8%E6%96%87%E4%BB%B6%E5%A4%B9%E5%92%8C-Markdown%EF%BC%8C%E6%80%8E%E4%B9%88%E6%90%AD%E4%B8%80%E4%B8%AA%E6%9C%80%E5%B0%8F%E5%8F%AF%E7%94%A8%E7%9A%84%E4%B8%89%E5%B1%82-AI-%E8%AE%B0%E5%BF%86%E7%B3%BB%E7%BB%9F%EF%BC%9F)
   通过 macOS 与 Win11 各 18 次正式实验、6 次探索性模型对照，以及在 macOS 上用第二个模型配置补做的 36 次正式对照，验证只用文件夹与 Markdown 把当前状态、稳定记忆和可索引资料分开，能否减少 AI 为单一任务读取的项目文本。

2. [长期记忆里，哪些信息应该常驻，哪些应该按需读取？](https://github.com/ExDevilLee/ai-work-system/wiki/17-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E9%87%8C%EF%BC%8C%E5%93%AA%E4%BA%9B%E4%BF%A1%E6%81%AF%E5%BA%94%E8%AF%A5%E5%B8%B8%E9%A9%BB%EF%BC%8C%E5%93%AA%E4%BA%9B%E5%BA%94%E8%AF%A5%E6%8C%89%E9%9C%80%E8%AF%BB%E5%8F%96%EF%BC%9F)
   在 macOS 上用两组模型配置各完成 36 次正式实验，并在 Win11 补充跨平台对照，对比全部常驻、选择性常驻和仅索引三种策略；除了变化频率、遗漏后果、检索成本与维护风险，执行配置的主动核对行为也会改变按需读取的实际成本。

3. [一条临时经验，什么时候值得成为长期记忆？](https://github.com/ExDevilLee/ai-work-system/wiki/18-%E4%B8%80%E6%9D%A1%E4%B8%B4%E6%97%B6%E7%BB%8F%E9%AA%8C%EF%BC%8C%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E5%80%BC%E5%BE%97%E6%88%90%E4%B8%BA%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%EF%BC%9F)
   通过 macOS 45 次正式运行的逐份 Review 建议、Win11 45 次正式计时评分，以及 macOS 上第二个模型配置的 36 次敏感性复核，对比直接晋升、规则门禁和分阶段人工门禁，观察一次成功、冲突、过期与敏感记录怎样被错误写成长期记忆，并检查治理门禁的结果方向能否在另一组配置下复现。

4. [长期记忆发生冲突或过期时，应该替代、降级还是删除？](https://github.com/ExDevilLee/ai-work-system/wiki/19-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E5%8F%91%E7%94%9F%E5%86%B2%E7%AA%81%E6%88%96%E8%BF%87%E6%9C%9F%E6%97%B6%EF%BC%8C%E5%BA%94%E8%AF%A5%E6%9B%BF%E4%BB%A3%E3%80%81%E9%99%8D%E7%BA%A7%E8%BF%98%E6%98%AF%E5%88%A0%E9%99%A4%EF%BC%9F)
   通过 macOS 与 Win11 共 90 次正式运行，以及 macOS 上第二个模型配置的 36 次敏感性复核，对比只追加、最新记录优先和显式生命周期治理，观察长期记忆面对冲突、过期、替代、范围收窄和紧急撤销时怎样退出当前行动，并检查治理结果的方向能否在另一组配置下复现。

5. [RAG 能把资料找回来，为什么还不等于系统形成了长期记忆？](https://github.com/ExDevilLee/ai-work-system/wiki/20-RAG-%E8%83%BD%E6%8A%8A%E8%B5%84%E6%96%99%E6%89%BE%E5%9B%9E%E6%9D%A5%EF%BC%8C%E4%B8%BA%E4%BB%80%E4%B9%88%E8%BF%98%E4%B8%8D%E7%AD%89%E4%BA%8E%E7%B3%BB%E7%BB%9F%E5%BD%A2%E6%88%90%E4%BA%86%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%EF%BC%9F)
   通过 macOS 与 Win11 共 90 次正式运行，以及 macOS 上第二个模型配置的 36 次敏感性复核，对比仅检索、检索加时间优先和检索加当前记忆治理，观察相同 Top-K 证据为什么仍可能产生不同的当前行动，并检查治理结果的方向能否在另一组配置下复现。

6. [为什么长期记忆需要一张“当前记忆地图”，而不应只藏在文件和索引里？](https://github.com/ExDevilLee/ai-work-system/wiki/21-%E4%B8%BA%E4%BB%80%E4%B9%88%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E9%9C%80%E8%A6%81%E4%B8%80%E5%BC%A0%E2%80%9C%E5%BD%93%E5%89%8D%E8%AE%B0%E5%BF%86%E5%9C%B0%E5%9B%BE%E2%80%9D%EF%BC%8C%E8%80%8C%E4%B8%8D%E5%BA%94%E5%8F%AA%E8%97%8F%E5%9C%A8%E6%96%87%E4%BB%B6%E5%92%8C%E7%B4%A2%E5%BC%95%E9%87%8C%EF%BC%9F)
   通过 macOS 上两个模型配置共 90 次正式 Agent 运行，验证当前记忆地图能否在不复制原始资料的前提下，显式表达状态、范围、关系和来源；实验没有证明地图让答案更准确或更快，但说明了它真正应该解决的治理问题；从本篇起验证策略改为 macOS 双模型配置敏感性复核（强力配置加快速配置）。

7. [长期记忆越来越多，怎样发现覆盖缺口和待治理事项？](https://github.com/ExDevilLee/ai-work-system/wiki/22-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%EF%BC%8C%E6%80%8E%E6%A0%B7%E5%8F%91%E7%8E%B0%E8%A6%86%E7%9B%96%E7%BC%BA%E5%8F%A3%E5%92%8C%E5%BE%85%E6%B2%BB%E7%90%86%E4%BA%8B%E9%A1%B9%EF%BC%9F)
   通过 macOS 上两组独立执行的 90 次正式运行，检验轻量覆盖治理投影能否帮助 Agent 发现覆盖缺口、逾期审查和未决治理项；实验没有证明投影让小型合成任务更准确，但验证了治理信号可以从事实源确定性派生并完整回链，也划清了不能自动处置的边界。

8. [AI 记忆恢复：复制文件为什么不够？](https://github.com/ExDevilLee/ai-work-system/wiki/23-AI-%E8%AE%B0%E5%BF%86%E6%81%A2%E5%A4%8D%EF%BC%9A%E5%A4%8D%E5%88%B6%E6%96%87%E4%BB%B6%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E5%A4%9F%EF%BC%9F)
   通过 macOS 上两组 session 请求配置各 18 格 Pilot（共 36 格），检验完整性校验、冲突停机、恢复后验证和 Human Gate 能否被编码为可审计的恢复资格链。最终产物 36/36 通过机械门禁；只读 Review 分别覆盖 9 格抽查和 18 格全量。过程还捕获了评分词法耦合与条件可见性违规，因此本文支持的是协议可执行性，不是真实备份可靠性或模型优劣。

9. [AI 不只要记住事实：规则、Skill 和工作流怎样成为长期记忆？](https://github.com/ExDevilLee/ai-work-system/wiki/24-AI-%E4%B8%8D%E5%8F%AA%E8%A6%81%E8%AE%B0%E4%BD%8F%E4%BA%8B%E5%AE%9E%EF%BC%9A%E8%A7%84%E5%88%99%E3%80%81Skill-%E5%92%8C%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%80%8E%E6%A0%B7%E6%88%90%E4%B8%BA%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%EF%BC%9F)
   通过 macOS 上两组模型配置的合成重复任务 Pilot，对比 prompt-only、guide-assisted 和 skill-workflow 三种条件。实验没有得到稳定的载体优劣排序：一组配置首轮分别通过 8/15、13/15、7/15，独立变体为 12/15、15/15、15/15；第二组配置在相同 Pilot-01 任务上三条件均为 15/15。结果支持把范围、来源、失败停止、Human Gate 和禁止自动晋升视为程序性记忆的核心边界，而不是把更重的载体本身当成效果证据。
