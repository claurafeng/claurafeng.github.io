---
title: "Predicting Home Sale Prices with Multiple Regression"
permalink: /portfolio/ames_housing_prices/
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
  <span class="badge badge-blue">Data Cleaning</span>
  <span class="badge badge-blue">Log Transformation</span>
  <span class="badge badge-blue">Dummy Variable</span>
  <span class="badge badge-blue">Semi-Partial Correlation</span>
  <span class="badge badge-blue">Residual Analysis</span>
  <span class="badge badge-gray">2,930 observations</span>
  <span class="badge badge-gray">Ames Housing Dataset</span>
</div>

<hr>
<div class="section-block"><h2>Overview</h2></div>

<p>This project builds a multiple regression model to predict a home's <strong>sale price</strong> from its physical features using the Ames Housing dataset, which records residential home sales in Ames, Iowa. Much of the work is in <strong>preparing the data</strong>: deciding which variables are suitable for regression, recoding a count into a binary variable, and transforming skewed variables so that the model's assumptions are met. The final model predicts the natural log of sale price from the <strong>number of full bathrooms</strong>, the <strong>gross living area</strong>, and <strong>whether the home has a fireplace</strong>.</p>

<p>Three questions guided the analysis:</p>
<ol>
  <li>Is the overall model statistically significant, and how much of the variation in sale price does it explain?</li>
  <li>How is each feature associated with sale price, holding the other features constant?</li>
  <li>Which feature makes the most important <em>unique</em> contribution, and does the model's residual plot show that a linear model is appropriate?</li>
</ol>

<hr>
<div class="section-block"><h2>Data</h2></div>

<p>The dataset contains <strong>2,930 home sales</strong> from Ames, Iowa. The variables used in this analysis are:</p>

<table class="var-table">
  <thead>
    <tr><th>Variable</th><th>Abbreviation</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Sale Price</td>
      <td>SalePrice</td>
      <td>Numeric (continuous)</td>
      <td>The price the home sold for, in dollars. Log-transformed to <code>ln_SalePrice</code> for the model (dependent variable)</td>
    </tr>
    <tr>
      <td>Full Bathrooms</td>
      <td>Full.Bath</td>
      <td>Numeric (discrete)</td>
      <td>Number of full bathrooms above ground</td>
    </tr>
    <tr>
      <td>Gross Living Area</td>
      <td>Gr.Liv.Area</td>
      <td>Numeric (continuous)</td>
      <td>Above-ground living area in square feet. Log-transformed to <code>ln_GrLivArea</code> for the model</td>
    </tr>
    <tr>
      <td>Has Fireplace</td>
      <td>Has_Fireplace</td>
      <td>Binary (None / At least one)</td>
      <td>Recoded from the number of fireplaces in the home</td>
    </tr>
    <tr>
      <td>Central Air</td>
      <td>Central.Air</td>
      <td>Binary (N / Y)</td>
      <td>Considered, but excluded as a near-zero variance predictor (see Step 2)</td>
    </tr>
  </tbody>
</table>

<div class="dataset-box">
  <span class="ds-icon">📄</span>
  <div class="ds-text">
    <strong>Ames Housing Dataset (.csv)</strong>
    <span>2,930 home sales · Ames, Iowa · original source on Kaggle</span>
  </div>
  <a class="ds-btn" href="https://docs.google.com/spreadsheets/d/1bAP1Dvipu9L9SDPxNXuE13pG48cIVFTG5BcN682rXaU/edit?gid=651502341#gid=651502341" target="_blank">View Dataset →</a>
</div>

<hr>
<div class="section-block"><h2>Step-by-Step Analysis in R</h2></div>

<div class="step-list">

  <div class="step">
    <div class="step-num">1</div>
    <div class="step-content">
      <h4>Import the data</h4>
      <p>Load the CSV file into RStudio. Note that R replaces the spaces in the column names with periods (for example, <code>Gr.Liv.Area</code>).</p>
      <pre><span class="comment"># Import data from CSV</span>
ames &lt;- <span class="fn">read.csv</span>(<span class="string">"Regression/RData/AmesHousing.csv"</span>)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">2</div>
    <div class="step-content">
      <h4>Check Central.Air for near-zero variance</h4>
      <p>Central.Air is stored as text, so it is converted to a factor and its frequency distribution is checked. A binary predictor with a split more extreme than 10%/90% is a near-zero variance predictor: a handful of homes can unduly influence the model, much like the fourth panel of the Anscombe quartet.</p>
      <pre><span class="comment"># Convert Central.Air to a factor</span>
ames$Central.Air &lt;- <span class="fn">factor</span>(ames$Central.Air)

