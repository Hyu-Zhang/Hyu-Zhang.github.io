---
layout: default
title: Haoyu Zhang
---

<span class="js-widget-page d-none"></span>

<div class="site-layout container-xl">
  <div class="row">
    <div class="col-12 col-lg-3 site-profile sticky-column">
      <div id="profile" class="profile-card">
        <img class="avatar avatar-circle" src="haoyu_zhang.jpg" alt="Haoyu Zhang">
        <h1 class="h2">Haoyu Zhang</h1>
        <p class="profile-role">PhD Student<br>Harbin Institute of Technology (Shenzhen)</p>

        <div class="profile-summary">
          <p class="profile-primary">
            <a href="https://www.hitsz.edu.cn/" target="_blank" rel="noopener">School of Computer Science and Technology</a>
          </p>
          <!-- <p class="profile-affiliation">Egocentric Vision and Spatial Understanding</p> -->
        </div>

        <div class="profile-contact">
          <p class="profile-contact-text">zhang.hy.2019 <span>AT gmail.com</span></p>
        </div>

        <ul class="network-icon" aria-hidden="true">
          <li><a href="mailto:zhang.hy.2019@gmail.com"><i class="fas fa-envelope big-icon"></i></a></li>
          <li><a href="https://scholar.google.com/citations?hl=zh-CN&user=HGPmq2YAAAAJ" target="_blank" rel="noopener"><i class="fas fa-graduation-cap big-icon"></i></a></li>
          <li><a href="https://github.com/Hyu-Zhang" target="_blank" rel="noopener"><i class="fab fa-github big-icon"></i></a></li>
          {% assign cv = site.static_files | where: "path", "/assets/Academic_CV.pdf" | first -%}
          <li><a href="assets/Academic_CV.pdf?v={{ cv.modified_time | date: '%s' }}" target="_blank" rel="noopener"><i class="far fa-file-lines big-icon"></i></a></li>
        </ul>
      </div>
    </div>

    <div class="col-12 col-lg-9 site-content">
      <section id="about" class="home-section wg-aboutme" style="padding: 0 0 0 0;">
        <div class="home-section-bg"></div>
        <div class="container">
          <div class="row">
            <div class="col-12 about-main">
              <p>I am <strong>Haoyu Zhang</strong> (张昊宇), a Ph.D. candidate at the School of Computer Science and Technology, <a href="https://www.hitsz.edu.cn/" target="_blank" rel="noopener">Harbin Institute of Technology (Shenzhen)</a>, under the supervision of <a href="https://liqiangnie.github.io/" target="_blank" rel="noopener">Prof. Liqiang Nie</a>, <a href="https://scholar.google.com/citations?user=o_DllmIAAAAJ&hl=zh-CN" target="_blank" rel="noopener">Prof. Yaowei Wang</a>, and <a href="https://mengliu1991.github.io/" target="_blank" rel="noopener">Prof. Meng Liu</a>. Prior to this, I received my M.S. degree from the School of Computer Science and Technology at <a href="https://www.sdu.edu.cn/" target="_blank" rel="noopener">Shandong University</a>, where I was advised by Prof. Liqiang Nie and Prof. Meng Liu.</p>

              <p>My research interests include multimodal retrieval, egocentric vision, and spatial intelligence. To date, I have published more than 10 papers in leading CCF-A conferences and journals, including IEEE TPAMI, IEEE TMM, ACM TOIS, CVPR, ICML, NeurIPS, and AAAI. I have also achieved strong results in international CVPR challenges, securing 9 first-place finishes, 2 second-place finishes, and 3 third-place finishes.</p>

              <div class="research-block">
                <details>
                  <summary><strong><u>Multimodal Retrieval</u></strong> <br> &rarr; show/hide representative work on multimodal retrieval.</summary>
                  <ul class="research-bullets">
                    <li>Dialogue Systems: <a href="https://dl.acm.org/doi/pdf/10.1145/3474085.3475234">TREASURE</a> (MM’21), <a href="https://arxiv.org/pdf/2310.07259">ISR</a> (TOIS’26)</li>
                    <li>Recommendation: <a href="https://dl.acm.org/doi/pdf/10.1145/3503161.3548020">BiHGH</a> (MM’22), <a href="https://arxiv.org/pdf/2604.20318">UniCVR</a></li>
                    <li>Person Re-Identification: <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10239469">AGCL</a> (TPAMI’23)</li>
                  </ul>
                </details>
                <details>
                  <summary><strong><u>Egocentric Vision</u></strong> <br> &rarr; show/hide representative work on egocentric vision.</summary>
                  <ul class="research-bullets">
                    <li>Video Understanding: <a href="https://proceedings.mlr.press/v235/zhang24aj/zhang24aj.pdf">MFAS</a> (ICML’24), <a href="https://arxiv.org/pdf/2503.09143">Exo2Ego</a> (AAAI’26)</li>
                    <li>Temporal Grounding: <a href="https://arxiv.org/pdf/2506.03710">OSGNet</a> (CVPR’25)</li>
                    <li>Action Anticipation: <a href="https://arxiv.org/pdf/2508.01742">INSIGHT</a> (AAAI’26)</li>
                  </ul>
                </details>
                <details>
                  <summary><strong><u>Spatial Intelligence</u></strong> <br> &rarr; show/hide representative work on spatial intelligence.</summary>
                  <ul class="research-bullets">
                    <li>Vision-Language Navigation: <a href="https://arxiv.org/pdf/2606.07244">Trajectory Waypoint</a> (MM’26)</li>
                    <li>Indoor Spatial Reasoning: <a href="https://arxiv.org/pdf/2506.03642">SpaceEra</a> (NeurIPS’25), <a href="https://arxiv.org/pdf/2607.01784">SpaceEra++</a> (TPAMI’26)</li>
                    <li>Low-Altitude Benchmark: <a href="https://arxiv.org/pdf/2606.27876">SpatialUAV</a> (TMM’26)</li>
                  </ul>
                </details>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="news" class="home-section wg-markdownme">
        <div class="home-section-bg"></div>
        <div class="container">
          <div class="row">
            <div class="col-12">
              <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start">
                <h1 class="mb-0">Recent News</h1>
              </div>
              <div class="section-body">
                <ul class="news-list">
                  <li>[2026/12] <em>SpatialUAV: Benchmarking Spatial Intelligence for Low-Altitude UAV Perception, Collaboration, and Motion</em> accepted by <strong>IEEE TMM 2026</strong>.</li>
                  <li>[2026/12] <em>EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization</em> is available on <a href="https://arxiv.org/abs/2612.07317" target="_blank" rel="noopener">arXiv</a>.</li>
                  <li>[2026/09] <em>From Where to How: Continuous 4D Interaction Forecasting from Egocentric Video</em> is available on <a href="https://arxiv.org/abs/2609.08636" target="_blank" rel="noopener">arXiv</a>.</li>
                  <li>[2026/06] <em>Beyond Waypoints: A Trajectory-Centric Waypointing Paradigm for Vision-Language Navigation</em> accepted by <strong>ACM MM 2026</strong>.</li>
                  <li>[2026/06] Received the <strong>Best Oral Presentation Award</strong> at PolyU COMP-HIT (Shenzhen) CST Research Student Conference.</li>
                  <li>[2026/06] Released <a href="https://github.com/Hyu-Zhang/SpatialUAV" target="_blank" rel="noopener">SpatialUAV</a>, a benchmark for low-altitude UAV spatial intelligence.</li>
                  <li>[2026/06] <em>SpatialUAV: Benchmarking Spatial Intelligence for Low-Altitude UAV Perception, Collaboration, and Motion</em> is available on <a href="http://arxiv.org/abs/2606.27876" target="_blank" rel="noopener">arXiv</a>.</li>
                  <li>[2026/06] Technical reports for MARS, OSGNet, VISTA, and JFAA at EgoVis 2026 are available online.</li>
                  <li>[2026/06] <strong>Won 1st place</strong> in Ego4D Natural Language Query, Goal Step, and Short-Term Object Interaction Anticipation tracks at the CVPR EgoVis Workshop 2026.</li>
                  <li>[2026/06] <strong>Won 1st place</strong> in the EPIC-Kitchens Action Anticipation Track and <strong>2nd place</strong> in the CASTLE VQA Track at the CVPR EgoVis Workshop 2026.</li>
                  <li>[2026/05] <em>SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video</em> accepted by <strong>IEEE TPAMI 2026</strong>.</li>
                  <li>[2026/04] <em>Uncovering Hidden Connections: Iterative Search and Reasoning for Video-grounded Dialog</em> accepted by <strong>ACM TOIS 2026</strong>.</li>
                  <li>[2026/02] <em>TINA: Text-Free Inversion Attack for Unlearned Text-to-Image Diffusion Models</em> accepted by <strong>CVPR 2026</strong>.</li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="publications" class="home-section wg-collection">
        <div class="home-section-bg"></div>
        <div class="container">
          <div class="row">
            <div class="col-12">
              <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start">
                <h1 class="mb-0">Publications</h1>
              </div>
              <p class="pub-intro">Below is a list of selected publications. Please refer to my <a href="https://scholar.google.com/citations?user=HGPmq2YAAAAJ" target="_blank" rel="noopener">Google Scholar</a> page for the full list of publications.</p>
              <ol class="pub-list">
                <li><img class="pub-thumb" src="assets/img/publications/episelect.png" alt="EpiSelect paper figure"><div><strong>EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization</strong><br>Yisen Feng, <strong>Haoyu Zhang</strong>, Meng Liu, Qiaohui Chu, Weili Guan, Liqiang Nie<br>arXiv 2612.07317, 2026<br><a href="https://arxiv.org/abs/2612.07317">[Paper]</a> <a href="https://github.com/Yisen-Feng/EpiSelect">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/from-where-to-how.png" alt="From Where to How paper figure"><div><strong>From Where to How: Continuous 4D Interaction Forecasting from Egocentric Video</strong><br>Qiaohui Chu, <strong>Haoyu Zhang</strong>, Meng Liu, Haoxiang Shi, Dongmei Jiang, Liqiang Nie<br>arXiv 2609.08636, 2026<br><a href="https://arxiv.org/abs/2609.08636">[Paper]</a> <a href="https://github.com/CorrineQiu/from-where-to-how">[Code]</a> <a href="https://corrineqiu.github.io/from-where-to-how/">[Project]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/spatialuav.jpeg" alt="SpatialUAV paper figure"><div><strong>SpatialUAV: Benchmarking Spatial Intelligence for Low-Altitude UAV Perception, Collaboration, and Motion</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Qianlong Xiang, Kun Wang, Yaowei Wang, Liqiang Nie<br>IEEE TMM 2026, CCF-A, SCI-1, IF 9.9<br><a href="https://arxiv.org/abs/2606.27876">[Paper]</a> <a href="https://github.com/Hyu-Zhang/SpatialUAV">[Code]</a> <a href="https://huggingface.co/datasets/Hyu-Zhang/SpatialUAV">[Data]</a> <a href="https://mp.weixin.qq.com/s/n36ivwZlKW32-hzyGoTO9g">[Wechat]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/unicvr.png" alt="UniCVR paper figure"><div><strong>UniCVR: From Alignment to Reranking for Unified Zero-Shot Composed Visual Retrieval</strong><br>Haokun Wen, Xuemeng Song, <strong>Haoyu Zhang</strong>, Weili Guan, Xiangyu Zhao, Liqiang Nie<br>arXiv 2604.20318, 2026<br><a href="https://arxiv.org/abs/2604.20318">[Paper]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/tina-plus.png" alt="TINA+ paper figure"><div><strong>TINA+: Probing Residual Visual Knowledge in Unlearned Diffusion Models via Diffusion-Consistent Text-Free Inversion</strong><br>Qianlong Xiang, Miao Zhang, Kun Wang, <strong>Haoyu Zhang</strong>, Junhui Hou, Liqiang Nie<br>arXiv 2608.17747, 2026<br><a href="https://arxiv.org/abs/2608.17747">[Paper]</a> <a href="https://github.com/qianlong0502/TINA-Plus">[Code]</a> <a href="https://qianlong0502.github.io/TINA-Plus-Homepage/">[Project]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/beyond-waypoints.jpeg" alt="Beyond Waypoints paper figure"><div><strong>Beyond Waypoints: A Trajectory-Centric Waypointing Paradigm for Vision-Language Navigation</strong><br>Haoxiang Shi, Xiang Deng, <strong>Haoyu Zhang</strong>, Qiaohui Chu, Yaowei Wang, Liqiang Nie<br>ACM MM 2026, CCF-A<br><a href="https://arxiv.org/abs/2606.07244">[Paper]</a> <a href="https://github.com/iLearn-Lab/MM26-BeyondWP">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/spaceera-plusplus.png" alt="SpaceEra++ paper figure"><div><strong>SpaceEra++: A Unified Framework Towards 3D Spatial Reasoning in Video</strong><br>Weili Guan, <strong>Haoyu Zhang</strong>, Meng Liu, Qianlong Xiang, Yaowei Wang, Liqiang Nie<br>IEEE TPAMI 2026, CCF-A, SCI-1, IF 24.3<br><a href="https://arxiv.org/abs/2607.01784">[Paper]</a> <a href="https://github.com/iLearn-Lab/NeurIPS25-SpaceEra">[Code]</a><span class="pub-note">Best Oral Presentation Award at PolyU COMP-HIT (Shenzhen) CST Research Student Conference</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/isr.png" alt="ISR paper figure"><div><strong>Uncovering Hidden Connections: Iterative Search and Reasoning for Video-grounded Dialog</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Yisen Feng, Yaowei Wang, Weili Guan, Liqiang Nie<br>ACM TOIS 2026, CCF-A, SCI-1, IF 9.1<br><a href="https://arxiv.org/abs/2310.07259">[Paper]</a> <a href="https://github.com/iLearn-Lab/TOIS26-ISR">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/tina.png" alt="TINA paper figure"><div><strong>TINA: Text-Free Inversion Attack for Unlearned Text-to-Image Diffusion Models</strong><br>Qianlong Xiang, Miao Zhang, <strong>Haoyu Zhang</strong>, Kun Wang, Junhui Hou, Liqiang Nie<br>CVPR 2026, CCF-A<br><a href="https://arxiv.org/abs/2603.17828">[Paper]</a> <a href="https://github.com/iLearn-Lab/CVPR26-TINA">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/exo2ego.png" alt="Exo2Ego paper figure"><div><strong>Exo2Ego: Exocentric Knowledge Guided MLLM for Egocentric Video Understanding</strong><br><strong>Haoyu Zhang</strong>, Qiaohui Chu, Meng Liu, Haoxiang Shi, Yaowei Wang, Liqiang Nie<br>AAAI 2026, CCF-A<br><a href="https://arxiv.org/abs/2503.09143">[Paper]</a> <a href="https://github.com/iLearn-Lab/AAAI26-Exo2Ego">[Code]</a> <a href="https://egovisiongroup.github.io/Exo2Ego.github.io/">[Project]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/insight.png" alt="INSIGHT paper figure"><div><strong>Intention-Guided Cognitive Reasoning for Egocentric Long-Term Action Anticipation</strong><br>Qiaohui Chu, <strong>Haoyu Zhang</strong>, Meng Liu, Yisen Feng, Haoxiang Shi, Liqiang Nie<br>AAAI 2026, CCF-A<br><a href="https://arxiv.org/abs/2508.01742">[Paper]</a> <a href="https://github.com/iLearn-Lab/AAAI26-INSIGHT">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/spatialmind.png" alt="SpatialMind paper figure"><div><strong>Spatial Understanding from Videos: Structured Prompts Meet Simulation Data</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Zaijing Li, Haokun Wen, Weili Guan, Yaowei Wang, Liqiang Nie<br>NeurIPS 2025, CCF-A<br><a href="https://www.arxiv.org/abs/2506.03642">[Paper]</a> <a href="https://github.com/Hyu-Zhang/SpatialMind">[Code]</a><span class="pub-note">Spotlight (Top 3%)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/object-shot.png" alt="Object-Shot Enhanced Grounding Network paper figure"><div><strong>Object-Shot Enhanced Grounding Network for Egocentric Video</strong><br>Yisen Feng, <strong>Haoyu Zhang</strong>, Meng Liu, Weili Guan, Liqiang Nie<br>CVPR 2025, CCF-A<br><a href="https://openaccess.thecvf.com/content/CVPR2025/html/Feng_Object-Shot_Enhanced_Grounding_Network_for_Egocentric_Video_CVPR_2025_paper.html">[Paper]</a> <a href="https://github.com/Yisen-Feng/OSGNet">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/egovideoqa.png" alt="EgoVideoQA paper thumbnail"><div><strong>Multi-Factor Adaptive Vision Selection for Egocentric Video Question Answering</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Zixin Liu, Xuemeng Song, Yaowei Wang, Liqiang Nie<br>ICML 2024, CCF-A<br><a href="https://proceedings.mlr.press/v235/zhang24aj.html">[Paper]</a> <a href="https://github.com/Hyu-Zhang/EgoVideoQA">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/partial-reid.png" alt="Partial ReID paper thumbnail"><div><strong>Attribute-guided Collaborative Learning for Partial Person Re-identification</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Yuhong Li, Ming Yan, Zan Gao, Xiaojun Chang, Liqiang Nie<br>IEEE TPAMI 2023, CCF-A, SCI-1, IF 24.3<br><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10239469">[Paper]</a> <a href="">[Code]</a></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/outfit-recommendation.png" alt="Outfit Recommendation paper thumbnail"><div><strong>Bi-directional Heterogeneous Graph Hashing towards Efficient Outfit Recommendation</strong><br>Weili Guan, Xuemeng Song, <strong>Haoyu Zhang</strong>, Meng Liu, Chung-Hsing Yeh, Xiaojun Chang<br>ACM MM 2022, CCF-A<br><a href="https://dl.acm.org/doi/pdf/10.1145/3503161.3548020">[Paper]</a> <a href="https://outfitrec.wixsite.com/bihgh">[Code]</a><span class="pub-note">Oral (Top 5.9%)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/multimodal-dialog.png" alt="Multimodal Dialog paper thumbnail"><div><strong>Multimodal Dialog System: Relational Graph-based Context-aware Question Understanding</strong><br><strong>Haoyu Zhang</strong>, Meng Liu, Zan Gao, Xiaoqiang Lei, Yinglong Wang, Liqiang Nie<br>ACM MM 2021, CCF-A<br><a href="https://dl.acm.org/doi/pdf/10.1145/3474085.3475234">[Paper]</a> <a href="https://acmmmtreasure.wixsite.com/treasure">[Code]</a></div></li>
              </ol>
            </div>
          </div>
        </div>
      </section>

      <section id="technical-reports" class="home-section wg-collection">
        <div class="home-section-bg"></div>
        <div class="container">
          <div class="row">
            <div class="col-12">
              <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start">
                <h1 class="mb-0">Technical Reports</h1>
              </div>
              <ol class="pub-list">
                <li><img class="pub-thumb" src="assets/img/publications/mars.png" alt="MARS paper figure"><div><strong>MARS: Technical Report for the CASTLE Challenge at EgoVis 2026</strong><br><strong>Haoyu Zhang</strong>, Qiaohui Chu, Yisen Feng, Meng Liu, Weili Guan, Yaowei Wang, Liqiang Nie<br>CVPR 2026 EgoVis Workshop<br><a href="https://arxiv.org/pdf/2605.18176">[Paper]</a> <a href="https://github.com/Hyu-Zhang/MARS">[Code]</a> <a href="https://www.codabench.org/competitions/13742/#/pages-tab">[Website]</a><span class="pub-note">Runner-up in the VQA Track of the CASTLE Challenge (2/44)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/osgnet-2026.png" alt="OSGNet 2026 paper figure"><div><strong>OSGNet with MLLM Reranking @ Ego4D Episodic Memory Challenge 2026</strong><br>Yisen Feng, Leigang Qu, <strong>Haoyu Zhang</strong>, Qiaohui Chu, Meng Liu, Xuemeng Song, Weili Guan, Liqiang Nie<br>CVPR 2026 EgoVis Workshop<br><a href="https://arxiv.org/pdf/2605.20818">[Paper]</a> <a href="https://github.com/iLearn-Lab/CVPR25-OSGNet">[Code]</a> <a href="https://www.codabench.org/competitions/15262/#/pages-tab">[Website-NLQ]</a> <a href="https://www.codabench.org/competitions/14878/#/pages-tab">[Website-GS]</a><span class="pub-note">Champion in the Natural Language Query and Goal Step Tracks of the Ego4D Challenge (1/19, 1/17)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/vista.png" alt="VISTA paper figure"><div><strong>VISTA: Technical Report for the Ego4D Short-Term Object Interaction Anticipation at EgoVis 2026</strong><br>Qiaohui Chu, <strong>Haoyu Zhang</strong>, Yisen Feng, Meng Liu, Weili Guan, Dongmei Jiang, Liqiang Nie<br>CVPR 2026 EgoVis Workshop<br><a href="https://arxiv.org/pdf/2605.20901">[Paper]</a> <a href="https://github.com/CorrineQiu/VISTA">[Code]</a> <a href="https://www.codabench.org/competitions/14477/#/pages-tab">[Website]</a><span class="pub-note">Champion in the Short-Term Object Interaction Anticipation Track of the Ego4D Challenge (1/21)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/jfaa.png" alt="JFAA paper figure"><div><strong>JFAA: Technical Report for the EPIC-KITCHENS-100 Action Anticipation Challenge at EgoVis 2026</strong><br>Qiaohui Chu, <strong>Haoyu Zhang</strong>, Yisen Feng, Meng Liu, Weili Guan, Dongmei Jiang, Liqiang Nie<br>CVPR 2026 EgoVis Workshop<br><a href="https://arxiv.org/pdf/2605.20904">[Paper]</a> <a href="https://github.com/CorrineQiu/JFAA">[Code]</a> <a href="https://www.codabench.org/competitions/14471/#/pages-tab">[Website]</a><span class="pub-note">Champion in the Action Anticipation Track of the EPIC-KITCHENS Challenge (1/18)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/osgnet-2025.png" alt="OSGNet 2025 paper figure"><div><strong>OSGNet @ Ego4D Episodic Memory Challenge 2025</strong><br>Yisen Feng, <strong>Haoyu Zhang</strong>, Qiaohui Chu, Meng Liu, Weili Guan, Yaowei Wang, Liqiang Nie<br>CVPR 2025 EgoVis Workshop<br><a href="https://www.arxiv.org/abs/2506.03710">[Paper]</a> <a href="https://www.youtube.com/watch?v=AIO9LZMbbuA">[Video]</a> <a href="https://github.com/Yisen-Feng/OSGNet">[Code]</a> <a href="https://eval.ai/web/challenges/challenge-page/1626/overview">[Website-MQ]</a> <a href="https://eval.ai/web/challenges/challenge-page/1629/overview">[Website-NLQ]</a> <a href="https://eval.ai/web/challenges/challenge-page/2188/overview">[Website-GS]</a><span class="pub-note">Oral Presentation</span><span class="pub-note">Champion in the Moment Queries, Natural Language Query, and Goal Step Tracks of the Ego4D Challenge (1/17, 1/28, 1/7)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/lta-2025.png" alt="Ego4D LTA 2025 paper figure"><div><strong>Technical Report for Ego4D Long-Term Action Anticipation Challenge 2025</strong><br>Qiaohui Chu, <strong>Haoyu Zhang</strong>, Yisen Feng, Meng Liu, Weili Guan, Yaowei Wang, Liqiang Nie<br>CVPR 2025 EgoVis Workshop<br><a href="https://arxiv.org/abs/2506.02550">[Paper]</a> <a href="https://github.com/CorrineQiu/Ego4D-LTA-Challenge-2025">[Code]</a> <a href="https://eval.ai/web/challenges/challenge-page/1598/overview">[Website]</a><span class="pub-note">Champion in the Long-Term Action Anticipation Track of the Ego4D Challenge (1/18)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/hcqa15.png" alt="HCQA-1.5 paper figure"><div><strong>HCQA-1.5 @ Ego4D EgoSchema Challenge 2025</strong><br><strong>Haoyu Zhang</strong>, Yisen Feng, Qiaohui Chu, Meng Liu, Weili Guan, Yaowei Wang, Liqiang Nie<br>CVPR 2025 EgoVis Workshop<br><a href="https://arxiv.org/abs/2505.20644">[Paper]</a> <a href="https://github.com/Hyu-Zhang/HCQA">[Code]</a> <a href="https://eval.ai/web/challenges/challenge-page/2238/overview">[Website]</a><span class="pub-note">Third place in the EgoSchema Track of the Ego4D Challenge</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/hcqa.png" alt="HCQA paper figure"><div><strong>HCQA @ Ego4D EgoSchema Challenge 2024</strong><br><strong>Haoyu Zhang</strong>, Yuquan Xie, Yisen Feng, Zaijing Li, Meng Liu, Liqiang Nie<br>CVPR 2024 EgoVis Workshop<br><a href="https://arxiv.org/abs/2406.15771">[Paper]</a> <a href="https://github.com/Hyu-Zhang/HCQA">[Code]</a> <a href="https://eval.ai/web/challenges/challenge-page/2238/overview">[Website-ES]</a> <a href="https://www.kaggle.com/competitions/egoschema-public/leaderboard">[Website-Kaggle]</a><span class="pub-note">Champion in the EgoSchema Track of the Ego4D Challenge (1/13) and Champion in the Kaggle EgoSchema Competition (1/72)</span></div></li>
                <li><img class="pub-thumb" src="assets/img/publications/objectnlq.png" alt="ObjectNLQ paper figure"><div><strong>ObjectNLQ @ Ego4D Episodic Memory Challenge 2024</strong><br>Yisen Feng, <strong>Haoyu Zhang</strong>, Yuquan Xie, Zaijing Li, Meng Liu, Liqiang Nie<br>CVPR 2024 EgoVis Workshop<br><a href="https://arxiv.org/abs/2406.15778">[Paper]</a> <a href="https://github.com/Yisen-Feng/ObjectNLQ">[Code]</a> <a href="https://eval.ai/web/challenges/challenge-page/1629/overview">[Website-NLQ]</a> <a href="https://eval.ai/web/challenges/challenge-page/2188/overview">[Website-GS]</a><span class="pub-note">Runner-up in the Natural Language Query Track and Third place in the Goal Step Track of the Ego4D Challenge</span></div></li>
              </ol>
            </div>
          </div>
        </div>
      </section>

      <section id="awards" class="home-section wg-markdownme">
        <div class="container"><div class="row"><div class="col-12">
          <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start"><h1 class="mb-0">Awards</h1></div>
          <ul class="award-list">
            <li><i class="fas fa-medal award-medal"></i><span>National Scholarship, 2026</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Everlasting Talent Award, 2026</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Best Oral Presentation Award at PolyU COMP-HIT (Shenzhen) CST Research Student Conference, 2026</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Chunhui Innovation Achievement Award, 2026 (HIT’s top science and technology award)</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Heilongjiang Provincial Model Student, 2025</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Tat-Seng Chua Scholarship, 2025</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>NeurIPS Scholar Award, 2025</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>INSUN Education Scholarship, 2024</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>ICML Travel Award, 2024</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Second and Third Prize at the Xinchuang and Digital Economy Postdoctoral Haihe Academic Event, 2023</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Outstanding Graduates of Shandong University, 2023</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>National Scholarship, 2021</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>ACM MM Student Travel Award, 2021</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Outstanding Graduates of Shandong Province, 2020</span></li>
            <li><i class="fas fa-medal award-medal"></i><span>Top 10 Outstanding Students in the School of Computer Science and Engineering, 2019</span></li>
          </ul>
        </div></div></div>
      </section>

      <section id="competitions" class="home-section wg-markdownme">
        <div class="container"><div class="row"><div class="col-12">
          <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start"><h1 class="mb-0">Competitions</h1></div>
          <ul class="competition-list">
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 3rd in CVPR Computer Vision in the Wild Workshop, MindCube Challenge, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Natural Language Query Track, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Goal Step Track, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Short-Term Object Interaction Anticipation Track, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, EPIC-Kitchens Challenge - Action Anticipation Track, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 2nd in CVPR EgoVis Workshop, CASTLE Challenge - VQA Track, 2026</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Long-Term Action Anticipation Track, 2025</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Moment Queries Track, 2025</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Natural Language Query Track, 2025</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - Goal Step Track, 2025</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 3rd in CVPR EgoVis Workshop, Ego4D Challenge - EgoSchema Track, 2025</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in Kaggle EgoSchema Competition, 2024</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 1st in CVPR EgoVis Workshop, Ego4D Challenge - EgoSchema Track, 2024</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 2nd in CVPR EgoVis Workshop, Ego4D Challenge - Natural Language Query Track, 2024</span></li>
            <li><i class="fas fa-trophy competition-trophy"></i><span>Rank 3rd in CVPR EgoVis Workshop, Ego4D Challenge - Goal Step Track, 2024</span></li>
          </ul>
        </div></div></div>
      </section>

      <section id="experience" class="home-section wg-markdownme">
        <div class="container"><div class="row"><div class="col-12">
          <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start"><h1 class="mb-0">Experience</h1></div>
          <div class="timeline-item"><div><strong>Kuaishou Technology, Beijing</strong><br>Academic Intern, Community Science, Jul 2024 - Jul 2025<br>Project: Multimodal Large Language Model.</div><img src="kuaishou_square.png" alt="Kuaishou logo"></div>
          <div class="timeline-item"><div><strong>Alibaba Group, Hangzhou</strong><br>Academic Intern, Alibaba Cloud Intelligence, Wed 2022 - Jul 2022<br>Project: Partial Person Re-identification.</div><img src="alibaba_white.jpg" alt="Alibaba logo"></div>
        </div></div></div>
      </section>

      <section id="service" class="home-section wg-markdownme">
        <div class="container"><div class="row"><div class="col-12">
          <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start"><h1 class="mb-0">Academic Service</h1></div>
          <ul class="service-list">
            <li><span class="service-heading">Conference Reviewer:</span> CVPR 2025-2026, ICCV 2025, NeurIPS 2022-2025, ICML 2023-2025, ICLR 2024-2025, SIGIR 2025, ACM MM 2022-2026, AAAI 2025-2026, IJCAI 2024, ICMR 2025-2026, PRCV 2023-2024, ISCAS 2024, ECAI 2024.</li>
            <li><span class="service-heading">Journal Reviewer:</span> IEEE TPAMI, IEEE TIP, IEEE TCSVT, IEEE TMM, IEEE TKDE, Information Sciences.</li>
            <li><span class="service-heading">Volunteer:</span> ICML 2024, China3DV 2024.</li>
          </ul>
        </div></div></div>
      </section>

      <!--
      <section id="education" class="home-section wg-markdownme">
        <div class="container"><div class="row"><div class="col-12">
          <div class="section-heading mb-3 d-flex flex-column align-items-center align-items-lg-start"><h1 class="mb-0">Education</h1></div>
          <div class="timeline-item"><div><strong>Harbin Institute of Technology, Shenzhen</strong><br>School of Computer Science and Technology, PhD Student, Sep 2023 - Now<br>Advisors: Prof. Liqiang Nie, Prof. Yaowei Wang, and Prof. Meng Liu.</div><img src="hit_logo.jpg" alt="HIT Shenzhen logo"></div>
          <div class="timeline-item"><div><strong>Shandong University</strong><br>School of Computer Science and Technology, M.S., Sep 2020 - Jun 2023<br>Advisors: Prof. Liqiang Nie and Prof. Meng Liu.</div><img src="sdu_logo.jpg" alt="Shandong University logo"></div>
        </div></div></div>
      </section>
      -->


    </div>
  </div>
</div>
