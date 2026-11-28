# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

## YYYY-MM-DD: short title

- Decision. What you chose.
- Why. The evidence.
- Alternative. What you rejected.
- Revisit. What would change the choice.

## 2026-11-01: Research topic

- **Decision.** Investigate phishing website detection using machine learning.
- **Why.** Phishing is a cybersecurity threat, and machine learning can help identify suspicious websites using measurable website characteristics.
- **Alternative.** Investigating other cybersecurity problems, such as malware detection or network intrusion detection.
- **Revisit.** If the available phishing dataset becomes unsuitable for answering the research question.

## 2026-11-04: Dataset selection

- **Decision.** Use the UCI Phishing Websites dataset.
- **Why.** The dataset contains 11,055 website observations, 30 predictive features, labeled outcomes and no missing values.
- **Alternative.** Collecting and labeling phishing websites from live internet sources.
- **Revisit.** If more recent and representative phishing website data becomes available.

## 2026-11-05: Evaluation metric

- **Decision.** Measure model performance using missed phishing websites per 1,000 websites evaluated.
- **Why.** False negatives represent phishing websites incorrectly classified as legitimate, which is particularly important for cybersecurity screening.
- **Alternative.** Using classification accuracy as the primary evaluation metric.
- **Revisit.** If operational requirements establish a different measure of cybersecurity risk.

## 2026-11-07 : Data storage and integrity

- **Decision.** Store the dataset as a CSV file in a GitHub data release and verify its integrity using SHA-256.
- **Why.** This supports reproducibility and ensures that the notebook uses the intended dataset before model fitting.
- **Alternative.** Downloading the dataset directly from UCI every time the notebook runs or committing the CSV directly to the repository.
- **Revisit.** If the dataset changes or redistribution restrictions require a different storage method.

## 2026-11-09: Data preprocessing

- **Decision.** Encode phishing websites as 1 and legitimate websites as 0 while retaining the 30 original predictive features.
- **Why.** Binary encoding simplifies classification, probability estimation and false-negative calculations, while the dataset contains no missing values requiring imputation.
- **Alternative.** Removing features or applying additional feature transformations before training.
- **Revisit.** If feature analysis identifies redundant variables, data leakage or unreliable measurements.

## 2026-11-10: Training and testing split

- **Decision.** Use a stratified 80/20 training and testing split with random seed 42.
- **Why.** The split preserves the class distribution and provides 8,844 training observations and 2,211 held-out testing observations.
- **Alternative.** Using an unstratified random split or a chronological split.
- **Revisit.** If timestamped observations become available or a different split is required for independent validation.

## 2026-11-11: Reproducibility

- **Decision.** Use random seed 42 for data splitting, model training where applicable, bootstrapping, simulation and cross-validation.
- **Why.** A consistent seed allows randomized experimental results to be reproduced.
- **Alternative.** Allowing random processes to produce different results during every execution.
- **Revisit.** If experiments across multiple random seeds are needed to evaluate model stability.

## 2026-11-14: Baseline model

- **Decision.** Use a majority-class classifier as the baseline.
- **Why.** Legitimate websites represent 55.69% of the dataset, providing a simple reference against which machine learning models can be evaluated.
- **Alternative.** Using random classification as the baseline.
- **Revisit.** If an existing operational phishing detection system becomes available for comparison.

## 2026-11-25: Logistic regression model

- **Decision.** Use logistic regression as the primary machine learning model.
- **Why.** Logistic regression is suitable for binary classification, provides probability estimates and allows feature coefficients to be interpreted. It achieved 92.76% accuracy and 44.32 missed phishing websites per 1,000 evaluated.
- **Alternative.** Starting with a more complex classification model.
- **Revisit.** If nonlinear relationships or feature interactions significantly limit its predictive performance.

## 2026-11-16: Decision tree model

- **Decision.** Train a decision tree as an alternative to logistic regression.
- **Why.** Decision trees can capture nonlinear relationships and interactions between website characteristics. The model achieved 96.97% accuracy and 19.90 missed phishing websites per 1,000 evaluated.
- **Alternative.** Using logistic regression as the only trained classification model.
- **Revisit.** If independent validation indicates that the decision tree overfits or generalizes poorly.

## 2026-11-17: Bootstrap uncertainty estimation

- **Decision.** Use 2,000 bootstrap resamples to calculate 95% confidence intervals for missed phishing websites per 1,000 evaluated.
- **Why.** Bootstrapping estimates sampling uncertainty in held-out performance without requiring a normality assumption. The decision tree produced an interval of 14.47–25.78 missed phishing websites per 1,000.
- **Alternative.** Reporting only point estimates of model performance.
- **Revisit.** If the test observations are dependent or insufficiently representative of the target population.

## 2026-11-18: Monte Carlo simulation

