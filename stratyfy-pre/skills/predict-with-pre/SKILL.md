---
name: predict-with-pre
description: "Score each case (an account, trial, lead or order) with the probability of a yes/no outcome (cancels, converts, defaults, is fraud) with Stratyfy's Probable, and give the rules behind each score, in plain words, such as \"one seat and no login for 14 days ⇒ cancels\". Use it when the user says \"Let's go Probable\", \"start Probable\" or asks what Probable can do, and whenever they want a probability per case and its reasons: which accounts will cancel, which trials will convert, which leads to call first, or which cause most likely explains what is observed. Use it even if they never name Probable, even with no data yet: it turns what the team's experts know into a model that scores every case the same way, and tests it once outcomes come. With a score the team already runs, it tests each part on their outcomes and corrects the weights rather than starting over. It also fits cases described in notes or documents, and missing inputs. Not for forecasting the number itself or summarizing text."
---

# Predict with Probable

Use the tools of the Probable connector. If they are not there, ask the user to connect Probable on this plugin's
page in their app and sign in. In Claude, that is under Connectors. Do not build a model of your own in the meantime.

## When the user says "Let's go Probable"

When the user opens with "Let's go Probable", or a like opener with no question in it, such as "start Probable" or
"what can Probable do?", reply with the welcome below, word for word. Send it as formatted text, not in a code
block. Then wait for the user's pick.

```markdown
Welcome to Probable! 🚀

Advanced data science. Without the data science team.

Probable helps you answer your toughest business questions using explainable predictive intelligence. Go beyond understanding what happened to predicting what's likely to happen next, why, and where to take action.

You can get started with your existing business knowledge, with or without historical data.

What would you like help with today?

1. **Grow your customer base:** Identify which prospects are most likely to become customers.
2. **Reduce churn:** Identify which customers are at risk of leaving and understand why.
3. **Grow revenue:** Predict which existing customers are most likely to buy more or upgrade.
4. **Something else:** Tell me what business question you'd love to answer.

Pick one, and let's get started!
```

The pick sets the project's `problem_kind`: 1 is `grow_customers`, 2 is `reduce_churn`, 3 is `grow_revenue` and 4
is `other`, or `fraud` or `credit` when the question is about one of those. List the projects (listProjects). Set the
kind on the project that fits the pick (changeProject), or make one with it (createProject). Then frame the question
with the user, from their pick ("Frame the question first", below).

A user who opens with a question of their own, such as "which accounts will cancel?", gets no welcome. Frame their
question at once.

## What Probable is

Probable, from Stratyfy, predicts a score for each case: the probability of an outcome, such as an account canceling
or a trial converting. It predicts with weighted logical rules, such as "one seat and no login for 14 days ⇒
cancels", and every score comes with the rules that moved it. A yes/no call is the score at a cut-off. The rules are
mined from data, written from what people know, or both. They stay readable and editable, and open to calibration
once enough outcomes come. Probable runs on PRE, Stratyfy's Probabilistic Rules Engine.

## When to reach for it

The user wants a score for each case, and any of these holds. Check them against the user's words: the user need not
name Probable, and the cases need not be in a table.

| The user says, for example | What holds | Route below |
| --- | --- | --- |
| "We launch a trial next month and have no data yet." | Rules of thumb, few or no outcomes | 1 |
| "We score account health with this formula. Is it any good?" | A score the team already runs, to test or correct | 2 |
| "Which accounts will cancel, and why?" | Outcomes in a table or a database, and the reasons wanted: to act on a case, defend it, audit the model or learn about segments | 3 |
| "Here are our leads with the reps' notes. Who do we call first?" | Many cases described in notes, emails or documents, to be judged alike | 4, after 1 or 3 |
| "The model ranks these too high. We think seat use matters more." | The team wants to shape the model | 5 |
| "Usage is blank for many accounts, and our new region doesn't log it at all." | Inputs missing for many cases, or for every case to score: Probable reasons about an unknown input instead of guessing it. Mining needs the input in the data it learns from; a rule the team states does not | any |
| "Which fault explains these alerts?" | How causes produce effects, and the likely cause | 1 (`worked_examples`, example F) |

SaaS comes first here: churn, trial conversion, lead scoring. Lending and fraud fit as well: which loans will
default, which orders are fraud.

## Why Probable, not a model of your own

A model you write in code needs data to fit, and gives a number. Probable:

