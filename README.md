# Assignment 3: Research Project

[Versión en español](README.es.md)
![Neural network](assets/cover.webp)

This assignment is done in **groups of 3 or 4 students**.

To complete this graded assignment, you must develop an implementation using one of the datasets listed at the end of this document, depending on the type of application you wish to build.

## Possible Approaches

You must choose **one** of the following approaches:

- Implementation of **one** of the networks proposed in the **last 7 years** (they may have been mentioned in class).
- Use of **transfer learning** with **3 different networks** proposed in the **last 5 years**.

## Use of Third-Party Code

- Third-party code may be used (this does **NOT** include LLMs).
- Code from projects that directly use the chosen dataset **may not** be used (this will be **penalized**).
- Properly citing any code sources used is recommended.

## Deliverables

For both approaches, you must submit:

1. The **code** used.
2. A **report** including:
   - Information about the chosen topic.
   - The development process.
   - A comparison of results between the selected models, if applicable, or simply the presentation of results.
3. **Slides** in `.pptx` or `.pdf` format (submitted beforehand) for the in-class presentation.

## Presentation

- Duration: **4 minutes per team member**, plus **5 additional minutes** for questions.
- Each member is individually assessed on: command of the topic, clarity of explanations, and time management.

## Grading

| Part | Points | Type | Weight in the final course grade | Category |
|------|:------:|------|:--------------------------------:|----------|
| Presentation | 4 | Individual | 10 % | Class participation |
| Code and report | 6 | Group | 15 % | Assignments and projects |

## Datasets for the Implementation

| Task | Topic | Dataset |
|------|-------|---------|
| Classification | Human actions | CRCV (Center for Research in Computer Vision, University of Central Florida, ucf.edu) |
| Segmentation | 3D medical diagnosis (**select only one tumor type**) | Medical Segmentation Decathlon |
| Detection and classification | Different topics | Dark Image Dataset |
| Generation | Video games | Downloads – Pokédex (veekun) |

> All datasets are labeled.

# Get started
 - Download the source code for this repository.
 - Download the dataset (https://drive.google.com/file/d/1BHmPgu8EsHoFDDkMGLVoXIlCth2dW6Yx/view) and put it into the working repository, in the same level as the **"main.py"** file.
 - (Recomended): create a venv and download the required packages listed in the **"requirements.txt" file.** ($$ pip install -r "requirements.txt")