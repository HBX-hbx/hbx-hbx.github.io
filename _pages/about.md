---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 👋 About Me

Hi! I am a third-year Ph.D. student at [Tsinghua University](https://www.tsinghua.edu.cn/), majoring in Computer Science and Technology. I am a member of [THUNLP](http://nlp.csai.tsinghua.edu.cn/), advised by [Prof. Zhiyuan Liu](http://nlp.csai.tsinghua.edu.cn/~lzy/), and I am fortunate to work closely with [Dr. Chaojun Xiao](https://xcjthu.github.io/), [Prof. Ning Ding](https://www.stingning.cn/) and [Dr. Ganqu Cui](https://cgq15.github.io/). I received my bachelor's degree with honors from Tsinghua University in June 2024. I am currently a research intern at DeepSeek AI, working on post-training. I am also a co-founder of [Thinking-Space](https://thinking-space.ai/) and [OpenRUA](https://openrua.ai/).

My research centers around large foundation models and post-training. My current research topics include:

- **Alignment**: [DRM @ICLR27](https://arxiv.org/pdf/2609.33803), [AIR @COLM25](https://arxiv.org/pdf/2504.03612), [Tell Me More @ACL24](https://arxiv.org/pdf/2402.09205), [Dynamics of Zero-Shot Generalization @ACL25](https://arxiv.org/pdf/2406.11721)
- **Post-Training**: [Rethinking OPD I @TMLR](https://arxiv.org/pdf/2604.13016), [Rethinking OPD II](https://arxiv.org/pdf/2609.04172), [JustRL @ICLR26-Blog](https://arxiv.org/pdf/2512.16649), [Unsupervised RLVR @ICLR26](https://arxiv.org/pdf/2603.08660)
- **Recursive Self-Improvement (RSI)**: [AutoSFT](https://arxiv.org/pdf/2610.22194), [AutoRLBench](https://thinking-space.ai/AutoRLBench/), [StudyBench @EMNLP26](https://arxiv.org/pdf/2609.00787), [PACE-Bench @EMNLP26](https://arxiv.org/pdf/2608.14441)

If you are interested in collaboration, please feel free to reach out via e-mail!
<!-- <a href='https://scholar.google.com/citations?user=mb36VikAAAAJ'><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fscholar.google.com%2Fcitations%3Fuser%3Dmb36VikAAAAJ&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a> -->

<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->

<span class='anchor' id='news'></span>

# 🌟 News

<style>
  .news-list {
    max-height: 300px;
    overflow-y: auto;
    list-style-type: disc;
    padding: 0 1rem 0 20px;
    margin: 0 0 2rem;
    font-size: 0.9rem;
    line-height: 1.5;
    scrollbar-width: thin;
  }
  .news-list li { padding: 0.12rem 0; }
</style>
<ul class="news-list" aria-label="Recent news">
  <li><em>2026.12</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2604.13016">Rethinking OPD I</a> selected as one of <strong>The Top 100 AI Papers in 2026</strong> <a href="https://www.alphaxiv.org/abs/2612.the-top-100-ai-papers-in-2026">alphaXiv</a></li>
  <li><em>2026.12</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2609.33803">Diffusion Reward Models</a> accepted by ICLR 2027</li>
  <li><em>2026.12</em>: &nbsp;🎉 Selected for the <strong>NSFC Youth Student Basic Research Project</strong> (国家自然科学基金青年学生基础研究项目)!</li>
  <li><em>2026.11</em>: &nbsp;🎉 Honored to receive the 1984-Class Innovation Future Scholarship (Top 1), Dept. of CST!</li>
  <li><em>2026.11</em>: &nbsp;📣 <a href="https://thinking-space.ai/AutoRLBench/">AutoRLBench</a> has collected 50+ tasks and is still calling for contributions <a href="https://thinking-space.ai/AutoRLBench/blog.html"><i class="fas fa-book" aria-hidden="true"></i> Blog</a></li>
  <li><em>2026.11</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2604.13016">Rethinking OPD I</a> received the TMLR <strong>Journal-to-Conference (J2C) Certification</strong></li>
  <li><em>2026.11</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2611.01560">uni-robot-agent</a> released at arXiv — a unified harness for robot-use agents with open-weight models <a href="https://github.com/Open-RUA/uni-robot-agent"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a> <a href="https://uni-robot-agent.com"><i class="fas fa-globe" aria-hidden="true"></i> Website</a></li>
  <li><em>2026.10</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2610.25749">CoDI</a> accepted by EMNLP 2026 as <strong>Oral</strong> with <strong>SAC Highlight Award</strong></li>
  <li><em>2026.10</em>: &nbsp;🎉 Selected for the CAST Young Scientific and Technological Talent Development Program (中国科协青年科技人才培育工程博士生专项计划)</li>
  <li><em>2026.10</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2610.22194">AutoSFT</a> released at arXiv <a href="https://github.com/Thinking-Space/AutoSFT"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.10</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2604.13016">Rethinking OPD I</a> accepted by TMLR <a href="https://github.com/Thinking-Space/Rethinking-OPD"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.10</em>: &nbsp;🎉 Attending <a href="https://2026.emnlp.org/">EMNLP 2026</a> in Budapest, Hungary — let's chat!</li>
  <li><em>2026.09</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2609.33803">Diffusion Reward Models</a> released at arXiv <a href="https://github.com/thunlp/DRM"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.09</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2609.04172">Rethinking OPD II: One-Shot OPD</a> released at arXiv <a href="https://github.com/Thinking-Space/One-Shot-OPD"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.09</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2609.00787">StudyBench</a> released at arXiv and accepted by EMNLP 2026 <a href="https://github.com/thunlp/StudyBench"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.08</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2608.14441">PACE-Bench</a> released at arXiv and accepted by EMNLP 2026 <a href="https://github.com/thunlp/PACE-Bench"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.07</em>: &nbsp;🎉 Selected for the <a href="https://www.cie.org.cn/list_43/16649.html">CIE-Tencent Doctoral Research Incentive Project</a> (中国电子学会-腾讯大模型博士生科研激励计划，44 recipients nationwide)!</li>
  <li><em>2026.06</em>: &nbsp;🎉 Honored to be one of <a href="https://mp.weixin.qq.com/s/VwzvuyToY79B2DtWmenjVQ">Qingyuan InnoVibe 2026's Most Promising Rising Academic Stars</a> (25 Winners Nationwide)!</li>
  <li><em>2026.06</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2606.24530">NatureBench</a> released at arXiv <a href="https://github.com/FrontisAI/NatureBench"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a> <a href="https://frontisai.github.io/NatureBench"><i class="fas fa-trophy" aria-hidden="true"></i> Leaderboard</a></li>
  <li><em>2026.05</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2604.13016">Rethinking OPD I</a> accepted by ICML 2026 FoGen Workshop, see you in Seoul! BTW metrics are merged into <a href="https://github.com/verl-project/verl/pull/6469">veRL</a>.</li>
  <li><em>2026.05</em>: &nbsp;🎉 Honored to be recognized as a Gold Reviewer of ICML 2026 (Top 25%)!</li>
  <li><em>2026.05</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2602.02979">CPMobius</a> accepted by ICML 2026 <a href="https://github.com/thunlp/CPMobius"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.04</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2604.13016">Rethinking OPD I</a> released at arXiv <a href="https://github.com/thunlp/OPD"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2026.02</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2603.08660">Unsupervised RLVR</a> accepted by ICLR 2026 <a href="https://github.com/PRIME-RL/TTRL/tree/urlvr-dev"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.12</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2512.16649">JustRL</a> accepted by ICLR 2026 Blog Track <a href="https://github.com/thunlp/JustRL"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.10</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2510.01932">Veri-R1</a> released at arXiv <a href="https://github.com/H0key-22/Veri-R1"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.09</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2509.18154">MiniCPM-V 4.5</a> accepted by CVPR 2026 <a href="https://github.com/OpenBMB/MiniCPM-V"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.09</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2509.08827">Survey of RL for LRM</a> released at arXiv <a href="https://github.com/TsinghuaC3I/Awesome-RL-for-LRMs"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.07</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2504.03612">AIR</a> accepted by COLM 2025</li>
  <li><em>2025.06</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2506.07900">MiniCPM4</a> released at arXiv <a href="https://github.com/openbmb/minicpm"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.05</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2412.13549">EscapeBench</a> accepted by ACL 2025 <a href="https://github.com/qiancheng0/EscapeBench"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.05</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2406.11721">Dynamics of Zero-Shot Generalization</a> accepted by ACL 2025 <a href="https://github.com/thunlp/Dynamics-of-Zero-Shot-Generalization"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2025.02</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2502.01456">PRIME</a> released at arXiv <a href="https://github.com/PRIME-RL/PRIME"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2024.05</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2402.09205">Tell Me More</a> accepted by ACL 2024 <a href="https://github.com/OpenBMB/Tell_Me_More"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2024.05</em>: &nbsp;🔥 <a href="https://arxiv.org/pdf/2310.01377">UltraFeedback</a> accepted by ICML 2024 <a href="https://github.com/OpenBMB/UltraFeedback"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2023.10</em>: &nbsp;🎉 Our work on <a href="https://aclanthology.org/2023.emnlp-main.463">LLM-generated Text Detection</a> is accepted by EMNLP 2023 <a href="https://github.com/thunlp/LLM-generated-text-detection"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
  <li><em>2022.09</em>: &nbsp;🎉 <a href="https://arxiv.org/pdf/2206.08514">OpenBackdoor</a> accepted by NeurIPS Datasets &amp; Benchmarks 2022 <strong>(Spotlight)</strong> <a href="https://github.com/thunlp/OpenBackdoor"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a></li>
</ul>







<span class='anchor' id='publications'></span>

# 📝 Publications 

(* denotes equal/core contribution, <sup>†</sup> denotes project lead, <sup>‡</sup> indicates corresponding author.)

[<i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar](https://scholar.google.com/citations?user=mb36VikAAAAJ) · **3800+ citations**

- [SpinningRL: Efficient RLVR via Theoretical Reward Gain Modeling](https://openreview.net/forum?id=3bWLsX86q3)<br>
  Yike Zhang, Zhiyuan He, **Bingxiang He**, Xufang Luo, Jihang Xu, Bowen Dong, Tengyu Pan, Zhenyu Li, Yuqing Yang, Jianyong Wang<br>
  *ICLR 2027* 

- [AutoRLBench: Can AI Agents Diagnose and Repair RL Training Failures?](https://thinking-space.ai/AutoRLBench/)<br>
  **Bingxiang He**<sup>†</sup> and the AutoRLBench Team<br>
  [<i class="fas fa-book" aria-hidden="true"></i> Blog](https://thinking-space.ai/AutoRLBench/blog.html) [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/Thinking-Space/AutoRLBench) [<i class="fas fa-code-fork" aria-hidden="true"></i> Contribute](https://thinking-space.ai/AutoRLBench/contribute.html)

  <small>▸[<span class="x-brand-icon" aria-hidden="true">𝕏</span> Thread](https://x.com/HBX_hbx/status/2123058076014272788) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Zhihu Frontier](https://x.com/ZhihuFrontier/status/2123267374258536930), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/-y6A_iDgIwJ2qVXxvf5M_Q), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/H2ffRSw1crnmPNPwx0_XdA), [<i class="fab fa-weixin" aria-hidden="true"></i> GAIR DAO](https://mp.weixin.qq.com/s/vLofmaxMiJd77bGxG9ufcA), [<i class="fab fa-weixin" aria-hidden="true"></i> BAAI](https://mp.weixin.qq.com/s/Rq2zm9hTKfygcwtCeDq6GQ), [<i class="fab fa-weixin" aria-hidden="true"></i> AI TIME](https://mp.weixin.qq.com/s/Gm8k-pw7ouoh4zo8u3xSIw), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/AxMY4AcUiOYj1N_mEmQqOg) ([<i class="fab fa-weixin" aria-hidden="true"></i> 2nd](https://mp.weixin.qq.com/s/KEtnFpMXUcJIx4uTeZ9GMQ)), and 3 more ([<i class="fab fa-weixin" aria-hidden="true"></i> 1](https://mp.weixin.qq.com/s/-zqj2AOetb7iTBqevRuXgA), [<i class="fab fa-weixin" aria-hidden="true"></i> 2](https://mp.weixin.qq.com/s/Sh1NlOqbWKuSC4sbkMudOg), [<i class="fab fa-weixin" aria-hidden="true"></i> 3](https://mp.weixin.qq.com/s/GMwkLVlWGL8_HNmadTrs2w))</small>

- [Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/pdf/2611.01560)<br>
  Jiarui Yuan\*, Yuxin Zuo\*<sup>†</sup>, Xiaoyu Huang\*<sup>†</sup>, Wenbo Zhang\*, Kwanyoung Park\*, Junlin Yang\*, Tianxiang Zhang\*, Ruoqu Chen\*, Yutao Ouyang\*, **Bingxiang He**\*, Xingtai Lv\*, Hongjin Wu\*, Jiajun Liu, Jiahao Zhao, Tianwei Luo, Haozhan Li, Cheng Qian, Jiaxin Ge, Huan-ang Gao, Kaisen Yang, Jiaqi Deng, Qixin Xu, Siqiao Huang, Bowen Zhou, Mengdi Xu, Zhiyuan Liu, Pieter Abbeel, Ning Ding<br>
  *Submitted to CVPR 2027* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 600+ Stars](https://github.com/Open-RUA/uni-robot-agent) [<i class="fas fa-globe" aria-hidden="true"></i> Website](https://uni-robot-agent.com) [<i class="fas fa-book" aria-hidden="true"></i> Blog](https://openrua.ai/uni-robot-agent)

  <small>▸[🤗 HF Daily Paper](https://huggingface.co/papers/2611.01560) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 112k+ views](https://x.com/zuo_yuxin/status/2117635294115795134) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> QwenDevelopers](https://x.com/qwendevs/status/2117644199860601297), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Xiaoyu Huang](https://x.com/x_h_ucb/status/2117672915042959409), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Susu](https://x.com/NFT_Chen/status/2117672156746424381), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Shuai Bai](https://x.com/shuai_bai_/status/2117923246263927231), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> ModelScope](https://x.com/ModelScope2022/status/2117635714313802099), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Zhihu Frontier](https://x.com/ZhihuFrontier/status/2118300574915739927) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/Qne6wB2EpdcQi9dm16qXeg), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/_CWa2_CbkfSKD9jSe7l11A), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/bfpdoe2LOY6P_DbSJCqr_A), and 8 more ([<i class="fab fa-weixin" aria-hidden="true"></i> 1](https://mp.weixin.qq.com/s/mdF2MZN7RURdU0MvEAfD5A), [<i class="fab fa-weixin" aria-hidden="true"></i> 2](https://mp.weixin.qq.com/s/nwa5NivgnLt1GOcOlmS7FA), [<i class="fab fa-weixin" aria-hidden="true"></i> 3](https://mp.weixin.qq.com/s/lCVF3NBWTpAtxNWgvWGP4A), [<i class="fab fa-weixin" aria-hidden="true"></i> 4](https://mp.weixin.qq.com/s/8r0fjUuxpWHktD9lbkK_MQ), [<i class="fab fa-weixin" aria-hidden="true"></i> 5](https://mp.weixin.qq.com/s/rZFFOZXA_gwL20sTyJ9N3w), [<i class="fab fa-weixin" aria-hidden="true"></i> 6](https://mp.weixin.qq.com/s/Qm0pmkfNGqlqmG0H7cct3A), [<i class="fab fa-weixin" aria-hidden="true"></i> 7](https://mp.weixin.qq.com/s/igroUZejbgseJHiUr0b_eg), [<i class="fab fa-weixin" aria-hidden="true"></i> 8](https://mp.weixin.qq.com/s/n6e6060w_2Pg78MToFNx9w))</small>

- [Cognitively Decoupled Meta-Induction for Out-of-Distribution Generalization](https://arxiv.org/pdf/2610.25749)<br>
  Yuqian Wang, Yuanzheng Wang, Chaojun Xiao<sup>‡</sup>, Ke Xu, **Bingxiang He**, Jinghan Tan, Zijun Chen, Lu Chen<sup>‡</sup>, Yi-Xin Huo, Maosong Sun<sup>‡</sup><br>
  *EMNLP 2026 **Oral**, **SAC Highlight Award (~Top 0.13%)*** [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/Yuqian-Wang2277/codi-meta-induction)

- [AutoSFT: An Agentic System for Automated Data Research in Supervised Fine-Tuning](https://arxiv.org/pdf/2610.22194)<br>
  **Bingxiang He**\*<sup>†</sup>, Pengqi Sun\*, Shihao Peng\*, Shaoxuan Li\*, Huiyu Xiao\*, Hongjian Shi\*, Zixuan Fu\*, Ziqing Qiao\*, Yuxin Zuo\*<sup>†</sup>, Cheng Qian, Xinqiang Yu, Jiayi Li, Xiusi Chen, Yizhen Song, Xiangyang Wang, Iofai Lei, Yudong Wang, Ning Ding, Zhiyuan Liu, Xiaozhi Wang<sup>‡</sup>, Chaojun Xiao<sup>‡</sup><br>
  *Preprint* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/Thinking-Space/AutoSFT)

  <small>▸[🤗 HF Daily Paper](https://huggingface.co/papers/2610.22194) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Thread](https://x.com/HBX_hbx/status/2110969562271482355) · [[RSI AMA]](https://qingkeai.online/blog/2026-RSI) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/nM_MQZ0b89UMpKozL4nbhA), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/Aa8nNq0QWXK0sLFmd4E6IA)</small>

- [Diffusion Reward Models](https://arxiv.org/pdf/2609.33803)<br>
  Xiangyang Wang\*, **Bingxiang He**\*<sup>‡</sup>, Zeyuan Liu, Jiaze Wang, Ziqing Qiao, Yuxin Zuo, Tianyu Yu, Qianyu Chen, Huan-ang Gao, Cheng Qian, Wenbin Zhang, Ran Li, Youbang Sun, Ning Ding, Yuanchun Shi, Zhiyuan Liu, Chaojun Xiao<sup>‡</sup>, Chun Yu<sup>‡</sup><br>
  *ICLR 2027* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/DRM) [[HF Model]](https://huggingface.co/Teburile/DRM)

  <small>▸[🤗 HF Daily Paper](https://huggingface.co/papers/2609.33803) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 32k+ views](https://x.com/HBX_hbx/status/2104779296640467452) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> OpenBMB](https://x.com/OpenBMB/status/2105281510928458150), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/zsCju7erDq7clxlRubSwDg), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/bsaWsCvD8RvftjlpAbVtKg), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/nJIVmDqZv3MOzDa1ievetw) · [<i class="fab fa-zhihu" style="color:#0084FF" aria-hidden="true"></i> Zhihu](https://zhuanlan.zhihu.com/p/2088694902305640688)</small>

- [Rethinking On-Policy Distillation of Large Language Models II: One Training Example](https://arxiv.org/pdf/2609.04172)<br>
  Zixuan Fu\*, **Bingxiang He**\*<sup>†‡</sup>, Yuxin Zuo\*<sup>†</sup>, Haohuan Huang\*, Jinqian Zhang, Ruhang Xiao, Cheng Qian, Qinyu Luo, Huan-ang Gao, Yudong Wang, Zhiyuan Liu, Ning Ding<sup>‡</sup>, Chaojun Xiao<sup>‡</sup><br>
  *Preprint* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 100+ Stars](https://github.com/Thinking-Space/One-Shot-OPD)

  <small>▸[🤗 100+ upvotes on HF Daily Papers](https://huggingface.co/papers/2609.04172) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 19.4k+ views](https://x.com/HBX_hbx/status/2095716853196747175) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> alphaXiv](https://x.com/askalphaxiv/status/2096250248423231596), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Zen with AI](https://x.com/Zen_with_AI/status/2096272166174269895), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> TuringPost](https://x.com/TheTuringPost/status/2097624353076658179), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Andriy Burkov](https://x.com/burkov/status/2096384426313957483), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> HuggingPapers](https://x.com/HuggingPapers/status/2096088806126489776), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/4Dpb8qQ3rouHO4o2ptR6NA), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/7wS7MTUoPni_yyMx3mja-g), [<i class="fab fa-zhihu" style="color:#0084FF" aria-hidden="true"></i> Zhihu](https://zhuanlan.zhihu.com/p/2079700159114507443), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/ZcAZ8QL_QTIAxUepKaEpSA), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/eChkqqtdmg1lRIz1I95kbA)</small>

- [PACE-Bench: Benchmarking Physics Adaptation via Code Evolution in Dynamic Environments](https://arxiv.org/pdf/2608.14441)<br>
  Yuhao Zhan\*, **Bingxiang He**\*, Zecong Tang, Chaojun Xiao<sup>‡</sup><br>
  *EMNLP 2026 Findings* [[Project Page]](https://thunlp.github.io/PACE-Bench) [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/PACE-Bench) [[HF Benchmark]](https://huggingface.co/datasets/YuhaoZhan/PACE-Bench)

  <small>▸[🤗 HF Daily Paper](https://huggingface.co/papers/2608.14441) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 3k+ views](https://x.com/YuhaoZhan6/status/2089717175955407057) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/NB7xRUCEdFmlkvysVuAVrA), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/uG1nxUFzQhVo5CTrlSsE6g) </small>

- [StudyBench: Can Self-Evolution Squeeze Textbooks for Olympiad Capability?](https://arxiv.org/pdf/2609.00787)<br>
  Yinghao Chen\*, Zixi Chen\*, **Bingxiang He**\*<sup>‡</sup>, Ziqing Qiao, Huan-ang Gao, Yinuo Xu, Yuxin Zuo, Zeyuan Liu, Yuhao Zhan, Chaojun Xiao<sup>‡</sup><br>
  *EMNLP 2026 Findings* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/StudyBench)

  <small>▸[🤗 HF Daily Paper](https://huggingface.co/papers/2609.00787) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Thread](https://x.com/cyhlss2004/status/2097861521212924053) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/NeVbBlpKVIzWGcSaCK7BmA), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/fS_7KPNjvQp3NYeCpBxNsA)</small>

- [CPMobius: Iterative Coach-Player Reasoning for Data-Free Reinforcement Learning](https://arxiv.org/pdf/2602.02979)<br>
  Ran Li\*, Zeyuan Liu\*, Yinghao Chen, **Bingxiang He**, Jiarui Yuan, Zixuan Fu, Weize Chen, Jinyi Hu, Zhiyuan Liu<sup>‡</sup>, Maosong Sun<br>
  *ICML 2026* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/CPMobius)<br>
  <small>▸ Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Tsinghua University](https://x.com/Tsinghua_Uni/status/2079522074490519928), [<i class="fab fa-linkedin" aria-hidden="true"></i> Tsinghua University](https://www.linkedin.com/posts/ai-innovativetsinghua-icml-share-7485578528025890816-q1Z4/), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/hlfHG8nfteAVdfpO3ocXtQ)</small>

- [Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe](https://arxiv.org/pdf/2604.13016)<br>
  Yaxuan Li\*, Yuxin Zuo\*<sup>†</sup>, **Bingxiang He**\*<sup>†</sup>, Jinqian Zhang, Chaojun Xiao<sup>‡</sup>, Cheng Qian, Tianyu Yu, Huan-ang Gao, Wenkai Yang, Zhiyuan Liu<sup>‡</sup>, Ning Ding<sup>‡</sup><br>
  *TMLR **Journal-to-Conference (J2C) Certification (Top 10%)**, ICML 2026 FoGen Workshop, **The Top 100 AI Papers in 2026*** [<i class="fab fa-github" aria-hidden="true"></i> GitHub 1k+ Stars](https://github.com/Thinking-Space/Rethinking-OPD) [<i class="fas fa-trophy" aria-hidden="true"></i> Top 100 AI Papers](https://www.alphaxiv.org/abs/2612.the-top-100-ai-papers-in-2026)<br>
  <small>▸ Adopted by <i class="fab fa-github" aria-hidden="true"></i> [ModelBest (MiniCPM5)](https://github.com/OpenBMB/MiniCPM/tree/minicpm5#what-does-rl--opd-bring) and [ByteDance Seed's veRL](https://github.com/verl-project/verl/pull/6469) · [🤗 #1 on HF Daily Papers](https://huggingface.co/papers/2604.13016) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 19k+ views](https://x.com/HBX_hbx/status/2044464414829777354) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> AK](https://x.com/_akhaliq/status/2044444138582466652), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> TuringPost](https://x.com/TheTuringPost/status/2046710304999104954), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/kBPunQnTnp2GEU3DbZRYGQ), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/uUGZc2sireEyCJg8Q200aw), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/x32CJozGUhl9RKm0BiaciA), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/vbt3JkS782byAzYPhC7NRw)</small>

- [How Far Can Unsupervised RLVR Scale LLM Training?](https://arxiv.org/pdf/2603.08660)<br>
  **Bingxiang He**\*, Yuxin Zuo\*, Zeyuan Liu\*, Shangziqi Zhao\*, Zixuan Fu, Junlin Yang, Cheng Qian, Kaiyan Zhang, Yuchen Fan, Ganqu Cui, Xiusi Chen, Youbang Sun, Xingtai Lv, Xuekai Zhu, Li Sheng, Ran Li, Huan-ang Gao, Yuchen Zhang, Bowen Zhou<sup>‡</sup>, Zhiyuan Liu<sup>‡</sup>, Ning Ding<sup>‡</sup><br>
  *ICLR 2026* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 1k+ Stars](https://github.com/PRIME-RL/TTRL/tree/urlvr-dev)<br>
  <small>▸ [🤗 #3 on HF Daily Papers](https://huggingface.co/papers/2603.08660) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 10k+ views](https://x.com/HBX_hbx/status/2031406636930338828) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> AK](https://x.com/_akhaliq/status/2031390379388350507), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> TuringPost](https://x.com/TheTuringPost/status/2033856658615767496), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> HuggingPapers](https://x.com/HuggingPapers/status/2031406570366525729), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> sheriyuo](https://x.com/sheriyuo/status/2061382777623519284), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/W6v7E-Rm3vybbjn265Ev4w), [<i class="fab fa-weixin" aria-hidden="true"></i> OpenBMB](https://mp.weixin.qq.com/s/oR73dIBt2bPhO8dQcjmBCQ), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/ovfQfgvbwS42RMemx6kyLQ)</small>

- [JustRL: Scaling a 1.5B LLM with a Simple RL Recipe](https://arxiv.org/pdf/2512.16649)<br>
  **Bingxiang He**, Zekai Qu, Zeyuan Liu, Yinghao Chen, Yuxin Zuo, Cheng Qian, Kaiyan Zhang, Weize Chen, Chaojun Xiao, Ganqu Cui, Ning Ding<sup>‡</sup>, Zhiyuan Liu<sup>‡</sup><br>
  *ICLR 2026 Blog* [<i class="fas fa-book" aria-hidden="true"></i> Blog](https://www.notion.so/JustRL-Scaling-a-1-5B-LLM-with-a-Simple-RL-Recipe-24f6198b0b6b80e48e74f519bfdaf0a8) [<i class="fab fa-github" aria-hidden="true"></i> GitHub 300+ Stars](https://github.com/thunlp/JustRL)<br>
  <small>▸ [🤗 30k+ HF downloads](https://huggingface.co/collections/hbx/justrl) · Adopted by <i class="fab fa-github" aria-hidden="true"></i> [ModelBest (MiniCPM5)](https://github.com/OpenBMB/MiniCPM/tree/minicpm5#what-does-rl--opd-bring) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 64k+ views](https://x.com/HBX_hbx/status/1988474153436090776) · [<i class="fab fa-zhihu" style="color:#0084FF" aria-hidden="true"></i> 100k+ views on Zhihu](https://www.zhihu.com/question/1987478921730613767) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> alphaXiv](https://x.com/askalphaxiv/status/2003196659426316294), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> DAIR.AI](https://x.com/dair_ai/status/2004235730613371251), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Zhihu Frontier](https://x.com/ZhihuFrontier/status/2098362348029477077), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/F4zvQfWusb-QetDi-ReErg), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/J-_vndAFQwiWgnyS0AW4xQ), [<i class="fab fa-weixin" aria-hidden="true"></i> QingKeAI](https://mp.weixin.qq.com/s/Ya6QHWQ5HKo-8XngAg3a7g)<br>▸ Follow-up work JustRL v2 promoted on X: [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 26k+ views](https://x.com/HBX_hbx/status/2097249861355933879), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> OpenBMB](https://x.com/OpenBMB/status/2097308982071431543) (8.9k+), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> sheriyuo](https://x.com/sheriyuo/status/2097274116843905353) (5.7k+), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Zhihu Frontier](https://x.com/ZhihuFrontier/status/2098365535033684278) (3.2k+)</small>

- [MiniCPM-V 4.5: Cooking Efficient MLLMs via Architecture, Data, and Training Recipe](https://arxiv.org/pdf/2509.18154)<br>
  MiniCPM-V Team <br>
  *CVPR 2026* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 25k+ Stars](https://github.com/OpenBMB/MiniCPM-V)<br>
  <small>▸ [🤗 280k+ HF downloads/mo](https://huggingface.co/openbmb/MiniCPM-V-4_5) · Integrated into <i class="fab fa-github" aria-hidden="true"></i> [llama.cpp](https://github.com/ggml-org/llama.cpp/pull/15575), [vLLM](https://github.com/vllm-project/vllm/pull/23586), [Ollama](https://github.com/ollama/ollama/pull/12078), [SGLang](https://github.com/sgl-project/sglang/pull/9610), [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory/pull/9022) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> OpenBMB](https://x.com/OpenBMB/status/1960407534784942247)</small>

- [A Survey of Reinforcement Learning for Large Reasoning Models](https://arxiv.org/pdf/2509.08827)<br>
  Kaiyan Zhang\*<sup>†</sup>, Yuxin Zuo\*<sup>†</sup>, **Bingxiang He**\*, Youbang Sun\*, Runze Liu\*, Che Jiang\*, Yuchen Fan\*, Kai Tian\*, Guoli Jia\*, Pengfei Li\*, Yu Fu\*, Xingtai Lv\*, Yuchen Zhang\*, Sihang Zeng\*, Shang Qu\*, Haozhan Li\*, Shijie Wang\*, Yuru Wang\*, Xinwei Long, Fangfu Liu, Xiang Xu, Jiaze Ma, Xuekai Zhu, Ermo Hua, Yihao Liu, Zonglin Li, Huayu Chen, Xiaoye Qu, Yafu Li, Weize Chen, Zhenzhao Yuan, Junqi Gao, Dong Li, Zhiyuan Ma, Ganqu Cui, Zhiyuan Liu, Biqing Qi<sup>‡</sup>, Ning Ding<sup>‡</sup>, Bowen Zhou<sup>‡</sup><br>
  *Preprint* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 2.5k+ Stars](https://github.com/TsinghuaC3I/Awesome-RL-for-LRMs)<br>
  <small>▸ [🤗 #1 on HF Daily Papers](https://huggingface.co/papers/2509.08827) · [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 150k+ views](https://x.com/omarsar0/status/1966147234954940705) · Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> elvis (DAIR.AI)](https://x.com/omarsar0/status/1966147234954940705), [<span class="x-brand-icon" aria-hidden="true">𝕏</span> TuringPost](https://x.com/TheTuringPost/status/1966619126186795489), [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/CkKlHplf-kO30L6B_ucv1g), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/hudQhUp9j95Se35-rGxY2Q)</small>

- [NatureBench: Can Coding Agents Match the Published SOTA of Nature-Family Papers?](https://arxiv.org/pdf/2606.24530)<br>
  Yuru Wang\*, Lejun Cheng\*, Yuxin Zuo\*, Sihang Zeng, **Bingxiang He**, Che Jiang, Junlin Yang, Yuchong Wang, Kaikai Zhao, Weifeng Huang, Kai Tian, Zhenzhao Yuan, Jincheng Zhong, Weizhi Wang, Ning Ding, Bowen Zhou<sup>‡</sup>, Kaiyan Zhang<sup>‡</sup><br>
  *Preprint* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 120+ Stars](https://github.com/FrontisAI/NatureBench) [[Data]](https://huggingface.co/datasets/FrontisAI/NatureBench) [[Leaderboard]](https://frontisai.github.io/NatureBench)<br>
  <small>▸ [🤗 #2 on HF Daily Papers](https://huggingface.co/papers/2606.24530) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaC3I](https://mp.weixin.qq.com/s/k1yXiOGwznFmbvugjBvLOw)</small>

- [AIR: A Systematic Analysis of Annotations, Instructions, and Response Pairs in Preference Dataset](https://arxiv.org/pdf/2504.03612)<br>
  **Bingxiang He**\*, Wenbin Zhang\*, Jiaxi Song, Cheng Qian, Zixuan Fu, Bowen Sun, Ning Ding, Haiwen Hong, Longtao Huang, Hui Xue, Ganqu Cui<sup>‡</sup>, Wanxiang Che<sup>‡</sup>, Zhiyuan Liu, Maosong Sun <br>
  *COLM 2025*<br>
  <small>▸ [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 8k+ views](https://x.com/OpenBMB/status/2012179938388926679) · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> Synced](https://mp.weixin.qq.com/s/sIpYVxFlrW76D2151p5Nbg), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/jMFyZaIsdaodGMpIVQOo2w)</small>

- [MiniCPM4: Ultra-Efficient LLMs on End Devices](https://arxiv.org/pdf/2506.07900)<br>
  MiniCPM Team<br>
  *Preprint* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 11.3k+ Stars](https://github.com/openbmb/minicpm) [[HF Collection]](https://huggingface.co/collections/openbmb/minicpm-4-6841ab29d180257e940baa9b)<br>
  <small>▸ Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> OpenBMB](https://x.com/OpenBMB/status/1930983161577754747) (18k+ views), [<i class="fab fa-weixin" aria-hidden="true"></i> TsinghuaNLP](https://mp.weixin.qq.com/s/bgKUJRKKt72GB5xU_3QyAQ)</small>

- [Process Reinforcement through Implicit Rewards](https://arxiv.org/pdf/2502.01456)<br>
  Ganqu Cui\*, Lifan Yuan\*, Zefan Wang\*, Hanbin Wang\*, Yuchen Zhang\*, Jiacheng Chen\*, Wendi Li\*, **Bingxiang He\***, Yuchen Fan\*, Tianyu Yu\*, Qixin Xu\*, Weize Chen, Jiarui Yuan, Huayu Chen, Kaiyan Zhang, Xingtai Lv, Shuo Wang, Yuan Yao, Xu Han, Hao Peng, Yu Cheng, Zhiyuan Liu, Maosong Sun, Bowen Zhou, Ning Ding<br>
  *TMLR* [<i class="fas fa-book" aria-hidden="true"></i> Blog](https://curvy-check-498.notion.site/Process-Reinforcement-through-Implicit-Rewards-15f4fcb9c42180f1b498cc9b2eaf896f) [<i class="fab fa-github" aria-hidden="true"></i> GitHub 1.9k+ Stars](https://github.com/PRIME-RL/PRIME)<br>
  <small>▸ [<span class="x-brand-icon" aria-hidden="true">𝕏</span> 240k+ views](https://x.com/lifan__yuan/status/1874867809983033649) · Liked by John Schulman and reposted by Nathan Lambert · Featured by [<i class="fab fa-weixin" aria-hidden="true"></i> QbitAI](https://mp.weixin.qq.com/s/s-DeQCAX1gth82YkABxLLA)</small>

- [EscapeBench: Pushing Language Models to Think Outside the Box](https://arxiv.org/pdf/2412.13549)<br>
  Cheng Qian, Peixuan Han, Qinyu Luo, **Bingxiang He**, Xiusi Chen, Yuji Zhang, Hongyi Du, Jiarui Yao, Xiaocheng Yang, Denghui Zhang, Yunzhu Li, Heng Ji<br>
  *ACL 2025 Main* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/qiancheng0/EscapeBench)

- [The Right Time Matters: Data Arrangement Affects Zero-Shot Generalization in Instruction Tuning](https://arxiv.org/pdf/2406.11721)<br>
  **Bingxiang He\***, Ning Ding\*, Cheng Qian\*, Jia Deng, Ganqu Cui, Lifan Yuan, Haiwen Hong, Huan-ang Gao, Longtao Huang, Hui Xue, Huimin Chen, Zhiyuan Liu<sup>‡</sup>, Maosong Sun<sup>‡</sup><br>
  *ACL 2025 Findings* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/Dynamics-of-Zero-Shot-Generalization)

- [Tell Me More! Towards Implicit User Intention Understanding of Language Model Driven Agents](https://arxiv.org/pdf/2402.09205)<br>
  Cheng Qian\*, **Bingxiang He\***, Zhong Zhuang, Jia Deng, Yujia Qin, Xin Cong, Zhong Zhang, Jie Zhou, Yankai Lin, Zhiyuan Liu, Maosong Sun<br>
  *ACL 2024 Main* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/HBX-hbx/Mistral-Interact)<br>
  <small>▸ Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> AK](https://x.com/arankomatsuzaki/status/1758315401782407584) (10k+ views)</small>

- [UltraFeedback: Boosting Language Models with High-quality Feedback](https://arxiv.org/pdf/2310.01377)<br>
  Ganqu Cui\*, Lifan Yuan\*, Ning Ding, Guanming Yao, **Bingxiang He**, Wei Zhu, Yuan Ni, Guotong Xie, Ruobing Xie, Yankai Lin, Zhiyuan Liu, Maosong Sun<br>
  *ICML 2024* [<i class="fab fa-github" aria-hidden="true"></i> GitHub 350+ Stars](https://github.com/OpenBMB/UltraFeedback) [[Data]](https://huggingface.co/datasets/openbmb/UltraFeedback)<br>
  <small>▸ Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Thomas Wolf](https://x.com/Thom_Wolf/status/1720503998518640703) (170k+ views)</small>

- [Beat LLMs at Their Own Game: Zero-Shot LLM-Generated Text Detection via Querying ChatGPT](https://aclanthology.org/2023.emnlp-main.463)<br>
  Biru Zhu, Lifan Yuan, Ganqu Cui, Yangyi Chen, Chong Fu, **Bingxiang He**, Yangdong Deng, Zhiyuan Liu, Maosong Sun, Ming Gu<br>
  *EMNLP 2023 Main* [<i class="fab fa-github" aria-hidden="true"></i> GitHub](https://github.com/thunlp/LLM-generated-text-detection)

- [A Unified Evaluation of Textual Backdoor Learning: Frameworks and Benchmarks](https://arxiv.org/pdf/2206.08514)<br>
  Ganqu Cui\*, Lifan Yuan\*, **Bingxiang He**, Yangyi Chen, Zhiyuan Liu, Maosong Sun<br>
  *NeurIPS Datasets & Benchmarks 2022* **(Spotlight)** [<i class="fab fa-github" aria-hidden="true"></i> GitHub 200+ Stars](https://github.com/thunlp/OpenBackdoor)

<span class='anchor' id='educations'></span>

# 📖 Educations
- *2024.09 - present*, [Tsinghua University](https://www.tsinghua.edu.cn/)
  Ph.D. in Computer Science and Technology ([THUNLP](http://nlp.csai.tsinghua.edu.cn/))
- *2020.09 - 2024.06*, [Tsinghua University](https://www.tsinghua.edu.cn/)
  B.S. in Computer Science and Technology with honors

<span class='anchor' id='experience'></span>

# 💼 Experience

- *2026.03 - 2026.09*, [ModelBest (面壁智能)](https://www.modelbest.cn/), Beijing. Research Intern, Forward-Four Program (前进四计划). Working with [Postdoc Chaojun Xiao](https://xcjthu.github.io/).
  - Post-training of the MiniCPM4 & MiniCPM5 series: SFT, RL, and on-policy distillation (OPD).
  - **AutoSFT**: a coding-agent that autonomously searches SFT data recipes; the SFT data engine of the pipeline. [AutoSFT](https://arxiv.org/pdf/2610.22194)
  - **RL**: a minimal, stable RL recipe landed as MiniCPM5's math & reasoning RL; diagnosing and fixing training collapse. [JustRL I](https://arxiv.org/pdf/2512.16649), [JustRL II](https://x.com/HBX_hbx/status/2097249861355933879)]
  - **OPD**: co-developed the OPD recipe, integrated into MiniCPM5 as the cross-domain model-merging mechanism. [Rethinking OPD I](https://arxiv.org/pdf/2604.13016), [Rethinking OPD II](https://arxiv.org/pdf/2609.04172)]

- *2026.09 - present*, [DeepSeek AI (深度求索)](https://www.deepseek.com/), Beijing. Research Intern, post-training (MOPD).

<span class='anchor' id='projects'></span>

# 🚀 Projects

- *2026.04 - present*, **Thinking-Space**, Founder. <a href="https://github.com/Thinking-Space"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a> <a href="https://thinking-space.ai"><i class="fas fa-globe" aria-hidden="true"></i> Homepage</a> 
  - Studying the foundations of language intelligence, and building agents on top of it.
- *2026.11 - present*, **OpenRUA**, Co-Founder. <a href="https://github.com/Open-RUA"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a> <a href="https://openrua.ai"><i class="fas fa-globe" aria-hidden="true"></i> Homepage</a> 
  - Building the open foundations for agents that act in the physical world: harness, data, and training.

<span class='anchor' id='honors-and-awards'></span>

# 🎖 Honors and Awards
* National Natural Science Foundation of China (NSFC) Youth Student Basic Research Project (国家自然科学基金青年学生基础研究项目, ¥300,000), only 3 recipients in the Dept. of CST. *2026.12*
* 1984-Class Innovation Future Scholarship, First Prize, Dept. of CST, THU (Top 1), [THU CST Alumni](https://mp.weixin.qq.com/s/QXz3Qb4QPPlyXPWSL7lLZQ). *2026.11*
* TMLR Journal-to-Conference (J2C) Certification for [Rethinking OPD I](https://arxiv.org/pdf/2604.13016) (Top 10%). *2026.11*
* EMNLP 2026 SAC Highlight Award for [CoDI](https://arxiv.org/pdf/2610.25749) (Oral, ~Top 0.13%). *2026.10*
* CAST Young Scientific and Technological Talent Development Program (中国科协青年科技人才培育工程博士生专项计划), [THUNLP](https://mp.weixin.qq.com/s/GcJnvz8kLtjtlDIZTuIEDg). *2026.10*
* CIE-Tencent Doctoral Research Incentive Project ([CIE](https://www.cie.org.cn/list_43/16649.html) ([announcement](https://mp.weixin.qq.com/s/eVUy4dBh3aUBk5uRW2GBPw)); [Tencent](https://mp.weixin.qq.com/s/H-7tSjsoBgUQayb4MbHahQ); [THUNLP](https://mp.weixin.qq.com/s/dy9IjlakI7vpFltGhu6llg); 中国电子学会-腾讯大模型博士生科研激励计划, 44 Recipients Nationwide, ¥100,000 Grant). *2026.07*
* Qingyuan InnoVibe 2026 (青源最受瞩目学术新星, 25 Winners Nationwide), [BAAI](https://mp.weixin.qq.com/s/VwzvuyToY79B2DtWmenjVQ), [THUNLP](https://mp.weixin.qq.com/s/mhkVUCZw8eGlc6glxuIudQ). *2026.06*
* ICML 2026 Gold Reviewer (Top 25%). *2026.05*
* Comprehensive Scholarship of Tsinghua University for 2024-2025, Dept. of CST (Top 10). *2025.12*
* Outstanding Graduate Award, Beijing Municipal Education Commission (Top 5%). *2024.06*
* Outstanding Paper Award for Diploma Project, Tsinghua University (Top 5%). *2024.06*
* Comprehensive Scholarship of Tsinghua University for 2022-2023, Dept. of CST (Top 10). *2023.10*
* 12·9 Scholarship of Tsinghua University for 2021-2022, Dept. of CST (Top 1). *2022.10*
* NeurIPS Datasets & Benchmarks 2022 **(Spotlight)** for [OpenBackdoor](https://arxiv.org/pdf/2206.08514). *2022.09*
* Third Prize in THU Challenge Cup Academic Competition, Tsinghua University. *2022.04*
* Comprehensive Scholarship of Tsinghua University for 2020-2021, Dept. of CST (Top 10). *2021.10*
* Second Prize in Freshmen Scholarship, Tsinghua University (Top 10 in Guangdong Province, Gaokao). *2020.09*

<span class='anchor' id='invited-talks'></span>

# 💬 Invited Talks

- Scalable Post-Training for Large Models. Dept. of CST Rising Star OpenDay. [THU CST](https://mp.weixin.qq.com/s/xzwrWF_TFJFOny1zRExxYA). *2026.12*
- AutoSFT → AutoRLBench: When AI builds itself / AI-for-AI in Post-Training. [CSSA Cambridge](https://mp.weixin.qq.com/s/wA-e6I1nVQdHHVfMRxLBSw). [T-ONE Session 1](https://mp.weixin.qq.com/s/0KLxfxdPDb7jMdvCgDW7tg) & [Session 2](https://mp.weixin.qq.com/s/xhbdjpM4L8WbTadsbngQyg). [Aseed](https://thu-cube-ai.feishu.link/app/app_17g58tzstwv/events/reczz28fkEWnOBPJ). [BAAI](https://event.baai.ac.cn/activities/1105). [QingKeAI](https://qingkeai.online/blog/AutoSFT-AutoRLBench). *2026.11 - 2026.12*
- AMA (Ask Me Anything) on RSI as the host, related to [AutoSFT](https://arxiv.org/pdf/2610.22194) and  [AutoRLBench](https://thinking-space.github.io/AutoRLBench/). [QingKeAI](https://qingkeai.online/blog/2026-RSI) ([recap](https://mp.weixin.qq.com/s/k7ZxRP-QJJA9B5V1sZwRTA)). *2026.10*
- Rethinking OPD [I](https://arxiv.org/pdf/2604.13016) & [II](https://arxiv.org/pdf/2609.04172). [QingKeAI](https://qingkeai.online/blog/Rethinking-OPD-talk). [BAAI](https://mp.weixin.qq.com/s/VTTcJRDHWppqB1-WW4TAkg). [Shanghai AI Lab](https://www.xiaohongshu.com/explore/6ab4f79e0000000013018eec). [DINQ Session 1](https://mp.weixin.qq.com/s/zwCWTr1TM99UofaHRMaHVw) ([recap](https://mp.weixin.qq.com/s/duzfHjwMtX4OMXRa4D3seA)). *2026.09*
- [Rethinking OPD II: One-Shot OPD](https://arxiv.org/pdf/2609.04172). Paper walk-through on [YouTube](https://www.youtube.com/watch?v=gR-wGiTBd58). Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Kian Kyars](https://x.com/neuralkian/status/2096467880909111300). *2026.08*
- [Rethinking OPD I](https://arxiv.org/pdf/2604.13016). Paper walk-through on [YouTube](https://www.youtube.com/watch?v=i7TqHMHlKQ0). Featured by [<span class="x-brand-icon" aria-hidden="true">𝕏</span> Kian Kyars](https://x.com/neuralkian/status/2091238980184392135). *2026.08*
- Three Boundaries for Scalable Reinforcement Learning. [Qingyuan InnoVibe 2026 in BAAI](https://event.baai.ac.cn/activities/1030). *2026.06*
- AMA (Ask Me Anything) for [Rethinking OPD I](https://arxiv.org/pdf/2604.13016). [QingKeAI](https://mp.weixin.qq.com/s/dgZ9Iy2ercIrynrdsXFOMA). *2026.05*
- Towards Scalable Reinforcement Learning for LLMs. [BAAI](https://event.baai.ac.cn/activities/1054). [NICE](https://weixin.qq.com/sph/A8w25KHX4r). *2026.05*
- How Far Can Unsupervised RLVR Scale LLM Training? [AI TIME](https://live.bilibili.com/21813994). [Synced](https://channels.weixin.qq.com/finder-preview/pages/sph?id=A9nMDqasTh). [QingKeAI](https://qingkeai.online/archives/urlvr-talk). *2026.04*
- JustRL: Scaling a 1.5B LLM with a Simple RL Recipe. [QingKeAI](https://qingkeai.online/archives/JustRL). *2026.02*
- The Right Time Matters: Data Arrangement Affects Zero-Shot Generalization in Instruction Tuning. [Alibaba Security](https://mp.weixin.qq.com/s/Ig_1I_3_U0L8P1PWJsIA2A). *2025.05*
- Tell me more! towards implicit user intention understanding of language model driven agents. Wiztalk. *2024.08*
<!-- - Tell me more! towards implicit user intention understanding of language model driven agents. ModelBest. *2024.04* -->

<span class='anchor' id='services'></span>

# 🛠️ Services

- **Conference Reviewer**: NeurIPS (2024 - 2025), ICLR (2025 - 2027), ICML (2025 - 2027), ACL ARR (2024 - 2026), COLM (2025 - 2026), COLM SCALR Workshop (2025), AAAI (2026), AISTATS (2025 - 2026), ICCV (2025)


<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

<div style="width:300px;margin:0 auto;text-align:center;">
<script type='text/javascript' id='mapmyvisitors' src='https://mapmyvisitors.com/map.js?cl=a1a0a3&w=a&t=tt&d=1TDvEahPmV3VuWyZ7W9mP_u5oVF0eoyT5LaJP0C-Oc4&co=ffffff&cmo=3acc3a&cmn=ff5353&ct=808080'></script>
<!-- <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?cl=aaaaaa&w=300&t=tt&d=REPLACE_WITH_YOUR_WIDGET_ID&co=ffffff&ct=666666&cmo=3acc3a&cmn=ff5353"></script> -->
</div>