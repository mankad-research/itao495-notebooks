# ITAO 495: AI Models and Agents for Business

Colab notebooks, project templates and practice data for **ITAO 495, AI Models and Agents for Business**, an undergraduate course at the NC State University Poole College of Management (Spring 2027).

**Faculty:** Shawn Mankad

The notebooks are hands-on labs. You call real language models from code, build small tools and agents, and then test how well they hold up. Three labs (Sessions 4, 6 and 15) are interactive web pages instead: they open in your browser, with no Colab and no key. No coding background is assumed. Notebook 1 sets you up, and Notebook 2 teaches the Python you need. Notebook 2 also has a translation sheet for students who already know R, and a 15-problem practice set that checks your answers.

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
| 15 | Audit by Group, Accuracy for Whom? | [Open the lab](https://mankad-research.github.io/itao495-notebooks/labs/S15_Lab_Audit_by_Group.html) |

## Notebooks by session

Sessions that are not listed do not have a notebook in this repository.

| Session | Notebook | Open |
|---|---|---|
| 1 | Setup and First Contact | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S01_Notebook1_Setup_Diagnostics.ipynb) |
| 1 | The class demo: One Task, Four Rungs (optional, rerun it after class) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S01_Four_Rung_Demo.ipynb) |
| 2 | Python for Business Readers (with an R bridge and a practice set) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S02_Notebook2_Python_for_Business.ipynb) |
| 5 | Build It, Break It, Audit It | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S05_Notebook5_Build_Break_Audit.ipynb) |
| 7 | The Ladder Lab: Template vs. Rules, then Route It (run it in class) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S07_Notebook7_Ladder_Lab.ipynb) |
| 8 | Inside the Black Box | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S08_Notebook8_Inside_the_Black_Box.ipynb) |
| 9 | Fine-Tuning and RLHF: Shaping Model Behavior | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S09_Notebook9_FineTuning_RLHF.ipynb) |
| 10 | The class demo: The Cost of Thinking (rerun it after class) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S10_Notebook10_Reasoning_Cost_Demo.ipynb) |
| 11 | Anatomy of an API Call | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S11_Notebook11_API_Anatomy.ipynb) |
| 12 | 12a: Giving AI "Hands": Tool Calling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S12_Notebook12a_Tool_Calling.ipynb) |
| 12 | 12b: Build and Call an MCP Server | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S12_Notebook12b_MCP_Server.ipynb) |
| 13 | 13a: Workflows Before Agents (five patterns in plain Python) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S13_Notebook13a_Workflow_Patterns.ipynb) |
| 13 | 13b: Building an Agent Loop From Scratch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S13_Notebook13b_Agent_Loop.ipynb) |
| 13 | 13c: A Data Analyst Agent (optional) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S13_Notebook13c_Data_Analyst_Agent.ipynb) |
| 14 | Prompt Engineering Practicum | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S14_Notebook14_Prompt_Engineering.ipynb) |
| 15 | 15a: Prompt Sensitivity | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S15_Notebook15a_Prompt_Sensitivity.ipynb) |
| 15 | 15b: What "Learning From Data" Actually Means (Overfitting; try it at home) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S15_Notebook15b_Overfitting.ipynb) |
| 15 | 15c: Explainability: Can You Tell the Customer Why? (optional) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S15_Notebook15c_Explainability.ipynb) |
| 16 | Hallucination Probe | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S16_Notebook16_Hallucination_Probe.ipynb) |
| 17 | Build a RAG System on a Real Filing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S17_Notebook17_RAG_System.ipynb) |
| 18 | Skills Files and AGENTS.md: A Working Harness | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S18_Notebook18_Skills_AGENTS_md.ipynb) |
| 20 | The Cloud, Hands On: Colab and AI Services on Azure | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S20_Notebook20_Colab_Rented_Computer.ipynb) |
| 23 | A Mini Evaluation Harness | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S23_Notebook23_Eval_Harness.ipynb) |
| 24 | 24a: Injection Sandbox: Attacking a Toy Agent (Safely) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S24_Notebook24a_Injection_Sandbox.ipynb) |
| 24 | 24b: Enterprise Guardrails: Answer Only When the Sources Support It | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/notebooks/S24_Notebook24b_Enterprise_Guardrails.ipynb) |

