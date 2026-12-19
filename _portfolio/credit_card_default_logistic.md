---
title: "Predicting Credit Card Default with Logistic Regression"
permalink: /portfolio/credit_card_default_logistic/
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
  <span class="badge badge-blue">Logistic Regression</span>
  <span class="badge badge-blue">Odds Ratios</span>
  <span class="badge badge-blue">Multicollinearity (VIF)</span>
  <span class="badge badge-blue">Confusion Matrix</span>
  <span class="badge badge-blue">McFadden's Pseudo R²</span>
  <span class="badge badge-gray">10,000 customers</span>
  <span class="badge badge-gray">ISLR Default Dataset</span>
</div>

<hr>

<div class="section-block"><h2>Overview</h2></div>

<p>This project uses <strong>logistic regression</strong> to understand which customer characteristics predict whether a credit card customer will <strong>default</strong> on their debt. The predictors examined are annual income, monthly credit card balance and student status. The analysis answers five questions:</p>
<ol>
  <li>Is income truly irrelevant to default, or is its effect being masked by another predictor?</li>
  <li>How much do the odds of default change with each additional dollar of balance?</li>
  <li>What is the predicted probability of default for a student with a $1,500 balance?</li>
  <li>Why do students look riskier overall but turn out less likely to default in the model?</li>
  <li>How effective is the model from the perspective of a bank's Chief Risk Officer?</li>
</ol>

<hr>

<div class="section-block"><h2>Data</h2></div>

<p>The dataset is the <em>Default</em> dataset from the ISLR package in R. It contains <strong>10,000 credit card customers</strong>, of whom <strong>333 (3.3%)</strong> defaulted. About 29% of customers are students.</p>

<table class="var-table">
  <thead>
    <tr><th>Variable</th><th>Abbreviation</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Default</td>
      <td>default</td>
      <td>Binary (No / Yes)</td>
      <td>Whether the customer defaulted on their debt (dependent variable)</td>
    </tr>
    <tr>
      <td>Balance</td>
      <td>balance</td>
      <td>Numeric (continuous)</td>
      <td>Monthly credit card balance, in dollars</td>
    </tr>
    <tr>
      <td>Income</td>
      <td>income</td>
      <td>Numeric (continuous)</td>
      <td>Annual income, in dollars</td>
    </tr>
    <tr>
      <td>Student</td>
      <td>student</td>
      <td>Binary (No / Yes)</td>
      <td>Whether the customer is a student</td>
    </tr>
  </tbody>
</table>

<hr>

<div class="section-block"><h2>Step-by-Step Analysis in R</h2></div>

<div class="step-list">

  <div class="step">
    <div class="step-num">1</div>
    <div class="step-content">
      <h4>Load the data</h4>
      <p>Load the Default dataset from the ISLR package and check the variables.</p>
      <pre><span class="fn">install.packages</span>(<span class="string">"ISLR"</span>)
<span class="fn">library</span>(ISLR)
<span class="fn">data</span>(<span class="string">"Default"</span>)

<span class="fn">summary</span>(Default)</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">2</div>
    <div class="step-content">
      <h4>Fit the full logistic regression</h4>
      <p>Predict default from income, balance and student status. Because the outcome is binary, <code>family = binomial</code> is used.</p>
      <!-- TODO: replace this code with your exact code -->
      <pre>full_model &lt;- <span class="fn">glm</span>(default ~ income + balance + student,
                  data = Default, family = binomial)
