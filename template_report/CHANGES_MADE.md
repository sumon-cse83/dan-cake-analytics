# Changes made to the report (template edition)

This file lists every difference between your Word file *Project documents - self written.docx* and the LaTeX template edition in this folder (`thesis.tex`, compiled to `thesis.pdf`). Your sentences were copied run by run from the Word file; nothing was reworded, reordered or polished. A word-by-word comparison of the compiled PDF against the Word text confirmed that the only differences are the ones listed below (plus layout effects such as line breaks).

## 1. Template format

- University template `rac.sty` and `thesis.tex` used unchanged in design: `report` class, 12 pt, one-sided, 1.5 line spacing, template margins, CHAPTER I-VI headings, numbered sections (x.y, x.y.z, x.y.z.w), captions "Figure x.y:" / "Table x.y:", front matter in the template order (Title, Declaration, Certificate with Board of Examiners, Acknowledgements, Abstract, List of Abbreviations, List of Notations, List of Figures, List of Tables, Table of Contents), IEEE-style reference list, appendices after the references.
- Added to the preamble only what the content needs: `float` (figures/tables stay exactly where they are in your text), `array` and `longtable` (table column alignment; abbreviation list over two pages), web addresses in the body font, and a little line-stretch so no line runs into the margin.
- Table type is 11 pt (\small); the two widest tables use 10 pt (Table 5.2) and 8 pt (Table 5.3, ten columns) so that they fit the page width. Code listings are 8 pt.
- Title page: your title and subtitle, roll 253032, supervisor, December 2026 (a stray space before the comma in "Rahman , Professor" removed).
- Images: the JU logo and 19 Chapter 5 chart files were saved again without their transparency layer, so Overleaf's free plan (10-second compile limit) compiles faster. The charts were already fully opaque and the logo's transparent background became white, so every figure looks the same on the page.

## 2. Figures kept (26)

| Category | Old no. | New no. | Caption |
|---|---|---|---|
| Framework | 2.1 | 2.1 | Conceptual framework: from raw data to business decisions |
| Framework | 4.2 | 4.2 | Layered architecture of the intelligent analytics framework |
| Diagram | 4.1 | 4.1 | Use-case view of the framework: the analyst operates the pipeline, managers consume its results |
| Diagram | 4.3 | 4.3 | Sequence of calls in one run of the pipeline and the artefacts exchanged |
| Diagram | 4.4 | 4.4 | Star schema of the analytical data store |
| Diagram | 4.15 | 4.8 | Continuous deployment: one push updates both the dashboard and the website |
| Flowchart | 3.1 | 3.1 | Project lifecycle, adapted from CRISP-DM |
| Flowchart | 5.16 | 5.12 | Time-ordered protocol used by every supervised experiment in this section |
| Graph | 5.1 | 5.1 | Monthly net sales with 12-month moving average (top) and monthly units sold (bottom) |
| Graph | 5.9 | 5.6 | Company monthly units: actual values and competing forecasts over the test period |
| Graph | 5.11 | 5.8 | Net sales outlook for October 2026 – September 2027 with 80% prediction interval |
| Graph | 5.12 | 5.9 | ROC curves of all classifiers (left) and confusion matrix of the best model (right) for large-order classification |
| Graph | 5.15 | 5.11 | Daily net sales, expected level and detected anomalies |
| Chart | 5.3 | 5.2 | Seasonal index by month (top) and year × month heat map of net sales (bottom) |
| Chart | 5.4 | 5.3 | Share of net sales by category (left) and Pareto curve of products (right) |
| Chart | 5.7 | 5.4 | Spearman correlation matrix of the main numeric variables |
| Chart | 5.8 | 5.5 | Test RMSE of all forecasting models (left; best model highlighted, baselines in grey) and actual versus predicted units for the best model (right) |
| Chart | 5.10 | 5.7 | Permutation importance for the best forecasting model (left) and mean absolute SHAP values for XGBoost (right) |
| Dashboard | 4.5 | 4.5 | Dashboard page 1 – Executive overview: KPI cards and monthly sales trend |
| Dashboard | 4.9 | 4.6 | Dashboard page 5 – 12-month demand forecast with its 80% interval |
| Website screen | 4.14 | 4.7 | Project website on GitHub Pages, linking the dashboard, report and code |
| Figure | 5.14 | 5.10 | Silhouette score by number of clusters (left); products (centre) and market cells (right) projected onto the first two principal components |
| Figure | 5.17 | 5.13 | Linear regression: the learned line with one input (left); predicted versus actual units and the error distribution on the test period (right) |
| Figure | 5.18 | 5.14 | Logistic regression: the sigmoid link (left); confusion matrix and ROC curve on the test period (right) |
| Figure | 5.19 | 5.15 | Decision tree: tuning the depth on 2024 (top); the top levels of the final tree (bottom) |
| Figure | 5.25 | 5.16 | K-means: elbow and silhouette for K = 2,…,8 (left); products and cluster centres on the first two principal components (right) |

Count per category: Framework 2, Diagram 4, Flowchart 2, Graph 5, Chart 5, Dashboard 2, Website screen 1, Figure 5 (as you asked).

## 3. Tables kept (10)

| Old no. | New no. | Caption |
|---|---|---|
| 2.1 | 2.1 | Summary of key literature and its use in this project |
| 3.1 | 3.1 | Research design choices, following the layers of Saunders et al. (2019) |
| 3.2 | 3.2 | Dataset profile and data-quality validation results |
| 4.1 | 4.1 | Functional requirements and their implementation |
| 4.2 | 4.2 | Non-functional requirements and how they were verified |
| 5.1 | 5.1 | Annual performance summary, 2020–2026 |
| 5.7 | 5.2 | Monthly product-demand forecasting: test-set performance (one-step-ahead, Jan 2025–Sep 2026) |
| 5.11 | 5.3 | Large-order classification (≥10 units): test-set performance, 2025–2026 |
| 5.12 | 5.4 | Product portfolio segments (K-Means, k=5) |
| 5.23 | 5.5 | Decisions on the research hypotheses |

## 4. Figures and tables removed

Figures removed (17): 4.6 Dashboard page 2 – Trends and seasonality; 4.7 Dashboard page 3 – Products and Pareto/ABC analysis; 4.8 Dashboard page 4 – Markets: region × channel heat maps; 4.10 Dashboard page 6 – Model errors against the baselines; 4.11 Dashboard page 7 – Anomaly monitor; 4.12 Dashboard page 8 – Generated insights and recommendations; 4.13 Dashboard page 9 – Data quality and method; 4.16 Public GitHub repository holding the code, the dashboard data, the website and the report; 5.2 Decomposition of growth (left) and price versus volume indices (right); 5.5 Net sales (left) and mean units per order (right) by region and channel; 5.6 Distributions of units per order, order value (log scale) and discount; 5.13 Drivers of large orders: XGBoost gain aggregated by original variable; 5.20 Random forest: validation error (2024) against the number of trees; 5.21 Gradient boosting: validation error (2024) against the number of trees for three learning rates; 5.22 XGBoost: ROC-AUC on the training and validation years as trees are added, with the early-stopping point; 5.23 Support vector machine: validation ROC-AUC (2024) for combinations of C and γ; 5.24 k-nearest neighbours: ROC-AUC on the learned data and on 2024 for different k.

Tables removed (31): 1.1 Organisation of the report; 2.2 Textbooks consulted and their use in the project; 3.3 Features of the demand-forecasting model (24 in total); 3.4 Hypotheses, statistical tests and decision rules; 3.5 Threats to validity and how they were mitigated; 4.3 Modules of the framework (package src/dancake); 4.4 Pages of the interactive dashboard; 4.5 Public addresses of the deployed system; 4.6 Automated unit tests and the requirement each one protects; 5.2 Decomposition of annual sales growth into volume and price effects; 5.3 Revenue and growth by product category; 5.4 Top ten products by net sales (Pareto/ABC analysis); 5.5 Performance by region, channel and customer type; 5.6 Statistical tests of the main exploratory hypotheses; 5.8 Recursive 21-month forecast from December 2024 (no actual data used after training); 5.9 Company-level monthly units forecast, test period Jan 2025–Sep 2026; 5.10 Twelve-month forward forecast, October 2026 – September 2027; 5.13 Market segments of region × channel × customer-type cells (K-Means, k=4); 5.14 Comparison of clustering algorithms at the selected number of clusters; 5.15 Ten most unusual trading days (seasonally adjusted); 5.16 Detection of 1,000 injected transaction errors in 500,000 orders; 5.17 Summary of the selected model for each analytical problem; 5.18 Algorithm experiments and what each one demonstrates; 5.19 Problem A, monthly units per product: test results 2025–2026 of the algorithm lessons (sorted by MAE; best in bold); 5.20 Problem B, large order (≥ 10 units): test results 2025–2026 of the algorithm lessons (sorted by ROC-AUC; best in bold); 5.21 Practical profile of the nine algorithms, based on the experiments; 5.22 Evaluation of the framework against the criteria in the proposal; 5.24 Findings of this study compared with the literature; 6.1 Achievement of the research objectives; A.1 Data dictionary of the transaction dataset; B.1 Hyper-parameters selected by randomised search with expanding-window validation (demand forecasting).

