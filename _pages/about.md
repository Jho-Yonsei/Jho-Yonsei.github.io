---
permalink: /
# title: "About Me"
# excerpt: "About me"
author_profile: true
redirect_from: 
  - /home/
  - /home.html
---

{% include base_path %}

# About Me
I am Jungho Lee, a Research Scientist at [NAVER AI Lab](https://www.navercorp.com/main). I received my Ph.D. in [School of Electrical and Electronics Engineering](https://ee.yonsei.ac.kr/ee_en/index.do) at [Yonsei University](https://www.yonsei.ac.kr/sites/en_sc/index.do).

My research centers on world models, with a focus on video world models and agentic world models. I am also interested in 3D computer vision, including geometric foundation models and 3D scene representation.

If you are interested in me, feel free to [contact me]({{ base_path }}/contacts.html).

<small><i class="fa fa-download" aria-hidden="true"></i> Download my [CV]({{ "/files/CV.pdf" | relative_url }})</small>

***
# News
- <span style="font-size: 15px;"><span class="news-date">[Dec. 2026]</span> <a href="https://hydragon.co.kr/DensiTok/">DensiTok</a> and <a href="https://openreview.net/forum?id=pPyZ9BOUBW">M-R1</a> were accepted to ICLR 2027!</span>
- <span style="font-size: 15px;"><span class="news-date">[Dec. 2026]</span> <a href="https://seoul-world-model-2.github.io/">Seoul World Model 2</a> and <a href="https://seoul-drive-model.github.io/">Seoul Drive Model</a> are now available on arXiv!</span>
- <span style="font-size: 15px;"><span class="news-date">[Dec. 2026]</span> <a href="https://cjchoe-kr.github.io/SCALE">SCALE</a> was accepted to AAAI 2027!</span>
- <span style="font-size: 15px;"><span class="news-date">[Aug. 2026]</span> I will start my new position as a Research Scientist at NAVER AI Lab!</span>
- <span style="font-size: 15px;"><span class="news-date">[Jun. 2026]</span> <a href="https://minseokii.github.io/PAWS/">PAWS</a> was accepted to ECCV 2026!</span>
- <span style="font-size: 15px;"><span class="news-date">[Feb. 2026]</span> <a href="https://leewonjoon9868.github.io/MoRGS/">MoRGS</a> and <a href="https://jho-yonsei.github.io/SwiftVGGT/">SwiftVGGT</a> (Findings) were accepted to CVPR 2026!</span>
{: .news-list}

<div class="news-older" id="news-older" markdown="1">
- <span style="font-size: 15px;"><span class="news-date">[Nov. 2025]</span> <a href="https://arxiv.org/abs/2511.07862">MonoCLUE</a> was accepted to AAAI 2026!</span>
- <span style="font-size: 15px;"><span class="news-date">[Jun. 2025]</span> <a href="https://jho-yonsei.github.io/CoMoGaussian/">CoMoGaussian</a> was accepted to ICCV 2025!</span>
- <span style="font-size: 15px;"><span class="news-date">[Jun. 2025]</span> I was selected as an Outstanding Reviewer for CVPR 2025!</span>
- <span style="font-size: 15px;"><span class="news-date">[Apr. 2025]</span> <a href="https://dogyoonlee.github.io/sparsederf/">Sparse-DeRF</a> was accepted to TPAMI!</span>
- <span style="font-size: 15px;"><span class="news-date">[Apr. 2025]</span> <a href="https://arxiv.org/abs/2411.14723">ESC-Net</a> was selected as a 🏆 CVPR 2025 Oral Paper!</span>
- <span style="font-size: 15px;"><span class="news-date">[Feb. 2025]</span> <a href="https://jho-yonsei.github.io/CoCoGaussian/">CoCoGaussian</a> and <a href="https://arxiv.org/abs/2411.14723">ESC-Net</a> were accepted to CVPR 2025!</span>
- <span style="font-size: 15px;"><span class="news-date">[Dec. 2024]</span> <a href="https://arxiv.org/abs/2408.11402">FFF-VDI</a> was accepted to AAAI 2025!</span>
- <span style="font-size: 15px;"><span class="news-date">[Aug. 2024]</span> I will start my 2024 internship at NAVER Cloud Video Team!</span>
- <span style="font-size: 15px;"><span class="news-date">[Feb. 2024]</span> <a href="https://arxiv.org/abs/2303.08314">GSA-Net</a> was accepted to CVPR 2024!</span>
- <span style="font-size: 15px;"><span class="news-date">[Jul. 2023]</span> <a href="https://arxiv.org/abs/2208.10741">HD-GCN</a> and <a href="https://arxiv.org/abs/2212.04761">STC-Net</a> were accepted to ICCV 2023!</span>
</div>

<button type="button" class="news-toggle" id="news-toggle" aria-controls="news-older" aria-expanded="false" hidden>Show earlier news</button>

<script>
(function () {
  var older = document.getElementById("news-older");
  var button = document.getElementById("news-toggle");
  if (!older || !button) { return; }
  function setOpen(open) {
    older.hidden = !open;
    button.setAttribute("aria-expanded", open ? "true" : "false");
    button.textContent = open ? "Hide earlier news" : "Show earlier news";
  }
  button.hidden = false;
  setOpen(false);
  button.addEventListener("click", function () { setOpen(older.hidden); });
})();
</script>
