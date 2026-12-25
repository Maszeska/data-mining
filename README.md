# Data Mining Labs

Jupyter notebooks from the Data Mining course at Gdańsk University of Technology. The labs cover regression, clustering, recommender systems, network analysis, feature selection and extraction, and anomaly detection.

## Labs

| Lab | Topic | Methods |
| --- | --- | --- |
| [1](lab_1_2_5/lab_1.ipynb) | Wind turbine active power prediction | Decision Tree and Random Forest regression, chronological validation, and error analysis |
| [2](lab_1_2_5/lab_2.ipynb) | Wind turbine operating regimes before a rotor bearing fault | K-means and hierarchical clustering, cluster profiles, and changes over time |
| [3](lab_3/Amazon_Digital_Music_RS.ipynb) | Rating sparsity in music recommender systems | User-based and item-based KNN, a global mean baseline, and MAE/RMSE at three training data sizes |
| [4](lab_4/Friendship_at_University_STUDENT.ipynb) | Information diffusion in a university friendship network | Network centrality, seed selection, and Independent Cascade simulations |
| [5](lab_1_2_5/lab_5.ipynb) | Feature selection and extraction for wind turbine power classification | Chi-square feature selection, PCA, LDA, and logistic regression |
| [6](lab_6/AI4I_anomaly_detection_1.ipynb) | Anomaly detection in industrial equipment | A univariate detector, Local Outlier Factor, and Isolation Forest. The final test evaluation is incomplete. |

## Datasets

Place each input file next to the corresponding notebook and keep its filename unchanged. Labs 1, 2, and 5 share one copy of the wind turbine data.

| Labs | Local input | Source and preparation |
| --- | --- | --- |
| 1, 2, 5 | `lab_1_2_5/53.csv` | [Wind Turbine SCADA Data For Early Fault Detection](https://zenodo.org/records/15846963). Use event 53 from Wind Farm B. |
| 3 | `lab_3/amazon_digital_music_5core.csv` | Use the course-provided CSV with `user_id`, `item_id`, and `rating` columns. [Amazon Review Data](https://nijianmo.github.io/amazon/) provides background on the Digital Music data. |
| 4 | `lab_4/friendships_university_case.gml` | Obtain the graph file from the course materials. |
| 6 | `lab_6/AI4I_train.csv`, `lab_6/AI4I_validation.csv`, and `lab_6/AI4I_test.csv` | Use the course-provided 6,000/2,000/2,000 row splits of the [AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C) (Stephan Matzka, CC BY 4.0). |

## Running the notebooks

Use Python 3.12. On macOS or Linux, run these commands from the repository root.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab "numpy<2" pandas scipy scikit-learn scikit-surprise matplotlib seaborn networkx
jupyter lab
```

Open a notebook in JupyterLab, select the kernel from this environment, and run its cells in order. The NumPy constraint follows the setup note in Lab 3 for scikit-surprise.
