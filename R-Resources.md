1. [`dplyr`](#dplyr)
2. [R techniques](#r-techniques)
3. [Links for learning R](#links-for-learning-r)

#### `dplyr`:

- Five main verbs for data manipulation:

  - `filter()`: pick observation based on their values 

  - `arrange()`: reorder rows

  - `mutate()`: create new variables as a function of existing variables

  - `summarize()`: collapse many values down to a single summary

- These can all be used as a function of the entire dataframe / tibble OR group-wise:

  - `group_by()`: changes the scope of following function from operating on the entire dataset to operating on it group-by-group. 

- Each of these functions work similarly:

  - First argument of the function is always the data frame.

  - Subsequent arguments describe what to do with the data frame, using the variable names without quotes

  - Result in a new data frame

- Useful creation functions:

  - `x / sum(x)`: proportion of the total

  - `y - mean(y)`: difference from the mean

  - `(n())`: to count, or `(sum(!is.na(x)))`: to count nonmissing values

  - `quantile(x, 0.25)`: find value of x that is greater than 25% of the values (and less than 75%)

- Useful wrangling functions:

  - `na.rm = TRUE`: drop NA rows

- Useful operators:

  - `%>%` pipe operator, hotkey: `command+shift+M`: use this instead of creating intermediate-step variables, useful to read this symbol as “then”

#### R techniques:

- Get Reliability Metrics in R (Studio):

  - [Intraclass Correlation](https://rdrr.io/cran/psy/man/icc.html)

  - [Cohen's Kappa](https://rdrr.io/cran/psy/man/icc.html)

- Measure duration of every `.wav` file in a directory 

  - [here](https://marce10.github.io/warbleR/reference/wavdur.html)

- [Power analysis in R](https://github.com/selmling/Analytics-and-Data-Exploration/wiki/Power-Analysis-in-R)

#### RStudio themes and fonts:

- [ththeme-editor](https://tmtheme-editor.herokuapp.com/#!/editor/theme/Wildlife%20-%20Day)

- [Fira Code iScript](https://github.com/kencrocken/FiraCodeiScript)

#### Links for learning R:

- [What is R Studio?](https://www.youtube.com/watch?v=riONFzJdXcs)

- [Import Data in R (Studio)](https://www.datacamp.com/community/tutorials/r-data-import-tutorial#txt)

- [Install Packages in R (Studio)](https://www.r-bloggers.com/installing-r-packages/)

- [Get Basic Descriptives in R (Studio)](https://www.youtube.com/watch?v=_V8eKsto3Ug&t=3349s)

- [Subset your Data in R (Studio)](https://www.youtube.com/watch?v=ahTLpzTIJNE)

- Sanity check your R code results with Microsoft Excel:

  - [Excel formulas](https://www.youtube.com/watch?v=Jl0Qk63z2ZY&ab_channel=KevinStratvert)

  - [Conditional Excel formulas](https://www.excel-easy.com/examples/averageif.html)