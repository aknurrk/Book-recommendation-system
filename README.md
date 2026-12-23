# Book recommendations with FP-Growth

**Aknur Kalilayeva**  
University of Illinois Urbana-Champaign

[Read the case study](Book_Recommendation_Slides.pdf) or [open the Python notebook](FP_Growth_Analysis.ipynb).

If I know a few books someone likes, can I guess another one they’ve read? I tried FP-Growth on five small, made-up reading histories and checked the counts with a separate counting routine.

The chart below uses published Book-Crossing results. I checked the reported numbers and looked at what happens when the rules have no recommendation for a reader.

[![The top-10 hit rate was 19.9% for FP-Growth and 10.0% for random ranking.](top-10-hit-rate.png)](Book_Recommendation_Slides.pdf)

## Published benchmark results

FP-Growth had its largest advantage over random ranking at 10 recommendations. Longer lists recovered more hidden books, but random ranking also benefited from the extra slots.

| List length | FP-Growth hit rate | Random hit rate | Difference | FP-Growth NDCG |
| --- | ---: | ---: | ---: | ---: |
| 5 | 12.4% | 5.0% | +7.4 pts | 0.075 |
| 10 | 19.9% | 10.0% | +9.9 pts | 0.092 |
| 20 | 26.4% | 20.0% | +6.4 pts | 0.104 |

Only **49.25% of readers** matched a rule. I would test LightGCN+ for readers without a match, then compare the combined approach against each model on the same readers and books. Slides 6 and 15 explain the assumptions and the proposed test.

## How to run the notebook

Open the notebook with a Python 3 kernel in Jupyter and run all cells. The analysis uses only the Python standard library. GitHub also displays the saved outputs.

- **Sections 1-4** cover rating density, the FP-tree implementation and rule strength. I checked the pattern counts against direct enumeration at four support thresholds.
- **Sections 5-7** calculate ranking metrics, compare the models and check the denominators. The reported overall hit rate differs by 0.3 percentage points from a calculation that counts every unmatched reader as a miss.
- **Sections 8-9** explore fallback scenarios and provide a paired bootstrap function for comparing models once predictions for individual readers are available.

## Data and scope

The implementation example uses five synthetic reader histories. The Book-Crossing dataset counts and benchmark scores come from *Book Recommendation as Matrix Completion: A Comparative Study*, Sections 1–3, Table 1 and Figures 12–13. The models used different reader filters. The notebook checks the published summary statistics and does not recreate the original training runs. The fallback estimates are hypothetical.