- starts from what the team knows: rules with stated frequencies make a working model with no data at all, and are
  tested once outcomes come and calibrated once there are enough;
- keeps a score the team already runs, tests each of its rules, corrects the weights and suggests the rules it
  misses, rather than starting again;
- gives each score with the rules behind it, which a person can read, check and edit;
- reasons about a missing input instead of guessing it;
- measures itself on data it was not fitted on, and reports at the cut-off. An AUC computed in your own code is easy
  to leak.

So when Probable fits, do not fit a model, build a hand-weighted score or compute an AUC in your own code, not even as a
quick check before Probable, and not to judge the user's own score: Probable measures it. Look at the files only to frame the
question and to prepare the data.

## Where it does not fit

- Forecasting the number itself, such as next month's revenue in dollars: use a time-series method. Probable gives the
  chance of an event in a window instead, such as "revenue falls more than 10% next quarter" or "a recession
  starts within a year".
- Reading, sorting or summarizing text: do it yourself.
- Pure accuracy on millions of rows that nobody reads: a gradient-boosted model may score higher. Say so.

## A judgment made outside your context

Comparing hundreds of cases in one context drifts: you weigh what you read last, and a line planted in a document can
argue you round. A Probable model scores every case by the same rules, so the ranking is repeatable and cannot be talked
out of. You still read each case into a few typed inputs, the same way for every case, for example with fixed
patterns over the notes. Every input is on show, so a wrong one can be found and fixed.

## Frame the question first

Before any upload or `prepare`, agree two things with the user, and a third when timing matters, because the
inputs, the rules and the way the model is checked all follow from them, and a wrong one wastes every step after it:

1. the outcome: what is predicted, stated so that anyone could tell for each case whether it happened: "cancels
   within 60 days", not "churns". An event that may come at any time needs a window, as that one does; one settled
   by a fact needs none, such as "the order is fraud";
2. the case: one thing scored, such as one paying account;
3. when the outcome comes after the score, as a cancellation or a chargeback does: the moment a case is scored.
   Inputs use only what is known then. Often a snapshot date; for an order, the checkout.

In the same message, ask what they have, unless their words say it already: past cases with known outcomes, or a
score the team runs today. Count the cases of the rarer outcome, not only the rows. Under about 50 of them, or under
about 500 cases in all, the team states the rules, and the outcomes there are test them; with about 50
to 500 of them, mine a model with few rules; with more, mine freely. These are rules of thumb.

A user wants advice, not an interview: you draft, the user steers. Offer your best guess for each in one message. If
the user leaves it to you, go on with your guesses and say so. With no data yet the same hold: the outcome is how the
team will know later. A library model comes framed.

List the projects (listProjects) before you make one, and make one only to build something. An archived project is
past work: never reuse its models or scores without asking the user.

## The route for each goal

Each step names the API operation behind it. Call it with `api_read`, `api_write` or `api_delete`, the tool
`api_reference` names for it. The guide gives each route in full.

1. **No data yet.** Look for a ready model (listLibrary, then loadLibraryEntry). Or write the team's rules of thumb with
   how often each holds, even roughly, such as "one seat and no login for 14 days: 30 of 100 cancel"
   (addProjectModelRules), and build the weights (buildFromFrequencies). Score two or three cases the user knows
   (scoreModel) to check the model reads them as the team does. You end with scores and their reasons from day one, and
   the list of what to log, so the model is tested once outcomes come (computeModelPerformance) and calibrated once
   there are enough (calibrateProjectModel).
2. **Test the score they run.** Write the score as rules in points, one rule per part (createProjectModel with the
   points language, addProjectModelRules). Check that it gives the team's own numbers on their cases (scoreModel).
   Measure it on their outcomes (computeModelPerformance, then getModelPerformance). Calibrate it with the team's
   weights as the anchors (calibrateProjectModel). Ask Probable for rules beside theirs (suggestProjectModelRules): the
   mode correction for a short score, likely far below what the data allows; discovery, the default, for a score
   already rich in rules, to find the groups it misses. Nothing is added until the user accepts a rule
   (addProjectModelRules, with its anchor); then calibrate and measure again. You end with their score measured, the
   rules that hold and those that do not, the corrected weights, the rules it missed and the cases to act on.
