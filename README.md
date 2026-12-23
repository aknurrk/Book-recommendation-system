# Book recommendations with FP-Growth

I used five sample reading histories to find books that readers often picked together. I checked the counts by listing the combinations separately and comparing the totals.

[Python notebook](FP_Growth_Analysis.ipynb) · [Slides](Book_Recommendation_Slides.pdf)

## Results from the published study

The study hid a book from each reader’s history and checked whether it appeared in the recommendations. With ten suggestions, FP-Growth found the hidden book **19.9%** of the time. Random ranking found it **10%** of the time.

![Hit rates for ten recommendations](top-10-hit-rate.png)

| List length | FP-Growth hit rate | Random hit rate | Difference | FP-Growth NDCG |
| --- | ---: | ---: | ---: | ---: |
| 5 | 12.4% | 5.0% | +7.4 pts | 0.075 |
| 10 | 19.9% | 10.0% | +9.9 pts | 0.092 |
| 20 | 26.4% | 20.0% | +6.4 pts | 0.104 |

Only 49.25% of readers matched a rule. Counting every unmatched reader as a miss gave me a hit rate 0.3 percentage points away from the published overall rate. The notebook shows the calculation.

The figures come from *Book Recommendation as Matrix Completion: A Comparative Study*, Table 1 and Figures 12–13. I checked the reported numbers without retraining the models. The models used different groups of readers, which makes direct comparisons difficult.

Run the notebook in Jupyter with Python 3. It uses the standard library. The final section explores what might happen if a second model handled readers who had no match.
