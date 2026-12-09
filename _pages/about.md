---
permalink: /
title: "Keyao Xu"
excerpt: "M.Sc. student in mathematics at Nankai University, working on LLM data pipelines, math reasoning, and VLM agents."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="home" markdown="0">
<h2 id="about"><span lang="en">About</span><span lang="zh-CN">个人简介</span></h2>
<p><span lang="en">I am a master's student at the <strong>School of Mathematical Sciences, Nankai University</strong>. I work on <strong>data for large language models</strong>: how training data is synthesized, filtered, verified, and evaluated, with a focus on <strong>mathematical reasoning</strong>.</span><span lang="zh-CN">我是<strong>南开大学数学科学学院</strong>的硕士研究生，关注<strong>大模型数据</strong>：训练数据如何合成、筛选、校验与评测，重点是<strong>数学推理</strong>方向。</span></p>
<p><span lang="en">At <strong>ByteDance Seed</strong> I built multi-stage math-reasoning data pipelines and the evaluation harness for base models. At <strong>Xiaohongshu</strong> I worked on multimodal representations and semantic IDs with <strong>Qwen2.5-VL</strong>. I am now a research intern at the <strong>Embodied Brain Lab (EBL), Tianjin University</strong>, building VLM agents that diagnose and repair their own failures. A background in dynamical systems shapes how I think about learning and evaluation.</span><span lang="zh-CN">在<strong>字节跳动 Seed</strong> 为基座模型搭建数学推理数据的多阶段管线与评测 Harness；在<strong>小红书</strong>基于 <strong>Qwen2.5-VL</strong> 做多模态表征与语义 ID；目前在<strong>天津大学 Embodied Brain Lab（EBL）</strong>做 VLM Agent 的失败诊断与自修复。动力系统背景让我习惯从结构和可验证性的角度看待模型训练与评测。</span></p>
<p class="interests"><span class="interests-label"><span lang="en">Research interests</span><span lang="zh-CN">研究兴趣</span></span><span class="chip"><span lang="en">LLM Data Pipelines</span><span lang="zh-CN">大模型数据管线</span></span><span class="chip"><span lang="en">Mathematical Reasoning</span><span lang="zh-CN">数学推理</span></span><span class="chip"><span lang="en">RLVR &amp; Post-training</span><span lang="zh-CN">RLVR 与后训练</span></span><span class="chip"><span lang="en">LLM Evaluation</span><span lang="zh-CN">大模型评测</span></span><span class="chip"><span lang="en">VLM Agents</span><span lang="zh-CN">VLM Agent</span></span><span class="chip"><span lang="en">World Models</span><span lang="zh-CN">世界模型</span></span></p>
<h2 id="news"><span lang="en">News</span><span lang="zh-CN">近期动态</span></h2>
<ul class="news-list"><li><span class="news-date">Nov. 2026</span><span class="news-text"><span lang="en">Completed my research internship at <strong>ByteDance Seed</strong>, building math-reasoning data pipelines for base models.</span><span lang="zh-CN">结束在<strong>字节跳动 Seed</strong> 的研究实习，为基座模型搭建数学推理数据管线。</span></span></li><li><span class="news-date">Nov. 2026</span><span class="news-text"><span lang="en">Our team won <strong>Second Prize</strong> in the Embodied AI track of the BoHack Tianjin Youth Hackathon.</span><span lang="zh-CN">带队获「BoHack」天津青年黑客松具身智能赛道<strong>二等奖</strong>。</span></span></li><li><span class="news-date">Nov. 2026</span><span class="news-text"><span lang="en"><a href="https://arxiv.org/abs/2611.21258">ThinkWAM</a> is now on arXiv.</span><span lang="zh-CN"><a href="https://arxiv.org/abs/2611.21258">ThinkWAM</a> 已发布于 arXiv。</span></span></li><li><span class="news-date">Sep. 2026</span><span class="news-text"><span lang="en"><a href="https://github.com/HaoyunT/HaM_World">HaM-World</a> was accepted to <strong>NeurIPS 2026</strong>.</span><span lang="zh-CN"><a href="https://github.com/HaoyunT/HaM_World">HaM-World</a> 被 <strong>NeurIPS 2026</strong> 录用。</span></span></li><li><span class="news-date">Sep. 2026</span><span class="news-text"><span lang="en">I started my master's studies in Mathematics at <strong>Nankai University</strong>.</span><span lang="zh-CN">进入<strong>南开大学</strong>攻读数学硕士学位。</span></span></li><li><span class="news-date">Nov. 2024</span><span class="news-text"><span lang="en">Our work on multi-patch stability was published in <a href="https://doi.org/10.3390/axioms13110783">Axioms</a>.</span><span lang="zh-CN">关于多斑块系统稳定性的研究发表于 <a href="https://doi.org/10.3390/axioms13110783">Axioms</a>。</span></span></li></ul>
<h2 id="experience"><span lang="en">Experience</span><span lang="zh-CN">实习经历</span></h2>
<div class="entry">
<div class="entry-logo"><img src="/images/bytedance.png" alt="ByteDance logo"></div>
<div class="entry-body"><div class="entry-head"><h3><span lang="en">Nankai Mathematics × ByteDance Seed</span><span lang="zh-CN">南开数学 × 字节跳动 Seed</span></h3><span class="date"><span lang="en">08 – 11 / 2026</span><span lang="zh-CN">2026.08 – 2026.11</span></span></div><p class="role"><span lang="en">Base-Model Data Research Intern</span><span lang="zh-CN">基座模型数据研究实习生</span></p><p class="desc"><span lang="en">Built a multi-stage math-reasoning data pipeline for base models: problem synthesis → quality filtering → batch inference → answer verification → error analysis. Every stage persists its outputs for tracing, and failed samples flow back for regeneration and re-verification. Rebuilt the math-reasoning evaluation harness into modular task configuration, inference, answer parsing, grading, and error handling, so data iterations can be checked quickly and reproducibly.</span><span lang="zh-CN">为基座模型搭建数学推理数据的多阶段管线：题目合成 → 质量过滤 → 批量推理生成解答 → 答案校验 → 错误分析；各阶段中间产物落盘可追溯，失败样本回流重新生成与验证。重构数学推理评测 Harness，拆分为任务配置、模型推理、答案解析、自动判分与异常处理模块，让数据迭代的效果能快速、可复现地验证。</span></p><p class="stack">Data Synthesis · Quality Filtering · Answer Verification · Evaluation Harness</p></div>
</div>
<div class="entry">
<div class="entry-logo"><img src="/images/xiaohongshu.png" alt="Xiaohongshu logo" class="bleed"></div>
<div class="entry-body"><div class="entry-head"><h3><span lang="en">Xiaohongshu</span><span lang="zh-CN">小红书</span></h3><span class="date"><span lang="en">03 – 07 / 2026</span><span lang="zh-CN">2026.03 – 2026.07</span></span></div><p class="role"><span lang="en">Multimodal LLM Algorithm Intern</span><span lang="zh-CN">多模态大模型算法实习生</span></p><p class="desc"><span lang="en">Extracted image-text representations of notes with <strong>Qwen2.5-VL-7B</strong> and designed an <strong>RQ-KMeans + FSQ</strong> hybrid quantizer for three-level semantic IDs: two 256-centroid residual levels for shared semantics, plus a final level that projects the residual to 4 dimensions × 4 levels (256 codes) for fine-grained distinction. Final-level code usage rose from 64% to 83%. Used as generation targets for generative retrieval, the IDs lifted offline Recall@1000 from 25.0% to 27.0% under identical code length, vocabulary, and model settings.</span><span lang="zh-CN">基于 <strong>Qwen2.5-VL-7B</strong> 提取笔记图文表征，设计 <strong>RQ-KMeans + FSQ</strong> 混合量化构建三级语义 ID：前两级各 256 个聚类中心逐级编码语义与残差，末级将残差投影至 4 维 × 4 档组合为 256 个细粒度码字，末级码字使用率由 64% 提升至 83%；作为生成式召回的生成目标，在编码长度、词表与模型配置一致的对照下，离线 Recall@1000 由 25.0% 提升至 27.0%。</span></p><p class="stack">Qwen2.5-VL · Multimodal Representations · Semantic IDs · Generative Retrieval</p></div>
</div>
<div class="entry">
<div class="entry-logo"><span class="text-logo">EBL</span></div>
<div class="entry-body"><div class="entry-head"><h3><a href="https://tju-ma-ebl.github.io/"><span lang="en">Embodied Brain Lab (EBL), Tianjin University</span><span lang="zh-CN">天津大学 Embodied Brain Lab（EBL）</span></a></h3><span class="date"><span lang="en">09 / 2026 – Present</span><span lang="zh-CN">2026.09 – 至今</span></span></div><p class="role"><span lang="en">VLM Agent Research Intern</span><span lang="zh-CN">VLM Agent 研究实习生</span></p><p class="desc"><span lang="en">LoopRSR: a VLM agent that reads images, joint, and contact signals from a failed real-robot run, locates the failing stage, reproduces it in a simulation scene generated from real photos, and repairs only that stage. A consistency check rejects lucky "fake fixes" before the repair is re-validated on the robot, and fixes are stored as reusable experience. Stage-level repair fixed 12/12 controlled failure cases in Isaac Sim, versus 10/12 for a global-search baseline.</span><span lang="zh-CN">LoopRSR：VLM Agent 读取真机失败时的图像、关节与接触信号，定位出错阶段，从真实照片生成仿真场景复现失败，只修正出错阶段；用一致性校验拦下偶然成功的“假修复”后再回真机复验，修正经验存入记忆供复用。在 Isaac Sim 的 12 个受控失败案例上修复 12/12，全局搜索基线为 10/12。</span></p><p class="stack">VLM Agent · Self-Verification · Experience Memory · Real-to-Sim-to-Real</p></div>
</div>
<h2 id="publications"><span lang="en">Publications</span><span lang="zh-CN">论文成果</span></h2>
<p class="section-note"><span lang="en">* Equal contribution. † Co-corresponding authors.</span><span lang="zh-CN">* 表示共同贡献，† 表示共同通讯作者。</span></p>
<div class="paper">
<div class="paper-media"><a href="https://thinkwam-project.github.io/"><img src="https://haoyunt.github.io/images/ThinkWAM.webp" alt="ThinkWAM overview" loading="lazy"></a></div>
<div class="paper-body">
<span class="venue">arXiv preprint · 2026</span>
<h3><a href="https://arxiv.org/abs/2611.21258">ThinkWAM: Rethinking Latent Futures for Action Refinement</a></h3>
<p class="authors">Haoyun Tang*, Baqiao Deng*, Enjin Zhou, Songwen Tian, <strong>Keyao Xu</strong>, Bowen Jing, Kun Wang, Ke Ma, Zhandong Mei†, Huibin Li†</p>
<p class="desc"><span lang="en">Closes the gap between an action proposal and its predicted future: the proposal corrects multi-horizon future latents that condition a second action pass, reaching 64.4% real-world OOD success at 101.2 ms per chunk.</span><span lang="zh-CN">先提出动作，再用它修正多时间尺度的未来隐变量，并以修正后的未来引导第二轮动作生成；真机分布外任务成功率 64.4%，每个动作块推理 101.2 ms。</span></p>
<p class="links"><a class="link-btn" href="https://arxiv.org/abs/2611.21258"><i class="fas fa-file-lines" aria-hidden="true"></i>arXiv</a><a class="link-btn" href="https://www.alphaxiv.org/abs/2611.21258"><i class="fas fa-file-lines" aria-hidden="true"></i>alphaXiv</a><a class="link-btn" href="https://thinkwam-project.github.io/"><i class="fas fa-globe" aria-hidden="true"></i><span lang="en">Website</span><span lang="zh-CN">项目主页</span></a><a class="link-btn" href="https://github.com/HaoyunT/Thinkwam"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a></p>
</div>
</div>
<div class="paper featured">
<div class="paper-media"><a href="https://raw.githubusercontent.com/HaoyunT/HaM_World/main/assets/architecture_overview.png"><img src="https://raw.githubusercontent.com/HaoyunT/HaM_World/main/assets/architecture_overview.png" alt="HaM-World architecture" loading="lazy"></a></div>
<div class="paper-body">
<span class="venue">NeurIPS 2026</span>
<h3><a href="https://github.com/HaoyunT/HaM_World">HaM-World: Soft-Hamiltonian World Models with Selective Memory for Planning</a></h3>
<p class="authors">Haoyun Tang*, Haodong Cui*, <strong>Keyao Xu</strong>, Zhandong Mei†, Kun Wang†</p>
<p class="desc"><span lang="en">Soft-Hamiltonian latent dynamics and selective memory for long-horizon prediction and model-based planning.</span><span lang="zh-CN">结合软哈密顿隐空间动力学与选择性记忆，研究长时序预测和基于世界模型的规划。</span></p>
<p class="links"><a class="link-btn" href="https://github.com/HaoyunT/HaM_World"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a><a class="link-btn" href="https://github.com/HaoyunT/HaM_World#results"><i class="fas fa-chart-simple" aria-hidden="true"></i><span lang="en">Results</span><span lang="zh-CN">实验结果</span></a><a class="link-btn" href="https://raw.githubusercontent.com/HaoyunT/HaM_World/main/assets/architecture_overview.png"><i class="fas fa-image" aria-hidden="true"></i><span lang="en">Architecture</span><span lang="zh-CN">框架图</span></a></p>
</div>
</div>
<div class="paper">
<div class="paper-media"><a href="https://doi.org/10.3390/axioms13110783" class="math-visual"><svg viewBox="0 0 220 140" role="img" aria-label="Illustrative network of interacting patches and a Lyapunov stability function">
<defs><linearGradient id="math-wash" x2="1" y2="1"><stop stop-color="#f8f4ff"/><stop offset="1" stop-color="#eae1f5"/></linearGradient></defs>
<rect width="220" height="140" rx="6" fill="url(#math-wash)"/>
<g stroke="#a28abc" stroke-width="1.4"><path d="M33 43 70 24 104 49 85 86 45 96 33 43 85 86M70 24 85 86M45 96 104 49M33 43 104 49" fill="none"/></g>
<g fill="#7954a4" stroke="#fff" stroke-width="2"><circle cx="33" cy="43" r="7"/><circle cx="70" cy="24" r="8"/><circle cx="104" cy="49" r="7"/><circle cx="85" cy="86" r="8"/><circle cx="45" cy="96" r="7"/></g>
<path d="M122 52h15m-4-4 4 4-4 4" stroke="#a28abc" fill="none" stroke-width="1.5"/>
<text x="153" y="59" font-size="23" font-family="Georgia,serif" font-style="italic" fill="#65418c">V̇ ≤ 0</text>
<text x="147" y="78" font-size="8" fill="#796b87">GLOBAL STABILITY</text>
<text x="110" y="125" text-anchor="middle" font-size="8" letter-spacing="1.4" fill="#796b87">MULTI-PATCH SYSTEMS</text>
</svg></a></div>
<div class="paper-body">
<span class="venue">Axioms, 13(11), 783 · 2024</span>
<h3><a href="https://doi.org/10.3390/axioms13110783">The Stability of a Predator–Prey Model with Cross-Dispersal in a Multi-Patch Environment</a></h3>
<p class="authors"><strong>Keyao Xu</strong>, Keyu Peng, Shang Gao</p>
<p class="desc"><span lang="en">Graph-theoretic and Lyapunov methods for the global stability of nonlinear multi-patch dynamical systems.</span><span lang="zh-CN">利用图论与 Lyapunov 方法，建立多斑块非线性动力系统的全局稳定性判据。</span></p>
<p class="links"><a class="link-btn" href="https://doi.org/10.3390/axioms13110783"><i class="fas fa-file-lines" aria-hidden="true"></i><span lang="en">Paper</span><span lang="zh-CN">论文</span></a><span class="doi">DOI: 10.3390/axioms13110783</span></p>
</div>
</div>
<h2 id="projects"><span lang="en">Projects</span><span lang="zh-CN">研究项目</span></h2>
<div class="project">
<div class="project-body">
<div class="project-head"><h3><span lang="en">Math-Reasoning RLVR: Data Selection and Verifiable Rewards for GRPO</span><span lang="zh-CN">数学推理 RLVR：面向 GRPO 的数据筛选与可验证奖励</span></h3><span class="status"><span lang="en">Ongoing</span><span lang="zh-CN">进行中</span></span></div>
<p class="desc"><span lang="en">Studies how the choice of RL data shapes reinforcement learning with verifiable rewards on math. Builds a deduplicated, benchmark-decontaminated set of verifiable math problems with pass-rate difficulty tiers, trains GRPO on Qwen2.5-Math-1.5B with a rule-based plus symbolic-equivalence verifier, and compares difficulty-filtered against random data on MATH500 and AIME24.</span><span lang="zh-CN">研究 RL 数据的选择如何影响数学推理上的可验证奖励强化学习：构建去重、对评测集去污染、答案可验证的数学题集，按参考模型通过率分档难度；在 Qwen2.5-Math-1.5B 上用规则判分 + 符号等价校验的验证器训练 GRPO，在 MATH500 与 AIME24 上对比难度筛选数据与随机数据。</span></p>
<p class="stack">GRPO · verl · Qwen2.5-Math · Data Curation</p>
<p class="links"></p>
</div>
</div>
<div class="project has-media">
<div class="project-media"><video class="full-frame" autoplay muted loop playsinline preload="auto" width="720" height="544" poster="/images/b601-pick-place-poster.jpg" src="/images/b601-pick-place.mp4"></video></div><div class="project-body">
<div class="project-head"><h3><span lang="en">VLM Action Model: Automated SFT Data and Qwen3.5-2B LoRA Fine-tuning on reBot B601</span><span lang="zh-CN">VLM 动作模型：自动化 SFT 数据构建与 Qwen3.5-2B LoRA 微调（reBot B601）</span></h3><span class="date">11 / 2026</span></div>
<p class="desc"><span lang="en">Ported the Show-Harness VLM agent to a 6-DoF <strong>reBot B601-DM</strong> arm with dual-view perception and IK execution: 2/10 zero-shot real-robot successes. A LoRA-tuned <strong>Qwen3.5-2B</strong> on 1,351 MuJoCo demo samples then grasped 3/3 and placed 2/3 in closed-loop simulation.</span><span lang="zh-CN">将 Show-Harness 视觉语言智能体移植到六轴 <strong>reBot B601-DM</strong>（双视角观测、逆运动学执行），零样本真机抓放 2/10 成功；再用 1,351 个 MuJoCo 示范样本 LoRA 微调 <strong>Qwen3.5-2B</strong>，仿真闭环抓取 3/3、放置 2/3。</span></p>
<p class="stack">Qwen3.5-2B · LoRA SFT · SFT Data Generation · MuJoCo</p>
<p class="links"><a class="link-btn" href="https://github.com/keyao0121/rebot-b601-show-harness"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a><a class="link-btn" href="/images/b601-hardware-trial.mp4"><i class="fas fa-circle-play" aria-hidden="true"></i><span lang="en">Real-robot recording</span><span lang="zh-CN">真机录像</span></a></p><p class="media-note"><span lang="en">Looping video: AI-reconstructed demonstration.</span><span lang="zh-CN">循环视频为 AI 重建演示。</span></p>
</div>
</div>
<div class="project">
<div class="project-body">
<div class="project-head"><h3><span lang="en">Risk-aware IL/RL Adaptive Mixing for Policy Optimization</span><span lang="zh-CN">风险感知的 IL/RL 自适应混合策略优化</span></h3><span class="status"><span lang="en">Ongoing</span><span lang="zh-CN">进行中</span></span></div>
<p class="desc"><span lang="en">Adapts the IL/RL mixing weight at the policy-update level: the imitation weight is raised only when a held-out, importance-weighted lower confidence bound on its marginal return gain shows it is no worse than pure RL, with derived convergence and safety ranges. Benchmarked against BC+PPO, DAPG and fixed weights on MuJoCo Hopper / Walker2d; the same question underlies how to mix SFT and RL in LLM post-training.</span><span lang="zh-CN">在策略更新层面自适应调节 IL/RL 混合权重：以纯 RL 更新为参照，用留出数据、重要性加权与置信下界估计模仿方向的边际回报收益，仅在高概率不劣于纯 RL 时放大模仿权重，并推导权重的收敛区间与安全区间；在 MuJoCo Hopper / Walker2d 上对比 BC+PPO、DAPG 与固定权重方法；同一问题对应大模型后训练中 SFT 与 RL 的配比。</span></p>
<p class="stack">PPO · Imitation Learning · MuJoCo</p>
<p class="links"></p>
</div>
</div>
<div class="project has-media">
<div class="project-media"><video autoplay muted loop playsinline preload="auto" width="640" height="360" poster="https://haoyunt.github.io/images/thinkwam_realrobot_poster.jpg?v=4" src="https://haoyunt.github.io/images/thinkwam_realrobot.mp4?v=4"></video></div><div class="project-body">
<div class="project-head"><h3><span lang="en">ThinkWAM Real-Robot Deployment (Galaxea A1Z)</span><span lang="zh-CN">ThinkWAM 真机部署（Galaxea A1Z）</span></h3></div>
<p class="desc"><span lang="en">Deployed ThinkWAM on a Galaxea A1Z arm for pick-and-place under three out-of-distribution conditions with human disturbance: 64.4% mean success at 101.2 ms per action chunk.</span><span lang="zh-CN">在 Galaxea A1Z 机械臂上部署 ThinkWAM 做抓取放置，覆盖三类分布外条件并加入人为干扰：平均成功率 64.4%，每个动作块推理 101.2 ms。</span></p>
<p class="stack">World Action Model · OOD Generalization · Real Robot</p>
<p class="links"><a class="link-btn" href="https://thinkwam-project.github.io/"><i class="fas fa-globe" aria-hidden="true"></i><span lang="en">Website</span><span lang="zh-CN">项目主页</span></a><a class="link-btn" href="https://haoyunt.github.io/images/thinkwam_realrobot.mp4?v=4"><i class="fas fa-circle-play" aria-hidden="true"></i><span lang="en">Demo (2×)</span><span lang="zh-CN">演示（2 倍速）</span></a></p>
</div>
</div>
<div class="project has-media">
<div class="project-media"><video autoplay muted loop playsinline preload="auto" width="640" height="360" poster="/images/tianjin-hackathon-poster.jpg" src="/images/tianjin_hackathon_3x.mp4"></video></div><div class="project-body">
<div class="project-head"><h3><span lang="en">BoHack Tianjin Youth Hackathon: Dual-Station Pre-Welding Part Loading</span><span lang="zh-CN">「BoHack」天津青年黑客松：焊前双工位取料与装夹</span></h3><span class="date">11 / 2026</span></div>
<span class="prize"><span lang="en">Embodied AI Track · Second Prize · Team Lead</span><span lang="zh-CN">具身智能赛道 · 二等奖 · 队长</span></span><p class="desc"><span lang="en">Led a desktop dual-station prototype on a <strong>reBot B601-DM</strong> arm for pre-welding loading and fixturing of automotive parts: both part sets seated in their fixtures in the customer's assembly orientation, horizontal-pin fixtures with CAD-checked insertion paths, a twin-roller sheet separator for stacked stamped plates, and an overhead-RGB orientation filter for loose square nuts that matches contours against CAD pose projections.</span><span lang="zh-CN">面向汽车零部件焊前取料与定位，带队基于 <strong>reBot B601-DM</strong> 搭建桌面双工位样机：两组零件按企业装配姿态在工装中就位，CAD 校核避让路径的水平销工装，叠放冲压薄板的双轮分张送料原型，以及用 CAD 姿态投影做轮廓匹配的散放螺母俯拍 RGB 朝向筛选原型。</span></p>
<p class="stack">reBot B601-DM · Fixture Design · CAD Path Check · RGB Contour Matching</p>
<p class="links"><a class="link-btn" href="/images/tianjin_hackathon_3x.mp4"><i class="fas fa-circle-play" aria-hidden="true"></i><span lang="en">Demo (3×)</span><span lang="zh-CN">演示（3 倍速）</span></a></p>
</div>
</div>
<div class="project has-media">
<div class="project-media"><img src="/images/vdp-square-observations.jpg" width="818" height="406" alt="NutAssemblySquare observations from the agent-view and wrist cameras at four timesteps" loading="lazy"><p class="media-note"><span lang="en">Policy inputs: agent-view (top) and wrist (bottom) cameras over one expert demo.</span><span lang="zh-CN">策略输入：一条专家示范中的桌面相机（上）与腕部相机（下）观测。</span></p></div><div class="project-body">
<div class="project-head"><h3><span lang="en">Visual Diffusion Policy with Temporal Memory</span><span lang="zh-CN">视觉 Diffusion Policy 机器人操控 + 时序记忆增强</span></h3><span class="date">09–10 / 2026</span></div>
<p class="desc"><span lang="en">Reproduced visual Diffusion Policy on RoboMimic NutAssemblySquare and added a gated state-space memory module between the visual encoders and the policy; baseline and memory model each succeeded 5/5 on the same test seeds in closed-loop MuJoCo evaluation.</span><span lang="zh-CN">在 RoboMimic NutAssemblySquare 上复现视觉 Diffusion Policy，在视觉编码器与策略之间加入门控状态空间记忆模块；MuJoCo 闭环评估中，基线与记忆模型在相同测试种子上各 5/5 成功。</span></p>
<p class="stack">PyTorch · RoboMimic · MuJoCo</p>
<p class="links"><a class="link-btn" href="https://github.com/keyao0121/visual-diffusion-policy"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a></p>
</div>
</div>
<div class="project has-media" id="supermimic">
<div class="project-media"><video class="full-frame" autoplay muted loop playsinline preload="metadata" width="800" height="322" aria-label="Unitree G1 walking on the left and running on the right in MuJoCo" poster="/images/supermimic-g1-poster.jpg" src="/images/supermimic-g1-demo.mp4"></video><p class="media-note"><span lang="en">MuJoCo simulation · Walk (left), run (right) · 1× speed</span><span lang="zh-CN">MuJoCo 仿真 · 左侧走路，右侧跑步 · 原速播放</span></p></div><div class="project-body">
<div class="project-head"><h3><span lang="en">SuperMimic Humanoid Motion Tracking Reproduction</span><span lang="zh-CN">SuperMimic 人形机器人运动跟踪复现</span></h3><span class="date">11 / 2026</span></div>
<p class="desc"><span lang="en">Trained a world model and tracking policy from scratch for Unitree G1 on a single RTX A6000. In MuJoCo, the same policy tracked two 50 Hz LAFAN1 sequences from the first frame to the last, walking for 261.30 s and running for 237.80 s.</span><span lang="zh-CN">在单张 RTX A6000 上从头联合训练 Unitree G1 的世界模型与运动跟踪策略。在 MuJoCo 仿真中，同一策略从首帧连续跟踪两条 50 Hz 的 LAFAN1 参考动作，完成 261.30 秒走路和 237.80 秒跑步。</span></p>
<p class="stack">MuJoCo Warp · PyTorch · Unitree G1 · LAFAN1</p>
<p class="links"><a class="link-btn" href="https://github.com/keyao0121/supermimic-repro"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a><a class="link-btn" href="https://github.com/keyao0121/supermimic-repro/releases/tag/g1-walk-run-9350"><i class="fas fa-circle-play" aria-hidden="true"></i><span lang="en">Full recordings</span><span lang="zh-CN">完整录像</span></a></p>
</div>
</div>
<h2 id="education"><span lang="en">Education</span><span lang="zh-CN">教育背景</span></h2>
<div class="entry">
<div class="entry-logo"><img src="/images/nankai-emblem.jpg" alt="Nankai University emblem"></div>
<div class="entry-body"><div class="entry-head"><h3><span lang="en">Nankai University</span><span lang="zh-CN">南开大学</span></h3><span class="date"><span lang="en">09 / 2026 – Present</span><span lang="zh-CN">2026.09 – 至今</span></span></div><p class="desc"><span lang="en">M.Sc. in Mathematics · School of Mathematical Sciences</span><span lang="zh-CN">数学硕士 · 数学科学学院</span></p></div>
</div>
<div class="entry">
<div class="entry-logo"><img src="https://xxgk.nefu.edu.cn/virtual_attach_file.vsb?afc=RU4-74Um7ioz7DoVRCPLmfkM4GiLmG2aMNLbMmVkMRMfoR70gihFp2hmCIa0UYybU1yPU1hVn7LDozlZUz-4nmffnNlaUllPnmQRUmLYUlnFL8L4Lm-YL46Foz9iLlLJv2bjo4OeosAZQDxJgDTJQty0Lz7iL1y8MR9agtA8pUdcc&amp;oid=1680665402&amp;tid=1152&amp;nid=4480&amp;e=.png" alt="Northeast Forestry University emblem"></div>
<div class="entry-body"><div class="entry-head"><h3><span lang="en">Northeast Forestry University</span><span lang="zh-CN">东北林业大学</span></h3><span class="date">09 / 2022 – 07 / 2026</span></div><p class="desc"><span lang="en">B.Sc. in Mathematics · College of Science</span><span lang="zh-CN">数学学士 · 理学院</span></p></div>
</div>
<h2 id="awards"><span lang="en">Awards & Honors</span><span lang="zh-CN">奖项荣誉</span></h2>
<ul class="awards"><li><span class="news-date">2023</span><span><span lang="en">Meritorious Winner, Mathematical Contest in Modeling</span><span lang="zh-CN">美国大学生数学建模竞赛 · M 奖</span></span></li><li><span class="news-date">2024</span><span><span lang="en">Provincial First Prize, Chinese Mathematics Competitions, Category A</span><span lang="zh-CN">全国大学生数学竞赛 A 类 · 省一等奖</span></span></li><li><span class="news-date">2024</span><span><span lang="en">First Prize, Northeast Three Provinces Mathematical Modeling Contest</span><span lang="zh-CN">东三省数学建模竞赛 · 一等奖</span></span></li><li><span class="news-date">2024</span><span><span lang="en">First-class University Scholarship · Top 5%</span><span lang="zh-CN">校级一等奖学金 · Top 5%</span></span></li></ul>
</div>
