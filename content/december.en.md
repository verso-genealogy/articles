# Which model to read old documents with: the December models

![Price and silent errors: the new models and the earlier ones](../img/december/cost-vs-silent.png)

A month ago I published an [article](../models/) comparing how different models read old documents in Russian. Several new models have come out in the month since: Claude Opus 5.6, Claude Sonnet 5.6, GPT-6.3 Astra and Gemini Helium. I tested them the same way as described in the first article.

Claude Opus 5.6 medium now leaves the fewest unnoticed errors: almost four times fewer than Opus 5.5 at its best level, xhigh, and at a third of the price, $1.14 per 100 records.

But by my estimate proofreading is still faster after Gemini 4 Carbon low, because it flags half as many fields (this is how a model marks the words it is not sure of, so that a person checks them). If you use Opus 5.5 or Fable 5.2, it is worth moving to Opus 5.6, but there is no need to leave Carbon.

![The new models flag more fields than Carbon and Neon](../img/december/leaders-flagged.png)

<!--more-->

The table below shows the new models at every level I ran in full, and the best of the earlier ones at their best levels. The new ones are in bold. The number is the place among all configurations, old and new.

{{TABLE}}

Each row is the mean of two runs. With Opus 5.6 max, 6 answers out of 334 were cut off at the length limit and count as errors; without them it is 1.8. Batch prices, as of 20-22 December 2026.

The up-to-date chart is in the [first article](../models/), and the table with all the models is on a [separate page](../chart/#table).

![Opus 5.6 leaves the fewest silent errors](../img/december/leaders.png)

With Claude Opus 5.6 there is no significant difference in errors between low and medium, and the price is the same. Going above medium does not reduce silent errors. But at xhigh there are fewer errors in total, 8.5 per 100 names against 10.8, and fewer flagged fields, 21% against 26%. By my estimate it is faster to proofread, but it costs twice as much as medium. Sonnet 5.6 also beat Opus 5.5, but even at xhigh it is weaker than Opus 5.6 medium and costs twice as much.

![Opus 5.6 medium reads best and costs less than the other leaders](../img/december/leaders-price.png)

Gemini Helium at medium is behind Carbon. At high it makes about as many silent errors as Carbon, but flags twice as many fields and costs seven times more, because it thinks a lot: 22 thousand tokens per record on average against 600 for Carbon low.

![Effort helps Sonnet 5.6 and Helium, but not Opus 5.6](../img/december/effort-levels.png)

GPT-6.3 Astra makes half as many silent errors as 6.2, but it flags about a third of the fields, so proofreading takes a long time. At high it makes as many silent errors as at medium, but costs twice as much.

![The new models make fewer errors than the previous ones](../img/december/generations.png)

I also tested four models available through OpenRouter: Qwen4 35B-A3B, DeepSeek V4.1 Flash, GLM 5.4 and Kimi K3.1 Pro. Some of them are very cheap, from 3 cents per 100 records, but none is good enough for manuscripts: on 20 trial records they made from 28 to 64 silent errors per 100 names. In the first article the small models, Haiku 5.5 and GPT-6 Luna, read just as badly. The full table is [there](../models/).

The new Claude models did so well on my test that I even began to suspect they had seen these records on the internet during training. So I ran special tests to check whether the models know them: for example, I asked it to name the people in a record without the image. I found no signs of that, though I cannot rule it out completely.

## Conclusion

Overall, the December results are very impressive. The new models from Anthropic and OpenAI read manuscripts much more accurately than the previous ones, and with Claude Opus and GPT Astra reading has also become cheaper. Google gained less: Gemini Helium beat its predecessor Hydrogen, but not Carbon. This gives hope that affordable ways to read archives in bulk will appear soon.

The test set comes from my corpus, whose records are stored as code. I collected the tools for it in the open library [verso](https://github.com/verso-genealogy/verso): it includes the skills Claude Code uses to read scans, and the checks for what has been read. If you work with metric books or revision lists, take a look at the repository.