Appendix A (Data dictionary) and Appendix B (Tuned hyper-parameters) consisted only of these removed tables, so they were removed; your Appendix C and D are now Appendix A and B.

## 5. Spelling corrections

Only misspelt words, missing letters and stray spaces/characters.

| Where | Your text | Now |
|---|---|---|
| Section 1.1 | bere.dy | be ready |
| Section 1.3 | managment | management |
| Section 2.2 | interative | iterative |
| Section 2.11 | compareTo | compared to |
| Section 3.5 | all of the the “hand-on” practice | all of the “hands-on” practice |
| Section 3.7 | Kruskal–Walli’s test | Kruskal–Wallis test |
| Section 3.7 | Kruskal–Walli’s statistic | Kruskal–Wallis statistic |
| Section 4.1 | (Somerville 2016) | (Sommerville 2016) |
| Section 4.5.2 | via? page=forecast | via ?page=forecast |
| Section 4.5.3 | February through very | February trough very |
| Section 5.1.2 | Kruskal–Walli’s test | Kruskal–Wallis test |
| Section 5.2.2 | accurately.\ | accurately. |
| Section 5.3.6 | (Friedman, 2001).the model | (Friedman, 2001). the model |
| Section 5.4 | region- channel-customer | region-channel-customer |
| Section 5.4 | field- sales | field-sales |
| Section 5.4 | high- growth | high-growth |
| Section B.4 | in the. gitignore file | in the .gitignore file |
| Title page | Rahman , Professor | Rahman, Professor |
| Acknowledgements | Jahangirna- gar | Jahangirnagar |

## 6. Mathematical symbols restored

Subscripts, superscripts and symbols that were lost in the Word text (for example R2 written for R²). The ten displayed equations were pictures in Word; they are now typeset with the same content.

