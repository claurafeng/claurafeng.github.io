---
title: "Forecasting US Natural Gas Consumption"
permalink: /portfolio/natural_gas_forecasting/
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
  <span class="badge badge-blue">Multiple Regression</span>
  <span class="badge badge-blue">Log Transformation</span>
  <span class="badge badge-blue">Lagged Variable</span>
  <span class="badge badge-blue">Model Selection</span>
  <span class="badge badge-gray">276 monthly observations</span>
  <span class="badge badge-gray">US Residential Natural Gas</span>
</div>

<hr>

<div class="section-block"><h2>Overview</h2></div>

<p>This project builds a regression model to forecast <strong>total monthly US residential natural gas consumption</strong>, framed as a contest for the lead data scientist of a major energy utility. Unlike earlier assignments, there were no step-by-step instructions: the goal was to use the available variables (<strong>month</strong>, <strong>time</strong> and <strong>temperature</strong>) and any transformations, lags, dummy variables or interactions of them to build the most accurate model possible with as few predictors as possible.</p>

<p>Models were judged on three criteria:</p>
<ol>
  <li><strong>Accuracy:</strong> the adjusted R², which shows how much of the variation in usage the model explains.</li>
  <li><strong>Parsimony:</strong> using as few independent variables (slopes) as possible. The top tier required three or fewer.</li>
  <li><strong>Communication:</strong> a short summary for a non-technical manager explaining why the model beats simply using the average of past usage.</li>
</ol>

<hr>

<div class="section-block"><h2>Data</h2></div>

<p>The dataset contains the total US residential natural gas consumption for each month, in billions of cubic feet, along with the variables below. The temperature data was <strong>simulated</strong> for the exercise and assumes that average monthly temperatures have not changed over time. All new variables had to be built from the variables provided.</p>

<table class="var-table">
  <thead>
    <tr><th>Variable</th><th>Abbreviation</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Usage</td>
      <td>usage</td>
      <td>Numeric (continuous)</td>
      <td>Total US residential natural gas consumption for the month, in billions of cubic feet</td>
    </tr>
    <tr>
      <td>Month</td>
      <td>month</td>
      <td>Numeric (discrete)</td>
      <td>Month of the year (1 to 12)</td>
    </tr>
    <tr>
      <td>Time</td>
      <td>time</td>
      <td>Numeric (discrete)</td>
      <td>Running count of months, which captures the long-term growth of the country</td>
    </tr>
    <tr>
      <td>Temperature</td>
      <td>temp</td>
      <td>Numeric (continuous)</td>
      <td>Simulated average US temperature for the month, in degrees Fahrenheit</td>
    </tr>
    <tr>
      <td>Log Usage</td>
      <td>log_usage</td>
      <td>Numeric (continuous)</td>
      <td>Created: the natural log of usage (dependent variable)</td>
    </tr>
    <tr>
      <td>Lagged Log Usage</td>
      <td>lag12_log_usage</td>
      <td>Numeric (continuous)</td>
      <td>Created: the log of usage in the same month one year (12 months) earlier</td>
    </tr>
  </tbody>
</table>

<div class="dataset-box">
  <span class="ds-icon">📄</span>
  <div class="ds-text">
    <strong>Natural Gas Usage Dataset</strong>
    <span>276 monthly observations · US residential natural gas consumption</span>
  </div>
  <a class="ds-btn" href="https://docs.google.com/spreadsheets/d/1lsIDQetxKdYCW3g8EZlHmRTAzs7tRpLptK-yckg9GbA/edit?gid=809340226#gid=809340226" target="_blank">View Dataset →</a>
</div>

<hr>

<div class="section-block"><h2>Step-by-Step Analysis in R</h2></div>

<div class="step-list">

  <div class="step">
    <div class="step-num">1</div>
    <div class="step-content">
      <h4>Import the data</h4>
      <p>Load the monthly data into RStudio.</p>
      <!-- TODO: replace this code with the exact import code you used -->
      <pre><span class="comment"># Import data</span>
