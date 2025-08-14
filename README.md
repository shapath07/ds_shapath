## Project Overview

This project analyzes historical trading data and fear/greed index data to understand trader behavior during different market sentiment periods. It aims to identify patterns in leverage usage, profitability, and risk-adjusted returns based on sentiment, and to segment traders into distinct groups based on their behavior.

## Setup Instructions

1. Open the Notebook: Open the trader\_behavior\_analysis.ipynb notebook in Google Colab.  
2. Mount Google Drive: The notebook requires access to data stored in your Google Drive. Ensure you have mounted your Google Drive by running the cell that contains from google.colab import drive and drive.mount('[/content/drive](https://colab.research.google.com/drive/1Mz5eD1L6tUnEwsOvQ3o4484Qa0TFsbu6?authuser=1#)'). Grant the necessary permissions when prompted.  
3. Data Placement: Make sure the fear\_greed\_index.csv and historical\_data.csv files are placed in the specified directories within your Google Drive:  
   * fear\_greed\_index.csv: /content/drive/MyDrive/ds\_shapath/csv\_files/Data files/fear\_greed\_index.csv  
   * Historical\_data.csv: /content/drive/MyDrive/ds\_shapath/csv\_files/Data          files/historical\_data.csv  
4. Run All Cells: Execute all the code cells in the notebook sequentially. This will load the data, perform the analysis, and generate the output files.

## Dataset Sources

* fear\_greed\_index.csv: This dataset contains historical data on the fear and greed index, including the date, index value, and sentiment classification (e.g., Fear, Greed, Neutral).  
* historical\_data.csv: This dataset contains historical trading data, including information about individual trades, trader accounts, position sizes, profits/losses, and timestamps.

## Notebook Description

The trader\_behavior\_analysis.ipynb notebook performs the following steps:

1. Data Loading: Loads the fear\_greed\_index.csv and historical\_data.csv files into pandas DataFrames.  
2. Data Preprocessing and Feature Engineering: Merges the two dataframes based on date, converts timestamp columns to datetime objects, calculates daily average leverage, and categorizes sentiment based on the fear/greed index.  
3. Profitability Analysis: Calculates the total profitability (Closed PnL) for each sentiment class.  
4. Risk-Adjusted Returns: Calculates risk-adjusted returns for each trader using the Sharpe Ratio, both overall and per sentiment class.  
5. Trader Segmentation: Analyzes trader behavior during 'Fear' and 'Greed' periods by calculating total PnL and average leverage for each trader in these periods.  
6. Pattern Identification: Examines correlations between total PnL and average leverage during 'Fear' and 'Greed' periods and summarizes the observed patterns.  
7. Clustering: Applies KMeans clustering to group traders based on their behavior (PnL and leverage) during 'Fear' and 'Greed' periods.  
8. Output Saving: Saves the generated dataframes (containing analysis results) as CSV files and the generated plots (visualizing cluster characteristics) as PNG files to specified directories in Google Drive.

## Double-check:

*  Google Colab links are accessible: Ensure that the link to the Google Colab notebook is publicly accessible or shared appropriately.  
*  GitHub repo matches the required structure: If hosted on GitHub, verify that the repository structure is organized as required, including the placement of data files if they are part of the repository.
* Google Colab Notebooks
- [notebook_1.ipynb](https://colab.research.google.com/drive/your_link_here)
- [notebook_2.ipynb](https://colab.research.google.com/drive/your_link_here)

---


