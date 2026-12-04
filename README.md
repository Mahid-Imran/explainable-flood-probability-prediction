\# Explainable Flood Probability Prediction



!\[Python](https://img.shields.io/badge/Python-3-blue)

!\[CatBoost](https://img.shields.io/badge/Model-CatBoost-yellow)

!\[SHAP](https://img.shields.io/badge/Explainability-SHAP-green)

!\[Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange)

!\[Research](https://img.shields.io/badge/Project-Research-purple)



\## Overview



This research project presents an explainable machine learning framework for flood probability prediction using environmental, infrastructural, climatic, and human-related indicators.



The framework integrates Principal Component Analysis (PCA), interaction-based feature engineering, CatBoost regression, and explainable artificial intelligence techniques to investigate predictive performance and understand the factors influencing estimated flood probability.



\## Research Objectives



\- Develop a machine learning framework for flood probability prediction.

\- Construct environmental vulnerability and infrastructure weakness indices.

\- Investigate the contribution of engineered features through ablation studies.

\- Evaluate model generalization through leakage-safe cross-validation.

\- Interpret model predictions using SHAP explainability.

\- Explore hypothetical interventions through counterfactual scenario analysis.



\## Dataset



| Attribute | Description |

|---|---|

| Dataset file | flood.csv |

| Total observations | 50,000 |

| Input features | 20 |

| Target variable | FloodProbability |

| Training samples | 40,000 |

| Testing samples | 10,000 |

| Problem type | Regression |

| Missing values | 0 |



The input dataset includes indicators related to monsoon intensity, climate change, deforestation, urbanization, drainage systems, infrastructure deterioration, population, and disaster preparedness.



The original dataset is not included in this repository. Its source, provenance and redistribution license should be documented before publication.



\## Proposed Methodology



1\. Dataset loading and exploratory data analysis.

2\. Data preprocessing and train-test splitting.

3\. PCA-based environmental vulnerability index construction.

4\. PCA-based infrastructure weakness index construction.

5\. Interaction-based feature engineering.

6\. CatBoost regression model training.

7\. Train-test performance evaluation.

8\. Five-fold leakage-safe cross-validation.

9\. SHAP-based model interpretation.

10\. Ablation study and counterfactual analysis.



\## Experimental Results



\### Model Performance



| Metric | Training | Testing |

|---|---:|---:|

| MAE | 0.001294 | 0.001779 |

| RMSE | 0.001735 | 0.002613 |

| R² | 0.998799 | 0.997259 |

| Explained Variance | 0.998799 | 0.997262 |



\### Five-Fold Cross-Validation



| Metric | Mean Validation Score |

|---|---:|

| MAE | 0.002028 |

| RMSE | 0.002952 |

| R² | 0.996513 |



\### Ablation Study



| Model | MAE | RMSE | R² |

|---|---:|---:|---:|

| Baseline Original Features | 0.001784 | 0.002690 | 0.997095 |

| PCA Indices Only | 0.001612 | 0.002443 | 0.997604 |

| Interaction Features Only | 0.001952 | 0.002885 | 0.996659 |

| Full Proposed Framework | 0.001779 | 0.002613 | 0.997259 |



The PCA-only configuration achieved the highest test R² score among the evaluated configurations.



\## Research Visualizations



The notebook includes:



\- Feature correlation heatmap

\- Actual versus predicted flood probability

\- Residual analysis

\- Feature importance visualization

\- SHAP summary and dependence plots

\- Three-dimensional flood probability visualizations

\- Ablation study comparison

\- Flood probability distribution

\- Risk-zone analysis

\- Cross-validation performance comparison



\## Technologies Used



\- Python

\- Pandas

\- NumPy

\- Scikit-learn

\- CatBoost

\- SHAP

\- Matplotlib

\- Seaborn

\- Google Colab

\- Jupyter Notebook



\## Execution Instructions



1\. Clone or download this repository.

2\. Open `notebooks/flood\_probability\_prediction.ipynb` in Google Colab.

3\. Run the library installation cell.

4\. Upload the required `flood.csv` dataset when prompted.

5\. Execute the notebook cells sequentially.

6\. Review the experimental results and research visualizations.



\## Research Limitations



\- External dataset validation is required.

\- Temporal and spatial generalization remain to be evaluated.

\- Additional baseline models should be investigated.

\- Counterfactual results represent model-based explanations rather than causal evidence.

\- High predictive performance on the available dataset does not establish real-world flood forecasting reliability.



\## Future Work



\- External and real-world flood dataset validation.

\- Geospatial and temporal modeling.

\- Comparison with additional machine learning and deep learning methods.

\- Uncertainty quantification.

\- Development of an operational flood risk assessment framework.



\## Research Status



Experimental research and ongoing development.



\## Acknowledgments



This repository is intended for academic research, reproducibility, and investigation of explainable machine learning methods for flood probability prediction.