- **Decision.** Conduct 5,000 Monte Carlo trials simulating the screening of 10,000 websites.
- **Why.** The simulation illustrates variation in missed phishing counts under fixed estimated error probabilities. The decision tree produced an average of 199.15 missed phishing websites per 10,000 evaluated.
- **Alternative.** Reporting only expected missed-phishing counts without a simulated distribution.
- **Revisit.** If operational evidence indicates that website observations are dependent or error probabilities vary over time.

## 2026-11-19: Parameter recovery

- **Decision.** Generate 11,055 synthetic observations using a logistic regression model with known parameters and refit the model to recover those parameters.
- **Why.** The estimated parameters were close to their known values, with absolute errors ranging from 0.0072 to 0.0566. Synthetic phishing prevalence was 45.53%, compared with 44.31% in the real dataset.
- **Alternative.** Evaluating logistic regression exclusively on the historical dataset without a controlled parameter recovery experiment.
- **Revisit.** If simulations using more realistic website features reveal difficulties recovering known parameters.

## 2026-11-20: Cross-validation

- **Decision.** Use five-fold stratified cross-validation on the training dataset.
- **Why.** Cross-validation evaluates model stability across different training and validation subsets. The decision tree achieved an average accuracy of 95.62% and 25.10 missed phishing websites per 1,000 evaluated.
- **Alternative.** Relying exclusively on a single held-out test set.
- **Revisit.** If additional validation folds, repeated cross-validation or independent datasets are required to assess generalization.

## 2026-11-22: Loss function

- **Decision.** Define the loss function as L = 10FN + FP, assigning 10 loss units to each false negative and one loss unit to each false positive.
- **Why.** Missing a phishing website is assumed to have more serious cybersecurity consequences than unnecessarily flagging a legitimate website for investigation.
- **Alternative.** Assigning equal costs to false negatives and false positives.
- **Revisit.** If actual operational costs become available to replace the illustrative cost assumptions.

## 2026-11-23: Cost sensitivity analysis

- **Decision.** Compare the three classifiers under different false-negative to false-positive cost ratios.
- **Why.** The decision tree produces lower loss than logistic regression for nonnegative cost ratios and outperforms the majority-class baseline when the ratio exceeds approximately 0.0246.
- **Alternative.** Evaluating model suitability using only the assumed 10:1 cost ratio.
- **Revisit.** If operational costs, classification thresholds or investigation capacity change.

## 2026-11-24: Final model recommendation

- **Decision.** Recommend the decision tree as a candidate model for phishing website screening.
- **Why.** The decision tree reduced missed phishing websites by 95.51% compared with the majority-class baseline and 55.10% compared with logistic regression. Its illustrative held-out loss was 463 units, compared with 1,042 for logistic regression and 9,800 for the baseline.
- **Alternative.** Recommending logistic regression because of its simpler mathematical structure and interpretability.
- **Revisit.** If independent validation, probability calibration or testing on recent phishing websites demonstrates that another model is more reliable.

## 2026-11-25: Operational decision

- **Decision.** Use the recommended model to flag suspected phishing websites for human investigation rather than automatically declaring websites safe or malicious.
- **Why.** Machine learning can improve screening efficiency, but false negatives and false positives remain possible, and historical performance does not establish real-world reliability.
- **Alternative.** Fully automating website security decisions without human review.
- **Revisit.** If independent operational testing establishes sufficient reliability and appropriate safeguards for greater automation.

## 2026-11-27: Model limitations

- **Decision.** Limit conclusions to historical held-out classification performance and treat operational projections as conditional estimates.
- **Why.** The dataset may not represent modern phishing techniques, the unrestricted decision tree may overfit, and the simulations assume independent observations and fixed error probabilities.
- **Alternative.** Treating historical model performance as guaranteed performance on future phishing websites.
- **Revisit.** If recent independent datasets, operational cost measurements and deployment evaluations become available.

## 2026-11-28: Individual prediction uncertainty

- **Decision.** Represent each website prediction using a Bernoulli predictive distribution and calculate its predictive variance and standard deviation.
- **Why.** Phishing detection is a binary classification problem. A total of 6,633 predictive distributions were generated. Logistic regression achieved a mean predictive standard deviation of 0.1694, while the decision tree achieved 0.0133. The results reveal potential overconfidence in the decision tree.
- **Alternative.** Reporting only predicted classifications without individual predictive distributions.
- **Revisit.** If probability recalibration, bootstrap-based parameter uncertainty estimation or independent validation provides more reliable uncertainty estimates.

## 2026-11-28: Error relative to training data distance

- **Decision.** Use nearest-neighbor Hamming distance to measure the similarity between held-out websites and training observations, and evaluate classification errors across four distance groups.
- **Why.** The dataset contains discrete predictive features and no timestamps. The results show that prediction errors generally increase as websites become less similar to training observations. Decision tree error increased from 1.61% for identical feature vectors to 9.38% for websites differing by four or more features.
- **Alternative.** Using Euclidean distance, temporal forecasting horizons or reporting only aggregate held-out classification errors.
- **Revisit.** If timestamped data becomes available, grouped validation reveals optimistic performance, or larger samples of unfamiliar websites provide more reliable generalization estimates.