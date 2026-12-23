# Data Science Teaching Portfolio — Dr. Krish Sabapathy

University mathematics and computing educator with 25+ years of teaching, including classes of about 450 students, now teaching data science. PhD in Computing; Data Science & AI Specialist Advanced Diploma with Honours. This portfolio holds my own course designs, labs and assessments for undergraduate data science, built on Canadian open data.
💼 [LinkedIn](https://linkedin.com/in/krish-sabapathy) · ✉️ krishnasaba2018@gmail.com

---

## Start here

| Course | What's ready to view |
|---|---|
| **An Introduction to Data Science Methods** (STATS 2DA3-style, R) | [Lab 1: Exploring Canada's labour market with R](courses/STATS-2DA3/lab-01-labour-force-data/) — import, tidy, visualise and predict with Statistics Canada data, with questions and a marking rubric |
| **Data Science Methods** (STATS 3DA3-style) | [Course outline](courses/) · [Syllabus](syllabi/) |
| **Introduction to Data Science Theory** (STATS 3DS3-style) | [Course outline](courses/) · [Syllabus](syllabi/) |

**Applied projects used as teaching case studies**

- [Student performance analysis](projects/01-student-performance-analysis/notebooks/Student_Performance_Analysis.ipynb): regression and pass/fail classification on synthetic teaching data, with baselines, cross-validation and student tasks.
- [Canadian unemployment analysis and forecasting](https://nbviewer.org/github/sabakrish/canada-unemployment-analysis/blob/main/canada_unemployment_analysis.ipynb): regression and classification on Labour Force Survey data, with a time-based train/test split.
- [SmartRetail data pipeline and dashboard](https://github.com/sabakrish/smartretail-databricks-pipeline/blob/main/README.md): Databricks pipeline with 12 automated data-quality checks and a Power BI dashboard.

---

## How I teach data science

- **Real, local data.** Students work with Statistics Canada and Ontario open data, so every result means something to them.
- **The whole workflow, every time.** Each lab runs import → tidy → summarise → visualise → model → communicate, in a reproducible R Markdown or Jupyter report.
- **Mathematics behind the methods.** Students learn why a method works (linear algebra, optimisation, numerical methods), not only which function to call.
- **Honest evaluation.** Models are always compared with a simple baseline and tested on data they have not seen.
- **Clear, transparent assessment.** Every assignment comes with a rubric that students see before they start.

---

## Repository contents

| Folder | Contents |
|---|---|
| [`courses/`](courses/) | Labs, lecture notes and worked examples, organised by course |
| [`syllabi/`](syllabi/) | Sample course outlines with weekly schedules and assessment weights |
| [`assignments/`](assignments/) | Assignments and project briefs |
| [`assessment/rubrics/`](assessment/rubrics/) | Marking rubrics |
| [`curriculum/`](curriculum/) | Program-level curriculum design and learning-outcome maps |
| [`projects/`](projects/) | Student project ideas built on open data |
| [`resources/`](resources/) | Setup guides and reference sheets for R and Python |

## Running the materials

- **R labs:** install R and RStudio, run `install.packages(c("tidyverse", "cansim"))`, open the `.Rmd` file and click **Knit**.
- **Python notebooks:** `pip install -r requirements.txt`, then open the notebook in Jupyter or VS Code.

Full assignment solutions are available to instructors on request.

---
**Sources:** Topic coverage was informed by published Canadian course descriptions, listed in [Curriculum References](curriculum/CANADIAN-CURRICULUM-REFERENCES.md).
*All materials are my own work and are not institutional coursework. Course codes such as STATS 2DA3 indicate the McMaster course each design is aligned with. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Statistics Canada data are used under the Statistics Canada Open Licence.*