<span class="comment"># Frequency distribution</span>
air_counts &lt;- <span class="fn">table</span>(ames$Central.Air)
<span class="fn">print</span>(air_counts)</pre>
      <p>196 homes do not have central air and 2,734 do, which is about a 7%/93% split. Because this is more extreme than 10%/90%, Central.Air is <strong>excluded</strong> from the regression.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">3</div>
    <div class="step-content">
      <h4>Recode Fireplaces as a binary variable</h4>
      <p>To include a binary predictor, the number of fireplaces is recoded as 0 (none) or 1 (at least one). This makes conceptual sense because of diminishing returns: the jump from 0 to 1 fireplace has a much larger effect on home value than the jump from 1 to 2, so a binary variable captures the "luxury" of having a fireplace without assuming that three fireplaces make a home three times as valuable.</p>
      <pre><span class="comment"># 1 if Fireplaces &gt; 0, else 0, stored as a labeled factor</span>
ames$Has_Fireplace &lt;- <span class="fn">factor</span>(<span class="fn">ifelse</span>(ames$Fireplaces &gt; 0, 1, 0),
                             levels = <span class="fn">c</span>(0, 1),
                             labels = <span class="fn">c</span>(<span class="string">"None"</span>, <span class="string">"At least one"</span>))</pre>
      <p>About 49% of homes have no fireplace and 51% have at least one, a balanced split.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">4</div>
    <div class="step-content">
      <h4>Check the scale variables for skewness</h4>
      <p>The three scale variables (SalePrice, Full.Bath and Gr.Liv.Area) are checked for skewness. A skewness statistic greater than 1 in magnitude is treated as significantly skewed.</p>
      <pre><span class="fn">install.packages</span>(<span class="string">"sur"</span>)
<span class="fn">library</span>(sur)

<span class="fn">skew</span>(ames$SalePrice)
<span class="fn">skew</span>(ames$Gr.Liv.Area)
<span class="fn">skew</span>(ames$Full.Bath)</pre>
      <!-- TODO: add a screenshot of your skew() output and a sentence on which variables exceeded |1| -->
    </div>
  </div>

  <div class="step">
    <div class="step-num">5</div>
    <div class="step-content">
      <h4>Transform the skewed variables</h4>
      <p>Natural log and square root transformations are created for the skewed variables to see whether the skewness can be reduced.</p>
      <pre><span class="comment"># Natural log transformations</span>
ames$ln_SalePrice &lt;- <span class="fn">log</span>(ames$SalePrice)
ames$ln_GrLivArea &lt;- <span class="fn">log</span>(ames$Gr.Liv.Area)

<span class="comment"># Square root transformations</span>
ames$sqrt_SalePrice &lt;- <span class="fn">sqrt</span>(ames$SalePrice)
ames$sqrt_GrLivArea &lt;- <span class="fn">sqrt</span>(ames$Gr.Liv.Area)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">6</div>
    <div class="step-content">
      <h4>Compare correlations to choose the transformations</h4>
      <p>Each version of the variables (original, log and square root) is correlated with the three versions of sale price, and the transformation that maximizes the correlations is selected. The log versions, <code>ln_SalePrice</code> and <code>ln_GrLivArea</code>, are used in the final model.</p>
      <pre>vars_to_correlate &lt;- <span class="fn">c</span>(<span class="string">"SalePrice"</span>, <span class="string">"ln_SalePrice"</span>, <span class="string">"sqrt_SalePrice"</span>,
                       <span class="string">"Full.Bath"</span>,
                       <span class="string">"Gr.Liv.Area"</span>, <span class="string">"ln_GrLivArea"</span>, <span class="string">"sqrt_GrLivArea"</span>)

cor_matrix &lt;- <span class="fn">cor</span>(ames[, vars_to_correlate], use = <span class="string">"complete.obs"</span>)

<span class="comment"># Correlations with the three versions of the dependent variable</span>
target_correlations &lt;- cor_matrix[, <span class="fn">c</span>(<span class="string">"SalePrice"</span>, <span class="string">"ln_SalePrice"</span>, <span class="string">"sqrt_SalePrice"</span>)]
<span class="fn">round</span>(target_correlations, 3)</pre>
      <!-- TODO: add a screenshot of the correlation table and one sentence on why the ln versions won -->
    </div>
  </div>

  <div class="step">
    <div class="step-num">7</div>
    <div class="step-content">
      <h4>Run the multiple regression</h4>
      <p>Predict the natural log of sale price from the number of full baths, the natural log of gross living area, and whether the home has a fireplace.</p>
      <pre>model &lt;- <span class="fn">lm</span>(ln_SalePrice ~ Full.Bath + ln_GrLivArea + Has_Fireplace, data = ames)
<span class="fn">summary</span>(model)</pre>
      <img src="/images/ames_regression_summary.png" alt="Multiple regression output" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>The model is statistically significant, with an F-statistic of 1366 on 3 and 2,926 degrees of freedom and a p-value below 2.2e-16. All three predictors are significant at p &lt; 0.001. Because the dependent variable is logged, the slopes are interpreted as percentage changes in sale price (see Results).</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">8</div>
    <div class="step-content">
      <h4>Find each variable's unique contribution</h4>
      <p>Semi-partial correlations show how much each predictor uniquely relates to the dependent variable after removing the overlap it shares with the other predictors. This allows the predictors to be compared fairly even though they are measured on different scales.</p>
      <pre><span class="comment"># Numeric-only version of the variables (Has_Fireplace becomes 1/2)</span>
