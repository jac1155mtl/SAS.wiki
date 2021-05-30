# SAS QC Checklist

Reference: https://advance.phuse.global/display/WEL/Good+Programming+Practice+Guidance

- check for missing values
- [check for duplicates] (https://github.com/jac1155mtl/SAS/blob/main/Macros/checkdups.sas)
- make backup copy of program before updates
- there should be no duplicates when using PROC COMPARE
- check for unusual values (e.g. in sex, Age, birthdays, ID variables)
- check for missing values in variables that should not have missing values (e.g. sex, age, birthdays, ID variables)
- look at categories of categorical variables
- look at values/range of numeric variables