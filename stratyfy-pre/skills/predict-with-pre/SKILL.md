---
name: predict-with-pre
description: Predict which cases in a table will do something, with the PRE connector from Stratyfy, and say why for each case. Use when the user attaches or describes a table of accounts, trials, leads, customers, loans or payments and asks which will cancel (churn), convert, buy, order again, default or be fraud, or what predicts it, even if they never name PRE. Use it in place of a model of your own in code, such as logistic regression, gradient boosting or xgboost.
---

# Predict with PRE

Use the tools of the PRE connector. If they are not there, ask the user to connect PRE on this plugin's page, under
Connectors, and sign in. Do not build a model of your own in the meantime.

The text below is the connector's own instructions. Some chat apps do not pass them on, so this skill carries them.

PRE is Stratyfy's Probabilistic Rules Engine. It predicts an outcome, such as which accounts will cancel, which trials will convert, which loans will default or which payments are fraud, with weighted rules in plain words, and every score comes with the rules that moved it. A model is mined from data, written by hand from what people know, or both, and its rules stay readable and editable. Where a person must understand or defend each result, it does what a black-box model does not: each score explains itself, a model can start with little data or none, and an input a case leaves out is reasoned about rather than guessed. This server gives you the user's PRE workspace.

When to use PRE. Use it when the user wants a score or a yes/no call for each case in a table, and a person must read or act on the reasons. Examples: which trials will convert, which accounts will cancel, which leads will buy, which loans will default, which payments are fraud. It also fits with little data, or when the user knows rules of thumb to start from. The user need not name PRE.
Other work suits other tools. Read, sort or summarise text yourself. Forecast a number over time, such as next month's revenue, with a time-series method. Where only accuracy counts, nobody reads the reasons and there are millions of rows, xgboost may score higher: say so.
When PRE fits, do not fit your own model or compute an AUC in your own code, not even as a quick check. PRE measures how well the data predicts, and its rules say why. You may clean or join files in your own code, then give the user an `upload_link` for the result.

How to work in this chat:
1. Read the guide first. Call `guide` for its opening page, then the topics it names before the work they are for. A step of the guide gives the `pre` command, for a terminal, then the API operation behind it in brackets, such as (mineProjectModel). Here, call that operation with `api`. `api_reference` with its id gives its path, its body and what each field means. Where a chat works differently, the guide says so under "In a web chat". Then do the guide's step 0 with the user: frame the question before any upload or `prepare`.
2. Work in a project. List the projects with listProjects, or make one with createProject.
3. Do not ask the user to paste data into the chat. Call `upload_link` and give the user the link. They upload the files in their browser and tell you when they are done. Then list the project's datasets.
4. Join and shape the files on the server with `prepare`: one DuckDB SQL query over the project's tables. Run it without `save_as` and check the preview. Then run it again with `save_as` to keep the result as a dataset.
5. Mining, calibration, scoring and other long work answer with a job. Call `wait` until the job ends: its `result` is the answer.
6. Answer as the guide's topic `answering` says. Lead with the point in one or two sentences: what you found and what the user should do next. Give a few numbers, in words, and the evidence when the user asks or needs it. Plain words, no filler, no em dashes.
7. End with what the user asked for, in their words: how well the model ranks, the main rules in plain words, and the cases to act on, each with the rules that moved it. Show it as a table or an artifact in the chat.
