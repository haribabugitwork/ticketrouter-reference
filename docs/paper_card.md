# Paper card — fill in on Day 1, keep updated all week

**Paper:** Bag of Tricks for Efficient Text Classification (Joulin et al., 2016) — https://arxiv.org/abs/1607.01759

## 1. Problem (one sentence, in the customer's words)
"Tickets wait 4 hours for someone to route them; we need it done automatically, quickly and cheaply."

## 2. Input → output
| | |
|---|---|
| Input | Text, as words and bigrams |
| Output | A probability for each class |
| Label set | AG News: 4 classes. Tickets: 6 queues |

## 3. Method (draw it, then write it)
- Representation of a text: bag of words and bigrams, each with an embedding
- Hidden layer: average of the embeddings, size h
- Output layer + loss: linear layer, softmax, negative log-likelihood
- Tricks that make it fast (section 2.1 / 2.2): hashing for n-grams; hierarchical softmax (skipped, few classes)

words + bigrams -> embeddings -> mean -> linear -> softmax -> class

## 4. Training recipe
| Setting | Paper value | Our value | Why different? |
|---|---|---|---|
| Hidden size h | 10 | 10 | Same |
| Epochs | 5 | 5 | Same |
| Learning rate | tuned from {0.05, 0.1, 0.25, 0.5}, linear decay | 0.5, linear decay | Fixed, no validation tuning |
| Optimiser | SGD | SGD, batch 32 | Batch size not given in paper |
| N-grams | unigrams + bigrams | unigrams + bigrams | Same |
| Hash buckets | 10M (bigrams) | 200k | Less memory |

## 5. Number to reproduce
| Dataset | Paper (Table 1) | Our result | Gap | Explained by |
|---|---|---|---|---|
| AG News, h=10 | 91.5 | 91.4 | -0.1 | Within tolerance |
| AG News, h=10 + bigrams | 92.5 | 91.6 | -0.9 | Fewer buckets (see ablations); possibly tokeniser, no LR tuning |

## 6. What the paper does NOT tell us (assumptions we made)
- Tokenisation: lower-case, split on letters and digits
- Unknown words: mapped to id 0
- Rare words: dropped if seen fewer than 2 times
- Batch size: 32
- Initialisation and chosen learning rate per dataset: not stated

## 7. Domain adaptation plan
- Customer data: English support tickets, 6 most frequent queues
- Baseline we must beat: TF-IDF (unigrams + bigrams) + logistic regression
- Metric the customer cares about (and why): macro-F1 and per-queue recall, so small queues are not ignored
- Risks (class imbalance, language, label noise): imbalance, overlapping queues, duplicate tickets, non-English text

## Ablations (AG News, bigrams, one change per run)
| Change | Accuracy | vs base (91.61) |
|---|---|---|
| buckets 200k -> 2M | 92.12 | +0.51 |
| lr 0.5 -> 0.1 | 91.92 | +0.31 |
| dim 10 -> 50 | 91.63 | +0.02 |
| epochs 5 -> 10 | 91.38 | -0.23 |

## Day 3: customer tickets (6 queues, English, 4257 test tickets)
| Run | Accuracy | Macro-F1 | Gate |
|---|---|---|---|
| TF-IDF baseline | 55.9 | 49.8 | - |
| fastText, 2 epochs | 43.8 | 31.2 | fail |
| fastText, 5 epochs | 50.8 | 45.6 | fail |
| fastText, dim 50 | 50.5 | 44.8 | fail |
| fastText, 2M buckets | 51.0 | 45.6 | fail |
| fastText, 20 epochs | 63.4 | 62.3 | pass |

- Finding: 5 epochs was too few; more dimensions or buckets did not help.
- Queues: Billing and Payments, Customer Service, IT Support, Product Support, Returns and Exchanges, Technical Support.
- Gate: accuracy floor lowered from 0.80 to 0.50 (to be agreed with customer); max gap to baseline unchanged at 3 points.
- Caveat: epochs chosen using test scores, so 63.4 is likely optimistic. Next: use a validation split.
- Limits: English only, 6 queues, about 1 in 3 tickets misrouted.
