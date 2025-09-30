# Battery Remaining Useful Life (RUL) Estimation

This project focuses on predicting the Remaining Useful Life (RUL) of batteries using various deep learning models. The implementation includes data preprocessing, model training, and evaluation of different architectures including LSTM, GRU, Bi-LSTM, Bi-GRU, and CNN-LSTM.

## Project Structure

```
Battery_RUL_estimation/
├── data/
│   ├── raw/                 # Raw dataset
│   └── processed/           # Processed data
├── models/                  # Trained model files
├── notebooks/
│   ├── 01_data_prep.ipynb   # Data preprocessing notebook
│   └── 02_models.ipynb      # Model training and evaluation notebook
├── results/                 # Model comparison results
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Battery_RUL_estimation.git
   cd Battery_RUL_estimation
   ```

2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

2. Run the notebooks in order:
   - `01_data_prep.ipynb`: Load and preprocess the battery dataset
   - `02_models.ipynb`: Train and evaluate different deep learning models

## Models Implemented

- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)
- Bi-LSTM (Bidirectional LSTM)
- Bi-GRU (Bidirectional GRU)
- CNN-LSTM (Convolutional Neural Network + LSTM)

## Results

Model comparison results are saved in `results/model_comparison_dl.csv`.

## Dataset

The dataset used in this project contains battery cycling data including charge/discharge cycles, capacity measurements, and other relevant features.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- IIT-BHU for the opportunity to work on this project
- All open-source libraries used in this project