| Where | Your text | Now |
|---|---|---|
| Section 1.6 | H0 denotes | H_0 denotes |
| Section 1.6 | (Ha) | (H_a) |
| Section 2.5.4 | (RMSE), R2, the mean | (RMSE), R², the mean |
| Section 3.5.4 | threshold Q3-p for | threshold Q_3⁽ᵖ⁾ for |
| Section 3.6.3 | ∑((yi – ŷi) / yi) | ∑((y_i – ŷ_i) / y_i) |
| Section 3.6.3 | product-months yi (actual | product-months y_i (actual |
| Section 3.6.3 | and ŷi (predicted | and ŷ_i (predicted |
| Section 3.7 | the chi2 test | the χ² test |
| Section 3.7 | (ε2, ρ2, Cram | (ε², ρ², Cram |
| Section 3.7 | denoted by ε2. | denoted by ε². |
| Section 3.7 | Rj is the sum | R_j is the sum |
| Section 3.7 | with nj cases | with n_j cases |
| Section 3.7 | χ2 is the Pearson X2-statistic | χ² is the Pearson X²-statistic |
| Section 5.1.1.1 | (1 + gsales) = (1 + gvolume)(1 + gprice) | (1 + g_sales) = (1 + g_volume)(1 + g_price) |
| Section 5.1.1.2 | effects αp are | effects α_p are |
| Section 5.1.1.2 | effects αy are | effects α_y are |
| Section 5.1.1.2 | effects αm are | effects α_m are |
| Section 5.1.6 | (ε2 = 0.087) | (ε² = 0.087) |
| Section 5.1.6 | (ε2 = 0.055) | (ε² = 0.055) |
| Section 5.2.1.2 | R2 = 0.744 | R² = 0.744 |
| Section 5.2.1.3 | (R2 = 0.736) | (R² = 0.736) |
| Section 5.3.2 | ŷ = β0 + β1x1 + … + βpxp | ŷ = β_0 + β_1 x_1 + … + β_p x_p |
| Section 5.3.2 | β0, …, βp | β_0, …, β_p |
| Section 5.3.2 | unitŝ = 253.4 + 0.663 × unitst−1 | unitŝ = 253.4 + 0.663 × units_(t−1) |
| Section 5.3.2 | an R2 value | an R² value |
| Section 5.3.3 | z = β0 + β⊤x | z = β_0 + β^⊤ x |
| Section 5.3.3 | e.g. xj, | e.g. x_j, |
| Section 5.3.3 | eβj | e^(β_j) |
| Section 5.3.3 | increase in xj. | increase in x_j. |
| Section 5.3.4 | shares pk is | shares p_k is |
| Section 5.3.4 | G = 1−∑kpk2 | G = 1 - ∑_k p_k² |
| Section 5.3.5 | is σ2, | is σ², |
| Section 5.3.5 | (R2 = 0.696) | (R² = 0.696) |
| Section 5.3.5 | an R2 of 0.670 | an R² of 0.670 |
| Section 5.3.6 | constant, F0, is | constant, F_0, is |
| Section 5.3.6 | tree hm is | tree h_m is |
| Section 5.3.8 | ‖x−x′‖2 | ‖x−x′‖² |
| Section 5.3.8 | R2 of 0.698 | R² of 0.698 |
| Section 5.3.9 | Nk(x) | N_k(x) |
| Section 5.3.10 | center μj | center μ_j |
| Abstract | grown by 16.6 | grown by 16.6% |

## 7. Numbers corrected

| Where | Your text | Now |
|---|---|---|
| Section 1.10 | 4 appendices (Table 1.1) | 2 appendices |
| Section 3.5.6 | 52 products * 52 months | 52 products * 81 months |
| Section 4.4 | 220 regions * 2 channels * 5 customer types | 11 regions * 4 channels * 5 customer types |

## 8. References to removed figures/tables deleted

Only the pointer to a removed item was deleted (a bracket, or a sentence that only pointed to it). The rest of each sentence is unchanged.

| Where | Your text | Now |
|---|---|---|
| Section 2.13 | Table 2.2 lists the 44 textbooks from different areas of application that have been consulted for this work, and how they have been used for each part of the work.  | *(deleted)* |
| Section 3.5.6 |  (see Table 3.3) | *(deleted)* |
| Section 3.7 |  For a more detailed view on the hypotheses of Section 1.6 and the corresponding test statistics see Table 3.4. | *(deleted)* |
| Section 3.10 |  In this study, these main threats and their work-around are listed in Table 3.5. | *(deleted)* |
| Section 4.3 |  (see Table 4.3) | *(deleted)* |
| Section 4.5.2 |  The different pages of the dashboard are listed in Table 4.4. | *(deleted)* |
| Section 4.5.2 |  All the figures of the different pages of the dashboard under review here are shown in Figures 4.5, 4.6, 4.7, 4.8, 4.9, 4.10, 4.11, 4.12 and 4.13. | *(deleted)* |
| Section 4.5.3 |  (Figure 4.6) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.7) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.8) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.10) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.11) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.12) | *(deleted)* |
| Section 4.5.3 |  (Figure 4.13) | *(deleted)* |
| Section 4.6.1 |  (cf. Table 4.5) | *(deleted)* |
| Section 4.7 |  (see Table 4.6) | *(deleted)* |
| Section 5.1.1.1 |  This has been depicted in detail in Table 5.2 and in the graph Figure 5.2. | *(deleted)* |
| Section 5.1.3 | According to Table 5.3 and Figure 5.4, | According to Figure 5.3, |
| Section 5.1.3 |  (Table 5.4) | *(deleted)* |
| Section 5.1.4 |  (Table 5.5) | *(deleted)* |
| Section 5.1.4 |  (Figure 5.5) | *(deleted)* |
| Section 5.1.5 |  (Figure 5.6) | *(deleted)* |
| Section 5.1.6 | Table 5.6 presents the results of the hypotheses tests for the effect sizes.  | *(deleted)* |
| Section 5.2.1.1 | , which are presented in Appendix B | *(deleted)* |
| Section 5.2.1.3 |  in the following table | *(deleted)* |
| Section 5.2.1.3 |  Results are presented in Table 5.8. | *(deleted)* |
| Section 5.2.1.4 | (Table 5.9 and Figure 5.9) | (Figure 5.6) |
| Section 5.2.1.6 | in Table 5.10 and in Figure 5.11 | in Figure 5.8 |
| Section 5.2.2 |  in Figure 5.13 | *(deleted)* |
| Section 5.2.3.1 | in Fig. 5.14 and Table 5.14. | in Fig. 5.10. |
| Section 5.2.3.2 |  (Table 5.13) | *(deleted)* |
| Section 5.2.4.1 | (Figure 5.15 and Table 5.15) | (Figure 5.11) |
| Section 5.2.4.2 |  (Table 5.16) | *(deleted)* |
| Section 5.3.6 |  (see Figure 5.21 above) | *(deleted)* |
| Section 5.3.7 |  (see Figure 5.22) | *(deleted)* |
| Section 5.3.8 |  (see Figure 5.23) | *(deleted)* |
| Section 5.3.9 |  in Fig. 5.24 | *(deleted)* |
| Section 5.5 |  These are summarized in Table 5.22. | *(deleted)* |
| Section 5.7 |  in the space of Table 4.5 | *(deleted)* |
| Section 5.8 | Table 5.24 summarizes our research findings and corresponding literature in Chapter 2.  | *(deleted)* |

## 9. Renumbering

Figures, tables, the heading "2.14 Core textbooks" (now 2.13, because there is no section 2.13 in your text), Appendix C/D (now A/B with sections B.1-B.5) and every cross-reference to them were renumbered:

- Figures: 4.9 → 4.6, 4.14 → 4.7, 4.15 → 4.8, 5.3 → 5.2, 5.4 → 5.3, 5.7 → 5.4, 5.8 → 5.5, 5.9 → 5.6, 5.10 → 5.7, 5.11 → 5.8, 5.12 → 5.9, 5.14 → 5.10, 5.15 → 5.11, 5.16 → 5.12, 5.17 → 5.13, 5.18 → 5.14, 5.19 → 5.15, 5.25 → 5.16.
- Tables: 5.7 → 5.2, 5.11 → 5.3, 5.12 → 5.4, 5.23 → 5.5.
- Heading 2.14 → 2.13; Appendix C → A; Appendix D → B (D.1-D.5 → B.1-B.5).
- In the text, "Figure 4.9", "Table 5.7", "Appendix C" and so on were changed to the new numbers in 53 places (captions included).

## 10. Other paragraphs removed

- Section 5.2.1.5: "5.2.1.5  What drives the forecasts?" (duplicate heading '5.2.1.5 What drives the forecasts?' (kept once))
- Section 5.2.5: "The hyper-parameter search of the expanding-window is listed in the Appendix B." (sentence only pointed to the removed Appendix B)
- Section 5.3.11: "Tables 5.19 and 5.20 bring the supervised experiments together." (sentence only pointed to the removed Tables 5.19 and 5.20)
- Section 6.2: "Table 6.1 maps each objective of Chapter 1 to the work that fulfilled it and to the evidence in this report." (sentence only pointed to the removed Table 6.1)
- Section 5.1.3: the heading text "5.1.4 Regions, channels and customers" also sat in the same paragraph as the picture of Figure 5.3 (old 5.4); the heading is kept once, directly after the figure.
- Your List of Figures, List of Tables and Table of Contents are generated again by LaTeX with the new numbers.

## 11. Added (as you asked)

- List of Notations: 15 symbols used in the report.
- Figure 2.1 had no caption under the picture; its caption was taken from your own List of Figures.
- References: shortened to 23 core books (author and book name only):
  - Charu C. Aggarwal. Outlier Analysis
  - George E. P. Box, Gwilym M. Jenkins, Gregory C. Reinsel, and Greta M. Ljung. Time Series Analysis: Forecasting and Control
  - Leo Breiman, Jerome H. Friedman, Richard A. Olshen, and Charles J. Stone. Classification and Regression Trees
  - Thomas H. Davenport and Jeanne G. Harris. Competing on Analytics: The New Science of Winning
  - Stephen Few. Information Dashboard Design: Displaying Data for At-a-Glance Monitoring
  - Salvador García, Julián Luengo, and Francisco Herrera. Data Preprocessing in Data Mining
  - Jiawei Han, Micheline Kamber, and Jian Pei. Data Mining: Concepts and Techniques
  - Trevor Hastie, Robert Tibshirani, and Jerome Friedman. The Elements of Statistical Learning: Data Mining, Inference, and Prediction
  - David W. Hosmer, Stanley Lemeshow, and Rodney X. Sturdivant. Applied Logistic Regression
  - Rob J. Hyndman and George Athanasopoulos. Forecasting: Principles and Practice
  - Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. An Introduction to Statistical Learning with Applications in R
  - Leonard Kaufman and Peter J. Rousseeuw. Finding Groups in Data: An Introduction to Cluster Analysis
  - John D. Kelleher, Brian Mac Namee, and Aoife D’Arcy. Fundamentals of Machine Learning for Predictive Data Analytics: Algorithms, Worked Examples, and Case Studies
  - Ralph Kimball and Margy Ross. The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling
  - Max Kuhn and Kjell Johnson. Applied Predictive Modeling
  - Wes McKinney. Python for Data Analysis: Data Wrangling with pandas, NumPy, and Jupyter
  - Christoph Molnar. Interpretable Machine Learning: A Guide for Making Black Box Models Explainable
  - Douglas C. Montgomery, Elizabeth A. Peck, and G. Geoffrey Vining. Introduction to Linear Regression Analysis
  - Foster Provost and Tom Fawcett. Data Science for Business: What You Need to Know about Data Mining and Data-Analytic Thinking
  - Mark Saunders, Philip Lewis, and Adrian Thornhill. Research Methods for Business Students
  - Bernhard Schölkopf and Alexander J. Smola. Learning with Kernels: Support Vector Machines, Regularization, Optimization, and Beyond
  - Ian Sommerville. Software Engineering
  - Jeffrey M. Wooldridge. Introductory Econometrics: A Modern Approach

## 12. Left exactly as written - please check these yourself

These look like slips, but fixing them would change your wording, so they were not touched:

- **Abstract**: The abstract stops in mid-sentence: "Our findings show that while Net sales have grown by 16.6" (only the % sign was added).
- **Section 2.5.2**: Unusual author names in citations: "Montgomery, Peck, & Vailleux, 2021", "Kelleher, Mac Namee, & D Keynes (2020)", "Raschka, Vitus, & Roggow (2022)".
- **Section 2.12**: "as opposed to a non repeatable analysis" - usually written "non-repeatable".
- **Section 3.2**: Table 3.1, row "Approach to theory": "Analysis of existing theory Data Service transactions included in seminal work (List topline per Layer) lends itself ..." reads as garbled.
- **Section 3.2**: "http://keelpa.blue/keelpa/" and "http://keelpa.blue/keelpa/dashboard.html" are not the project's addresses (Appendix B gives the GitHub and Streamlit addresses).
- **Section 3.4.1**: "The above Table 3.2" - the table comes after this sentence.
- **Section 3.7**: Cramér's V is named as an effect size, but its formula is not given.
- **Section 3.9**: Unusual citations: "Plotly (constitution, 2015)", "SQLite ( rowNum, 2009)", "LaTeX (Linux, 2004)", "(Adams, 1979)", "Seabold and Perktomian, 2010", "Walt et al., 2011".
- **Section 5.2.1.6**: "followed by WII and (after some fluctuation) Cake" - "WII" looks like a typing slip.
- **Section 5.3.2**: "(for the 25 test cases in total)" - please confirm the number.
- **Section 5.3.5**: "(Besimar, 2001)" - unusual author name (random forests are Breiman, 2001).
- **Section 5.3.6**: "(Friedman, 2001). the model in the end," - the sentence after the equation starts in lower case and seems incomplete (only the missing space after the full stop was added).
- **Section 5.7**: The answer to RQ1 has no "RQ1:" label, while RQ2-RQ7 have one.
- **Section 5.7**: "an interactive dashboard (created with Tableau Online ...)" - the dashboard is built with Streamlit everywhere else in the report.

Totals: 19 spelling, 41 math-symbol, 3 number corrections; 40 deletions of pointers to removed items; 53 renumbered references.

## 13. IEEE citation style (your instruction of 11 December 2026)

Your sentences, their order and the layout were kept. Only the changes below were made. Section 11's short list of 23 books is replaced by the full IEEE reference list described in 13.2.

### 13.1 Citations in the text

- Every author-year citation (165 places in Chapters 1-6) is now an IEEE reference number in square brackets. Writer names, book names and years no longer appear in any paragraph. Examples:
  - "(Davenport and Harris, 2007; Provost and Fawcett, 2013)" → "[2], [3]"
  - "As Hyndman and Athanasopoulos (2021) pointed out that" → "As [1] pointed out that"
  - Table 2.1, column Source: "Shearer (2000)" → "[12]"
- Page and chapter numbers stay inside the bracket: [7, Ch. 9], [1, Ch. 11], [32, Ch. 5], [25, Ch. 3], [66, p. 238]. "Section 10" is written the IEEE way: [41, Sec. 10].
- A source cited again keeps its first number (for example Streamlit is [74] both times in Section 3.9).
- Names that are part of a method's name were kept, because they name a method and are not citations: Holt-Winters, "the method of Ward", Davies-Bouldin index, Kruskal-Wallis, Cramér's V, Lloyd's algorithm, Bayes error rate.

Two sentences needed a small change because the writer's name was the subject or a possessive:

| Where | Your text | Now |
|---|---|---|
| Section 2.11 | Sculley and colleagues (Sculley et al., 2015) state that | [8] state that |
| Section 4.7 | follows Sommerville's (2016) recommendations | follows the recommendations of [52] |

### 13.2 Reference list

- Style: IEEE (style file IEEEtran), numbered [1]-[80] in the order in which the sources are first cited.
- Why 80 entries instead of 23: in IEEE style every number in the text must point to a full entry in the list, and the list holds only sources that are cited in the text. Your text cites 80 different sources, so the short list of 23 books was replaced by 80 entries with full details (authors, title, edition, city, publisher, year; for articles: journal, volume, issue, pages).
- 69 entries come from the reference list in your Word file, with the same details. Kotler and Keller, *Marketing Management* (2016), is in your Word list but is not cited in the text, so IEEE style leaves it out.
- 11 sources are cited in your text but had no entry in your Word list, so entries were added: Holt (1957) [22], NumPy [68], SciPy [69], statsmodels [70], Matplotlib [71], Plotly [72], SQLite [73], Streamlit [74], GitHub [75], LaTeX [76], Adams (1979) [77].
- Journal names use the IEEE abbreviations (for example *Int. J. Forecasting*, *Mach. Learn.*, *IEEE Trans. Inf. Theory*). Works with more than six authors show the first author and "et al."
- The citation in the caption of Table 3.1 does not make Saunders number [1]: the package `notoccite` keeps the List of Tables out of the numbering, so Saunders is [62], where Section 3.2 first cites it.
- `\nocite{*}` was switched off, because IEEE lists only cited sources (all 80 entries are cited).

The unusual citations listed in section 12 now point to these entries (please confirm):

| Where | Your text | Number and entry |
|---|---|---|
| Section 2.5.2 | Montgomery, Peck, & Vailleux, 2021 | [25] Montgomery, Peck and Vining, *Introduction to Linear Regression Analysis*, 2021 |
| Section 2.5.2 | Kelleher, Mac Namee, & D Keynes (2020) | [35] Kelleher, Mac Namee and D'Arcy, 2020 |
| Section 2.5.2 | Raschka, Vitus, & Roggow (2022) | [37] Raschka, Liu and Mirjalili, 2022 |
| Section 3.9 | NumPy (Walt et al., 2011) | [68] S. van der Walt, S. C. Colbert and G. Varoquaux, 2011 |
| Section 3.9 | statsmodels (Seabold and Perktomian, 2010) | [70] S. Seabold and J. Perktold, 2010 |
| Section 3.9 | Plotly (constitution, 2015) | [72] Plotly Technologies Inc., "Collaborative data science", 2015 |
| Section 3.9 | SQLite ( rowNum, 2009) | [73] D. R. Hipp, "SQLite", 2009 |
| Section 3.9 | LaTeX (Linux, 2004) | [76] F. Mittelbach et al., *The LaTeX Companion*, 2nd ed., 2004 |
| Section 5.3.5 | (Besimar, 2001) | [45] L. Breiman, "Random forests", 2001 |

### 13.3 Chapter 1: Research questions and Objectives

- "1.4 Aim and objectives": "Aim and" and the aim sentence were deleted; the section is now "Objectives".
- The research questions now come first: 1.4 Research questions, 1.5 Objectives (1.6 onwards unchanged).
- Objectives merged as you asked. Every sentence is unchanged; the sentences are only placed together:
  - O1 = old O1 + O2
  - O2 = old O3
  - O3 = old O4
  - O4 = old O5 + O6 + O7
- Chapter 1 introduction: "outlines the aim of the study and the objectives to be achieved" → "outlines the objectives to be achieved" (the aim was deleted).
- Objective numbers in other chapters: Section 4.1 "(O1--O7)" → "(O1--O4)"; Section 6.1 "(O1 and O2)" → "(O1)", "(O3)" → "(O2)", "(O4)" → "(O3)" (twice), "(O5)", "(O6)" and "(O7)" → "(O4)".

### 13.4 (IQR) and roman numbering

- Section 2.3: "the inter-quartile range (IQR) and the median absolute deviation" → "the inter-quartile range and the median absolute deviation". This was the only "(IQR)" in a paragraph. "IQR" in formulas, in "the IQR method" and in the List of Abbreviations is unchanged.
- Numbered lists now use roman numerals (i), (ii), (iii) ...: Sections 3.3, 3.5.2, 4.5.1, 5.1.7, 5.3.12, 5.4 and Appendix B.4 (39 items).
- Numbers inside sentences too: "(1) ... (2) ..." → "(i) ... (ii) ..." in Sections 2.11, 2.13, 5.3.2 and 5.7.
- Labels such as RQ1-RQ7, H1-H7, O1-O4 and the section numbers were kept: they are names, not list numbers.

### 13.5 Chapter 6

- Title: "Conclusion, Recommendations and Future Work" → "Conclusion and Future Work".
- Section 6.3 "Recommendations for management" (6 paragraphs) deleted. Sections 6.4-6.8 are now 6.3-6.7.
- Chapter introduction: " and maps out the findings to present management-oriented recommendations" deleted (it described the deleted section).
- Section 3.11: "(Section 6.5)" → "(Section 6.4)", because Limitations is now Section 6.4.

### 13.6 Numbering check, top to bottom

Chapters I-VI, all section numbers, figure and table numbers, the cross-references in the text ("Section 5.7", "Section 1.6", "Table 5.5" ...) and the reference numbers [1]-[80] were checked in the rebuilt PDF (105 pages; the reference list now takes 7 pages).

### 13.7 Please check these yourself

- Section 6.1: "seven objective key steps", "seven steps" and "7 steps" were left as written. If "seven" meant the seven old objectives, it should now be "four".
- Chapter 6 introduction now reads "...summarizes the research work presented in the thesis, recapitulates all the objectives of the study." (the deleted part began with "and").
- Section 2.3: "[19] in his comprehensive review": "his" refers to the writer.
- The entries added for SQLite [73] and LaTeX [76] (your text: "rowNum, 2009" and "Linux, 2004"): please confirm these are the works you meant.

Totals for this round: 165 citations numbered; 80 references; 39 list items and 11 in-sentence numbers changed to roman numerals; 1 "(IQR)" removed; deleted: the aim sentence, Section 6.3 Recommendations for management and the two places that pointed to them; 9 objective and section numbers corrected.

## 14. Chapter 6: four sections deleted (your second instruction of 11 December 2026)

- Deleted as you asked: 6.2 Achievement of the objectives, 6.3 Contributions of the study, 6.4 Limitations, 6.5 Reflection on the methodology.
- Chapter 6 now has: 6.1 Summary of the study, 6.2 Future work (was 6.6), 6.3 Concluding remarks (was 6.7).
- Two places pointed to the deleted sections. Only the pointer was deleted:

| Where | Your text | Now |
|---|---|---|
| Chapter 6 introduction | It concludes the main contributions of the work, highlights some limitations, and outlines the methodology employed in the research and possible ways to extend it in the future. | It outlines possible ways to extend it in the future. |
| Section 3.11 | reported transparently (Section 6.4). | reported transparently. |

- Reference list unchanged: the two citations in the deleted Contributions section ([8] and [6]) are also cited earlier in the report, so all 80 references keep their numbers.
- The PDF now has 104 pages.

Please check yourself: Section 3.11 still says "All model limitations and uncertainties are reported transparently.", but the report no longer has a Limitations section.

## 15. Fresh copy in PDF and Word (12 December 2026)

Your teacher's plagiarism checker said the PDF was "virus affected". No text was changed for this.

- **Check of the PDF:** it contains none of the things PDF viruses use (no JavaScript, no automatic actions, no attached files, no forms, no links); nothing was added to the file after LaTeX made it, and the website copy is the same file.
- **VirusTotal scan (12 December 2026):** both fresh files were uploaded to VirusTotal; no antivirus engine flagged either file. Anyone can open the reports:
  - PDF: 0 of 63 engines flagged it (10 more cannot read PDF files): https://www.virustotal.com/gui/file/2921fdb94e19c896605085b20674eb2c5378c44f203414735b8533b7432625a1
  - Word: 0 of 65 engines flagged it (8 more cannot read Word files): https://www.virustotal.com/gui/file/a47baa0716332f51cb1acbf3d1490b609ffa16fa9312e010a8f3398375037719
  - Screenshots: `fresh_copy/VirusTotal_result_PDF.png` and `fresh_copy/VirusTotal_result_Word.png`. The long codes are the files' SHA-256 fingerprints: if a file changes, it gets a new code and needs a new scan.
- **Fresh PDF:** built again from clean sources (104 pages; same text and same look on every page), then saved with a simpler file structure (a classic cross-reference table instead of compressed object streams) and with the title, author and subject filled in.
- **Word file:** made from the same LaTeX sources by `tools/thesis_to_word.py` and `tools/thesis_word_finish.ps1` (Microsoft Word does the final step). Same wording, numbering, citations and references; equations are pictures. No macros, no embedded objects, no links to outside files.
- **Files:** `fresh_copy/Md_Jahangir_Alam_253032_Final_Project_Report.pdf` and `fresh_copy/Md_Jahangir_Alam_253032_Final_Project_Report.docx`.

## 16. Report shortened to 64 pages, with appendices and 30 references (your instructions of 20 December 2026)

Your instructions: do not change any word or sentence, do not change the pattern, keep the report within 65 pages, delete less important sentences, figures, tables and pages, check the numbering from beginning to end, use roman numerals under the sub-titles, update the Overleaf project in the university template, keep the references to 1 or 2 pages (about 30 important references), and include the appendices at the end. Earlier the same day you gave the first seven points with a 50-page limit (49-page version) and then with a 65-page limit (64-page version without appendices and with 45 references). This section describes the new 64-page version, which replaces both.

- **Only deletions.** Every sentence that is still in the report is exactly as you wrote it, in the same order. Nothing was re-worded or added. Besides deletions, the only characters changed are numbers that pointed to renumbered parts (16.6) and the two label marks in 16.7. Six citations of removed works were deleted from sentences that stay (16.8).
- **Pages: 104 → 64** (Overleaf, pdfTeX: 64 pages, no errors).

| Part | Before | Now |
|---|---|---|
| Front pages (title to Table of Contents) | 15 (i–xv) | 12 (i–xii) |
| Chapter I Introduction | 6 | 4 (pages 1–4) |
| Chapter II Literature Review | 9 | 5 (pages 5–9) |
| Chapter III Research Methodology | 11 | 7 (pages 10–16) |
| Chapter IV System Design and Implementation | 13 | 8 (pages 17–24) |
| Chapter V Results, Evaluation and Discussion | 34 | 19 (pages 25–43) |
| Chapter VI Conclusion and Future Work | 3 | 2 (pages 44–45) |
| References | 7 (80 works) | 2 (pages 46–47, 30 works) |
| Appendices (title page, A and B) | 6 | 5 (pages 48–52) |
| **Total** | **104** | **64** |

### 16.0 What is different from the 64-page version

- **Appendices (your point 9):** included again at the end, after the References: the APPENDICES title page, Appendix A Example SQL Queries and Appendix B Reproducing and Deploying the Project. Three things in them pointed to parts that are no longer in the report, so they were deleted: “of Figure 4.4” (the star-schema figure is deleted), the section “Running the algorithm study” (the nine-algorithm study, old Section 5.3, is deleted) and “(Figure 4.8)” (the deployment figure is deleted).
- **Kept again because the appendices are back:** section 1.8 Structure of the report; the last sentence of the Chapter I introduction (“Finally, the chapter provides an outline for the six chapters of the report.”); and the paragraph in 4.4 Dimensional data store that points to Appendix A (“As a star schema, the data can also be queried directly in SQL. Appendix A contains …”).
- **References (your point 8):** 45 → 30 works on 2 pages (16.8).
- **Deleted in addition**, to make room for the appendices: section Validity and reliability (old 3.10), and the sentences marked “new” in 16.4. The figures and tables are the same as in the 64-page version.

### 16.1 Sections deleted

Each line was deleted with everything in it (text, figures, tables, sub-sections). Old numbers as in the 104-page report.

| Chapter | Old number | Title |
|---|---|---|
| I | 1.2 | Motivation |
| I | 1.7 | Significance of the study |
| II | 2.11 | Engineering and evaluating analytical systems |
| II | 2.13 | Core textbooks |
| III | 3.5.1 | Data type conversion and validation |
| III | 3.5.3 | Duplicate removal |
| III | 3.5.5 | Normalization and encoding |
| III | 3.8 | Two complementary modelling studies |
| III | 3.9 | Tools and environment |
| III | 3.10 | Validity and reliability |
| V | 5.1.5 | Distributions and relationships |
| V | 5.1.7 | Summary of exploratory findings |
| V | 5.2.1.3 | Recursive multi-step results |
| V | 5.2.1.5 | What drives the forecasts? |
| V | 5.2.5 | Summary of model evaluation |
| V | 5.3 | Algorithm-level study of nine machine-learning methods (with its 15 sub-sections) |
| Appendix B | B.3 | Running the algorithm study (how to run the nine-algorithm study, which is deleted) |

### 16.2 Figures

Deleted (14):

| Old Figure | Caption |
|---|---|
| Figure 4.1 | Use-case view of the framework: the analyst operates the pipeline, managers consume its results |
| Figure 4.3 | Sequence of calls in one run of the pipeline and the artefacts exchanged |
| Figure 4.4 | Star schema of the analytical data store |
| Figure 4.6 | Dashboard page 5 – 12-month demand forecast with its 80% interval |
| Figure 4.7 | Project website on GitHub Pages, linking the dashboard, report and code |
| Figure 4.8 | Continuous deployment: one push updates both the dashboard and the website |
| Figure 5.4 | Spearman correlation matrix of the main numeric variables |
| Figure 5.6 | Company monthly units: actual values and competing forecasts over the test period |
| Figure 5.7 | Permutation importance for the best forecasting model (left) and mean absolute SHAP values for XGBoost (right) |
| Figure 5.12 | Time-ordered protocol used by every supervised experiment in this section |
| Figure 5.13 | Linear regression: the learned line with one input (left); predicted versus actual units and the error distribution on the test period (right) |
| Figure 5.14 | Logistic regression: the sigmoid link (left); confusion matrix and ROC curve on the test period (right) |
| Figure 5.15 | Decision tree: tuning the depth on 2024 (top); the top levels of the final tree (bottom) |
| Figure 5.16 | K-means: elbow and silhouette for K = 2,...,8 (left); products and cluster centres on the first two principal components (right) |

Kept (12), with their new numbers:

| Old | New | Caption |
|---|---|---|
| Figure 2.1 | Figure 2.1 | Conceptual framework: from raw data to business decisions |
| Figure 3.1 | Figure 3.1 | Project lifecycle, adapted from CRISP-DM |
| Figure 4.2 | Figure 4.1 | Layered architecture of the intelligent analytics framework |
| Figure 4.5 | Figure 4.2 | Dashboard page 1 – Executive overview: KPI cards and monthly sales trend |
| Figure 5.1 | Figure 5.1 | Monthly net sales with 12-month moving average (top) and monthly units sold (bottom) |
| Figure 5.2 | Figure 5.2 | Seasonal index by month (top) and year $\times$ month heat map of net sales (bottom) |
| Figure 5.3 | Figure 5.3 | Share of net sales by category (left) and Pareto curve of products (right) |
| Figure 5.5 | Figure 5.4 | Test RMSE of all forecasting models (left; best model highlighted, baselines in grey) and actual versus predicted units for the best model (right) |
| Figure 5.8 | Figure 5.5 | Net sales outlook for October 2026 – September 2027 with 80% prediction interval |
| Figure 5.9 | Figure 5.6 | ROC curves of all classifiers (left) and confusion matrix of the best model (right) for large-order classification |
| Figure 5.10 | Figure 5.7 | Silhouette score by number of clusters (left); products (centre) and market cells (right) projected onto the first two principal components |
| Figure 5.11 | Figure 5.8 | Daily net sales, expected level and detected anomalies |

### 16.3 Tables

Deleted (1):

| Old Table | Caption |
|---|---|
| Table 2.1 | Summary of key literature and its use in this project |

Kept (9), with their new numbers:

| Old | New | Caption |
|---|---|---|
| Table 3.1 | Table 3.1 | The Research Design Choices – Reflected through the Layers of [ref]. |
| Table 3.2 | Table 3.2 | Dataset profile and data-quality validation results |
| Table 4.1 | Table 4.1 | Functional requirements and their implementation |
| Table 4.2 | Table 4.2 | Non-functional requirements and how they were verified |
| Table 5.1 | Table 5.1 | Annual performance summary, 2020–2026 |
| Table 5.2 | Table 5.2 | Monthly product-demand forecasting: test-set performance (one-step-ahead, Jan 2025–Sep 2026) |
| Table 5.3 | Table 5.3 | Large-order classification ($\geq$10 units): test-set performance, 2025–2026 |
| Table 5.4 | Table 5.4 | Product portfolio segments (K-Means, k=5) |
| Table 5.5 | Table 5.5 | Decisions on the research hypotheses |

### 16.4 Sentences and paragraphs deleted

Shown as the first words … last words of what was deleted. “Where” is the section in the new report.

**Abstract**

| Where | What | Deleted |
|---|---|---|
| Abstract | sentence | For each of the nine supervised models a separate experiment is performed to independently verify the results. |

**Chapter I Introduction**

| Where | What | Deleted |
|---|---|---|
| 1.1 Context of the study | sentence(s) | The number of each decision is small but the total value of … the total profitability of the company. |
| 1.1 Context of the study | sentence(s) | They sell single-serve muffins, and layer cake slices, pound cakes, Swiss rolls, … and also online through e-commerce portals. |
| 1.1 Context of the study | sentence(s) | Given the nature of this data, it is too large and complex … using open-source software within a laptop. |
| 1.1 Context of the study | sentence(s) | This makes a perfect test case to develop and present a framework for intelligent data analysis for businesses. |
| 1.2 Problem statement | sentence(s) | It is rare that organizations provide any explanation of why something happened … expected to happen in the future. |
| 1.2 Problem statement | sentence(s) | These historical reports do little more than to reveal a flood of details hidden in the data. |
| 1.5 Research hypotheses | sentence(s) | All hypotheses are tested using methods described in Chapter 3. |
| 1.6 Scope | sentence(s) | The main business domain as defined by the proposal for this paper … work has concentrated on sales analytics. |
| 1.6 Scope | sentence(s) | A complete working prototype for all of the above problems has been … and other similar organizations as well. |
| 1.7 Contributions | list point | • An algorithm-level study of the nine algorithms that were listed in … the results of the said experiment. |

**Chapter II Literature Review**

| Where | What | Deleted |
|---|---|---|
| Chapter II introduction | sentence(s) (new) | Each of the main methods has been studied in some detail using … for a number of the models. |
| 2.1 Business intelligence and analytics | sentence(s) (new) | [ref] examine practices of companies that compete on the basis of analytics, … as contrast to stand alone projects. |
| 2.1 Business intelligence and analytics | sentence(s) (new) | [ref] explain how to organize an organization to support Analytics at three levels of activity, namely, descriptive, predictive, and prescriptive. |
| 2.1 Business intelligence and analytics | sentence(s) | However, the work at Descriptive, Predictive, and Prescriptive Analytics as described in … at the three levels of activity. |
| 2.1 Business intelligence and analytics | paragraph | Several authors have emphasized the importance of data-analytic thinking. A business problem … be evaluated on its own merits. |
| 2.2 Process models for analytics projects | sentence(s) | The ten-phase plan for analytics presented in the project proposal for this … it is a refinement of CRISP-DM. |
| 2.2 Process models for analytics projects | sentence(s) | The knowledge-discovery process in the data mining processes presented by [ref] also … two-phases approach of the knowledge-discovery process. |
| 2.3 Data quality and preprocessing | sentence(s) | Data is rarely 100% ready for analysis, and most of the textbooks … moving on to the actual modeling. |
| 2.3 Data quality and preprocessing | sentence(s) | As mentioned previously, [ref] provide a comprehensive view of handling missing data. … of outliers and noise in data. |
| 2.3 Data quality and preprocessing | sentence(s) | [ref] also stress that how one constructs and encodes predictors can often … model that is used for prediction. |
| 2.3 Data quality and preprocessing | sentence(s) | [ref] also stressed the importance of so called “tidy data” where every … designed for this study organizes data. |
| 2.3 Data quality and preprocessing | paragraph | Outlier treatment needs to be treated with care. First, it is important … flagged and included in subsequent analyses. |
| 2.4 Data warehousing | sentence(s) (new) | A framework for solving business problems using data mining is presented in this book. |
| 2.4 Data warehousing | sentence(s) (new) | Data systems, in general, are discussed by [ref]. |
| 2.4 Data warehousing | sentence(s) (new) | In addition to this, the simple, stable file format used for the … stages of processing is also considered. |
| 2.5.2 Machine-learning methods | sentence(s) | K-nearest neighbours can also be utilized by treating the historical cases as … as sample size increases, per [ref]). |
| 2.5.2 Machine-learning methods | sentence(s) | Further reading regarding implementation of such models within the scope of predictive … subject by [ref], [ref], and [ref]. |
| 2.5.4 Accuracy measures | sentence(s) | The report will thus list the average of the absolute errors (MAE), … tested methods versus the simple benchmarks. |
| 2.6 Classification and evaluation | sentence(s) (new) | The decision threshold for a classification model can be set on a … specific business case at hand [ref]. |
| 2.7 Clustering and segmentation | sentence(s) | Other methods for forming hierarchical clusters (agglomerative, or top-down) include the method … normal distribution, as introduced by [ref]. |
| 2.8 Anomaly detection | sentence(s) | Related to rule-based methods for unusual cases, the application of such an approach is also described in this thesis. |
| 2.9 Explainable machine learning | sentence(s) (new) | Permutation importance of individual input features [ref] has been a means to … the input features of that prediction. |
| 2.9 Explainable machine learning | sentence(s) | In fact, models can be split into two groups: those that are … fact using various post-hoc methods [ref]. |
| 2.10 Dashboards and visual decision support | sentence(s) | [ref] would have added even more to data-ink ratio. The work here … few words as possible, following [ref]. |
| 2.10 Dashboards and visual decision support | sentence(s) (new) | A number of free, open-source tools now exist for data scientists to … language and publish them without cost. |
| 2.10 Dashboards and visual decision support | sentence(s) | The basic libraries for data science are pandas [ref], scikit-learn [ref] for … and the Streamlit [ref] application builder. |
| 2.11 Conceptual framework of the study | sentence(s) | A feedback loop completes the pipeline above. The outcomes of the decisions … opposed to a non repeatable analysis. |

