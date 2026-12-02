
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
git clone https://github.com/kelleyjenkins04/Project_CS4371.git
cd Project_CS4371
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

### Goals, Explanation, and Results
**Goals:** 
1. Reproduce the baseline models that were used in the original paper using a Random Forest model and a Logistic Regression Model.
2. After, address class imbalance to see if giving more importance to underrepresented classes can improve the metrics for the random forest baseline model by automatically assigning higher weights to classes that are underrepresented in the dataset.
3. Next, implement SMOTE (Synthetic Minority Over-Sampling Technique) in an additional way to address class imbalance.
4. Lastly, use these techniques that address class imbalance in a lighter CNN with fewer CNN layers.
   <br><br>
### Explanation
**1. Loading Data**<br>
&emsp;Here, we begin by loading the data. We find the file path, and then load the data using the provided data loader function given by the authors of the original paper/code. We do this in order to ensure that the way in which data is loaded is consistent. Data is then flattened for CNN use. CNNs expect data in 3-D format (x,y,z) while traditional machine learning models expect 2-D format (x,y). The data is converted into integer labels because earlier, the labels were converted to one-hot encoded representations. Traditional machine learning models expect integer representations. We need to find the largest value across each row, so we use axis=1. This identifies the position of the largest value when used in combination with np.argmax(). Finally, we tell the CNN the dimensions of the input and the number of output neurons.
<br><br>
**2. Baselines: Random Forest and Logistic Regression**<br>
&emsp;Next, we are going to reproduce the baseline models that were used in the original paper. We do this because the original paper had no code for these models.
Random Forest: Combines multiple decision trees. We create 100 decision trees to be combined later and use all available CPUs.
Logistic Regression: Estimates the probability that a data point belongs to a class. We let the optimized algorithm run 1000 times in order to find the coefficients.
The remaining code iterates through every model. Each iteration provides the name of the model and the actual model itself. We train the model using .fit() while passing the training features(X_train_flat) and the training labels (y_train).
After training, the model is tested, and the metrics and results for each class are printed.
<br><br>
<img src="assets/06_cm19_original_cnn.png" alt="Alt text description" width="600">
<br><br>
<img src="assets/01_headline_vs_macro_f1.png" alt="Alt text description" width="600">
<br><br>
**3. Random Forest With Class Weighting**<br>
&emsp;We now attempt to address class imbalance. We are attempting to see if giving more importance to underrepresented classes can improve the metrics for the random forest baseline model. rf_weighted is like the random forest above except that class_weight = "balanced automatically assigns higher weights to classes that are underrepresented in the data set. We then train and predict using the new weighted random forest.
<br><br>

**4. SMOTE (training data only)**<br>
&emsp;Implementing SMOTE (Synthetic Minority Over-Sampling Technique) in an additional way to address class imbalance. SMOTE creates synthetic training examples for each underrepresented class. This enables a model to have more examples of rare classes. This can lead to better metrics for the underrepresented class when it comes to testing.

Choose 4 classes to use SMOTE with: 
1. Spoofing
2. Recon-VulScan
3. Recon-OS_Scan
4. MQTT-Malformed_Data
   
50,000 examples for these classes are required. If the class does not have 50,000 examples, then more examples are created until the limit is reached.
SMOTE works with numerical labels, so the cid variable holds the label associated with each class. Then, each class is checked to see if there are more than 2 examples, and skips classes that already have more than 50,000.
SMOTE uses k-nearest neighbors, so there must be a determination of how many nearest neighbors will be used. SMOTE interpolates between observations in the same minority class using the k-nearest neighbors.
<br><br>
**5. Lighter CNN**<br>
&emsp;Now, we have moved on to evaluating a smaller CNN model. This lighter CNN model is almost the exact same as the original CNN model. The differences are as follows.

1. Original CNN filters (1st layer) = 32
2. Lighter CNN filters (1st layer) = 8
3. Original CNN filters (2nd layer)= 64
4. Lighter CNN filters (2nd layer) = 16
5. Original CNN layer contains 128 neurons
6. Lighter CNN layer contains 32 neurons
   
Training is first done on the original data, then the model is trained on the SMOTE training data


<img src="assets/03_per_class_recall_heatmap.png" alt="Alt text description" width="600">

<img src="assets/04_weak_class_recall.png" alt="Alt text description" width="600">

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

### Studied Paper
Mohammadi, A., Ghahramani, H., Asghari, S. A., & Aminian, M. (2024). Securing healthcare with deep learning: A CNN-based model for medical IoT threat detection. In *2024 19th Iranian Conference on Intelligent Systems (ICIS)* (pp. 168–173). IEEE. https://arxiv.org/abs/2410.23306

### Prior Research (Foundation)
Dadkhah, S., Pinto Neto, E. C., Ferreira, R., Molokwu, R. C., Sadeghi, S., & Ghorbani, A. A. (2024). CICIoMT2024: A benchmark dataset for multi-protocol security assessment of IoMT. *Internet of Things, 28*, 101351. https://doi.org/10.1016/j.iot.2024.101351 (preprint: https://www.preprints.org/manuscript/202402.0898)

**How it helped us:** This is the paper that created the CICIoMT2024 dataset our entire project runs on. Its description of the 40-device testbed, the 18 attacks grouped into five categories, and the Wi-Fi, MQTT, and Bluetooth traffic captures is what the 2/6/19-class label mapping in `data_loader.py` is built around. It also set the Logistic Regression, AdaBoost, Random Forest, and DNN baselines that the CNN paper compares itself against. Since the CNN authors didn't release code for those baselines, we rebuilt Random Forest and Logistic Regression ourselves so the comparison would be fair, and found that Random Forest reaches 99.64% accuracy, on par with the CNN. The dataset's heavy skew toward DDoS and DoS traffic is also what led us to test class weighting and SMOTE.

### Later Work (Builds on the Studied Paper)
Uddin, M. A., Chu, N. H., & Rafeh, R. (2025). A hierarchical IDS for zero-day attack detection in Internet of Medical Things networks. *arXiv preprint* arXiv:2508.10346. https://arxiv.org/abs/2508.10346

**How it helped us:** This paper cites the CNN study and lists its results (99% accuracy, 98% F1-score) in its comparison table, which gave us an independent reading of the original numbers to check our reproduction against. It also points out that the CNN can only detect attacks it was trained on, which reinforced our decision to look past the headline accuracy. Our per-class results (`notebooks/results/per_class.csv`, `assets/03_per_class_recall_heatmap.png`) show weak classes such as `Recon-Ping_Sweep` and `MQTT-Malformed_Data` that a ~99% headline score hides. The zero-day detection approach it proposes (meta-learning and one-class classification) is outside the scope of our project, so we note it as a direction for future work.
