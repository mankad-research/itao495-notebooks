# ITAO 495: AI Models and Agents for Business

Colab notebooks, project templates and practice data for **ITAO 495, AI Models and Agents for Business**, an undergraduate course at the NC State University Poole College of Management (Spring 2027).

**Faculty:** Shawn Mankad

The notebooks are hands-on labs. You call real language models from code, build small tools and agents, and then test how well they hold up. Three labs (Sessions 4, 6 and 22, Lab 1) are interactive web pages instead: they open in your browser, with no Colab and no key. No coding background is assumed. Notebook 1 sets you up, and Notebook 2 teaches the Python you need. Notebook 2 also has a translation sheet for students who already know R, and a 15-problem practice set that checks your answers.

## Quick start

1. **Open a notebook in Colab.** Click an "Open in Colab" button in the tables below. You need a Google account.
2. **Set up your Groq key once.** Most labs call a model through Groq. Notebook 1 walks you through creating a free API key and storing it in Colab Secrets under the name `GROQ_API_KEY`, with Notebook access turned on. Colab then remembers it for every notebook.
3. **Run the cells from top to bottom.** Click the play button next to a cell or press Shift + Enter. If anything looks stuck, choose **Runtime, then Restart session**, and run again from the top.
4. **Save your own copy.** Colab cannot save changes back to this repository. Use **File, then Save a copy in Drive** to keep your work.

The notebooks are written for Colab's standard free runtime. No GPU is needed.

## Lab pages (open in your browser)

These labs are business arithmetic, not model calls, so they run as web pages: move the sliders and watch the decision change. Your answers stay in your browser; use the Copy or Download button at the end to keep them.

| Session | Lab | Open |
|---|---|---|
| 4 | The Economics of Cheap Prediction (fraud thresholds) | [Open the lab](https://mankad-research.github.io/itao495-notebooks/labs/S04_Lab_Economics_of_Prediction.html) |
| 6 | Klarna: When Does the AI Actually Save Money? | [Open the lab](https://mankad-research.github.io/itao495-notebooks/labs/S06_Lab_Klarna_Escalation_Economics.html) |
| 22 | Lab 1: Audit by Group, Accuracy for Whom? | [Open the lab](https://mankad-research.github.io/itao495-notebooks/labs/S22_Lab_Audit_by_Group.html) |

## Notebooks by session

Sessions that are not listed do not have a notebook in this repository.

| Session | Notebook | Open |
|---|---|---|
| 1 | Setup and First Contact | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S01_Notebook1_Setup_Diagnostics.ipynb) |
| 2 | Python for Business Readers (with an R bridge and a practice set) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S02_Notebook2_Python_for_Business.ipynb) |
| 5 | Build It, Break It, Audit It | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S05_Notebook5_Build_Break_Audit.ipynb) |
| 6 | Klarna: When Does the AI Actually Save Money? (optional: the code behind the Session 6 lab page) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S06_Notebook6_Klarna_Escalation_Economics.ipynb) |
| 9 | Colab Is a Rented Computer | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S09_Notebook9_Colab_Rented_Computer.ipynb) |
| 10 | Anatomy of an API Call | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S10_Notebook10_API_Anatomy.ipynb) |
| 11 | 11a: Giving AI "Hands": Tool Calling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S11_Notebook11a_Tool_Calling.ipynb) |
| 11 | 11b: Build and Call an MCP Server | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S11_Notebook11b_MCP_Server.ipynb) |
| 12 | Inside the Black Box | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S12_Notebook12_Inside_the_Black_Box.ipynb) |
| 13 | Fine-Tuning and RLHF: Shaping Model Behavior | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S13_Notebook13_FineTuning_RLHF.ipynb) |
| 15 | 15a: Workflows Before Agents (five patterns in plain Python) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S15_Notebook15a_Workflow_Patterns.ipynb) |
| 15 | 15b: Building an Agent Loop From Scratch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S15_Notebook15b_Agent_Loop.ipynb) |
| 16 | Prompt Engineering Practicum | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S16_Notebook16_Prompt_Engineering.ipynb) |
| 17 | Embeddings: Teaching a Computer What "Similar" Means | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S17_Notebook17_Embeddings_Retrieval.ipynb) |
| 18 | Build a RAG System on a Real Filing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S18_Notebook18_RAG_System.ipynb) |
| 19 | Skills Files and AGENTS.md: A Working Harness | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S19_Notebook19_Skills_AGENTS_md.ipynb) |
| 21 | Hallucination Probe | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S21_Notebook21_Hallucination_Probe.ipynb) |
| 22 | 22a: Audit by Group: Accuracy for Whom? (optional: the code behind the Session 22 lab page) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S22_Notebook22a_Audit_by_Group.ipynb) |
| 22 | 22b: What "Learning From Data" Actually Means (Overfitting) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S22_Notebook22b_Overfitting.ipynb) |
| 22 | 22c: Prompt Sensitivity | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S22_Notebook22c_Prompt_Sensitivity.ipynb) |
| 22 | 22d: Explainability: Can You Tell the Customer Why? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S22_Notebook22d_Explainability.ipynb) |
| 23 | A Mini Evaluation Harness | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S23_Notebook23_Eval_Harness.ipynb) |
| 24 | 24a: Injection Sandbox: Attacking a Toy Agent (Safely) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S24_Notebook24a_Injection_Sandbox.ipynb) |
| 24 | 24b: Enterprise Guardrails: Answer Only When the Sources Support It | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S24_Notebook24b_Enterprise_Guardrails.ipynb) |

