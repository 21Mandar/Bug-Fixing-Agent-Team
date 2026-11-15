# DADA3: A bug-fixing team

**Deployed app:** [bug-fixing-team-mandar](https://bug-fixing-team-ncqn.onrender.com)

## Write-up

### Setup
 
- **Model:** `claude-haiku-5-5` for every role in both systems: triage, fixer, verifier, and the report summary in the team, and the single deep agent in the baseline. It is selected with `CHAT_BACKEND=anthropic` in `.env`, through the `anthropic` backend that `bugteam/config.py` already provides.
- **Sandbox:** Daytona (`SANDBOX=daytona`), with `MAX_ROUNDS = 3` and `MAX_PARALLEL = 2` as in the bundle.
- **Runs:** two runs of each system. The first team run is from notebook 02 (`results/team.json`), and the first baseline run and both second runs are from notebook 03 (`results/baseline.json`, `results/second_runs.json`).
- **Changes from the bundle:** the code and prompts are as given. The one change is the model. I used Claude Haiku through the bundle's existing `anthropic` backend instead of the default Gemini model, and I put a `.env` inside the `DADA3` folder to select it. My results are therefore not directly comparable with runs on `gemini-3.5-flash-lite`. Both systems used the same model, as notebook 03 checks.
### Results
 
| run | resolved | triage | bugs fixed | false claims | model calls | tokens | time |
|---|---|---|---|---|---|---|---|
| team | 10/10 | 10/10 | 7/7 | 0 | 64 | 390,202 | 112 s |
| baseline | 10/10 | 10/10 | 7/7 | 0 | 10 | 149,981 | 59 s |
| team (2) | 10/10 | 10/10 | 7/7 | 0 | 63 | 395,813 | 118 s |
| baseline (2) | 10/10 | 10/10 | 7/7 | 0 | 8 | 102,794 | 45 s |
 
Both baseline runs finished within the recursion limit. Every run labeled all ten issues correctly: seven bugs, #3 and #9 as `not_a_bug`, and #7 as `enhancement`. Section 4 of notebook 03, which lists every wrong label, unfixed bug, false claim, or changed non-bug, printed nothing for any of the four runs.
 
### Did the team do better?
 
No. On this repository, the team and the baseline did equally well. Both resolved 10 of 10 issues with 0 false claims, in both runs.
 
The difference between the systems is 0 issues (0 points). The difference between two runs of the same system is also 0 for both systems. So there is no difference to separate from run-to-run noise, and no evidence either way that the team's split improves correctness here.
 
The main limitation is a ceiling effect. With this model, these ten issues were easy enough that both systems got everything right every time. Each bug is in one short function whose docstring gives exact examples, and the model fixed them all. A benchmark where both systems score 100% cannot show whether an independent verifier catches mistakes, because there were no mistakes to catch. The result says the split is unnecessary for this repository and this model, not that it is useless in general. A harder repository, or a weaker model, would be needed to test that.
 
### The handoff
 
There were no handbacks in either team run. Section 3 of notebook 03 printed nothing, so no pair's log contains a `verifier -> fixer` line.
 
The logs show why. `verifier_node` writes a `verifier -> fixer` line for every outcome other than acceptance, including a verifier that stops without deciding. So no such line means every verifier run accepted the fix. All seven bugs ended as verified, since the team's 7/7 counts only fixes the verifier accepted. Every pair therefore took exactly one round: the fixer handed over a fix, the verifier wrote its test, the test failed in `original/` and passed in `fixed/`, and it called `accept_fix`. Every first fix was correct by the hidden tests as well, so a handback would have had nothing true to report.
 
For contrast, while developing in notebook 01 I did see a handback, on issue #2 (`split_amount`). The first fix returned `[-333, -333, -334]` for `split_amount(-1000, 3)`, the result of floor division putting the leftover cent on the wrong share for a negative amount. The verifier sent it back with that output. It was right by the docstring, which lists `split_amount(-1000, 3) == [-334, -333, -333]`. The second fix split the absolute value and applied the sign, and the verifier accepted it. That run used a different model from the experiment, so it is not part of the results above, but it shows the mechanism working when the first fix is wrong.
 
### What did it cost?
 
| | model calls | tokens | time |
|---|---|---|---|
| team, mean of 2 runs | 63.5 | 393,008 | 115 s |
| baseline, mean of 2 runs | 9 | 126,388 | 52 s |
| team ÷ baseline | about 7× | about 3.1× | about 2.2× |
 
The team made about seven times as many model calls and used about three times as many tokens. The call ratio is larger than the token ratio because the baseline's calls are large: one agent carries the whole job in one growing context, about 14,000 tokens a call, against about 6,200 for the team. Of the team's 64 calls in run 1, 10 were triage and 1 was the summary, so the seven pairs used the other 53, about 7.5 calls per bug, for one fixer pass and one verifier pass each.
 
On these results, the difference is not worth it. The team bought an independent check of every fix, but every fix was already right, so it caught nothing. The baseline reached the same 10/10 with 0 false claims for about a seventh of the calls and a third of the tokens. The team's extra cost works as insurance, valuable only when first fixes are wrong often enough for the handback to catch them. My runs never reached that situation.