**Chapter III Research Methodology**

| Where | What | Deleted |
|---|---|---|
| Chapter III introduction | sentence(s) (new) | It also explains the preprocessing steps, the feature engineering, the evaluation and the statistical methods that were applied in this study. |
| Chapter III introduction | sentence(s) | This chapter also describes the tools that were used in this research … ethical considerations of this research study. |
| 3.1 Research approach | sentence(s) (new) | The framework is developed and rigorously evaluated against specific evaluation criteria for the business problem at hand. |
| 3.1 Research approach | sentence(s) | In general, the output of design-science research has to address a relevant … well as to managers of companies. |
| 3.3 Problem definition | paragraph (new) | Four analytical problems from the business problems are presented in this section. |
| 3.4 Data | sentence(s) | The information captured in each of the transactions includes product identity, date, … realization after offering discount to customers. |
| 3.4 Data | sentence(s) | Other important fields of information captured in each of the transactions include … of distribution and types of customers. |
| 3.4.1 Dataset profile and validation | sentence(s) | The five products introduced after 2020 are Lachcha Semai, two types of breads, a Croissant and a Cappuccino Muffin Gift Pack. |
| 3.5 Preprocessing pipeline | paragraph | This pipeline is written to work with very dirty data. It's actually … the pipeline correctly fixes them up. |
| 3.5.1 Missing-value treatment | paragraph | The robustness of the sales value derivation (by the accounting identities for … by several units in each order. |
| 3.5.2 Outlier detection and treatment | sentence(s) (new) | A z-score is very right skewed. |
| 3.5.2 Outlier detection and treatment | sentence(s) | We decide to go with a per-product approach by computing the IQR … product Y it would be fine). |
| 3.6.2 Hyper-parameter tuning | sentence(s) | For classification models a threshold on the predicted probability was also tuned … model trained on the years 2020–2023. |
| 3.6.3 Metrics | paragraph | WAPE = (1/n) * $\sum$((y_i – $\hat{y}_i$) / y_i) * 100 for … given product in a given month. |
| 3.6.3 Metrics | sentence(s) | For the clustering task the typical measures for assessing cluster quality such … with planted errors of known type. |
| 3.6.4 Benchmarks | sentence(s) (new) | The majority-class rule is used as a benchmark for the classification tasks. |
| 3.7 Statistical analysis | sentence(s) (new) | We use the conventions of [ref] for assessing the strength of the relationships found. |
| 3.8 Ethical considerations | sentence(s) (new) | All forecasts will be treated with skepticism and not put directly into practice. |
| 3.9 Chapter summary | sentence(s) (new) | The methodology presented in Chapter 3 of this book is implemented as a working system in Chapter 4 of this book. |

