# AI-Based Job Matching System

Matches job seekers with employers in Algeria by comparing skills, years of experience, salary expectations,
job type and location, then compares four AI strategies on the same problem.

Team project for the Introduction to AI course at ENSIA (spring 2025).

## Approaches

The notebook has one pair of cells per approach: the first runs the search, the second plots the results.

| Approach | Idea |
|---|---|
| Greedy search | For each job, picks the best-scoring seeker still available. Fast, used as the baseline. |
| Genetic algorithm | Evolves whole sets of assignments, with fuzzy matching of skills and job titles. |
| A* search | Searches assignments with a heuristic estimate of the score still reachable. |
| Constraint satisfaction | Models the hard constraints (skills, salary, location) and solves them with Google OR-Tools CP-SAT. |

Location costs use the distances between Algeria's wilayas.

## Data

- [`Data_Job_Seekers.json`](Data_Job_Seekers.json): 225 synthetic job seeker profiles (skills, experience,
  salary range in DZD, preferred locations, desired jobs). The profiles are made up for the project.
- `Data_Employers.json` and `Data_algeria_wilaya_distances.json` are also needed by the notebook but are not
  included in this repository yet.

## Run it

Open [`ai_job_matching_system.ipynb`](ai_job_matching_system.ipynb) in Google Colab, run the first cell to
install `ortools`, upload the three data files when the upload cell asks for them, then run each approach's
pair of cells. `matplotlib` is needed for the plots.
