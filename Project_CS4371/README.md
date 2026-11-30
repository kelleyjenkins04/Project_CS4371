
This repository contains the implementation and evaluation for detecting cyberattacks in Internet of Medical Things (IoMT) networks using the CICIoMT2024 dataset. It reproduces the baseline 1D Convolutional Neural Network (CNN) architecture (`main.py`, `model.py`, `data_loader.py`) and expands upon it in `fair_eval_light.ipynb` by evaluating traditional machine learning baselines, class imbalance mitigation, and a ligher CNN model designed for resource-constrained IoMT devices.

---

## Repository Structure

```text
├── data/
│   ├── train/                  # Training CSV files from CICIoMT2024 
│   └── test/                   # Testing CSV files from CICIoMT2024 
├── src/
│   ├── data_loader.py          # Data loading, attack label mapping (2/6/19 classes), scaling, and reshaping
│   ├── model.py                # Standard 1D-CNN architecture (32/64 filters, Dense 128)
│   └── main.py                 # CLI script for training and evaluating the standard 1D-CNN
├── notebooks/                  # (Actual project code)
│   └── project.ipynb           # Project: Baselines, SMOTE, Class Weighting, and Light CNN
|   └── results/                # Auto-generated directory containing CSV metrics and saved .keras models
├── assets/                     # Images 
├── README.md
├── REPORT.md                   # Report containg project information
└── AI_AUDIT.md                 # Verification log for AI-assistance
```

---

## Installation & Deployment

### 1. Clone the Repository
Open your terminal and clone this repo to your computer:
```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install the Required Libraries
Make sure you have Python 3.9 or newer installed. It helps to create a virtual environment first so packages don't clash:
```bash
python -m venv venv
source venv/bin/activate        # On Windows use: venv\Scripts\activate
pip install tensorflow scikit-learn imbalanced-learn pandas numpy jupyter

### 3. Add the Dataset

Download the CICIoMT2024 dataset (the CSV version).

Put the training files inside data/train/ and the testing files inside data/test/.

### 4. Run the Code

### Running the Original CNN (`src/main.py`)
To run the original paper's CNN from the terminal, go into the `src` folder and choose how many classes you want to classify (`2`, `6`, or `19`):
```bash
cd src
python main.py --class_config 19
```

#### Running Our Fair Evaluation Notebook (`fair_eval_light.ipynb`)
To run our experiments with Random Forest, SMOTE, and the Light CNN:
```bash
jupyter notebook fair_eval_light.ipynb
```
Once it opens in your browser, restart the kernel and run all cells from top to bottom. *(Note: Make sure the notebook is inside a subfolder like `notebooks/`, or update `../src` and `../data` in the third code cell if you keep it in the main folder).*

---


### What Works
* **Data Loading & Preprocessing (`data_loader.py`):** Reads all the CSV files, groups them into 2, 6, or 19 attack types, scales the numbers properly (fitting `StandardScaler` only on the training data so there is no data leakage), and reshapes the data for both standard ML models and the 1D-CNN.
* **Original 1D-CNN (`main.py` & `model.py`):** Runs cleanly from the command line and prints out test accuracy, precision, recall, F1-score, and a confusion matrix.
* **Baseline Models (`fair_eval_light.ipynb`):** We recreated the Random Forest and Logistic Regression baselines that were mentioned in the original paper (since the authors didn't include code for them). On the 19-class test set (~1.61 million rows), Random Forest gets **99.64% accuracy** (0.917 Macro-F1), while Logistic Regression gets **76.03% accuracy** (0.536 Macro-F1).
* **Imbalance Fixes (`fair_eval_light.ipynb`):**
  * **Class Weighting** on Random Forest (`class_weight="balanced"`) works and slightly nudges Macro-F1 up to `0.9174`.
  * **SMOTE** works on the training set only—we oversampled four weak classes (`Spoofing`, `Recon-VulScan`, `Recon-OS_Scan`, and `MQTT-Malformed_Data`) up to 50,000 samples each while keeping the test set completely untouched.
* **Light CNN & Speed/Size Testing (`fair_eval_light.ipynb`):** Our smaller CNN (`8` and `16` filters instead of `32` and `64`, and `32` dense neurons instead of `128`) trains with early stopping and achieves **98.70% accuracy**. It only has **5,699 parameters**, takes up **103.4 KB** on disk, and runs on a CPU in about **13.7 ms per sample**.
* **Saving Results:** The notebook automatically creates a `results/` folder and saves `comparison.csv`, `per_class.csv`, `size_speed.csv`, and the trained `cnn_light.keras` file.

### What Doesn't Work 
* **SMOTE Hurt Overall Macro-F1 on the Light CNN:** While SMOTE helped the Light CNN catch more `MQTT-Malformed_Data` attacks (recall jumped from `0.37` to `0.71`), it caused more false alarms on `Spoofing` and `Recon-OS_Scan`. Because of that, overall Macro-F1 actually dropped from `0.757` (`CNN (light)`) to `0.726` (`CNN (light + SMOTE)`).
* **`Recon-Ping_Sweep` Was Left Out of SMOTE:** Because `Recon-Ping_Sweep` only had 589 training examples, we didn't include it in our SMOTE target list. As a result, `CNN (light + SMOTE)` got a `0.00` F1-score on that specific class.
* **Inline `%pip install` Cells:** The notebook still has `%pip install` cells at the top, which can be slow to re-run if you already have everything installed.
* **Slow CPU Timing Loop:** Our CPU speed test loops through 500 samples one by one in standard TensorFlow (`for i in range(len(sample))`), which measures Python overhead rather than how fast the model would run if converted to TensorFlow Lite for an actual medical device.
* **Long Run Time** Our tests runs took several hours to complete everything.

---

## Research Papers 