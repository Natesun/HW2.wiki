Welcome to the HW2 wiki!
# **The goal of this study:**
In this analysis, I am trying to address the issue that whether there is a correlation between socioeconomic index and the number of affordable housing in Chicago area. To be specific, I will use a censor data from 2008-2012 regarding economic situation to compare another data from 2012-2015 regarding the unit number of affordable housing program.

## Appraoch of the problem: 
1.read the data and parse them into lists 
>status.csv=censorship data regarding the socioeconomic index, including income
>affordable.csv=affordable housing unit 

2. after creating two lists, I found there are some areas missing on that sheet, so I created two sets and found the difference and manually add the missing areas into that sheet, with 0 for the parameter
>parse.py = how to parse data
>transform.py = make to sets and found the missing area
>affordable2.csv = manually added the missing area with 0 for affordable housing unit number

3. After creating a new csv file with the same length and same orderI created two lists containing income and number of affordable housing units in the same order and same length. 
>affordable2.csv
>status.csv

5. I put these two lists into a scipy pearsonr test and got the r and p 
>pearsonr.py

6. I tried to do the unit test for my parsing data by confirming the length of my list is what i want, I also attempted to test the pearsonr test by choosing some known list and result
>pearsonr.py

### Drawback of the project:
I did not find the best way to write a proper code to parse my data, instead, I manually transformed my data. I will try to improve this skill next time 
*please ignore manual_calculation.py, that was my study process to code for the pearson's formula.

#### **Conclusion: **
From pearson's test, with r=0.19795112500667397 and p=0.084397024355638312, it is unlikely there is a correlation between income and the number of affordable housing in the area. In other words, when you go to an neighborhood with more affordable housing units, it does not imply this is a low income area based on the current study, likewise, from the current data, we can not assume poor people tend to live in affordable housing unit. 

The affordable housing program is a pretty new program, and there are almost 1/4-1/3 areas without any affordable housing in Chicago area (based on the current data), this might be the reason we get a significant small r value.