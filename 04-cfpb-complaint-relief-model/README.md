# Predicting Which Consumer Complaints Get Relief

**Python, OpenAI text-embedding-3-large, scikit-learn, GPT-4o-mini** · October 2026

## Goal
Use the text of 6,975 Consumer Financial Protection Bureau (CFPB) complaints to predict which ones a company will resolve with relief (a refund or correction), so a complaints team can prioritize.

## How it works
1. Split the data into 4,000 training and 2,975 test complaints.
2. Turned each complaint narrative into a 3,072-number embedding (about 1.9 million tokens, roughly $0.24 to run).
3. Trained and compared logistic regression, random forest and gradient boosting on the embeddings, against a product-and-company baseline and a zero-shot GPT-4o-mini model.

## Results

| Model | Test AUC | Top-10% hit rate |
|---|---|---|
| Product and company only | 0.742 | 0.397 |
| Logistic regression, default penalty | 0.686 | 0.377 |
| **Logistic regression, strong penalty** | **0.767** | **0.512** |
| Random forest | 0.774 | 0.519 |
| Gradient boosting | 0.758 | 0.492 |
| LLM zero-shot (GPT-4o-mini) | 0.567 | 0.256 |

![Model comparison](images/model_comparison.png)

## What I learned
- **Accuracy is misleading when outcomes are rare.** Only 16% of complaints got relief, so always guessing "no" scores 84% accuracy while being useless.
- **Regularization prevents memorizing.** The default logistic regression hit 100% training accuracy and did worse on new data; a strong penalty fixed it.
- **I'd recommend the strong-penalty logistic regression.** It nearly matches the random forest but is simpler and faster: 152 of its top 297 flagged complaints got relief, mostly credit card and bank fees that are easy to refund.
- **A general AI model isn't a substitute for training on real outcomes.** The zero-shot LLM judged whether complaints sounded fair and said "yes" too often.