## Project templates

| Project | Template | Open |
|---|---|---|
| Project 1 | Run One Task on 40 Items | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/projects/P1_Template.ipynb) |
| Project 2 | Build and Test a Grounded Assistant (RAG) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mankad-research/itao495-notebooks/blob/main/projects/P2_Template.ipynb) |
| Project 3 | Probe Runner and Results Summary | Posted when Project 3 opens |

Each template runs as is on a small built-in sample, so you can see the whole pipeline work before you use your own data.

## Data for the projects

All project data is synthetic. Companies, people, products and messages are invented.

| Folder | What is in it | Used by |
|---|---|---|
| `data/p1_workflow_library/` | Three datasets of 40 items each (product reviews, meeting notes, job postings). The Appendix of the Project 1 brief (on Moodle) describes each one | Project 1 |
| `data/p2_corpora/` | Three fictional document sets (an HR policy handbook, a university department handbook and a product manual), an example test set, and a README | Project 2 |
| `data/p3/` | The Probe Bank for the trust audit. Posted when Project 3 opens | Project 3 |
| `data/s02/` | `sales_orders.csv`, 240 invented orders. Notebook 2 reads it straight from GitHub, so there is nothing to download | Notebook 2, Exercise 4b |
| `data/s01/` | The Session 1 demo's 12 invented emails, the rules file (`triage_rules.md`) and the rung 2 template. The notebook has its own copies, so these are for reading | The Four Rungs demo (Session 1) |

To use a file in Colab, open it on GitHub, click the **Download raw file** button, and then upload it when the notebook asks (or drag it into the Files panel on the left side of Colab). To get everything at once, use **Code, then Download ZIP** at the top of this page.

## Good to know

- **First runs can be slow.** Notebooks 8, 9 and 17, and the Project 2 template, install packages and download small open models (`distilgpt2` and `all-MiniLM-L6-v2`) the first time. Allow a few minutes.
- **Notebook 17 downloads a public filing.** It fetches Apple's 2023 annual report (10-K) when it runs. If the download fails, the notebook tells you how to upload the PDF yourself.
- **Notebook 12b pins an exact version** of the MCP library (`mcp==1.30.0`) so the code keeps working. Leave the pin as it is.
- **Notebook 20, Part B uses Azure.** You need an Azure for Students account and two free Azure AI resources (Language and Content Safety). Their keys go in Colab Secrets, like the Groq key. Part A needs nothing but Colab. Delete your Azure resource group when you finish.
- **Models and limits change.** If you see `model_decommissioned` or a rate-limit error, the troubleshooting table at the end of Notebook 1 explains the fix.

## Keys and safety

- Treat your API key like a password. Keep it in Colab Secrets. Never paste it into a notebook cell, a file or a GitHub commit.
- If a key is ever exposed, delete it at https://console.groq.com and create a new one.
- Notebook 24a and Project 3 involve attacking and auditing AI systems. Use these techniques only on the toy agents and fake data the notebooks provide, and never on real systems, other people's accounts or real personal data.

## Repository layout

```
notebooks/   one notebook per lab, named S<session>_Notebook<number>_<topic>.ipynb
labs/        the three lab pages, named S<session>_Lab_<topic>.html
projects/    the project templates (Project 3 is posted when it opens)
data/        practice data for the projects
```

Slides, quizzes and other instructor materials are not part of this repository. If you find a bug or something that does not run, email Professor Mankad at smankad@ncsu.edu.

successfully downloaded text file (SHA: 7504af7e6934180b16619acc75201d82a4830584)