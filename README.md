### EX9 Preprocessing on Twitter Data using Rapidminer
### NAME: Mohanaprabha D
### REG NO: 212225040254
### DATE: 07.12.2026
### AIM: To implement preprocessing technique on Twitter Data using Rapidminer
### Description: 
<div align = "justify">
RapidMiner provides data mining and machine learning procedures including: data loading and transformation (ETL), data preprocessing and visualization, 
predictive analytics and statistical modeling, evaluation, and deployment. RapidMiner is written in the Java programming language. 
RapidMiner provides a GUI to design and execute analytical workflows. Those workflows are called “Processes” in RapidMiner and they consist of multiple “Operators”. 
Each operator performs a single task within the process, and the output of each operator forms the input of the next one. Alternatively, the engine can be called from 
other programs or used as an API. Individual functions can be called from the command line. 
RapidMiner provides learning schemes, models and algorithms and can be extended using R and Python scripts.

### Procedure:
1) ***Import Twitter data:*** Import the Twitter data into RapidMiner. You can do this by selecting the appropriate
data source operator, such as "Read Excel" or "Read CSV," and specifying the location of your Twitter data
file.
2) ***Preprocess data:*** Preprocess the imported data to clean and prepare it for text processing. Use the following
operators for preprocessing:
    <p>a. Tokenize: Split the text into individual words or tokens.
    <p>b. Transform Cases: Convert the text to lowercase or uppercase to ensure consistency.
    <p>c. Remove Stopwords: Remove common words that do not provide much meaningful information.
    <p>d. Remove Special Characters: Eliminate special characters, such as punctuation marks or symbols.
    <p>e. Remove Numbers: Exclude numeric values from the text.
3) ***Stemming:*** Apply stemming to reduce words to their root forms. You can use operators like "Stem (Porter)"
for this purpose.


### Output:
<img width="1248" height="696" alt="Screenshot 2026-12-07 142846" src="https://github.com/user-attachments/assets/9a57569d-271b-4ac1-a409-be84302385b5" />

<img width="1247" height="701" alt="Screenshot 2026-12-07 142902" src="https://github.com/user-attachments/assets/73b5f687-c55c-483b-b038-4034e0983fd8" />

<img width="1090" height="697" alt="Screenshot 2026-12-07 142925" src="https://github.com/user-attachments/assets/268afa1a-71ca-4de6-8277-7ed48c1948b7" />


### Result:
Thus, the preprocessing of Twitter data was successfully implemented using RapidMiner. The raw Twitter data was cleaned and transformed through tokenization, case transformation, token filtering, stopword removal, and stemming. The processed data was obtained successfully for further text mining and analysis.
