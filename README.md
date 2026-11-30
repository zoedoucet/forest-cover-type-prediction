# Forest Cover Type Prediction

## Project Context

This project was completed as part of the Data Science and Machine Learning Bootcamp at Ironhack Germany GmbH.

I independently selected the research topic, dataset, and research questions. The course provided a project template outlining potential analytical methods and techniques, which I adapted to my research objectives and to the dataset.

## Project Overview

This project was developed as part of the Data Science and Machine Learning bootcamp at Ironhack.

This project explores the Covertype dataset, which contains information about forest cover types and cartographic attributes such as elevation, aspect, slope, hillshade and soil type. The goal of the project is to understand the dataset, develop and tune a model capable of predicting the forest cover type from given cartographical data, and evaluate and interpret its performance on a test set.

---

## Dataset

For this project, the Covertype dataset was used. This dataset belongs to the UCI Machine Learning Repository. It was donated on 31 July 1998 and created by Jock Blackard ([https://doi.org/10.24432/C50K5N](https://doi.org/10.24432/C50K5N)).

The dataset contains information about forest cover types and attributes such as elevation, aspect, slope, hillshade, soil type and more.

Each row represents one 30 × 30 metre cell.

The raw dataset contains:

- **581 012 observations**
- **54 input features:** 10 quantitative features, 4 binary wilderness area features and 40 binary soil type features
- **1 target variable:** forest cover type

The input features provide information about:

- The elevation, aspect and slope
- The wilderness area
- The soil type
- The hillshade at three different times of the day
- The distance to roads and fire points
- The horizontal and vertical distance to hydrology

---

## Research Objective

The goal of the project is to build a machine learning classification model that can **predict the forest cover type** based on these cartographic variables. The model could help anticipate which type of forest is likely to occur in a given area. The **target variable** is the forest cover type, while the remaining variables serve as input features.

---

## Project Structure

The project starts with exploratory data analysis (EDA), followed by data cleaning and the development of a baseline model. The baseline model serves as a benchmark that every subsequent model aims to outperform.

Next, four different models are developed and compared, and the two best-performing models are tuned. The final model is selected based on its performance.

In the final stage, the model is evaluated and interpreted, saved, and reloaded to predict a few new samples.

An interactive application was also developed to demonstrate how the final model can be used to predict forest cover types.

---

## Model Performance

The final model is a Random Forest classifier, selected based on its performance compared with the other models tested.

| Metric | Baseline | Cross-validation | Test set |
|---|---:|---:|---:|
| Accuracy | 0.488 | 0.950 | **0.954** |
| Macro precision | 0.070 | 0.940 | **0.946** |
| Macro recall | 0.143 | 0.897 | **0.905** |
| Macro F1-score | 0.094 | 0.916 | **0.924** |

The final model achieves an accuracy of 95.4% and a macro F1-score of 0.924 on the test set.

Elevation, wilderness area and soil type are the three most important input features according to permutation importance. Aspen is the forest cover type that the model has the most difficulty identifying.

These metrics and findings provide an overview of the model's predictive performance. The evaluation notebook explores its strengths, weaknesses and classification errors in more detail.

---

## Interactive Demonstration

A Gradio application was developed to demonstrate how the final model can be used to make predictions on new samples.

The user can select an observation from a predefined set of samples from the test set, visualise the predicted probabilities for all seven forest cover types and compare the predicted and actual forest cover types. Information about the elevation, wilderness area and soil type of the selected observation is also displayed.

The application was developed with AI assistance as a supplementary demonstration of the machine learning model.

---

## Limitations

The model predicts forest cover types based on cartographic and environmental variables rather than direct observations of vegetation. Some cover types can be difficult to distinguish due to similarities in their environmental characteristics.

The dataset is imbalanced, with some forest cover types being less represented than others. Despite the high overall accuracy, the model has more difficulty identifying certain forest cover types, particularly Aspen.

The model's ability to predict forest cover types in other geographical regions has not been evaluated.

---

## Requirements

The project uses:

- **Python**
- **Pandas** and **NumPy** for data manipulation and numerical operations
- **Matplotlib** and **Seaborn** for visualisation
- **Jupyter Notebook** for exploratory analysis and model development
- **Git/GitHub** for version control
- **Scikit-learn** to build and evaluate the models
- **ucimlrepo** to download the dataset
- **Joblib** to save and reload the model
- **Gradio** for the interactive demonstration

The required Python libraries and their versions are listed in [requirements.txt](requirements.txt).

---

## How to Run

### 1. Clone the repository and install the requirements

Clone the repository and open the project directory.

To install the required Python libraries, run the following command in your terminal from the root directory of the project:

`python -m pip install -r requirements.txt`

### 2. Download the data

To download and process the data, run sections 2 and 6 of Notebook 1, including the required setup cells.

Alternatively, run section 1 of Notebook 2 or section 0 of Notebook 3. In Notebooks 2 and 3, a function automatically downloads, processes and cleans the data if the cleaned dataset does not already exist.

### 3. Run the notebooks

The notebooks can be run independently, depending on your interests. If you are only interested in the final model, you can go directly to Notebook 3.

Run the notebook [01_eda_and_baseline](notebooks/01_eda_and_baseline.ipynb) to gain insight into the exploratory data analysis and the baseline model.

Follow the model development process in the notebook [02_pipelines_and_models](notebooks/02_pipelines_and_models.ipynb), including the comparison of different models and hyperparameter tuning. Some models are computationally intensive and may take a long time to run.

Finally, run the notebook [03_evaluation_and_interpretation](notebooks/03_evaluation_and_interpretation.ipynb) to take a look at the performance of the final model, its strengths and limitations, and how it can be used to make predictions on new samples.

### 4. Run the demo

Before running the application, make sure that the final model and the demo samples have been generated by running Notebook 3.

Navigate to the application directory by typing the following command in your terminal:

`cd Gradio_App`

Run the [gradio_app.py](Gradio_App/gradio_app.py) file by typing:

`python gradio_app.py`

The app will start locally, and a local URL will be generated. Click the link or copy it into your browser to open the app and try out the model.

To stop the app, return to the terminal where it is running and press `Ctrl + C`. This will stop the local server and shut down the app.

---

## Acknowledgements

This project was completed as part of the Data Science and Machine Learning bootcamp at Ironhack.

The project uses the Covertype dataset from the UCI Machine Learning Repository.

Blackard, J. (1998). *Covertype*. UCI Machine Learning Repository. [https://doi.org/10.24432/C50K5N](https://doi.org/10.24432/C50K5N)
