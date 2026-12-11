Government Spending and Education Analysis
DATA 3301 - Introduction to Data Science
Team: Burgers
Members: Myanh Nguyen and Robert Lively

ABOUT THE PROJECT

For this project, we wanted to better understand the relationships between government spending, education costs and fourth-grade reading performance. We experimented with different models, feature combinations and training and testing splits to see how useful our data were for making predictions.

PROJECT FILES

Burgers-FinalProject.ipynb
    Our main notebook containing data cleaning, exploratory data analysis,
    predictive models, visualizations, findings and conclusions for all four
    of our predictive questions.

myanh-test-files/
    Contains the data used for our nationwide and California reading
    performance analyses.

    student-reading-levels.Xls
        NAEP fourth-grade reading scores by jurisdiction and assessment year.
        We use the average scale score as our target variable.

    hstpov19.xlsx
        Census population and poverty data by state and year. We use the
        population and poverty rate columns.

    CPI-U-02-25.html
        Annual CPI-U data from the Bureau of Labor Statistics. We use this
        to adjust federal revenue and spending per pupil for inflation.

    funding/
        Census public education finance files for the reading assessment years.
        We extract total, federal, state and local revenue and spending per
        pupil from each file.

        funding-2003.xls, funding-2005.xls, funding-2007.xls,
        funding-2009.xls, funding-2011.xls, funding-2013.xls,
        funding-2015.xls, funding-2017.xls, funding-2019.xls,
        funding-2022.xlsx, funding-2024.xlsx

    pupil-teacher-ratio/
        NCES Digest of Education Statistics files containing pupil-teacher
        ratios. We combine the tables, align the school years with the
        reading assessment years and remove duplicate state-year observations.

        digest-2008.xls, digest-2015.xls, digest-2017.xls,
        digest-2020.xls, digest-2023.xlsx, digest-2024.xlsx

    Additional student-reading-levels file
        An additional reading data file is included in this folder. The main
        notebook reads student-reading-levels.Xls rather than this extra file.

ds-government-spending/
    Contains the data and supporting code for our CPI and government
    outlays analyses.

    cpi-u.xlsx
        Combined monthly CPI data from the Bureau of Labor Statistics.
        We use selected education and college-related expenditure categories
        to predict government outlays and reading performance. For the reading
        analysis, we combine monthly values into annual averages.

    MonthlyReceiptsOutlaysDeficitSurplus.xls
        Monthly U.S. Treasury data on government receipts, outlays, deficits
        and surpluses. We use the period and outlays columns to predict
        government spending one and two months ahead.

requirements.txt
    Lists the Python libraries needed to run our main notebook.

README.txt
    Describes our project files and how to run them.

explorations/ 
    These are the notebooks and code from earlier approaches that we tried.
    They are included for reference and are not needed to run the main notebook.

HOW TO RUN THE PROJECT

1. Download or clone the repository and open the DATA3301 project folder.
2. Keep both data folders in their original locations next to
   Burgers-FinalProject.ipynb, since the notebook uses relative file paths.
3. Install the required libraries by running this command in the terminal:

   python -m pip install -r requirements.txt

4. Open Burgers-FinalProject.ipynb in Jupyter Notebook or VS Code and select
   the Python environment where the libraries were installed.
5. Restart the kernel and run all cells from top to bottom. The main
   notebook uses the provided data files, including the combined cpi-u.xlsx.
   The original CPI preparation code is kept for reference.

INTERACTIVE VISUALIZATION

Our interactive visualization allows users to change the training years and features used in our nationwide reading performance model. We wanted users to be able to see how these decisions affect our predictions and evaluation metrics. This visualization requires an active Python kernel to retrain the model. The exported HTML report can be viewed in a browser, but it does not have a live Python kernel for retraining.
