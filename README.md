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

Place each input next to its notebook at the path shown below. Labs 1, 2, and 5 share one copy of the wind turbine data.

| Labs | Notebook input | Where to get it |
| --- | --- | --- |
| 1, 2, 5 | `lab_1_2_5/53.csv` | Download `CARE_To_Compare.zip` from [Zenodo](https://zenodo.org/records/15846963) and extract event 53 from Wind Farm B. |
| 3 | `lab_3/amazon_digital_music_5core.csv` | Download the **Digital Music 5-core** file from [Amazon Review Data (2014)](https://mcauleylab.ucsd.edu/public_datasets/data/amazon/datasets.html) and convert it as shown below. |
| 4 | `lab_4/friendships_university_case.gml` | Use the friendship case graph with 381 nodes and 1,776 edges. Place a local copy here if the graph is distributed separately. |
| 6 | `lab_6/AI4I_train.csv`, `lab_6/AI4I_validation.csv`, `lab_6/AI4I_test.csv` | Use the experiment's fixed 6,000/2,000/2,000 row splits. The [UCI download](https://doi.org/10.24432/C5HS5C) provides the original dataset as a single CSV. |

### Prepare the Lab 3 CSV

Save the downloaded `reviews_Digital_Music_5.json.gz` in the repository root and run:

```bash
python3 - <<'PY'
import csv
import gzip
import json

with gzip.open("reviews_Digital_Music_5.json.gz", "rt", encoding="utf-8") as reviews:
    with open("lab_3/amazon_digital_music_5core.csv", "w", newline="", encoding="utf-8") as output:
        writer = csv.writer(output)
        writer.writerow(["user_id", "item_id", "rating"])
        for line in reviews:
            review = json.loads(line)
            writer.writerow([review["reviewerID"], review["asin"], review["overall"]])
PY
```

The expected output has 64,706 ratings. The notebook uses a seeded split, so any difference in row order from the original experiment CSV may change its results.

### Dataset attribution

- Christian Gück and Cyriana Roelofs, [Wind Turbine SCADA Data For Early Fault Detection](https://doi.org/10.5281/zenodo.15846963), CC BY-SA 4.0. See the accompanying paper [CARE to Compare](https://doi.org/10.3390/data9120138).
- Julian McAuley, Christopher Targett, Qinfeng Shi, and Anton van den Hengel, [Image-based recommendations on styles and substitutes](https://doi.org/10.1145/2766462.2767755), SIGIR 2015. The Lab 3 CSV projects the Digital Music 5-core records onto user, item, and rating.
- Stephan Matzka, [AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C), UCI Machine Learning Repository, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The three Lab 6 files are fixed train, validation, and test subsets of the original dataset.

## Running the notebooks

Use Python 3.12. On macOS or Linux, run these commands from the repository root.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab "numpy<2" pandas scipy scikit-learn scikit-surprise matplotlib seaborn networkx
jupyter lab
```

Open a notebook in JupyterLab, select the kernel from this environment, and run its cells in order. The NumPy constraint follows the setup note in Lab 3 for scikit-surprise.
