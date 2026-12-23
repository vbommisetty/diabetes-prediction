# Diabetes prediction

Quennie Zeng and I predicted whether someone has been diagnosed with diabetes from their age, lifestyle, and basic lab results. We built it for Kaggle's [Playground Series S5E12](https://www.kaggle.com/competitions/playground-series-s5e12), under the team name Ctrl Alt Eat. The competition's data is synthetic: 700,000 labeled people and 300,000 to predict.

![Validation AUC for seven models. Tuned LightGBM is highest at 0.729.](images/validation_auc.png)

The best model, a LightGBM tuned with Optuna, reached a validation AUC of 0.729. Given one person with a diagnosis and one without, it ranks the right one higher about 73% of the time. A score of 0.5 would be a coin flip.

## What we did

1. **Looked at the data.** We compared diagnosed and undiagnosed people on every feature.
2. **Trained six kinds of model** on 80% of the labeled people and scored them on the other 20%.
3. **Tuned the winner.** Tuning only moved LightGBM from 0.727 to 0.729.

The same 20% was used to stop training early and to compare models, so 0.729 is probably slightly optimistic. It is not our leaderboard score.

## A bug worth remembering

A later version of the notebook scored worse, 0.695 instead of 0.729. We had added a step that clips outliers to within 1.5 interquartile ranges, and applied it to every numeric column. Family history, hypertension, and heart disease are yes/no columns where fewer than a quarter of people say yes, so their interquartile range is zero. The step set all three to "no" for everyone. The notebook here is the version without it.

## Run it

Open [`diabetes_prediction.ipynb`](diabetes_prediction.ipynb) on Kaggle and attach the competition's data. The saved results are already in the notebook.
