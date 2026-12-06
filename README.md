# Aircraft Engine Remaining Useful Life (RUL) Prediction Using LSTM

## Project Overview

This project uses a Long Short-Term Memory (LSTM) neural network to predict the Remaining Useful Life (RUL) of aircraft engines. The goal is to estimate how many operational cycles remain before an engine reaches the end of its useful life.

The project uses the NASA C-MAPSS FD001 dataset, which contains simulated aircraft engine sensor measurements collected over multiple operating cycles. The model learns patterns in these measurements to estimate engine degradation and predict remaining useful life.

## Objectives

- Explore and preprocess aircraft engine sensor data.
- Develop an LSTM model that uses sequences of sensor measurements to predict RUL.
- Compare the LSTM model against a Linear Regression baseline.
- Evaluate model performance using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
- Examine the potential use of predictive maintenance to support aircraft engine maintenance decisions.

## Dataset

**Dataset:** NASA C-MAPSS FD001

The FD001 dataset contains:
- 100 training engines.
- 100 test engines.
- Three operational setting features.
- 21 sensor measurement features.
- Engine operating cycles and corresponding RUL information.

The dataset is not included in this repository. It must be obtained separately from the NASA C-MAPSS dataset source.

## Methodology

The project follows these main steps:

1. **Data preprocessing:** Load the FD001 data, organize measurements by engine and operating cycle, and calculate RUL labels for the training data.
2. **Data splitting:** Split the training engines into training and validation groups, using an engine-level split.
3. **Feature scaling:** Standardize the input features using a scaler fitted on the training portion.
4. **Sequence creation:** Create sequences containing 30 operating cycles, with a stride of 5 cycles.
5. **Baseline model:** Train a Linear Regression model using the standardized features from the final cycle of each training sequence.
6. **LSTM model:** Train an LSTM neural network using the full 30-cycle sensor sequences.
7. **Evaluation:** Compare validation and test performance using MAE and RMSE.

## Model Architecture

The LSTM model uses the following configuration:

| Component | Configuration |
|---|---|
| Input features | 24 |
| Sequence length | 30 time steps |
| LSTM hidden size | 64 |
| Dropout | 0.20 |
| Fully connected layer | 64 to 32 |
| Activation | ReLU |
| Output | 1 RUL prediction |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Mean Squared Error |
| Maximum epochs | 100 |
| Early stopping patience | 4 |

The model was implemented using PyTorch.

## Results

The final test results were:

| Model | Test MAE | Test RMSE |
|---|---:|---:|
| Linear Regression | 21.21 | 26.80 |
| LSTM | 17.33 | 23.82 |

The LSTM achieved approximately an 18.3% lower test MAE and an 11.2% lower test RMSE than the Linear Regression baseline.

One limitation is that the baseline uses only the final-cycle feature vector, while the LSTM uses the full 30-cycle sequence. Therefore, this comparison provides a reference point but does not isolate the effect of the model architecture under identical inputs.

## Results Visualizations

The following visualizations summarize the LSTM model's training behavior and test performance.

### Training and Validation Loss
![Training and Validation Loss](results/training_validation_loss.png)

### Training and Validation MAE
![Training and Validation MAE](results/training_validation_mae.png)

### Predicted vs. Actual RUL
![Predicted vs. Actual RUL](results/predicted_vs_actual_rul.png)

### Absolute Prediction Error
![Absolute Prediction Error](results/absolute_prediction_error.png)

### Baseline vs. LSTM MAE
![Baseline vs. LSTM MAE](results/baseline_vs_lstm_mae.png)


## Repository Structure

```text
Aircraft-Engine-RUL-Prediction/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── README.md
│   └── Milestone_C_Prototype_Implementation_Derrick_Owusu.ipynb
│
└── results/
    ├── README.md
    ├── training_validation_loss.png
    ├── training_validation_mae.png
    ├── predicted_vs_actual_rul.png
    ├── absolute_prediction_error.png
    └── baseline_vs_lstm_mae.png
```

Additional project visualizations and supporting files may be added as the repository is organized.

## Running the Notebook

The notebook was developed using Python and Google Colab.

1. Obtain the NASA C-MAPSS FD001 dataset separately.
2. Open the notebook in Google Colab or a compatible Jupyter environment.
3. Make the FD001 dataset files available in the `/content` directory, as expected by the notebook.
4. Install any missing Python dependencies.
5. Run the notebook cells in order to reproduce the preprocessing, model training, and evaluation steps.

## Dependencies

The project uses the following Python libraries:

- NumPy
- Pandas
- Matplotlib
- PyTorch
- Scikit-learn

## Limitations and Future Improvements

This project was evaluated using the simulated FD001 dataset and has not been validated on real-world aircraft engine data. Future improvements could include testing additional C-MAPSS subsets, comparing different model architectures, incorporating prediction uncertainty, and evaluating model interpretability.

The model should be viewed as a research prototype rather than a system ready for operational aircraft maintenance decisions.

## Author

**Derrick N. Owusu**  
Capitol Technology University  
AIT 716 – Advanced Artificial Intelligence
