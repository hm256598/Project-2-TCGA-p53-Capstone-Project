# Project-2-TCGA-p53-Capstone-Project
TCGA and GTEx capstone analysis testing whether target gene expression responds to TP53 loss in human tumours

Project Question:
Does my assigned genes expression respond to loss of TP53 function in human tumours and if so in what direction?

Assigned Gene and Cancer Type: 
BAX - gene
STAD (stomach adenocarcinoma) - cancer

Answer:
BAX is lower in TP53-mutant stomach adenocarcinoma, median difference -0.096 on the log2 scale, p = 0.011 - consistent with BAX being switched on by p53 and losing that switch when p53 is lost however the effect is weaker than p21 which is -0.65.

Repository Contents:
01_cohort_table.ipynb - cleans the raw clinical/phenotype table and generates Table 1
02_p53_analysis.ipynb - Explores expression across cancer types, runs two group comparisons via a Mann-Whitney U function, produces the comparison figure and builds final answer

How to run the notebooks:
1. open the notebooks in Google Colab and save copies to Google Drive or open in VS code with the correct Python environment
2. in the setup cell at the top of each notebook, set the student id to your Sussex username and leave the #Check cells and setup cells unedited
3. run cells sequentially from top to bottom

Data acknowledgements
open-access data from TCGA
