---
layout: page
title: "Research"
permalink: /research/
---

<style>
/* =========================================================
   1. ARTICLE TITLE AND TEXT STYLES
   調整論文標題、研究領域、作者及摘要的外觀
   ========================================================= */

/* 論文標題：字體大小、行距、上下間距及粗細 */
.working-papers h2 {
  font-size: 1.35rem;
  line-height: 1.45;
  margin-top: 2rem;
  margin-bottom: 0.35rem;
  font-weight: 600;
}

/* 論文狀態標籤：Under Review / R&R 等 */
.working-papers .paper-status {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  color: #1a3d7c;            /* 文字顏色（目前跟網站連結同色） */
  border: 1px solid #1a3d7c; /* 外框顏色 */
  border-radius: 3px;
  padding: 0.05rem 0.4rem;
  margin-left: 0.4rem;
  vertical-align: middle;
  white-space: nowrap;       /* 標籤不會被拆成兩行 */
}

/* R&R 用不同顏色：只要在 class 加上 rr */
.working-papers .paper-status.rr {
  color: #8a6d1d;
  border-color: #D4AF37;
}

/* 論文的研究領域標籤 */
.working-papers .research-fields {
  font-size: 0.9rem;
  color: #777;
  margin: 0.25rem 0 0.5rem;
}

/* 共同作者文字 */
.working-papers .coauthor {
  font-size: 0.92rem;
  margin-top: -0.15rem;
  margin-bottom: 0.35rem;
}

/* 論文之間的分隔線 */
.working-papers hr {
  margin: 1.4rem 0;
  border: 0;
  border-top: 1px solid #e5e5e5;
}


/* =========================================================
   2. ABSTRACT DROPDOWN
   控制摘要展開／收合的外觀
   ========================================================= */

/* 摘要區塊的上下間距 */
.working-papers details {
  margin: 0.4rem 0 1.2rem;
}

/* Show Abstract 按鈕的外觀 */
.working-papers details summary {
  cursor: pointer;
  color: #555;
  font-size: 0.9rem;
  list-style: none;
  display: inline-block;
  border-bottom: 1px solid #ccc;
  padding-bottom: 2px;
}

/* 隱藏部分瀏覽器預設的三角形圖示 */
.working-papers details summary::-webkit-details-marker {
  display: none;
}

/* 摘要收合時顯示 + */
.working-papers details summary::after {
  content: " +";
  color: #999;
}

/* 摘要展開時改為 − */
.working-papers details[open] summary::after {
  content: " −";
}

/* 摘要文字的行距與對齊 */
.working-papers details p {
  text-align: justify;
  text-justify: inter-word;
  line-height: 1.75;
  margin-top: 0.8rem;
  margin-bottom: 0.8rem;
}


/* =========================================================
   3. RESEARCH FILTER BUTTONS
   控制頁面最上方的研究領域篩選按鈕
   ========================================================= */

