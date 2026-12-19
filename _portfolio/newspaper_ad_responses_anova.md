---
title: "Newspaper Ad Responses by Day and Section: Two-Way ANOVA"
permalink: /portfolio/newspaper_ad_responses_anova/
layout: single
author_profile: true
---

<style>
.project-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}
.badge {
  display: inline-block;
  font-size: 0.78em;
  padding: 3px 10px;
  border-radius: 12px;
  font-weight: 500;
}
.badge-blue  { background: #dbeafe; color: #1e40af; }
.badge-green { background: #dcfce7; color: #166534; }
.badge-gray  { background: #f1f5f9; color: #475569; }

.section-block {
  border-left: 3px solid #52adc8;
  padding-left: 1rem;
  margin: 2rem 0 1rem;
  border-radius: 0;
}
.section-block h2 { margin: 0; font-size: 1.2em; }

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 1rem;
  margin: 1.25rem 0;
}
.stat-card {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.9rem 1rem;
  text-align: center;
}
.stat-card .stat-value { font-size: 1.5em; font-weight: bold; color: #0f172a; display: block; }
.stat-card .stat-label { font-size: 0.8em; color: #64748b; margin-top: 2px; display: block; }

.finding-box {
  background: #f0f9ff;
  border: 1px solid #bae6fd;
  border-radius: 8px;
  padding: 1rem 1.2rem;
  margin: 1rem 0;
}
.finding-box.green { background: #f0fdf4; border-color: #bbf7d0; }
.finding-box h4 { margin: 0 0 0.4rem 0; font-size: 0.95em; color: #0369a1; }
.finding-box.green h4 { color: #166534; }
.finding-box p { margin: 0; font-size: 0.9em; }

.var-table {
  width: 100%; border-collapse: collapse; font-size: 0.9em; margin: 1rem 0;
}
.var-table th {
  background: #f1f5f9; text-align: left; padding: 7px 12px;
  border: 1px solid #e2e8f0; font-weight: 600;
}
.var-table td { padding: 7px 12px; border: 1px solid #e2e8f0; vertical-align: top; }
.var-table tr:nth-child(even) td { background: #f8fafc; }

/* Dataset link box */
.dataset-box {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: #fafafa;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.9rem 1.2rem;
  margin: 1rem 0;
}
.dataset-box .ds-icon {
  font-size: 1.6em;
  flex-shrink: 0;
}
.dataset-box .ds-text { flex: 1; }
.dataset-box .ds-text strong { display: block; font-size: 0.95em; margin-bottom: 2px; }
.dataset-box .ds-text span { font-size: 0.82em; color: #64748b; }
.dataset-box a.ds-btn {
  display: inline-block;
  font-size: 0.82em;
  padding: 5px 14px;
  background: #52adc8;
  color: #fff;
  border-radius: 6px;
  text-decoration: none;
  white-space: nowrap;
  flex-shrink: 0;
}
.dataset-box a.ds-btn:hover { background: #3a8fa8; }

/* Step-by-step code blocks */
.step-list { margin: 1rem 0; }
.step {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.75rem;
  align-items: flex-start;
}
.step-num {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #52adc8;
  color: #fff;
  font-size: 0.82em;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}
.step-content { flex: 1; min-width: 0; }
.step-content h4 { margin: 0 0 0.35rem 0; font-size: 0.95em; color: #0f172a; }
.step-content p { margin: 0 0 0.5rem 0; font-size: 0.87em; color: #475569; line-height: 1.5; }
.step-content pre {
  background: #1e293b;
  color: #e2e8f0;
  border-radius: 8px;
  padding: 0.9rem 1rem;
  font-size: 0.82em;
  overflow-x: auto;
  margin: 0;
  line-height: 1.6;
}
.step-content pre .comment { color: #94a3b8; }
.step-content pre .string  { color: #86efac; }
.step-content pre .fn      { color: #93c5fd; }

.back-link {
  display: inline-block;
  margin-bottom: 1.5rem;
  font-size: 0.9em;
  color: #52adc8;
  text-decoration: none;
}
.back-link:hover { text-decoration: underline; }
</style>

<a class="back-link" href="/portfolio/">← Back to Portfolio</a>

<div class="project-meta">
  <span class="badge badge-blue">R / RStudio</span>
  <span class="badge badge-blue">Two-Way ANOVA</span>
  <span class="badge badge-blue">Interaction Effects</span>
  <span class="badge badge-blue">Levene's Test</span>
  <span class="badge badge-blue">Partial Eta Squared</span>
  <span class="badge badge-blue">Post Hoc Simple Effects</span>
  <span class="badge badge-blue">Group Project</span>
  <span class="badge badge-gray">60 observations</span>
  <span class="badge badge-gray">Brase, Understandable Statistics</span>
</div>

<hr>

<div class="section-block"><h2>Overview</h2></div>

<p>This group project uses a <strong>two-way ANOVA with interaction</strong> to study how the number of responses to a newspaper advertisement varies by the <strong>day of the week</strong> it is published, the <strong>section</strong> of the newspaper it appears in, or a <strong>combination</strong> of the two. The central question is whether there is a single best day or best section for advertisers, or whether the best choice for one factor depends on the other.</p>

<p>The project was completed by a team of four and written as a single report with a consistent style. The analysis covers testing the ANOVA assumptions, graphing the cell means, running the ANOVA, measuring the effect size with partial eta squared, and following up the significant interaction with post hoc tests of simple effects.</p>

<hr>

<div class="section-block"><h2>Data</h2></div>

<p>The dataset records advertising in local newspapers and comes from the textbook <em>Understandable Statistics</em> by Brase. It contains <strong>60 advertisements</strong>, four for each of the 15 combinations of day and section (a balanced 5 × 3 design).</p>

<table class="var-table">
  <thead>
    <tr><th>Variable</th><th>Abbreviation</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Responses</td>
      <td>Responses</td>
      <td>Numeric (dependent variable)</td>
      <td>The number of inquiries resulting from the advertisement</td>
    </tr>
    <tr>
      <td>Day</td>
      <td>Day</td>
      <td>Categorical (5 levels)</td>
      <td>Day of the week the ad was published: 1 = Monday, 2 = Tuesday, 3 = Wednesday, 4 = Thursday, 5 = Friday</td>
    </tr>
    <tr>
      <td>Section</td>
      <td>Section</td>
      <td>Categorical (3 levels)</td>
      <td>Newspaper section the ad was placed in: 1 = News, 2 = Business, 3 = Sports</td>
    </tr>
  </tbody>
</table>

<div class="dataset-box">
  <span class="ds-icon">📄</span>
  <div class="ds-text">
    <strong>Newspaper Ads Dataset</strong>
    <span>60 advertisements · 5 days × 3 sections · from Brase, Understandable Statistics</span>
  </div>
  <a class="ds-btn" href="https://docs.google.com/spreadsheets/d/1e80vYAVEkFzLFYDWmQZXHKgImSehKIu2WJErXYYCkpw/edit?gid=1090508073#gid=1090508073" target="_blank">View Dataset →</a>
</div>

<hr>

<div class="section-block"><h2>Step-by-Step Analysis in R</h2></div>

<div class="step-list">

  <div class="step">
    <div class="step-num">1</div>
    <div class="step-content">
      <h4>Import the data and label the factors</h4>
      <p>Day and Section are stored as numbers, so they are converted to factors with descriptive labels. Otherwise R would treat them as continuous variables.</p>
      <!-- TODO: replace this code with your group's exact code -->
      <pre>ads &lt;- <span class="fn">read.csv</span>(<span class="string">"Ads.csv"</span>)

ads$Day &lt;- <span class="fn">factor</span>(ads$Day, levels = 1:5,
                  labels = <span class="fn">c</span>(<span class="string">"Monday"</span>, <span class="string">"Tuesday"</span>, <span class="string">"Wednesday"</span>,
                             <span class="string">"Thursday"</span>, <span class="string">"Friday"</span>))
ads$Section &lt;- <span class="fn">factor</span>(ads$Section, levels = 1:3,
                      labels = <span class="fn">c</span>(<span class="string">"News"</span>, <span class="string">"Business"</span>, <span class="string">"Sports"</span>))</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">2</div>
    <div class="step-content">
      <h4>Check the normality assumption</h4>
      <p>Each of the 15 cells has only 4 observations, which is fewer than 30, so the central limit theorem cannot be relied on. Instead, a skewness ratio is calculated for each cell, and a magnitude below 2 indicates no significant skew. All of the ratios were below 2, so the normality assumption is met.</p>
      <!-- TODO: replace this code with your group's exact code -->
      <pre><span class="fn">table</span>(ads$Day, ads$Section)   <span class="comment"># cell sizes</span>

<span class="fn">library</span>(sur)
<span class="fn">tapply</span>(ads$Responses, <span class="fn">list</span>(ads$Day, ads$Section), skew.ratio)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">3</div>
    <div class="step-content">
      <h4>Check homogeneity of variance</h4>
      <p>Levene's test checks whether the variability in responses is similar across all 15 cells. The p-value was 0.975, far above 0.05, so the homogeneity of variance assumption is met.</p>
      <!-- TODO: replace this code with your group's exact code -->
      <pre><span class="fn">library</span>(car)
<span class="fn">leveneTest</span>(Responses ~ Day * Section, data = ads)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">4</div>
    <div class="step-content">
      <h4>Graph the cell means</h4>
      <p>A line graph of the average number of responses for each day and section combination, shown as Figure 1, gives a first look at the interaction.</p>
      <!-- TODO: replace this code with your group's exact code -->
      <pre><span class="fn">with</span>(ads, <span class="fn">interaction.plot</span>(Day, Section, Responses,
                           main = <span class="string">"Figure 1: Average Responses by Day and Section"</span>,
                           xlab = <span class="string">"Day of the Week"</span>, ylab = <span class="string">"Average Number of Responses"</span>))</pre>
      <img src="/images/ads_interaction_plot.png" alt="Figure 1: line graph of average responses by day and section" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>The lines for the three sections cross and do not move in parallel, which suggests an interaction: the effect of the day on responses changes depending on the section. For example, Friday is a peak day for the sports section but not for the business section, and business is highest on Monday while news is lowest on Thursday.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">5</div>
    <div class="step-content">
      <h4>Run the two-way ANOVA and measure the effect size</h4>
      <p>The model includes both main effects and their interaction. Type III sums of squares are used with sum-to-zero contrasts. Partial eta squared is then calculated as the effect size.</p>
      <!-- TODO: replace this code with your group's exact code -->
      <pre><span class="fn">options</span>(contrasts = <span class="fn">c</span>(<span class="string">"contr.sum"</span>, <span class="string">"contr.poly"</span>))

ads_model &lt;- <span class="fn">lm</span>(Responses ~ Day * Section, data = ads)
<span class="fn">Anova</span>(ads_model, type = <span class="string">"III"</span>)

<span class="fn">library</span>(effectsize)
<span class="fn">eta_squared</span>(ads_model, partial = <span class="fn">TRUE</span>)</pre>
      <img src="/images/ads_anova_table.png" alt="Two-way ANOVA summary table (Type III)" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>The Day × Section interaction is statistically significant, F(8, 45) = 9.67, p &lt; 0.001, as are both main effects. The partial eta squared for the interaction is <strong>0.63</strong> (135.8 / (135.8 + 79.0)), far above the 0.14 benchmark for a large effect. After accounting for the main effects, the interaction between day and section explains about 63% of the remaining variance in responses.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">6</div>
    <div class="step-content">
      <h4>Follow up with post hoc tests of simple effects</h4>
      <p>Because the interaction is significant, the main effects cannot be interpreted on their own. Pairwise post hoc tests of simple effects compare the days <em>within</em> each section, and then compare the sections <em>within</em> each day.</p>
      <!-- TODO: replace this code with your group's exact code (and note the p-value adjustment you used) -->
      <pre><span class="fn">library</span>(emmeans)

<span class="comment"># Compare days within each section</span>
<span class="fn">emmeans</span>(ads_model, pairwise ~ Day | Section)$contrasts

<span class="comment"># Compare sections within each day</span>
<span class="fn">emmeans</span>(ads_model, pairwise ~ Section | Day)$contrasts</pre>

      <p><strong>Comparing days within each section</strong></p>
      <table class="var-table">
        <thead>
          <tr><th>Section</th><th>Significant differences between days</th></tr>
        </thead>
        <tbody>
          <tr>
            <td>News</td>
            <td>Monday, Tuesday and Wednesday each had more responses than Thursday. Friday had more responses than Monday, Wednesday and Thursday.</td>
          </tr>
          <tr>
            <td>Business</td>
            <td>Monday had more responses than Wednesday and Thursday.</td>
          </tr>
          <tr>
            <td>Sports</td>
            <td>Friday had more responses than Monday, Tuesday, Wednesday and Thursday.</td>
          </tr>
        </tbody>
      </table>
      <p>No other differences were statistically significant.</p>

      <p><strong>Comparing sections within each day</strong></p>
      <table class="var-table">
        <thead>
          <tr><th>Day</th><th>Significant differences between sections</th></tr>
        </thead>
        <tbody>
          <tr>
            <td>Monday</td>
            <td>Business had more responses than both News and Sports.</td>
          </tr>
          <tr>
            <td>Tuesday</td>
            <td>News had more responses than Sports.</td>
          </tr>
          <tr>
            <td>Wednesday</td>
            <td>News had more responses than Sports.</td>
          </tr>
          <tr>
            <td>Thursday</td>
            <td>Business had more responses than News.</td>
          </tr>
          <tr>
            <td>Friday</td>
            <td>News had more responses than Business.</td>
          </tr>
        </tbody>
      </table>
      <p>No other differences were statistically significant.</p>
    </div>
  </div>

</div>

<hr>

<div class="section-block"><h2>Results</h2></div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-value">p &lt; 0.001</span>
    <span class="stat-label">Day × Section interaction is significant (F = 9.67)</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">ηp² = 0.63</span>
    <span class="stat-label">Very large effect size for the interaction</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">Levene p = 0.975</span>
    <span class="stat-label">Equal variances assumption is met</span>
  </div>
</div>

<div class="finding-box">
  <h4>The Interaction</h4>
  <p>The significant interaction means that the effect of the day of the week on ad responses depends on the section the ad is placed in, and the best section depends on the day. This is why the lines cross in Figure 1. The main effects of day and section are also significant, but they cannot be interpreted separately from the interaction.</p>
</div>

<div class="finding-box green">
  <h4>What the Post Hoc Tests Show</h4>
  <p>The best choice varies by combination. Business ads do best on Monday, sports ads do best on Friday, and news ads do best on Friday and worst on Thursday. Looking at days instead, business led on Monday and Thursday, while news led on Tuesday, Wednesday and Friday.</p>
</div>

<hr>

<div class="section-block"><h2>Summary</h2></div>

<p>There is no single best day or section for advertising: the number of responses depends on the <strong>combination</strong> of the two. Business ads performed best on Monday, sports ads performed best on Friday, and news ads performed best on Friday and worst on Thursday. Ignoring the combination would mean missing out on a lot of responses, because the interaction is so large (partial eta squared = 0.63). Advertisers should therefore choose the day and the section together, rather than picking either one alone.</p>

<hr>