## Project templates

| Project | Template | Open |
|---|---|---|
| Project 1 | Run One Task on 40 Items | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/projects/P1_Template.ipynb) |
| Project 2 | Build and Test a Grounded Assistant (RAG) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/projects/P2_Template.ipynb) |
| Project 3 | Probe Runner and Results Summary | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/projects/P3_Template.ipynb) |

Each template runs as is on a small built-in sample, so you can see the whole pipeline work before you use your own data.

## Data for the projects

All project data is synthetic. Companies, people, products and messages are invented.

| Folder | What is in it | Used by |
|---|---|---|
| `data/p1_workflow_library/` | Six datasets of 40 items each (support emails, product reviews, expenses, meeting notes, sales leads, job postings), plus a README that explains each one | Project 1 |
| `data/p2_corpora/` | Three fictional document sets (an HR policy handbook, a university department handbook and a product manual), an example test set, and a README | Project 2 |
| `data/p3/` | `Probe_Bank.csv`, 40 probes in four risk areas, and `Probe_Bank_README.md`, which explains how to use it | Project 3 |
| `data/s02/` | `sales_orders.csv`, 240 invented orders. Notebook 2 reads it straight from GitHub, so there is nothing to download | Notebook 2, Exercise 4b |

To use a file in Colab, open it on GitHub, click the **Download raw file** button, and then upload it when the notebook asks (or drag it into the Files panel on the left side of Colab). To get everything at once, use **Code, then Download ZIP** at the top of this page.

## Good to know

- **First runs can be slow.** Notebooks 12, 13, 17 and 18, and the Project 2 template, install packages and download small open models (`distilgpt2` and `all-MiniLM-L6-v2`) the first time. Allow a few minutes.
- **Notebook 18 downloads a public filing.** It fetches Apple's 2023 annual report (10-K) when it runs. If the download fails, the notebook tells you how to upload the PDF yourself.
- **Notebook 11b pins an exact version** of the MCP library (`mcp==1.30.0`) so the code keeps working. Leave the pin as it is.
- **Models and limits change.** If you see `model_decommissioned` or a rate-limit error, the troubleshooting table at the end of Notebook 1 explains the fix.

## Keys and safety

- Treat your API key like a password. Keep it in Colab Secrets. Never paste it into a notebook cell, a file or a GitHub commit.
- If a key is ever exposed, delete it at https://console.groq.com and create a new one.
- Notebook 24a and Project 3 involve attacking and auditing AI systems. Use these techniques only on the toy agents and fake data the notebooks provide, and never on real systems, other people's accounts or real personal data.

## Repository layout

```
notebooks/   one notebook per lab, named S<session>_Notebook<number>_<topic>.ipynb
labs/        the three lab pages, named S<session>_Lab_<topic>.html
projects/    the three project templates
data/        practice data for the projects
```

Slides, quizzes and other instructor materials are not part of this repository. If you find a bug or something that does not run, email Professor Mankad at smankad@ncsu.edu.