/* 篩選按鈕的排列方式及與論文列表的距離 */
.working-papers .research-filters {
  margin: 1.25rem 0 2rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

/* 所有篩選按鈕的基本樣式 */
.working-papers .research-filters button {
  cursor: pointer;
  padding: 0.35rem 0.8rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: transparent;
  color: inherit;
  font: inherit;
  font-size: 0.85rem;
  transition: background-color 0.15s ease,
              color 0.15s ease,
              border-color 0.15s ease;
}

/* 滑鼠移到按鈕上時的效果 */
.working-papers .research-filters button:hover {
  border-color: #777;
}

/* 目前選中的篩選按鈕
   可修改 background 和 border-color 改變按鈕顏色 */
.working-papers .research-filters button.active {
  background: #555;
  border-color: #555;
  color: #fff;
}

/* 被篩選隱藏的論文不佔據版面 */
.working-papers .paper-item[hidden] {
  display: none !important;
}

/* 顯示目前篩選結果數量的文字 */
.working-papers .filter-status {
  font-size: 0.85rem;
  color: #777;
  margin: -1rem 0 1.5rem;
}

/* =========================================================
   區塊標題：Working Papers / Work in Progress
   ========================================================= */
.working-papers .paper-section-title {
  font-size: 1.15rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #555;
  margin: 2.2rem 0 0.2rem;
  padding-bottom: 0.4rem;
  border-bottom: 2px solid #ddd;
}

/* Work in Progress 標題清單 */
.working-papers .wip-list {
  padding-left: 1.2rem;
  margin: 1rem 0 2rem;
}
.working-papers .wip-list li {
  margin-bottom: 0.5rem;
  line-height: 1.6;
}
.working-papers .wip-coauthor {
  font-size: 0.9rem;
  color: #777;
}

/* =========================================================
   論文連結列：[paper | supplementary materials | replication files | slides]
   方括號和分隔線 | 由這裡自動產生，
   所以每篇只要放有的項目，格式都會正確。
   ========================================================= */
.working-papers .paper-links {
  font-size: 0.88rem;
  color: #777;
  margin: -0.2rem 0 0.5rem;
}
.working-papers .paper-links::before { content: "["; margin-right: 0.15rem; }
.working-papers .paper-links::after  { content: "]"; margin-left: 0.15rem; }
.working-papers .paper-links a + a::before {
  content: "|";
  color: #aaa;
  margin: 0 0.45rem;
  display: inline-block;     /* 讓分隔線不帶底線 */
}
/* 沒有放任何連結時，整列不顯示 */
.working-papers .paper-links:not(:has(a)) {
  display: none;
}

/* 篩選後沒有論文的區塊整個隱藏 */
.working-papers .paper-section[hidden] {
  display: none !important;
}
</style>


<div class="working-papers">

<!-- =======================================================
     4. FILTER BAR
     新增、刪除或修改研究領域篩選按鈕的位置

     data-filter 是分類代碼，必須與下方論文的 data-tags
     完全一致。All 是顯示全部論文的特殊選項。
     ======================================================= -->

<p>Filter by research area:</p>

<div class="research-filters" aria-label="Filter papers by research area">

  <!-- 顯示全部論文；預設為選取狀態 -->
  <button type="button"
          class="active"
          data-filter="all"
          aria-pressed="true">All</button>

  <!-- 政黨政治 -->
  <button type="button"
          data-filter="political-parties"
          aria-pressed="false">Political Parties</button>

  <!-- 選舉政治 -->
  <button type="button"
          data-filter="electoral-politics"
          aria-pressed="false">Electoral Politics</button>

  <!-- 政治行為 -->
  <button type="button"
          data-filter="political-behavior"
          aria-pressed="false">Political Behavior</button>

  <!-- 公眾意見 -->
  <button type="button"
          data-filter="public-opinion"
          aria-pressed="false">Public Opinion</button>

  <!-- 政治經濟 -->
  <button type="button"
          data-filter="political-economy"
          aria-pressed="false">Political Economy</button>

  <!-- 外國經濟脅迫 -->
  <button type="button"
          data-filter="foreign-economic-coercion"
          aria-pressed="false">Foreign Economic Coercion</button>

</div>

<!-- 篩選結果數量；由 JavaScript 自動更新 -->
<p class="filter-status" id="filter-status" aria-live="polite">
  Showing all 5 papers
</p>


<!-- =======================================================
     區塊一：WORKING PAPERS
     把論文的整個 <article>…</article> 剪下，
     貼到另一個區塊裡，就能在兩個區塊之間移動。
     ======================================================= -->

<section class="paper-section">

<h2 class="paper-section-title">Working Papers</h2>

<!-- =======================================================
     5. PAPER 1
     新增論文時，可複製整個 article 區塊。
     data-tags 決定這篇論文會出現在哪些篩選結果中。
     多個分類以空格分隔，不要使用逗號。
     ======================================================= -->

<article class="paper-item"
         data-tags="political-parties political-behavior">

<h2>When Running Is Cheap: Primaries, Drafts, and the Party Certification of Political Ambition<span class="paper-status">Under Review</span></h2>

<!-- 文章下方顯示的研究領域標籤 -->
<p class="research-fields"><em>Political Parties · Political Behavior</em></p>

<!-- 論文連結：只留下有的項目，沒有的那一行直接刪掉 -->
<p class="paper-links">
  <!-- <a href="/assets/papers/檔名.pdf" target="_blank">paper</a> -->
  <!-- <a href="/assets/papers/檔名-appendix.pdf" target="_blank">supplementary materials</a> -->
  <!-- <a href="https://dataverse.harvard.edu/..." target="_blank">replication files</a> -->
  <a href="/assets/slides/2026_APSA_slide.pdf" target="_blank">slides</a>
</p>

<!-- 摘要內容：修改摘要時，只需要更改這個區塊 -->
<details>
<summary>Show Abstract</summary>

<p>Ambition theory treats a run for higher office as evidence of ambition because running usually puts the current seat at risk. In many democracies, however, legislators can run for executive office without giving up their seats. What does a candidacy reveal when running is cheap? This article argues that where parties control nominations, the nomination procedure takes over the signaling role of the candidacy, and that primaries and drafts certify different things. A primary certifies ambition tested against intra-party rivals; a draft certifies the party’s endorsement where few would volunteer. Original data on 396 Taiwanese legislator-terms (2008–2020) show that legislators run mainly when no co-partisan incumbent stands and that parties draft legislators whose districts cover much of the executive constituency. In a survey experiment, co-partisans are 15 percentage points more supportive of primary-selected than of drafted legislators, whereas out-partisans oppose both. The findings specify when a candidacy reveals ambition.</p>

</details>

<hr>
</article>


<!-- =======================================================
     6. PAPER 2
     若修改研究領域，請同步更新：
     (1) data-tags
     (2) research-fields 顯示文字
     ======================================================= -->

<article class="paper-item"
         data-tags="political-behavior electoral-politics">

<h2>Ambition, Horizontal Coordination, and the Reverse Coattail Effect: Evidence from Taiwan<span class="paper-status">Manuscript Available Upon Request</span></h2>

<p class="research-fields"><em>Political Behavior · Electoral Politics</em></p>

<!-- 論文連結：只留下有的項目，沒有的那一行直接刪掉 -->
<p class="paper-links">
  <!-- <a href="/assets/papers/檔名.pdf" target="_blank">paper</a> -->
  <!-- <a href="/assets/papers/檔名-appendix.pdf" target="_blank">supplementary materials</a> -->
  <!-- <a href="https://dataverse.harvard.edu/..." target="_blank">replication files</a> -->
  <a href="/assets/slides/2025_TPSA_slide.pdf" target="_blank">slides</a>
  <a href="https://apsa2026.ipostersessions.com/Default.aspx?s=5A-0D-ED-A7-85-A1-9B-9A-72-F1-CA-DB-DA-8B-5B-21#" target="_blank">2026APSA iPoster</a>
</p>

<details>
<summary>Show Abstract</summary>

<p>How do multiple ambitious local elites within the same party coordinate—or fail to coordinate—when mobilizing for a higher-tier objective? The reverse coattail literature has developed largely within single-member district contexts, leaving the horizontal interdependence among co-partisans in multi-member districts underexplored. This study argues that whether multiple ambitious local elites amplify or undermine mobilization depends on the excludability of the party’s electoral objective: non-excludable defensive goals invite free-riding, whereas excludable offensive prizes fuel a tournament that escalates with peer density. Using the 2025 Taiwan legislative recall as a quasi-experiment, propensity score matching reveals a behavioral asymmetry. Defending star councilors produce a protective effect that fails to scale under multi-agent crowding, while challenging star agents suppress the same margin, amplifying as more challengers compete. The study offers a portable identification strategy for contexts combining multi-member lower-tier institutions, single-member upper-tier objectives, and non-concurrent electoral cycles.</p>

</details>

<hr>
</article>


<!-- =======================================================
     7. PAPER 3
     共同作者請填在 coauthor 段落。
     沒有共同作者時，可刪除整個 coauthor 段落。
     ======================================================= -->

<article class="paper-item"
         data-tags="political-behavior public-opinion">

<h2>When the Signal Breaks: Origin-Country Elite Conflict and Vaccine Acceptance in Taiwan<span class="paper-status">Under Review</span></h2>

<p class="coauthor">(with Jason Kuo)</p>

<p class="research-fields"><em>Political Behavior · Public Opinion</em></p>

<!-- 論文連結：只留下有的項目，沒有的那一行直接刪掉 -->
<p class="paper-links">
  <!-- <a href="/assets/papers/檔名.pdf" target="_blank">paper</a> -->
  <!-- <a href="/assets/papers/檔名-appendix.pdf" target="_blank">supplementary materials</a> -->
  <!-- <a href="https://dataverse.harvard.edu/..." target="_blank">replication files</a> -->
  <a href="/assets/slides/2026_TPSA_slide.pdf" target="_blank">slides</a>
  <a href="/assets/slides/oral.pdf" target="_blank">slides</a>

</p>

<details>
<summary>Show Abstract</summary>

<p>When a country’s political leaders publicly question the safety of its own vaccines, does the country-of-origin (COO) premium those vaccines enjoy abroad erode? A vaccine’s country of origin shapes public willingness to receive it, and U.S.-developed vaccines are especially favored. Yet existing research assumes that the origin country sends a stable, internally consistent signal, an assumption that U.S. executive action against mRNA research in 2025 put to the test. We argue that elite conflict within the origin country attenuates this premium and creates an overlooked source of vaccine hesitancy among foreign publics. Across two pre-registered survey experiments conducted in Taiwan (pooled N = 4,147), we find that administrative opposition, whether presented alone or in a contested debate with an expert’s rebuttal, significantly reduces support for procuring a U.S.-developed mRNA vaccine (ordered probit coefficients of −0.15 in both conditions) and the intention to receive it (−0.12 and −0.11). Expert endorsement alone has no significant effect (0.08 and 0.06), and the two negative conditions are statistically indistinguishable, so rebuttal does not offset opposition. Causal mediation analyses point to distinct mechanisms: opposition alone operates partly through perceived protection (28% and 34% of its effects on support and intention), whereas contested debate operates partly through perceived safety (23% and 32%). The COO premium is thus politically contingent. Elite conflict in the origin country can erode an advantage long treated as fixed, carrying domestic disputes into vaccine attitudes abroad.</p>

</details>

<hr>
</article>


<!-- =======================================================
     8. PAPER 4
     本文同時屬於政治行為、公眾意見、政治經濟、
     外國經濟脅迫，因此 data-tags 包含四個分類。
     ======================================================= -->

<article class="paper-item"
         data-tags="political-behavior public-opinion political-economy foreign-economic-coercion">

<h2>No Punishment, Occupational Rally: The Domestic Politics of Foreign Trade Coercion Failure<span class="paper-status">Under Review</span></h2>

<p class="coauthor">(with Jason Kuo)</p>

<p class="research-fields"><em>Political Behavior · Public Opinion · Political Economy · Foreign Economic Coercion</em></p>

<!-- 論文連結：只留下有的項目，沒有的那一行直接刪掉 -->
<p class="paper-links">
  <!-- <a href="/assets/papers/檔名.pdf" target="_blank">paper</a> -->
  <!-- <a href="/assets/papers/檔名-appendix.pdf" target="_blank">supplementary materials</a> -->
  <!-- <a href="https://dataverse.harvard.edu/..." target="_blank">replication files</a> -->
  <!-- <a href="/assets/slides/檔名.pdf" target="_blank">slides</a> -->
</p>

<details>
<summary>Show Abstract</summary>

<p>When does foreign economic coercion fail to turn voters against the targeted government, and who rewards that government instead? Scholarship on geoeconomics and weaponized interdependence shows how great powers convert asymmetric trade ties into coercive leverage, and existing research on its domestic consequences suggests that targeted trade coercion weakens incumbents. We argue that this logic overlooks the target government’s strategic choice to neutralize economic pain before it reaches voters, and that this choice becomes available when geoeconomic coercion unfolds in two stages through non-tariff trade barriers (NTBs). When covert harassment precedes a public announcement of formal restrictions, the target government gains the lead time needed to pursue preventive export diversification. Diversification has different political effects by place and by occupation. In the communities that produce the banned good, it prevents the losses for which residents would otherwise punish the incumbent. Among farmers, the ban signals that Beijing has singled out their occupation and that the government can protect it, which gives them a sociotropic reason to reward the incumbent even if they do not produce the banned good. We test this theory using a difference-in-differences design centered on China's 2023 ban on Taiwanese mangoes. Administrative data from all 368 Taiwanese townships show that the nine main mango townships did not punish the incumbent Democratic Progressive Party in the 2024 presidential election: relative to comparable townships, the nine mango townships did not lose more than one percentage point of DPP support in any of our four main estimates. Micro-level analyses of surveys show that approval of the president rose by 12 percentage points among farmers, relative to other voters, between the ban and the election. The increase was similar among farmers outside the main mango-producing counties, while nonfarmers inside those counties showed no clear change. Our theory and evidence identify the boundary conditions of trade coercion and show how economic statecraft can fail where it is aimed and provoke a rally across an occupation.</p>

</details>

<hr>
</article>


<!-- =======================================================
     9. PAPER 5
     若新增或修改研究分類，請同步修改 data-tags
     和 research-fields。
     ======================================================= -->

<article class="paper-item"
         data-tags="political-behavior public-opinion political-economy">

<h2>From Rally to Rupture: Trump’s Tariffs in Taiwan<span class="paper-status">Manuscript Available Upon Request</span></h2>

<p class="coauthor">(with Jason Kuo)</p>

<p class="research-fields"><em>Political Behavior · Public Opinion · Political Economy</em></p>

<!-- 論文連結：只留下有的項目，沒有的那一行直接刪掉 -->
<p class="paper-links">
  <!-- <a href="/assets/papers/檔名.pdf" target="_blank">paper</a> -->
  <!-- <a href="/assets/papers/檔名-appendix.pdf" target="_blank">supplementary materials</a> -->
  <!-- <a href="https://dataverse.harvard.edu/..." target="_blank">replication files</a> -->
  <!-- <a href="/assets/slides/檔名.pdf" target="_blank">slides</a> -->
</p>

<details>
<summary>Show Abstract</summary>

<p>How does explicit economic pressure by a security patron affect domestic politics in a dependent ally? We examine Taiwan’s response to Trump’s “Liberation Day” tariffs and the ensuing U.S.–Taiwan Agreement on Reciprocal Trade (ART). Although sudden, dramatic, international events are expected to induce rally-around-the-flag effects, we argue that economic pressure from a security patron need not produce a rally but instead deepens preexisting partisan cleavages by weakening public confidence in the incumbent and favorability toward the patron among opposition but not ruling party supporters. We conduct two original surveys to test this claim. A survey, fielded after the first reduction in the negotiated tariffs in August 2025, finds no rally. Instead, respondents viewed the tariffs as harmful to the national economy, were dissatisfied with the trade negotiations, and expressed limited confidence in the government.</p>

<p>Responses also significantly diverged by partisan camp. We then exploit the ART’s unexpected January 2026 announcement during our follow-up survey to identify causal effects of the ART concession. Among opposition supporters, U.S. favorability fell by 16 percent of its range immediately after the announcement; yet ruling-party supporters showed no significant change. Aggregated interrupted time-series analyses of the ART concession further show that this erosion in U.S. favorability among opposition supporters remained stable throughout the observed post-announcement period. Our results broadly suggest that economic pressure from a security patron, the U.S. in this case, cannot rally a dependent ally’s public behind its incumbent. More generally, it can deepen domestic partisan divisions and erode cross-partisan support for the security patron.</p>

</details>

<hr>
</article>

</section>


<!-- =======================================================
     區塊二：WORK IN PROGRESS
     只列標題，不受上方篩選影響，永遠顯示。
     新增一篇：複製一行 <li>…</li> 改標題即可。
     有共同作者時，在標題後加 <span class="wip-coauthor">(with …)</span>
     ======================================================= -->

<div class="wip-section">

<h2 class="paper-section-title">Work in Progress (SELECTED)</h2>

<ul class="wip-list">
  <li>Votes Without a Contest: What Invalid Ballots Reveal About Electoral Vulnerability </li>
  <li>Whose Brokers? Redistricting and the Ownership of Electoral Networks </li>
  <li>When the Bottom Goes Quiet: Grassroots Competition as Mobilization Infrastructure </li>
  <li>From Club Good to Public Good: Bureaucratizing Self-Governance and the Erosion of Local Machines in Taiwan</li>
  <li>Subnational Mediation of Economic Coercion: The Political Returns of China's Selective Reopening to Taiwanese Agricultural Imports <span class="wip-coauthor">(with Jason Kuo)</span></li>
  <li>Frames Without Referents: Issue Salience and the Temporal Boundaries of Information Effects on Redistribution Preferences <span class="wip-coauthor">(with Chun-Fang Chiang and Jason Kuo)</span></li>
</ul>

</div>

</div>


<!-- =======================================================
     10. FILTER FUNCTION
     控制篩選按鈕的互動邏輯。

     新增分類按鈕時，必須確保：
     1. 按鈕的 data-filter 使用分類代碼。
     2. 論文的 data-tags 包含相同的分類代碼。
     3. 分類代碼使用英文小寫與連字號。
     4. All 顯示所有論文。
     ======================================================= -->

<script>
document.addEventListener("DOMContentLoaded", function () {

  // 取得論文頁面容器；其他頁面的元素不受影響
  const container = document.querySelector(".working-papers");
  if (!container) return;

  // 取得篩選按鈕、論文及結果數量文字
  const buttons = container.querySelectorAll(".research-filters button");
  const papers = container.querySelectorAll(".paper-item");
  const status = container.querySelector("#filter-status");
  const sections = container.querySelectorAll(".paper-section");

  // 執行篩選：只顯示包含指定分類的論文
  function applyFilter(filter) {
    let visibleCount = 0;

    papers.forEach(function (paper) {

      // 以空格分隔每篇論文的分類代碼
      const tags = (paper.dataset.tags || "")
        .split(/\s+/)
        .filter(Boolean);

      // All 顯示全部；其他按鈕依分類代碼篩選
      const visible =
        filter === "all" || tags.includes(filter);

      paper.hidden = !visible;

      if (visible) visibleCount++;
    });

    // 區塊裡沒有任何顯示中的論文時，連同區塊標題一起隱藏
    sections.forEach(function (section) {
      const anyVisible = Array.from(
        section.querySelectorAll(".paper-item")
      ).some(function (paper) { return !paper.hidden; });

      section.hidden = !anyVisible;
    });

    // 更新按鈕的選取狀態
    buttons.forEach(function (button) {
      const active = button.dataset.filter === filter;

      button.classList.toggle("active", active);
      button.setAttribute("aria-pressed", String(active));
    });

    // 更新目前的篩選結果說明
    const selectedButton = Array.from(buttons).find(
      button => button.dataset.filter === filter
    );

    const label = selectedButton
      ? selectedButton.textContent.trim()
      : "All";

    if (status) {
      status.textContent = filter === "all"
        ? "Showing all " + visibleCount + " papers"
        : "Showing " + visibleCount + (visibleCount === 1 ? " paper" : " papers") + " in " + label;
    }
  }

  // 為每個按鈕加入點擊事件
  buttons.forEach(function (button) {
    button.addEventListener("click", function () {
      applyFilter(button.dataset.filter);
    });
  });

  // 頁面載入時先執行一次：隱藏空的區塊並更新論文數量
  applyFilter("all");

});
</script>
