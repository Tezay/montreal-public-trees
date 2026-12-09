---
title: "Predicting the Trunk Diameter of Montreal Public Trees"
subtitle: "MOD10 Introduction to Machine Learning, final project report"
author: "CUPILLARD Eliot, DENOUAL Romain, ROY-NOUGUIER Erwann"
date: "December 2026"
---

# 1. Problem and dataset

The City of Montreal lists its public trees: species, place, borough, planting date and trunk diameter. The trunk diameter is measured at 1.4 m and called DHP. Measuring it means sending someone to each tree. We ask a simple question: can we predict the DHP of a public tree from its species, location and age?

A good estimate could help to plan pruning or budgets, or to fill gaps in the inventory. DHP is a number, so this is a regression problem.

- **Data:** Arbres publics sur le territoire de la Ville, City of Montreal, licence CC BY 4.0. We use an unchanged copy of 2026-10-07, saved on Zenodo so that everyone works on the same file.
- **Size:** 335,494 trees and 33 columns. The useful features are numbers (position, dates) and categories (borough, type of place, species).
- **Target:** `DHP`. Median 19, mean 25.2.

# 2. Exploration and preprocessing

## What we found

![Left: distribution of DHP. Right: DHP and age, for trees with a known age.](figures/exploration.png)

- 26.8% of the trees have a DHP of exactly 5. Of these trees with a known age, 87% have age 0. So 5 looks like the size written for a newly planted tree, and we keep it.
- Age and DHP are strongly linked (correlation 0.84 when the age is known).
- The age is unknown for 40% of the trees, and these trees are much bigger (median DHP 41 against 10 for street trees). We keep them and mark them with `age_missing`.
- About two trees out of three are street trees. The others are in parks.

## Cleaning

- We drop the columns that only exist for one type of tree, such as the street address or the park name.
- We drop the trees with no DHP or no position, with DHP = 0 or above 250, or far from Montreal. The 13 trees above 250 go up to 925, and some are small species (`Ostrya virginiana` at 259). Trees from 150 to 250 look like real big trees, so we keep them.
- In Deliverable 5, a map showed 489 Ville-Marie park trees placed far north-west of downtown. We now drop every tree more than 0.12 degree (about 10 km) from the middle of its borough: 490 trees. 334,460 trees are left.
- Age is the year of measurement minus the year of planting. Ages below 0 or above 100 are treated as unknown. Montreal surely has older trees, but not with a planting date in this file. Almost no tree is between 80 and 100 years old. The 123 trees above 100 are mostly in Saint-Léonard, planted in 1901 to 1904, with a median DHP of 23, against 59 for trees of 60 to 100 years. These dates look like mistakes, so a limit of 150 or 200 would only add them back.

## Encoding, split and scaling

We split first: 80% train, 20% test, with a fixed seed. In Deliverable 2, some steps used all the trees before the split. Now the train set alone gives the age median (used to fill unknown ages), the 30 most common species and the 10 most common places. Rare values become "Other". Categories become 0/1 columns. `Latitude`, `Longitude` and `age` are scaled with a scaler fitted on the train set. In the end we have 61 features.

# 3. Methods

| Model | Why |
|---|---|
| Baseline: mean DHP | The score to beat |
| Linear regression | Simple, fast, and we can read its coefficients |
| KNN regression | Close trees of the same species and age should have a close size |
| K-Means and hierarchical clustering | To look for groups of trees, without the target |

- **Tuning:** k for KNN is chosen with 5-fold cross-validation on 50,000 train trees.
- **Cross-validation:** 5-fold cross-validation on the train set gives the main scores. The rows are mixed first, because the file is sorted by borough.
- **Final test:** the test set is used once at the end.
- **New boroughs:** we also train on 12 boroughs and predict the 13th, because a random split puts trees of the same street in both train and test.

# 4. Results and evaluation

## Tuning

![Mean R² of 5-fold cross-validation for each k.](figures/knn_tuning.png){width=60%}

k = 5 gives the best mean R² (0.682), with k = 9 very close. k = 1 is clearly worse (0.574). This confirms the choice made in Deliverable 4.

## Main results

| Model | 5-fold CV R² (train) | Test R² | Test RMSE | Train R² |
|---|---|---|---|---|
| Baseline (mean) | | 0.000 | 22.0 | |
| Linear regression | 0.604 ± 0.001 | 0.605 | 13.8 | 0.604 |
| KNN (k = 5) | 0.759 ± 0.002 | 0.765 | 10.7 | 0.855 |

