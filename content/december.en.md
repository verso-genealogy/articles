# Which model to read old documents with: the December models

A month ago I published an [article](../models/) comparing how different models read old documents in Russian. Several new models have come out in the month since, and I tested four: Claude Opus 5.6, Claude Sonnet 5.6, GPT-6.3 Astra and Gemini Helium. The set is the same 167 records, and the first article describes how everything was measured.

Claude Opus 5.6 medium now leaves the fewest unnoticed errors: five times fewer than Opus 5.5 high, and at half the price, $1.14 per 100 records.

But by my estimate proofreading is still faster after Gemini 4 Carbon low, because it flags fields as doubtful half as often. If you use Opus 5.5 or Fable 5.2, it is worth moving to Opus 5.6, but there is no need to leave Carbon.

<!--more-->

The table below does not show every model and level. The new ones are in bold.

| Model | Silent errors per 100 names | Flagged fields | $ per 100 records |
|---|---:|---:|---:|
| **Claude Opus 5.6 medium** | 1.5 | 26% | 1.14 |
| **Claude Sonnet 5.6 high** | 2.6 | 23% | 1.54 |
| Gemini 4 Carbon low | 3.6 | 12% | 1.21 |
| **Gemini Helium high**\* | 3.7 | 23% | 8.33 |
| Claude Fable 5.2 high | 4.0 | 22% | 3.95 |
| **Gemini Helium medium** | 4.9 | 19% | 1.77 |
| **GPT-6.3 Astra medium** | 5.5 | 37% | 2.21 |
| Claude Opus 5.5 high | 7.3 | 25% | 2.26 |

\* One run; the others are the mean of two. Batch prices, as of 20-22 December 2026.

With Claude Opus 5.6, low and medium differ neither in errors nor in price, so the table has only medium, the default level. Going above medium does not reduce silent errors. Sonnet 5.6 also beat Opus 5.5, but at high it is weaker and more expensive than Opus 5.6 medium.

Gemini Helium at medium is behind Carbon. At high it makes as many silent errors as Carbon, but flags twice as many fields and costs seven times more.

GPT-6.3 Astra makes half as many silent errors as 6.2, but it flags more than a third of the fields, so proofreading takes a long time. I tested the high level only on 20 trial records, so I did not add it to the table.

There is one caveat. I checked whether Claude could have already seen these records on the internet. I found no signs of it, but I cannot rule it out completely. Without the image, given the first person in the record and the roles of the others, Sonnet named those others no better than chance, but the spread was wider than the threshold I had set in advance, so Sonnet did not pass this check.

Opus did not pass a different check. On 72 records that I did not yet have on 1 November, Opus 5.6 high (I did not run medium on them) made 3.6 silent errors per 100 names against 6.1 for Opus 5.5 high, although I expected at least a twofold difference. Almost all of Opus 5.6's silent errors, 22 out of 24, were in four records where both Opus and Sonnet, in both versions, made the same silent errors: in two of them the child's name was the only name that got into the image, and the other two are records of twins that share one image. But I noticed this only after the count, there was one run, and all the records are from one village. So you need to proofread against the scan after Opus 5.6 too.
