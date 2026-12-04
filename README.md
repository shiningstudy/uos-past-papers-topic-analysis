# UOS Past Papers – Topic Analysis (BS Computer Science, 2014–2026)

This repository shows how often each topic appeared in **51 University of Sargodha (UOS) BS Computer Science final exam papers** from 2014 to 2026. It covers five core subjects.

| Subject | Papers analysed |
|---|---|
| Object Oriented Programming | 14 |
| Digital Logic Design | 12 |
| Programming Fundamentals | 10 |
| Operating Systems | 8 |
| Discrete Structures | 7 |
| **Total** | **51** |

The full write-up, with charts and study advice, is here: [Most Repeated Topics in UOS Past Papers](https://shiningstudy.com/most-repeated-topics-uos-past-papers/).

## Files

- `topic_counts.csv` – one row per topic (62 topics).
- `papers_per_subject.csv` – the number of papers analysed in each subject.

### Columns in `topic_counts.csv`

| Column | Meaning |
|---|---|
| `subject` | The course name |
| `topic` | The topic or group of related topics |
| `papers_with_topic` | How many papers asked at least one question on this topic |
| `total_papers` | How many papers were analysed for this subject |
| `share_percent` | `papers_with_topic / total_papers × 100`, rounded half up |

## Key findings

- Some topics appear in **every** paper:
  - Constructors & destructors in all 14 OOP papers.
  - Number systems, logic gates, codes and complements in all 12 DLD papers.
  - CPU scheduling, deadlock and synchronisation in all 8 OS papers.
  - Arrays and functions in all 10 PF papers.
  - Graphs & trees in all 7 Discrete Structures papers.
- Some topics are rare:
  - Templates appear in only 3 of 14 OOP papers.
  - Disk scheduling appears in only 3 of 8 OS papers.
  - Comparators appear in only 2 of 12 DLD papers.

## Method and limits

- Each paper was checked for each topic. A topic counts once per paper, however many questions ask about it.
- Topics were matched by keywords, so a question worded in an unusual way may have been missed.
- The samples are small: 7 to 14 papers per subject.
- Most papers are from 2014–2019, with a few recent ones up to 2026.
- Use these counts to decide **what to study first**, not as a prediction of the next paper.

## Source

The data comes from the past papers archive at [Shining Study](https://shiningstudy.com/past-papers/), a free collection of University of Sargodha past papers with solved answers.

## License

The data is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse it, including in articles and research, if you credit **Shining Study (shiningstudy.com)**.
