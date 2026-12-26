# Student exercise circuit

[Open in Colab](https://colab.research.google.com/github/mahernandezg/manoxco-student-exercise-template/blob/main/notebooks/manoxco_exercise.ipynb)

This public template contains only deterministic synthetic data. Create a private repository from this template, then open the notebook. Run its setup and download cells; they verify the sample checksum. Implement the segment aggregation in the solution cell, run the self-check, and export `submission/solution.json`. Copy the exported file into your repository and open a pull request from your submission branch. Give the course administrator the repository and PR number using the agreed private channel. Never add credentials or personal data.

For each segment, count rows and sum integer revenue in cents. Submit exactly `{"segments": {"alpha": {"count": 0, "revenue_cents": 0}, "beta": {"count": 0, "revenue_cents": 0}, "gamma": {"count": 0, "revenue_cents": 0}}}`, replacing zeros with your results. The starter file intentionally fails. The local self-check validates shape and totals; the trusted evaluation is separate and requires human review.