<span class="fn">summary</span>(full_model)</pre>
      <table class="var-table">
        <thead>
          <tr><th>Predictor</th><th>Estimate</th><th>Std. Error</th><th>z value</th><th>p-value</th></tr>
        </thead>
        <tbody>
          <tr><td>(Intercept)</td><td>−10.869</td><td>0.4923</td><td>−22.08</td><td>&lt; 0.001</td></tr>
          <tr><td>income</td><td>0.0000030</td><td>0.0000082</td><td>0.37</td><td>0.712</td></tr>
          <tr><td>balance</td><td>0.005737</td><td>0.000232</td><td>24.74</td><td>&lt; 0.001</td></tr>
          <tr><td>studentYes</td><td>−0.647</td><td>0.2363</td><td>−2.74</td><td>0.006</td></tr>
        </tbody>
      </table>
      <p>Balance and student status are significant predictors of default, but income is not (p = 0.71). Since higher earners might be expected to default less often, the next step checks whether income is truly irrelevant or whether something else in the model is masking it.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">3</div>
    <div class="step-content">
      <h4>Investigate masking with the correlation matrix and VIF</h4>
      <p>The correlation matrix shows how the variables relate to each other, and the variance inflation factor (VIF) shows how much the overlap among predictors inflates the uncertainty of each coefficient. Student status is coded as 1 for students and 0 otherwise.</p>
      <!-- TODO: replace this code with your exact code -->
      <pre>Default$default_num &lt;- <span class="fn">as.numeric</span>(Default$default == <span class="string">"Yes"</span>)
Default$student_num &lt;- <span class="fn">as.numeric</span>(Default$student == <span class="string">"Yes"</span>)

<span class="fn">cor</span>(Default[, <span class="fn">c</span>(<span class="string">"default_num"</span>, <span class="string">"balance"</span>, <span class="string">"income"</span>, <span class="string">"student_num"</span>)])
<span class="fn">cor.test</span>(Default$income, Default$student_num)   <span class="comment"># p-value for one correlation</span>

<span class="fn">library</span>(car)
<span class="fn">vif</span>(full_model)</pre>
      <table class="var-table">
        <thead>
          <tr><th></th><th>default</th><th>balance</th><th>income</th><th>student</th></tr>
        </thead>
        <tbody>
          <tr><td>default</td><td>1</td><td>0.350</td><td>−0.020</td><td>0.035</td></tr>
          <tr><td>balance</td><td>0.350</td><td>1</td><td>−0.152</td><td>0.204</td></tr>
          <tr><td>income</td><td>−0.020</td><td>−0.152</td><td>1</td><td><strong>−0.754</strong></td></tr>
          <tr><td>student</td><td>0.035</td><td>0.204</td><td><strong>−0.754</strong></td><td>1</td></tr>
        </tbody>
      </table>
      <table class="var-table">
        <thead>
          <tr><th>Predictor</th><th>VIF</th></tr>
        </thead>
        <tbody>
          <tr><td>balance</td><td>1.08</td></tr>
          <tr><td>income</td><td>2.68</td></tr>
          <tr><td>student</td><td>2.76</td></tr>
        </tbody>
      </table>
      <p><strong>Correlations.</strong> The correlation coefficient <em>r</em> measures the strength and direction of a relationship, while its p-value only tests whether <em>r</em> differs from zero. The correlation between income and student status is r = −0.754 (p &lt; 0.001), a strong negative relationship: students have much lower incomes, averaging about $17,950 compared with about $40,012 for non-students. Balance is only weakly correlated with the other two predictors (0.20 with student and −0.15 with income). With 10,000 customers even tiny correlations are statistically significant, so the size of <em>r</em> is a better guide than the p-value.</p>
      <p><strong>VIF.</strong> All three VIF values are below 5, so there is no severe multicollinearity. However, income (2.68) and student (2.76) are noticeably higher than balance (1.08), which matches the strong correlation between income and student. A VIF of about 2.7 means the standard error of each of those coefficients is inflated by roughly 1.6 times compared with uncorrelated predictors, which makes it harder for either one to stand out.</p>
      <p><strong>Conclusion.</strong> Income is not truly irrelevant. Its information overlaps heavily with student status, and once student is in the model, income adds almost nothing unique (p = 0.71) while student remains significant (p = 0.006). In other words, student status is masking income's effect. This is a moderate overlap, not a severe multicollinearity problem, and balance plays no part in the masking.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">4</div>
    <div class="step-content">
      <h4>Fit the reduced model</h4>
      <p>For parsimony, income is dropped and the remaining questions use the reduced model predicting default from balance and student status.</p>
      <!-- TODO: replace this code with your exact code -->
      <pre>reduced_model &lt;- <span class="fn">glm</span>(default ~ balance + student,
                     data = Default, family = binomial)
