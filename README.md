# SWYNEX Bioinformatics Internship \- Task 03

## Project Title

Visualize Patterns in Gene Expression Data

## 1\. Project Overview

This project explores gene expression patterns across two conditions:

- Control  
- Comparison

The analysis uses normalized gene expression values (CPM) generated during Task 02\. Boxplots, violin plots, and a barplot were created to visualize expression distributions and group-level summaries.

This is an educational exercise using synthetic practice data. The visualizations are descriptive and do not establish causation or biological significance.

## 2\. Dataset and Data Provenance

- Original input: `practice-data.csv`  
- Data dictionary: `data-dictionary.csv`  
- Normalized input: `normalized_gene_expression.csv`  
- Data provider: SWYNEX Technologies (supplied internship practice materials)  
- Dataset type: Synthetic / fictional educational data  
- Records: 160  
- Conditions: 85 control and 75 comparison

No external biological dataset or real patient information was used.

Formal licence details were not included in the supplied materials. Redistribution permissions were not independently established.

## 3\. Tools and Technologies

- Google Colab  
- Python 3.13.18  
- Pandas 2.2.3  
- NumPy 2.4.6  
- Matplotlib  
- Seaborn 0.13.2

## 4\. Workflow

1. Imported the required Python libraries.  
2. Mounted Google Drive.  
3. Loaded the normalized expression dataset from Task 02\.  
4. Inspected dataset structure, data types, and condition distribution.  
5. Checked for missing values, duplicate rows, negative CPM values, and non-numeric CPM values.  
6. Generated three visualizations.  
7. Performed three validation tests.  
8. Saved the plots and validation results.

## 5\. Normalization

The input dataset contains CPM-normalized expression values calculated in Task 02\.

CPM \= (Raw Count / Library Size) × 1,000,000

## 6\. Visualizations

### Boxplot

`Task03_Boxplot_Expression_by_Condition.png`

Displays the distribution, median, quartiles, and potential outliers of normalized expression across conditions.

### Violin Plot

`Task03_Violin_Expression_by_Condition.png`

Displays the distribution shape and density of normalized expression values across conditions.

### Barplot

`Task03_Barplot_Mean_Expression_by_Condition.png`

Compares mean normalized expression between conditions with standard deviation error bars.

## 7\. Descriptive Results

| Condition | Count | Mean CPM | Median CPM | Minimum CPM | Maximum CPM |
| :---- | ----: | ----: | ----: | ----: | ----: |
| Comparison | 75 | 10774.07 | 8791.74 | 108.26 | 35446.56 |
| Control | 85 | 10110.16 | 7584.48 | 383.44 | 43535.54 |

The comparison group has a higher mean and median CPM than the control group. However, the control group has a higher maximum value.

The distributions show considerable variability and overlap. These observations are descriptive only and do not establish statistical significance or causation.

## 8\. Validation Results

| Test ID | Test Case | Expected Result | Observed Result | Status |
| :---- | :---- | :---- | :---- | :---- |
| T01 | Normal input | Normal input validation successful | Normal input validation successful | PASS |
| T02 | Missing or empty input | Empty dataset detected | Empty dataset detected | PASS |
| T03 | Constraint violation | Negative CPM values detected | Negative CPM detected | PASS |

All three validation tests passed.

Detailed results are available in `Task03_Validation_Results.csv`.

## 9\. Data Quality Checks

- Dataset contains 160 rows and 6 columns.  
- No missing values were detected.  
- No duplicate rows were detected.  
- No negative CPM values were detected in the original dataset.  
- All CPM values were numeric and finite.  
- Two condition categories were identified.

## 10\. Limitations

- The dataset is synthetic and intended for educational purposes.  
- CPM normalization does not correct for gene length, composition bias, or batch effects.  
- No differential expression or statistical significance testing was performed.  
- The analysis does not establish causal relationships.  
- No clinical or experimental conclusions should be drawn from these results.

## 11\. Project Outputs

- Three visualization PNG files.  
- `Task03_Validation_Results.csv`  
- Google Colab notebook containing the analysis and validation code.

## 12\. Reproducibility

The analysis was performed in Google Colab using Python and the libraries listed above.

The notebook uses the normalized dataset generated in Task 02\. The required input file, `normalized_gene_expression.csv`, is included in the project repository so that reviewers can reproduce the analysis.

The original practice dataset and data dictionary are also retained for reference.

The notebook may require updating the input file path when run outside the original Google Drive environment.