**Chapter IV System Design and Implementation**

| Where | What | Deleted |
|---|---|---|
| 4.1 Requirements analysis | paragraph | The system described in this proposal will have two categories of users … the recommendations generated by the system. |
| 4.2 Architecture of the framework | sentence(s) | For example, one could replace the Streamlit dashboard with a Power BI dashboard that reads from the same SQLite store. |
| 4.2 Architecture of the framework | bullet list | • the cleaned dataset (data/processed) and the warehouse (data/warehouse/dancake.db); • metrics are … the dashboard and the website (data/dashboard). |
| 4.3 Module design | paragraph | Figure 4.3 shows the order in which the orchestrator calls the modules and the artefacts that pass between them. |
| 4.5.1 Design goals | sentence(s) | Also average order value as well as discount rate and year-to-date growth are clearly depicted on this page. |
| 4.5.1 Design goals | sentence(s) (new) | All decoration that does not contain data (such as 3-D plots, gauges, etc.) has been avoided, following [ref]. |
| 4.5.2 Implementation | sentence(s) | Importantly, every filter application results in exact results. |
| 4.5.2 Implementation | sentence(s) | The data for the different pages are all cached in memory after first load. |
| 4.5.2 Implementation | sentence(s) | All the pages can be reached via different web URLs — for example the forecast page via ?page=forecast. |
| 4.5.2 Implementation | sentence(s) | All the figures here were automatically captured from the running application using … updated whenever the underlying data changes. |
| 4.5.3 Walk-through of the dashboard | paragraph | Next the demand forecast page (Figure 4.6) shows a 12-month outlook of … results of classification and clustering tasks. |
| 4.5.3 Walk-through of the dashboard | paragraph | Control and action. The anomaly monitor charts the actual versus expected sales … specific actions that should be undertaken. |
| 4.6.1 Live system | sentence(s) | In contrast to the raw transaction file that is not included in … with a private GitHub e-mail address. |
| 4.6.2 Continuous deployment | sentence(s) | The only thing to note is that on the free tier the … fine for a monthly planning tool). |
| 4.6.2 Continuous deployment | paragraph | This procedure can be followed after a custom domain name has been … complete the deployment for your project. |
| 4.7 Testing and quality assurance | sentence(s) | Each model is tested against its baseline and thus a broken feature … the naive rule for some reasons. |