gas &lt;- <span class="fn">read.csv</span>(<span class="string">"NaturalGas.csv"</span>)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">2</div>
    <div class="step-content">
      <h4>Log-transform usage</h4>
      <p>The natural log of usage is used as the dependent variable. Modeling the log means each slope can be read as an approximate percentage change in gas usage, and it puts the large winter and small summer months on a comparable scale.</p>
      <!-- TODO: replace this code with the exact code you used -->
      <pre>gas$log_usage &lt;- <span class="fn">log</span>(gas$usage)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">3</div>
    <div class="step-content">
      <h4>Create a 12-month lag</h4>
      <p>A lagged variable is built so that each month's usage can be predicted partly from usage in the <strong>same month one year earlier</strong>. This captures the year-over-year level and the long-term growth in demand in a single predictor. The first 12 months of data have no prior-year value, so those 12 observations drop out of the model (276 months become 264).</p>
      <!-- TODO: replace this code with the exact code you used -->
      <pre>gas$lag12_log_usage &lt;- <span class="fn">c</span>(<span class="fn">rep</span>(<span class="string">NA</span>, 12), <span class="fn">head</span>(gas$log_usage, -12))</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">4</div>
    <div class="step-content">
      <h4>Fit the final model</h4>
      <p>The final model predicts log usage from three independent variables: the month, the temperature, and the lagged log usage.</p>
      <pre>model &lt;- <span class="fn">lm</span>(gas$log_usage ~ gas$month + gas$temp + gas$lag12_log_usage)
<span class="fn">summary</span>(model)</pre>
      <img src="/images/natural_gas_regression_summary.png" alt="Final regression output for the natural gas model" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>The model is statistically significant, with an F-statistic of 3850 on 3 and 260 degrees of freedom and a p-value below 2.2e-16. All three predictors are significant (month at p &lt; 0.01, temperature and lagged usage at p &lt; 0.001), and the model uses exactly three independent variables.</p>
    </div>
  </div>

</div>

<hr>

<div class="section-block"><h2>Results</h2></div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-value">Adj. R² = 0.9777</span>
    <span class="stat-label">Variance in log usage explained</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">3 variables</span>
    <span class="stat-label">Independent variables (slopes) in the model</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">p &lt; 0.001</span>
    <span class="stat-label">Model is statistically significant (F = 3850)</span>
  </div>
</div>

<div class="finding-box">
  <h4>Overall Model</h4>
  <p>The adjusted R² of 0.9777 means the model explains about 97.8% of the variation in monthly gas consumption. This exceeds the 0.9669 benchmark that the instructor achieved, and it does so with only three independent variables. A model that simply predicts the average of past usage explains none of the variation (R² = 0) by definition.</p>
</div>

<table class="var-table">
  <thead>
    <tr><th>Predictor</th><th>Slope</th><th>Interpretation</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>temp</td>
      <td>−0.0156</td>
      <td>Each 1°F increase in average monthly temperature is associated with an approximately 1.6% decrease in gas usage, holding the other variables constant. Colder months mean more heating.</td>
    </tr>
    <tr>
      <td>lag12_log_usage</td>
      <td>0.655</td>
      <td>A 1% increase in usage in the same month one year earlier is associated with an approximately 0.66% increase in usage this month, holding the other variables constant.</td>
    </tr>
    <tr>
      <td>month</td>
      <td>−0.0069</td>
      <td>After accounting for temperature and last year's usage, each later month in the calendar year is associated with an approximately 0.7% decrease in usage. This is a small adjustment compared with the other two predictors.</td>
    </tr>
  </tbody>
</table>

<div class="finding-box green">
  <h4>Why This Model Works</h4>
  <p>Temperature explains the seasonal swings, because people burn more gas to heat their homes in cold months. The 12-month lag carries each month's typical level and the long-term growth of demand. Together they let a model with only three slopes capture both the seasonal cycle and the upward trend.</p>
</div>

<hr>

<div class="section-block"><h2>Summary for a Non-Technical Manager</h2></div>

<p>This model predicts gas usage far better than a simple average of past usage. A basic average treats every month the same, but gas demand swings sharply with the weather: it is high in the cold of winter and low in the heat of summer. The model accounts for three drivers: the <strong>month</strong>, the <strong>outdoor temperature</strong>, and <strong>last year's usage in the same month</strong>, which also adjusts for long-term growth. Each of these is statistically reliable, so the relationships are not due to chance. Together they explain <strong>97.8%</strong> of the variation in gas consumption, which makes the model a much more precise and dependable tool for utility planning than a standard average.</p>

<hr>