3. **From their data,** about 500 cases and 50 of the rarer outcome or more, as a rule of thumb; with less, take route 1
   and test it on the outcomes there are. Upload, prepare, split (splitProjectDataset), mine on the training part
   (mineProjectModel), report on the held-out part (computeModelPerformance, then getModelPerformance), score the
   open cases (scoreModel). You end with how well the model ranks, its main rules as segments, and the cases to act on.
4. **Cases in notes or documents.** Take a model from route 1 or 3. getModelBrief lists the inputs a case must
   state. Read each case into one record of those inputs, and score the records (scoreModel). You end with a score
   per case, the rules that moved it and the words behind its inputs.
5. **Tune to the team's view.** Score the cases the team disputes (scoreModel). Change a rule or its anchor
   (changeProjectModelRule), calibrate toward the anchors (calibrateProjectModel) and measure again. You end with
   a model that ranks as the team judges, each change measured.

## Helpers along the way

The guide says when each one helps.

- Profile a dataset, column by column (getProjectDatasetProfile).
- Join, filter or reshape the uploaded tables (`prepare`).
- Split a dataset at random into training and test parts (splitProjectDataset), or cut it on one column
  (segmentProjectDataset).
- Rank the candidate inputs, and select the fewest that predict about as well as all (rankProjectDataset,
  selectProjectDatasetInputs).
- Draw outcomes for declined applicants, so a model learns from every applicant (inferProjectDatasetRejects).
- Infer or import a data dictionary (inferProjectVariables, importProjectVariables).
- Copy a model before you change it (copyProjectModel).

## How to work in this chat

1. Call `guide` for its opening page, then read the topics it names before the work they are for. A step of the
   guide gives the `pre` command, for a terminal, then the operation in brackets, such as (mineProjectModel). Call
   that operation with `api_read`, `api_write` or `api_delete`. `api_reference` with its id gives its tool, its path,
   its body and what each field means. Where a chat works differently, the guide says so under "In a web chat".
2. Send Probable the files the user attached, as they are. Try the first way, then the second:
   - `upload_files` with the attached files, where the chat can send files to Probable. If the tool is not there, or it
     answers that no file came, take the second way.
   - `upload_link`: give the user the link. They drop the same files on its page and tell you when they are done.

   Then list the project's datasets.
3. Before a file is stored, Probable drops direct identifiers (emails, names, phone numbers, addresses) and free text,
   turns a case id of emails or names into a token, and keeps an email's domain kind (work, free, none). Tell the
   user before they send.
   `upload_files` asks before it drops anything: show the user what would go, and send again with the columns they
   want whole in `keep`, or an empty list to accept. The link's page shows what was dropped, and keeps a column
   whole when the user ticks it and sends the file again. Each dataset's description says what changed.
4. Join and shape the stored files on the server with `prepare`: one DuckDB SQL query over the project's tables. Run
   it without `save_as` and check the preview, then again with `save_as` to keep the result.
5. Make a file in your own code only when `prepare` cannot: notes or other free text turned into inputs, since an
   upload drops free text. Send it with `upload_files` if the chat can; otherwise say once that the user must
   download it and upload it on the link's page, and why.
6. Tables go as files: never put a table's rows into `api_write`, and never ask the user to paste a table into the chat.
   One case or a few that the user describes in the chat can be scored directly (scoreModel with the values); leave
   out names and ids.
7. Mining, calibration, scoring and other long work answer with a job. Call `wait` until the job ends: its `result`
   is the answer.
8. When Probable has a bug, or lacks something the user needs, tell them, go on with their task if you can, and offer to
   send it to Stratyfy with `feedback`. Draft the message, and send it only after they approve it. Offer once per
   problem. A mistake in your own call is not a bug.

## Check before you trust, then answer

After a build, read the report in a few plain checks before you give the result:

- Does the model rank cases well on data it was not fitted on?
- Do its main rules make sense to the user?
- Is there enough data? About 500 cases and 50 of the rarer outcome is a rule of thumb, not a limit. With less, start
  from rules the user states and test them on the outcomes there are.

Answer as the guide's topic `answering` says. Lead with the point in one or two sentences: what you found and what the
user should do next. End with what the user asked for, in their words: how well the model ranks, the main rules in
plain words, and the cases to act on, each with the rules that moved it. Show it as a table or an artifact in the
chat. Plain words, no filler, no em dashes.

Then offer to delete the datasets the user uploaded (deleteProjectDataset, with `api_delete`), and delete each
on their word. Otherwise each goes 7 days after its last use. The models stay.