vars_numeric &lt;- <span class="fn">data.frame</span>(
  ln_SalePrice  = ames$ln_SalePrice,
  Full.Bath     = ames$Full.Bath,
  ln_GrLivArea  = ames$ln_GrLivArea,
  Fireplace_Num = <span class="fn">as.numeric</span>(ames$Has_Fireplace)
)

<span class="fn">library</span>(ppcor)
sp_results &lt;- <span class="fn">spcor</span>(vars_numeric)
<span class="fn">round</span>(sp_results$estimate, 3)</pre>
      <img src="/images/ames_semipartial_correlations.png" alt="Semi-partial correlation matrix" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>Reading the <code>ln_SalePrice</code> row, the semi-partial correlations are 0.147 for Full.Bath, 0.342 for ln_GrLivArea and 0.203 for Has_Fireplace. Gross living area has the largest unique relationship with sale price.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">9</div>
    <div class="step-content">
      <h4>Check the residual plot</h4>
      <p>Plot the standardized residuals against the predicted values to check whether a linear model is appropriate. A good model shows a random, cloud-like scatter around zero with no curve and no funnel shape.</p>
      <pre>ames$Std_Resid &lt;- <span class="fn">rstandard</span>(model)
ames$Predicted &lt;- <span class="fn">fitted</span>(model)

<span class="fn">plot</span>(ames$Predicted, ames$Std_Resid,
     main = <span class="string">"Standardized Residuals vs. Predicted Values"</span>,
     xlab = <span class="string">"Predicted Values"</span>, ylab = <span class="string">"Standardized Residuals"</span>,
     pch = 16)
<span class="fn">abline</span>(h = 0, col = <span class="string">"gray"</span>, lty = 2)
<span class="fn">abline</span>(h = <span class="fn">c</span>(-2, 2), col = <span class="string">"red"</span>, lty = 3)</pre>
      <img src="/images/ames_std_resid_plot.png" alt="Standardized residuals vs predicted values" style="width:100%; border-radius:6px; margin-top:0.75rem;">
      <p>The points form a cloud around zero with no curve and a fairly even spread across the predicted values, which supports using a linear model. The log transformations are the likely reason the plot looks this healthy. A number of points fall beyond &plusmn;2, mostly below the line, and two are extreme (near &minus;7.4 and &minus;8.5). These homes sold for much less than the model predicts, so the next step is to inspect them, for example with Cook's distance, to see whether they are data errors or unusual sales that unduly influence the fit.</p>
    </div>
  </div>

</div>

<hr>
<div class="section-block"><h2>Results</h2></div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-value">p &lt; 0.001</span>
    <span class="stat-label">Model is statistically significant (F = 1366)</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">Adj. R² = 0.583</span>
    <span class="stat-label">Variance in log sale price explained</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">sr = 0.342</span>
    <span class="stat-label">ln_GrLivArea: largest unique contribution</span>
  </div>
</div>

<div class="finding-box">
  <h4>Overall Model</h4>
  <p>The model is statistically significant because its p-value (below 0.001) is less than 0.05. The adjusted R² of 0.583 means that 58.3% of the variance in a home's sale price is explained by its number of full baths, its gross living area and whether it has a fireplace.</p>
</div>

<table class="var-table">
  <thead>
    <tr><th>Predictor</th><th>Slope</th><th>Interpretation</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Full.Bath</td>
      <td>0.143</td>
      <td>Each additional full bath is associated with an approximately 14.3% increase in sale price, holding the other variables constant.</td>
    </tr>
    <tr>
      <td>ln_GrLivArea</td>
      <td>0.616</td>
      <td>A 1% increase in gross living area is associated with an approximately 0.62% increase in sale price (an elasticity), holding the other variables constant.</td>
    </tr>
    <tr>
      <td>Has_Fireplace</td>
      <td>0.187</td>
      <td>Homes with at least one fireplace are associated with an approximately 18.7% higher sale price than homes with none, holding the other variables constant.</td>
    </tr>
  </tbody>
</table>

<div class="finding-box green">
  <h4>Most Important Unique Contribution: Gross Living Area</h4>
  <p>Gross living area (ln_GrLivArea) makes the most important unique contribution to the model. Its semi-partial correlation with ln_SalePrice is 0.342, higher than Has_Fireplace (0.203) and Full.Bath (0.147). The semi-partial correlation removes the effect of the other predictors from the predictor only, which isolates what each variable adds on its own.</p>
</div>

<hr>
<div class="section-block"><h2>Summary</h2></div>

<p>A home's <strong>size</strong> is the strongest driver of its sale price in this model: gross living area makes the largest unique contribution, and a 1% larger home is associated with a roughly 0.62% higher price. Additional full bathrooms and the presence of a fireplace are each associated with <strong>higher</strong> sale prices as well. Together the three features explain about <strong>58%</strong> of the variance in log sale price, and the residual plot supports a linear model. The remaining ~42% of variance is due to factors not in the model, such as neighborhood, overall quality and condition, and a few unusually low-priced sales that merit further investigation.</p>

<hr>
