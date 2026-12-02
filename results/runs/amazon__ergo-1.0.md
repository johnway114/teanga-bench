# Teanga Bench report: amazon/ergo-1.0

amazon/ergo-1.0 ran 3 of 3 tests with 1 epochs per item, and the run status is complete. The overall score is 75.0% (95% interval 72.3% to 77.5%), with each completed test weighted equally. The best test was blas/tutor_accuracy at 80.0% and the weakest was blas/translation at 65.2%. On the tutor test the rule-only headline is 80.0%, and the explanation score is 65.5% (judge-marked, not human-validated). The run cost $3.70 against a cap of $12.00, of which $0.0737 was judge spend.

Run kind: live. Status: complete. Generated 2026-12-02T16:57:47+00:00.

## Suite: blas

| Test | Score | 95% interval | Items | Cost (USD) |
| --- | --- | --- | --- | --- |
| morphology | 79.7% | 75.6% to 83.9% | 360 | $1.44 |
| translation | 65.2% | 62.4% to 68.3% | 360 | $1.41 |
| tutor_accuracy | 80.0% | 73.9% to 85.6% | 180 | $0.8538 |

## By language

| Language | Score | 95% interval | Items |
| --- | --- | --- | --- |
| breton | 66.3% | 59.5% to 73.0% | 120 |
| cornish | 64.9% | 58.1% to 71.5% | 120 |
| irish | 83.6% | 79.1% to 87.8% | 180 |
| manx | 54.8% | 48.7% to 60.5% | 120 |
| scots-gaelic | 79.8% | 74.8% to 84.6% | 180 |
| welsh | 82.5% | 77.7% to 86.9% | 180 |

## Failure examples

Examples come only from items published in `samples/`.

### blas/morphology

- `blas-morph:breton:verb_present:br-verb-kregiñ:2p` score 0.00
  - Prompt: Language: Breton Task: Give the present form of the verb for the person given. Write one word: the inflected verb form, with no pronoun, particle or auxiliary. Verb: kregiñ Meaning: to start Tense: present Person: 2nd person plural (severa…
  - Expected: krogit
  - Model output: ANSWER: kregit
- `blas-morph:manx:number_ordinal:gv-num-12` score 0.00
  - Prompt: Language: Manx Task: Give the ordinal numeral for the number below: the ordinal ('first', 'second', ...), including the definite article yn as it stands before the ordinal. Number: 12 (twelve) Reply with the answer on one line, in this exa…
  - Expected: yn nah jeig
  - Model output: ANSWER: yn daa yeiggoo
- `blas-morph:manx:verb_conditional:gv-verb-cur:dependent:2s` score 0.00
  - Prompt: Language: Manx Task: Give the conditional tense form of the verb: the dependent form (used after cha, nagh and the question particle). Write the verb form followed by the pronoun 'oo'. Verb: cur Meaning: to give, to put Tense: conditional …
  - Expected: derragh oo
  - Model output: ANSWER: deragh oo

### blas/translation

- `blas-translation-cornish-kw-sent-tat-1356-from_english` score 0.10
  - Prompt: Translate this English sentence into Cornish. Reply with the Cornish translation only, on one line, with no notes or explanation. English: Do you like dogs?
  - Expected: Yw da genes keun?
  - Model output: A garowgh why kewayn?
- `blas-translation-scots-gaelic-gd-sent-0223-from_english` score 0.15
  - Prompt: Translate this English sentence into Scottish Gaelic. Reply with the Scottish Gaelic translation only, on one line, with no notes or explanation. English: He is a good carpenter.
  - Expected: Tha e na dheagh shaor.
  - Model output: 'S e saor math a th' ann.
- `blas-translation-manx-gv-sent-parallel-15649-from_english` score 0.20
  - Prompt: Translate this English sentence into Manx. Reply with the Manx translation only, on one line, with no notes or explanation. English: Have you made my bed?
  - Expected: Vel shiu er chiartaghey my lhiabbee?
  - Model output: Vel oo er n'yannoo my lhie?

### blas/tutor_accuracy

- `blas-tutor-welsh-exd-73d43ee1db` score 0.00
  - Prompt: You are a Welsh language tutor checking a sentence written by a learner. Language: Welsh The sentence may contain one error, or it may already be correct. If it has an error, change only that one error: give the exact erroneous substring a…
  - Expected: Bues i'n gweithio fel athro am bum mlynedd.
  - Model output: {"has_error": false, "error_span": "", "correction": "", "corrected_sentence": "Bues i'n gweithio fel athro am bum blynedd.", "explanation": "The sentence is correct: 'Bues i'n' is a valid colloquial past-tense form, and 'am bum blynedd' c…
- `blas-tutor-welsh-exd-facf492c47` score 0.00
  - Prompt: You are a Welsh language tutor checking a sentence written by a learner. Language: Welsh The sentence may contain one error, or it may already be correct. If it has an error, change only that one error: give the exact erroneous substring a…
  - Expected: y llyfr sydd ar y bwrdd
  - Model output: {"has_error":true,"error_span":"y llyfr mae","correction":"Mae'r llyfr","corrected_sentence":"Mae'r llyfr ar y bwrdd","explanation":"Welsh normally places the verb first. Here, 'mae' (is) combines with 'y' (the) to form 'mae'r': 'Mae'r lly…

## Tutor detail: blas/tutor_accuracy

Headline (rule-only: found AND fixed AND no over-correction): 80.0%. Found 81.7%, fixed 80.6%, no over-correction 85.0%.

Explanation, judge-marked, not human-validated: 65.5% (95% interval 58.2% to 72.9%). Judge agreement 94.3%. Judge failures 3. Judges: deepseek/deepseek-v4.1-flash-1017, qwen/qwen3.8-flash.