**Chapter V Results, Evaluation and Discussion**

| Where | What | Deleted |
|---|---|---|
| Chapter V introduction | sentence(s) | In Section 5.3, we present and discuss results for all nine algorithms … a decision on the hypotheses tested. |
| 5.2.3 (ii) Market segments | paragraph | As noted above, the average silhouette value for this clustering is 0.234 … for these small samples of features. |
| 5.3 Decision-support insights | list point | • Portfolio (What happened). Muffin is the largest category, accounting for 22.4% … rationalizing or repositioning the C-class products. |
| 5.3 Decision-support insights | list point | • Market (Segmentation). The 'Emerging high-growth cells' segment consists of 19 region-channel-customer … company to the emerging high-growth cells. |
| 5.6 Discussion: answers to the research questions | sentence(s) | The algorithm-level evaluation in Section 5.3 showed that even a simple feature … a ROC-AUC of 0.690 to 0.718. |
| 5.6 Discussion: answers to the research questions | sentence(s) | As such, application of segmentation provides two types of views, that of … single-serves of value & niche lines). |
| 5.6 Discussion: answers to the research questions | sentence(s) | Results have been published on free platforms (summary website and dashboard). Results … been completed and is now live. |

**Chapter VI Conclusion and Future Work**

| Where | What | Deleted |
|---|---|---|
| 6.1 Summary of the study | sentence(s) | Furthermore, the potential of each of the nine methods promised by the … obtained using the overall framework (O3). |
| 6.2 Future work | paragraph | MLOps (https://mlops.ai/): versioning of data and models, tracking of the accuracy of … on a test-set starts to drift. |
| 6.2 Future work | paragraph | Causal evaluation of the impact of promotions via controlled (before-and-after)-experiments on their effect. |
| 6.2 Future work | paragraph | Advanced models: Hierarchical Reconciliation of product level time-series and corresponding region-level and … data in higher granularity are accumulated. |
| 6.2 Future work | paragraph | Generative-AI assistant: With Generative-AI assistance, a manager can ask a question such … the framework's data and relevant metrics. |

### 16.5 Short phrases deleted because they pointed to deleted parts

| Where | Deleted words |
|---|---|
| Chapter I introduction | “and presents the motivations behind the work” |
| 4.4 Dimensional data store | “, shown in Figure 4.4” |
| 5.2.1 (iii) Company-level forecasting and model reconciliation | “(Figure 5.6)” |
| 5.8 Chapter summary | “Algorithm-level study achieved same results and so” |
| Appendix A (Example SQL Queries) | “of Figure 4.4” (new) |
| Appendix B, B.3 Free deployment (as carried out) | “(Figure 4.8)” (new) |

### 16.6 Numbers corrected in the text

Chapter, section, figure and table numbers, the Table of Contents, the List of Figures and the List of Tables are renumbered by LaTeX. These numbers are typed in your text, so they were corrected by hand:

| Where | Was | Now |
|---|---|---|
| 1.3 Research questions | Section 5.7 | Section 5.6 |
| 1.5 Research hypotheses | Section 5.6 | Section 5.5 |
| 4.5.3 Walk-through of the dashboard | Figure 4.5 | Figure 4.2 |
| 5.2.1 (ii) One-step-ahead results | Figure 5.5 | Figure 5.4 |
| 5.2.1 (iv) Twelve-month outlook | Figure 5.8 | Figure 5.5 |
| 5.2.2 Large-order classification | Figure 5.9 | Figure 5.6 |
| 5.2.3 (i) Product portfolio | Fig. 5.10 | Fig. 5.7 |
| 5.2.4 (i) Daily monitoring | Figure 5.11 | Figure 5.8 |
| 5.5 Hypothesis testing results | Section 1.6 | Section 1.5 |
| 5.6 Discussion: answers to the research questions (RQ6) | Section 3 | Section 4.5.1 (your choice of 20 December: the section with the three management questions, Design goals, item (iii). In the 49-page version this section was 4.4.1; Module design is kept now, so it is 4.5.1 again) |

Reference list: only works that are still cited are listed, so it went from 80 to 30 works (16.8), numbered [1], [2], ... in the order they are first cited (IEEE style).

### 16.7 Roman numerals under the sub-titles

- **Sub-sub-headings** were numbered 5.2.1.1, 5.2.1.2, ... They are now numbered (i), (ii), (iii), ... under each sub-title. One line was added to `thesis.tex`: `\renewcommand{\thesubsubsection}{(\roman{subsubsection})}`. Now:
  - 5.1.1 Overall performance and growth: (i) Where does growth come from?; (ii) Is demand sensitive to price?
  - 5.2.1 Monthly demand forecasting: (i) Set-up; (ii) One-step-ahead results; (iii) Company-level forecasting and model reconciliation; (iv) Twelve-month outlook
  - 5.2.3 Segmentation: (i) Product portfolio; (ii) Market segments
  - 5.2.4 Anomaly detection: (i) Daily monitoring; (ii) Transaction screening
- **Section 1.2 Problem statement** and **Section 1.7 Contributions:** the bullet points are now (i), (ii), (iii), (iv).
- **Section 5.3 Decision-support insights:** two of the ten points were deleted, so the points are numbered again (i)–(viii).
- **Labels:** in Section 1.3 “RQ6:” is now “RQ6.” and in Section 1.5 “H7:” is now “H7.”, the same as RQ1.–RQ7. and H1.–H7.
- Lists that already had roman numerals keep them. RQ1–RQ7, O1–O4 and H1–H7 stay as they are (they are names, not list numbers).

### 16.8 References: 30 important works on 2 pages

You allowed about 30 important references on 1 or 2 pages. The 64-page version cited 45 works. 15 less important works were taken out, so 30 remain, numbered [1]–[30] in the order they are first cited (IEEE style). A work is taken out only where the sentence that cites it was deleted anyway, or where its citation stands next to another citation that stays.

Taken out (15):

| Work | How |
|---|---|
| Davenport (2007), *Competing on Analytics: The New Science of Winning* | cited in a deleted sentence (2.1 Business intelligence and analytics) |
| Sharda (2018), *Business Intelligence, Analytics, and Data Science: A Managerial Perspective* | cited in a deleted sentence (2.1 Business intelligence and analytics) |
| Kleppmann (2017), *Designing Data-Intensive Applications* | cited in a deleted sentence (2.4 Data warehousing) |
| Schölkopf (2002), *Learning with Kernels: Support Vector Machines, Regularization, Optimization, and Beyond* | its citation was deleted in 2.5.2 Machine-learning methods; the other citation there stays |
| Kuhn (2013), *Applied Predictive Modeling* | cited in a deleted sentence (2.6 Classification and evaluation) |
| Tan (2019), *Introduction to Data Mining* | its citation was deleted in 2.7 Clustering and segmentation; the other citation there stays |
| Lundberg (2017), *A unified approach to interpreting model predictions* | cited in a deleted sentence (2.9 Explainable machine learning) |
| Little (2019), *Statistical Analysis with Missing Data* | its citation was deleted in 2.11 Conceptual framework of the study; the other citation there stays; cited in the deleted section Validity and reliability |
| Molnar (2022), *Interpretable Machine Learning: A Guide for Making Black Box Models Explainable* | its citation was deleted in 2.11 Conceptual framework of the study; the other citation there stays |
| Creswell (2018), *Research Design: Qualitative, Quantitative, and Mixed Methods Approaches* | its citation was deleted in 3.2 Research philosophy and design (Table 3.1, row “Methodological choice”) |
| Peffers (2007), *A design science research methodology for information systems research* | its citation was deleted in 3.2 Research philosophy and design; the other citation there stays |
| Cohen (1988), *Statistical Power Analysis for the Behavioral Sciences* | cited in a deleted sentence (3.7 Statistical analysis) |
| Shadish (2002), *Experimental and Quasi-Experimental Designs for Generalized Causal Inference* | cited in the deleted section Validity and reliability |
| Wohlin (2012), *Experimentation in Software Engineering* | cited in the deleted section Validity and reliability |
| Tufte (2001), *The Visual Display of Quantitative Information* | cited in a deleted sentence (4.5.1 Design goals) |

Kept (30), in the order of the new list: [1] Hyndman (2021), *Forecasting: Principles and Practice*; [2] Chen (2012), *Business intelligence and analytics: From big data to big impact*; [3] Shearer (2000), *The CRISP-DM model: The new blueprint for data mining*; [4] García (2015), *Data Preprocessing in Data Mining*; [5] Kaufman (2012), *Leakage in data mining: Formulation, detection, and avoidance*; [6] Kimball (2013), *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling*; [7] Holt (1957), *Forecasting seasonals and trends by exponentially weighted moving averages*; [8] Winters (1960), *Forecasting sales by exponentially weighted moving averages*; [9] Box (2015), *Time Series Analysis: Forecasting and Control*; [10] Montgomery (2021), *Introduction to Linear Regression Analysis*; [11] Breiman (1984), *Classification and Regression Trees*; [12] Chen (2016), *XGBoost: A scalable tree boosting system*; [13] Cortes (1995), *Support-vector networks*; [14] Makridakis (2018), *Statistical and machine learning forecasting methods: Concerns and ways forward*; [15] Bergmeir (2012), *On the use of cross-validation for time series predictor evaluation*; [16] Athanasopoulos (2009), *Hierarchical forecasts for Australian domestic tourism*; [17] Hyndman (2006), *Another look at measures of forecast accuracy*; [18] MacQueen (1967), *Some methods for classification and analysis of multivariate observations*; [19] Kaufman (1990), *Finding Groups in Data: An Introduction to Cluster Analysis*; [20] Liu (2008), *Isolation forest*; [21] Sculley (2015), *Hidden technical debt in machine learning systems*; [22] Few (2013), *Information Dashboard Design: Displaying Data for At-a-Glance Monitoring*; [23] Hevner (2004), *Design science in information systems research*; [24] Saunders (2019), *Research Methods for Business Students*; [25] Wooldridge (2020), *Introductory Econometrics: A Modern Approach*; [26] Field (2018), *Discovering Statistics Using IBM SPSS Statistics*; [27] Sommerville (2016), *Software Engineering*; [28] Shmueli (2010), *To explain or to predict?*; [29] Breiman (2001), *Random forests*; [30] Brooke (1996), *SUS: A `quick and dirty' usability scale*.

- **Spacing:** the reference list is now single spaced, as the note in your template's `thesis.tex` says (“Bibliography must be single spaced”), with 3 pt between the entries, so that the 30 works fit on 2 pages. Two lines were added around `\bibliography{bibfile}`: `\begin{singlespace}` with `\setlength{\bibsep}{3pt}`, and `\end{singlespace}`.

### 16.9 List of Abbreviations and List of Notations

- Abbreviations deleted because they no longer appear in the report (8): CAGR (Compound Annual Growth Rate); GT / MT (General Trade / Modern Trade); HW (Holt–Winters exponential smoothing); OLS (Ordinary Least Squares); OOB (Out-of-Bag (random forest validation)); PCA (Principal Component Analysis); RBF (Radial Basis Function (kernel)); XAI (Explainable Artificial Intelligence).
- Notations deleted for the same reason (3): μ̃ₖ (smoothed target encoding of level k); ν (learning rate of gradient boosting); C (penalty parameter of the support vector machine).

### 16.10 Please check these yourself

- Chapter V introduction: one sentence started with the deleted nine-algorithm study and then announced the insights, the system evaluation and the hypothesis tests (“In Section 5.3, we present and discuss results for all nine algorithms individually, …”). The whole sentence was deleted, so the introduction now names only Sections 5.1 and 5.2.
- Section 4.5.1 points to itself: “meets five goals as presented in Section 4.5.1”. Left as written.
- Section 2.11 says “(see Figure 2.1 above)” and Section 3.4.1 says “The above Table 3.2”, but the figure and the table are printed just after the text. Left as written.
- Section 3.3 Problem definition now starts with its list (i)–(iv), because its one-sentence introduction (“Four analytical problems from the business problems are presented in this section.”) was deleted.
- Table 3.1, row “Methodological choice”: “All evidence is numerical: transactions, metrics and test statistics” no longer has a citation, because that work was taken out of the references (16.8).

### 16.11 Files

- Changed: `thesis.tex` (the roman-numeral line; the unused abbreviation and notation rows; the reference list single spaced), `Abstract/Abstract.tex`, `Chap1/Chapter1.tex` – `Chap6/Chapter6.tex` and `Appendices/Appendices.tex`.
- Not changed and still in the project, but no longer used: the picture files of the deleted figures. Nothing was deleted from the Overleaf project.
- Overleaf (https://www.overleaf.com/project/6b191a19130d22f840e2826e): the nine changed files were uploaded on 20 December 2026 and compiled with pdfTeX: 64 pages, no errors, no missing references or citations. The only warnings are 10 “Overfull \hbox” lines (9 figures and tables are about 2 cm wider than the text area, as before, and one line of SQL code in Appendix A is 1.4 mm wider; the code is unchanged) and 2 “Underfull \hbox” lines (the long web addresses in Appendix B, as in the 104-page version). Overleaf’s font is slightly narrower than the one used for `thesis.pdf` on this computer, so section 2.11 starts on page 8 there instead of page 9; everything else is on the same pages.

## 17. Certificate page: doubled word "Professor" deleted (21 December 2026)

Your instruction: on the certificate page, delete the word “Professor” before “Dr. Fahima Tabassum”, because the word was typed twice.

- **Board of Examiners, third name:** “Professor Dr. Fahima Tabassum” is now “Dr. Fahima Tabassum”. Her title on the next line, “Professor, IIT, JU”, stays, as for the other examiners.
- **File changed:** `FrontMatter/certificate.tex` (one line). Nothing else changed; the report is still 64 pages.
- **Overleaf:** the file was uploaded on 21 December 2026 and compiled with pdfTeX: 64 pages, no errors.
