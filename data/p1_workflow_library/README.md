# Workflow Library (Project 1: Automate One Task)

Three datasets, 40 invented items each. **Read the Appendix of the Project 1 brief (`Project1_Brief.docx`, on Moodle) before choosing.** It describes each dataset's company and setting, who does the task today, the starting volume, what the model should return, what counts as correct, and what to think about when choosing.

| File | Task | Suggested JSON keys |
|---|---|---|
| `product_reviews.csv` | Sentiment and main topic of a product review (Northwind Outfitters) | `sentiment`, `main_topic` |
| `meeting_notes.csv` | Action items ("Owner: task") from meeting notes | `action_items` (list), `n_action_items` |
| `job_posting_skills.csv` | Required skills from a job posting | `required_skills` (list) |

Each file has one `id` column. Match model outputs to items by `id`.

**All data is synthetic.** Companies, people, products and messages are invented. Any resemblance to real ones is coincidence, and no real personal data is used.
