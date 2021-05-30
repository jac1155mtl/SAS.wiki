## References 
- [Good Programming Practice Guidance](https://advance.phuse.global/display/WEL/Good+Programming+Practice+Guidance) by PHUSE
- [Defensive programming techniques](https://www.lexjansen.com/phuse/2006/po/PO08.pdf) by John Woods and Jennie McGuirk
- [Basic Defensive Programming Techniques](https://www.lexjansen.com/pharmasug/2007/po/PO15.pdf) by Baoxian Lan and Daniel Tsui
- [Defensive Coding by Example](http://www.misug.org/uploads/8/1/9/1/8191072/nbrucken_dlevy_defensive_programming.pdf) by Nancy Brucken and Donna E Levy
- [The Art of Defensive Programming: Coping with Unseen Data](https://www.sas.com/content/dam/SAS/support/en/sas-global-forum-proceedings/2018/1791-2018.pdf) by Philip R Holland
- [Defensive Programming, Avoiding the Big Mistakes](https://www.lexjansen.com/pharmasug/2014/BB/PharmaSUG-2014-BB19.pdf) by David Franklin

## General checks
- check for missing values
- [check for duplicates](https://github.com/jac1155mtl/SAS/blob/main/Macros/checkdups.sas)
- make backup copy of program before updates
- there should be no duplicates when using PROC COMPARE
- check for unusual values (e.g. in sex, Age, birthdays, ID variables)
- check for missing values in variables that should not have missing values (e.g. sex, age, birthdays, ID variables)
- look at categories of categorical variables
- look at values/range of numeric variables