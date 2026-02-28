# ColumnTransformer in Scikit-Learn

## Overview

This repository demonstrates how to use **ColumnTransformer** to preprocess datasets efficiently by applying different transformations to different columns. It is especially useful when working with datasets that contain both numerical and categorical features.

---

## 🚀 Why ColumnTransformer?

In real-world datasets:

* Some columns need scaling
* Some need encoding
* Others should remain unchanged

Instead of preprocessing columns manually, **ColumnTransformer automates this process in a single pipeline**.

---

## 📂 Project Structure

```
├── ColumnTransformer.ipynb - Main file of Column Transformer Code.
├── covid_toy.csv - Dataset that has been used
├── tested.csv - Titanic Dataset
└── README.md - All the instructios here
```

---

## Installation

```bash
pip install numpy pandas scikit-learn
```
---

## Explanation

| Component         | Purpose                                 |
| ----------------- | --------------------------------------- |
| ColumnTransformer | Applies different transforms to columns |
| StandardScaler    | Scales numerical data                   |
| OneHotEncoder     | Converts categorical data to numeric    |
| remainder         | Keeps or drops unused columns           |

---

## Output

After transformation:

* Numerical columns are scaled
* Categorical columns are encoded
* Output is a NumPy array ready for ML models

---

## Use Cases

* Machine Learning preprocessing pipelines
* Feature engineering workflows
* Production ML systems
* Data science projects

---

## Advantages

✔ Clean code
✔ Reusable pipeline
✔ Prevents data leakage
✔ Scalable preprocessing

---

## Requirements

* Python 3.x
* NumPy
* Pandas
* Scikit-learn

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## License

This project is open-source and available under the MIT License.