<span class="fn">summary</span>(reduced_model)</pre>
      <table class="var-table">
        <thead>
          <tr><th>Predictor</th><th>Estimate</th><th>Std. Error</th><th>z value</th><th>p-value</th></tr>
        </thead>
        <tbody>
          <tr><td>(Intercept)</td><td>−10.7495</td><td>0.3692</td><td>−29.11</td><td>&lt; 0.001</td></tr>
          <tr><td>balance</td><td>0.005738</td><td>0.000232</td><td>24.75</td><td>&lt; 0.001</td></tr>
          <tr><td>studentYes</td><td>−0.7149</td><td>0.1475</td><td>−4.85</td><td>&lt; 0.001</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="step">
    <div class="step-num">5</div>
    <div class="step-content">
      <h4>Interpret the effect of balance</h4>
      <p>Exponentiating a logistic regression coefficient gives an odds ratio. For balance, e<sup>0.005738</sup> = 1.0058, so holding student status constant, <strong>each additional $1 of balance increases the odds of default by about 0.58%</strong>. On a more practical scale, each additional $100 of balance multiplies the odds of default by about 1.78.</p>
      <pre><span class="fn">exp</span>(<span class="fn">coef</span>(reduced_model))</pre>
    </div>
  </div>

  <div class="step">
    <div class="step-num">6</div>
    <div class="step-content">
      <h4>Predict the probability of default for a student with a $1,500 balance</h4>
      <p>The prediction is built on the log-odds scale, using the full-precision coefficients, and then converted to odds and a probability.</p>
      <pre>log-odds = −10.7495 + 0.005738(1500) − 0.7149(1) = −2.8572
odds     = e<sup>−2.8572</sup> = 0.0574
prob     = odds / (1 + odds) = 0.0574 / 1.0574 = 0.0543</pre>
      <pre><span class="fn">predict</span>(reduced_model,
        newdata = <span class="fn">data.frame</span>(balance = 1500, student = <span class="string">"Yes"</span>),
        type = <span class="string">"response"</span>)</pre>
      <p>The predicted probability of default for a student with a $1,500 balance is about <strong>5.4%</strong>. For comparison, a non-student with the same balance has a predicted probability of about 10.5%.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">7</div>
    <div class="step-content">
      <h4>Explain the student paradox</h4>
      <p>Students carry higher balances (an average of about $988 versus $772 for non-students), and higher balances raise the chance of default, so students have a higher raw default rate (4.3% versus 2.9%). In the logistic regression, however, the student coefficient is negative: holding balance constant, the odds of default for students are only about 0.49 times the odds for non-students, roughly half.</p>
      <p>The resolution is that balance <strong>confounds</strong> the raw comparison. Students look riskier overall only because they tend to carry larger balances, not because being a student makes default more likely. At the same balance, a student is less likely to default than a non-student. The data cannot explain <em>why</em>, but a plausible reason is that students often have financial support from family or financial aid to cover their debts, which keeps their default rate lower than their balances alone would suggest.</p>
    </div>
  </div>

  <div class="step">
    <div class="step-num">8</div>
    <div class="step-content">
      <h4>Evaluate the model with a confusion matrix and McFadden's pseudo R²</h4>
      <p>Customers are classified as predicted defaulters when their predicted probability is at least 0.5, and these predictions are compared with the actual outcomes.</p>
      <!-- TODO: replace this code with your exact code -->
      <pre>pred_class &lt;- <span class="fn">ifelse</span>(<span class="fn">predict</span>(reduced_model, type = <span class="string">"response"</span>) &gt;= 0.5, <span class="string">"Yes"</span>, <span class="string">"No"</span>)
