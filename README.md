\# Interpretable Machine Learning for Detecting Proton Ceramic Fuel Cell (PCFC) Anode Defects from Electrochemical Impedance Spectroscopy Data

Course: CS 5771 - Machine Learning  (University of Idaho)



\## 1. Project Overview



This project investigates the use of electrochemical impedance spectroscopy (EIS) and machine learning to distinguish between healthy and defective protonic ceramic fuel cell (PCFC) anodes.

The study compares an electrospun-fiber anode cell with a ceramic-powder anode cell. Scanning electron microscopy (SEM) and energy-dispersive X-ray spectroscopy (EDS) observations provide the basis for the defect labeling.

Several machine learning models are evaluated to determine whether impedance measurements can distinguish between the two anode conditions. The project also investigates whether models can identify differences in impedance-spectrum shape rather than relying mainly on resistance magnitude.



\## 2. Research Question



Can machine learning models distinguish defective PCFC anodes from healthy anodes using electrochemical impedance spectroscopy data, and can the models identify useful impedance-spectrum features associated with anode defects?



\## 3. Dataset



The dataset contains 142 measured impedance observations:

* 71 observations from the ceramic-powder anode cell, labeled defective (1).
* 71 observations from the electrospun-fiber anode cell, labeled healthy (0).



The defect label is based on SEM/EDS evidence of nickel oxide-barium zirconium yttrium (NiO–BZY phase) separation and nickel agglomeration in the ceramic-powder anode.



The impedance features include:

* Real impedance (Zr)
* Imaginary impedance (Zi)
* Impedance magnitude (|Z|)
* Phase angle
* Impedance ratio (Zi/Zr)



Two feature were investigated:

1\. Full-feature: Uses impedance magnitude and component information.

2\. shape-only: Uses phase angle and Zi/Zr to investigate spectral shape without using impedance magnitude.



\## 4. Machine Learning Methods



The project evaluates and compares the following models:

* Logistic Regression (baseline)
* Random Forest
* K-Nearest Neighbors (KNN)
* KNN using settings based on a published study by Yu et al.



Hyperparameter tuning is performed for selected models. Model comparisons use consistent evaluation splits and performance metrics.



\## 5. Evaluation Strategy



A predefined, within-cell blocked cross-validation strategy was used. The 142 observations are divided into 10 ordered blocks, with five blocks associated with each cell. Each outer evaluation fold holds out one block from both cells.



The evaluation includes:

* Accuracy
* Precision
* Recall
* F1-score
* Balanced accuracy
* ROC-AUC
* Confusion matrices
* Sensitivity analysis



A random seed of 42 was used where needed.



\## 6. Main Findings



The full-feature models achieve high classification performance. However, this performance is influenced by resistance-level differences between the two measured cells. 



The shape-only experiments provide a more careful assessment of whether impedance-spectrum shape contains useful information.



Logistic Regression achieved a balanced accuracy of approximately 0.697 with shape-only features, while the tuned Random Forest achieved approximately 0.613.



These findings suggest that simpler models can perform well in this pilot study.



\## 7. Important Limitations



This study has these limitations:

* Only two measured cells were available, one for each class.
* The 142 observations are repeated measurements from these two cells, not 142 independent cells.
* Evaluation is performed using within-cell blocked cross-validation.
* The results do not establish generalization to previously unseen cells.
* The high performance of full-feature models may reflect differences between the two cells rather than a generalizable defect signature.
* Additional cells, defect types, and independent experiments are needed to validate the findings.



Therefore, the results should be interpreted as a pilot investigation rather than a validated PCFC defect-detection system.



\## 8. Reproducibility

* Google colab notebook containing the analysis and model implementation.
* MLflow experiment tracking records.
* Model outputs and evaluation results.
* EDA figures.
* Dataset fingerprint information.
* Predefined evaluation split indices.
* Python environment information.
* Reproducibility records and supporting scripts.



The random seed is 42.



The dataset SHA-256 fingerprint is:



52761218dc2ba9dea8e974894f6c34e773ff95c31e080b677530ee67c4065d91



The recorded environment includes Python 3.13.18, pandas 2.2.3, scikit-learn 1.6.1, and MLflow 3.18.0.



The GPU availability was not verified in the recorded runtime.



\## 9. Repository Contents

* CS5771-Final-Report\_Codes.ipynb` – Main project notebook.
* EDA\_figures - Exploratory data analysis figures.
* final\_models\_outputs - Model results, metrics, and evaluation outputs.
* MLflow\_tracking - Experiment tracking database and artifacts.
* reproducibility - Environment, dataset fingerprint, split indices, and run records.
* scripts/ Supporting scripts.
* README.md` – Project overview and documentation.
* REPRODUCIBILITY.md - Additional reproducibility instructions.



\## 10. Running the Project



To run the project:

1\. Clone or download this repository.

2\. Open the notebook in Google Colab.

3\. Install the required dependencies using the provided requirements file, if available.

4\. Ensure that the original dataset is available at the path expected by the notebook.

5\. Execute the notebook cells in order.



The experiment outputs and MLflow records are provided for reference and verification.



\## 11. Conclusion



This project demonstrates a pilot application of interpretable machine learning to EIS-based PCFC anode defect classification.



The results highlight the potential of impedance measurements for distinguishing between the two investigated anode conditions. However, they also show why careful evaluation design and independent-cell validation are necessary before making broader claims about defect detection.



The work provides a foundation for future studies using additional PCFC cells, more defect conditions, and improved generalization testing.



Project: CS 5771 – Machine Learning  

University: University of Idaho  

Repository: https://github.com/osumanumusah949-hub/CS5771-PCFC-EIS-Defect-Detection

