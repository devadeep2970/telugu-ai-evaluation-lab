# Telugu AI Evaluation Lab

A portfolio project showing how I evaluate AI-generated Telugu: finding errors, explaining why they are wrong, and writing better versions.

## About Me

- **Native language:** Telugu
- **Region / dialect:** Coastal Andhra Telugu
- **Education:** Bachelor of Engineering in Computer Science and Engineering
- **Telugu education:** Studied Telugu up to 10th class
- **Experience with Telugu:** Private tutor for students up to 10th class, including Telugu
- **English:** Professional working proficiency

## Purpose

AI models often produce Telugu that is grammatically correct but unnatural, too literal, or culturally off. This project documents how I review such outputs the way a professional AI evaluator would:

1. Rate the quality using a clear rubric
2. Identify and label each error
3. Explain the failure in plain English
4. Write a better answer

## What's Inside

| Folder / File | Description | Status |
|---|---|---|
| [01-rubric](01-rubric/rubric.md) | My 1-5 scoring system for translation quality | Done |
| [02-evaluations](02-evaluations/) | 10 ChatGPT translations rated, analyzed and rewritten (each file includes my improved version) | Done |
| [04-error-taxonomy.md](04-error-taxonomy.md) | Types of errors AI makes in Telugu, with examples from my evaluations | Done |
| [05-style-guide.md](05-style-guide.md) | Register, vocabulary and loanword rules I use when judging | Done |
| [06-localization](06-localization/localization-examples.md) | Adapting units, names, festivals and idioms for Telugu readers | Done |
| [07-reflection.md](07-reflection.md) | My findings in plain English | Done |

## My Evaluation Method

Each AI output is scored from 1 to 5 on four criteria:

- **Accuracy:** Is the meaning preserved?
- **Fluency:** Does it read like natural Telugu?
- **Register and tone:** Is the formality (మీరు / నువ్వు) right for the context?
- **Cultural fit:** Are references, dates, units, and idioms appropriate for Telugu readers?

Every evaluation also lists each error with a severity (Critical, Major or Minor), a final verdict, and my improved Telugu version.

## Results at a Glance

Ten sentences were tested, one for each situation: casual chat, school notice, office notice, product label, news headline, idiom, medicine instruction, festival greeting, customer service reply, and numbers, dates and money.

| Criterion | Average score (out of 5) |
|---|---|
| Accuracy | 4.1 |
| Fluency | 3.6 |
| Register and tone | 4.2 |
| Cultural fit | 4.2 |

Verdicts: 3 Accept, 7 Accept with edits, 0 Reject.

## Main Findings

1. The AI usually keeps the facts right (dates, times, money, medicine words) but picks bookish or slightly wrong words where people speak plainly.
2. Fluency was the weakest score, mostly because of stiff passive forms and formal vocabulary.
3. The AI often adds content that is not in the source, such as headings, sign-offs and extra words.
4. A few single-word errors changed the meaning, for example సెలవు instead of రద్దు for "suspended".

## Tools Used

GitHub, Markdown, ChatGPT

## Notes

- Source sentences were prepared and finalized by me for this project.
- This repository contains no confidential or client material.
- All analysis, scores and explanations are my own judgement.

## Contact

devadeep834@gmail.com