<span class="fn">table</span>(Actual = Default$default, Predicted = pred_class)

null_model &lt;- <span class="fn">glm</span>(default ~ 1, data = Default, family = binomial)
1 - <span class="fn">as.numeric</span>(<span class="fn">logLik</span>(reduced_model)) / <span class="fn">as.numeric</span>(<span class="fn">logLik</span>(null_model))</pre>
      <table class="var-table">
        <thead>
          <tr><th></th><th>Predicted: No default</th><th>Predicted: Default</th><th>Total</th></tr>
        </thead>
        <tbody>
          <tr><td><strong>Actual: No default</strong></td><td>9,628</td><td>39</td><td>9,667</td></tr>
          <tr><td><strong>Actual: Default</strong></td><td>228</td><td>105</td><td>333</td></tr>
        </tbody>
      </table>
      <table class="var-table">
        <thead>
          <tr><th>Measure</th><th>Value</th><th>Meaning</th></tr>
        </thead>
        <tbody>
          <tr><td>Overall accuracy</td><td>97.33%</td><td>(9,628 + 105) / 10,000 customers classified correctly</td></tr>
          <tr><td>True positive rate (sensitivity)</td><td>31.5%</td><td>105 of the 333 customers who defaulted were caught by the model</td></tr>
          <tr><td>True negative rate (specificity)</td><td>99.6%</td><td>9,628 of the 9,667 customers who did not default were correctly identified</td></tr>
          <tr><td>McFadden's pseudo R²</td><td>0.462</td><td>Improvement in model fit over a model with no predictors</td></tr>
        </tbody>
      </table>
    </div>
  </div>

</div>

<hr>

<div class="section-block"><h2>Results</h2></div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-value">5.4%</span>
    <span class="stat-label">Predicted default probability: student, $1,500 balance</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">+0.58%</span>
    <span class="stat-label">Increase in odds of default per extra $1 of balance</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">97.3% vs 31.5%</span>
    <span class="stat-label">Overall accuracy vs. share of defaulters caught</span>
  </div>
</div>

<div class="finding-box">
  <h4>Income Is Masked by Student Status</h4>
  <p>Income looks irrelevant in the full model (p = 0.71), but it is strongly negatively correlated with student status (r = −0.754) and shares much of its information with it. VIF values of 2.68 for income and 2.76 for student show moderate overlap, not severe multicollinearity. Student status absorbs income's effect, while balance is unaffected.</p>
</div>

<div class="finding-box green">
  <h4>Effectiveness of the Model: A Message for the Chief Risk Officer</h4>
  <p>The model looks excellent on paper: 97.3% of customers are classified correctly and McFadden's pseudo R² of 0.46 is high, indicating a strong improvement over a model with no predictors. But overall accuracy is misleading here because only 3.3% of customers default. A model that simply predicted "no default" for everyone would be right 96.7% of the time. The measure that matters to a bank is the true positive rate: the model catches only <strong>31.5%</strong> of the customers who actually default, so 228 of 333 defaulters slip through undetected. The model is very good at confirming who will not default, but it would leave the bank exposed to most of its losses. One way to catch more defaulters would be to lower the probability cutoff below 0.5, at the cost of flagging more customers who would have repaid.</p>
</div>

<hr>

<div class="section-block"><h2>Summary</h2></div>

<p>Account balance is the dominant predictor of default, and each extra dollar raises the odds of default by about 0.58%. Student status also matters, but in the opposite direction from what the raw numbers suggest: students carry larger balances, yet at the same balance they are about half as likely to default (a predicted 5.4% at a $1,500 balance versus 10.5% for non-students). Income appears unimportant only because it overlaps with student status. Finally, a model with 97% accuracy is not necessarily a good one for a bank: it catches fewer than one-third of actual defaulters, so it should be used with a lower cutoff or alongside other tools before relying on it to manage credit risk.</p>

<hr>
