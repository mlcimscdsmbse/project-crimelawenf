# Crime and law enforcement project

### Causal Inference and Machine Learning. MSc in Data Science Methodology. Barcelona School of Economics.

Project idea borrowed from the articles by Cornwell and Trumbull (1994),
and Baltagi (2006).

## Description

In this project you should attempt to conduct a causal analysis of
data collected by the study of Cornwell and Trumbull (1994), where
they study the effect of economic factors and law enforcement on crime
rates. These data were re-analized by Baltagi (2006), where you can find
more details about the data and the variables involved. One of the
possible causal questions to answer is whether deterrent factors such as
arrest or conviction rates have a significant effect on crime rates, once
economic factors are controlled for. You can also explore other causal
questions that you may find interesting.

In this repo you will find two versions of the data. The original data
published by Cornwell and Trumbull (1994) is in the file `crime_original.csv`,
with a description of the variables in the file `codebook_original.txt`. The
other version of the data is in the file `crime_CRAN_plm.csv`, which is
the version of the data used by Baltagi (2006) and available in the R/CRAN
package `plm`. The description of the variables in this version of the data is
in the file `codebook_CRAN_plm.txt`. You can use either of the two versions of
the data, or both of them if you want to compare results.

## Deliverables

You should write your analysis in an R Markdown or Python notebook, intertwining
text and code to facilitate the understanding of the analysis steps and their
reproducibility. You should include the source code of the notebook as well as
the HTML output file of that notebook, along with all the files involved in the
analysis. The resulting HTML output should have the form of a report with the
following sectioning:

* Front matter (title of the project, name of the authors, date)
* Abstract (no more than 200 words summarising the question and findings)
* Introduction (explaining the data and the question addressed)
* Results (the whole analysis of the data, intertwining explanations with code
  and display items -tables and/or figures)
* Discussion (wrap up what your found and discuss limitations of the data or
  the approach you followed, and how would you improve the analysis and/or the
  addressing of that question)

Failing in any of these formal aspects will penalize the grade.

## Submission procedure

This project has to be submitted using
[GitHub Classroom](https://classroom.github.com). This
means that you should have cloned the GitHub repo of this project
from the organization account for CIML in the corresponding academic
year at https://github.com/MLCIXX using the submission link
provided through Google Classroom.

Once you have cloned this GitHub repo, then you can work on it in
your local disk and _push_ your changes whenever you like, but make
sure that you have pushed the last version of your assignment before
the deadline; consult the Google Classroom if you are unsure about
the deadline. There is no _submit_ button or any other specific
submission procedure or action than just pushing your changes to your
GitHub assignment repo. When correcting the assignment, the version
available at the deadline will be retrieved. If the last update to
the repo is posterior to the deadline, then the mark of the
assignment will have a penalty.