- KNN is the most accurate. Its RMSE is 10.7, against 22.0 for the baseline.
- The scores are almost the same in every fold, so they are not a lucky split.
- The linear regression has the same score on train and test, so we see no sign of overfitting. It is rather too simple.
- KNN has a gap of 0.09 between train and test. Part of it is normal, because each train tree is one of its own neighbours.

## Residuals

![Predicted against real DHP on the test set. The red line is a perfect prediction.](figures/residuals.png)

Both models give too much to small trees and too little to big trees. For trees above 60, the linear regression misses by 26.2 on average, KNN by 14.6. KNN has an error under 10 for 80% of the trees, the linear regression for 66%.

## New boroughs

![R² on the random test set and on boroughs the model has never seen.](figures/model_comparison.png){width=60%}

On new boroughs, the order changes. The linear regression keeps R² = 0.571, while KNN falls to 0.456. KNN depends on close trees of the same street, and the linear regression learns general trends.

![R² on each borough when the model has never seen it.](figures/borough_r2.png){width=70%}

The score also depends a lot on the borough. It goes from 0.674 (Villeray-Saint-Michel - Parc-Extension) to −0.580 (Lachine). In Lachine, only 3% of the trees have DHP = 5, against 17% or more in every other borough. New trees are not recorded the same way there.

## What the linear regression learned

- One standard deviation of age (13.3 years) adds 9.75 to the DHP.
- Trees with an unknown age get +23.3.
- Remarkable trees get +36.7.
- Street trees get +5.6 compared with park trees.
- The position counts very little.

## Groups of trees

With 4 columns (position, age, street or park), K-Means gives the best silhouette at k = 4 (0.421). We find four groups: old street trees, park trees, young street trees and trees of the west of the island. Only the old street trees are clearly bigger (mean DHP 44 against 21 to 24).

![The four K-Means groups on a map of 20,000 random trees.](figures/kmeans_map.png){width=75%}

![Dendrogram of a hierarchical clustering (Ward) on 2,000 random trees.](figures/dendrogram.png)

Hierarchical clustering needs a sample, so we use 2,000 trees. The dendrogram also suggests 4 groups. HCA is slightly better than K-Means on these trees (silhouette 0.421 against 0.416, Davies-Bouldin 0.904 against 0.937), and the groups are almost the same. Only the west group is smaller. The groups come from position, age and type, which the regression already uses, and only one group has a clearly different DHP. So we use clustering to describe the trees. We did not test the groups as a new feature.

# 5. Discussion

## Limitations

- About 40% of the DHP variation is not explained by the linear regression (R² 0.605), and big old trees are underestimated by both models.
- The age is unknown for 40% of the trees. We fill it with the median, and `age_missing` does a lot of the work.
- Boroughs do not record the data the same way (Lachine and DHP = 5). A model can fail on a borough it has not seen.
- KNN is slow on 334,000 trees, and it needs all the training data to predict.
- The scaler is fitted on the whole train set before cross-validation. It only learns a mean and a standard deviation for 3 columns, so the effect should be very small.

## Ethics

- **Missing trees:** only public trees are listed, not private gardens. Some areas may be measured less often or less carefully.
- **Cost of error:** if the city plans care or budgets with these predictions, the big old trees would get too little. These trees cost the most to care for.
- **Fairness:** the error is not the same in every borough. Areas like Lachine or Verdun would get worse estimates.
- **Privacy:** small risk. The data has no personal information, only trees on public land.

## Future work

- Ask the city how DHP = 5 and unknown ages are recorded, borough by borough.
- Try models that can follow a curve, since a straight line is too simple here.
- Add new features, for example the time since the last measurement.

# 6. Conclusion

We can predict the trunk diameter of a Montreal public tree fairly well. KNN (k = 5) is the most accurate on known boroughs, with R² 0.765 and an RMSE of 10.7. The linear regression is less accurate (R² 0.605), but it holds better on a new borough (0.571 against 0.456) and is easy to read. Age, unknown age, type of place and species explain most of the trunk size. Both models underestimate the biggest trees, so we would use them for groups of trees, not to decide about one old tree.

# References

- City of Montreal, *Arbres publics sur le territoire de la Ville*, https://donnees.montreal.ca/dataset/arbres, licence CC BY 4.0.
- Copy used (2026-10-07): https://doi.org/10.5281/zenodo.23540888
- scikit-learn, pandas, NumPy, Matplotlib and SciPy documentation.
- MOD10 course material (Concordia Continuing Education, Fall 2026).

# Appendix

- **Code:** https://github.com/Tezay/montreal-public-trees. The notebook `notebooks/final_project.ipynb` runs the whole project from the raw file. The weekly deliverables are in the same folder.
