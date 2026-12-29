# Ad Click Prediction

Which website visitors are likely to click on an ad? A logistic regression on 1,000 visitors, by someone who also works in digital marketing.

**Main finding:** five simple columns are enough. Adding 236 country columns brought no improvement, and the final model reaches **97.7% accuracy on the test set**.

![What drives a click](images/what_drives_a_click.png)

## Which columns help? (5-fold cross-validation)

| Features | Columns | Accuracy, not scaled | Accuracy, scaled |
|---|---|---|---|
| **Basic columns** | 5 | 96.6% | **96.7%** |
| Basic + hour, weekday, month | 8 | 96.4% | 97.0% |
| Basic + every country | 241 | 96.7% | 93.7% |

The small differences are within the normal variation between folds. The one clear change is that country columns hurt once the data is scaled.

In this data, visitors who spend more time online click less. Older visitors and visitors from lower-income areas click more.

![Clickers and non-clickers](images/clickers_vs_non_clickers.png)

## What I did

- Compared clickers with non-clickers
- Tested whether country and time of day improve the model
- Compared logistic regression with a random forest and kept the simpler one
- Read the scaled coefficients to explain the predictions

## Limits

This is a practice dataset with an exact 50/50 split of clicks. Real ads get far fewer clicks, so do not expect this accuracy from a live campaign.

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook ad_click_prediction.ipynb
```

Data: practice advertising dataset provided with the course.

## About

I started this as an exercise in the Udemy *Python for Data Science and Machine Learning Bootcamp*, then extended it: feature tests, time features, scaling, cross-validation and a model comparison.

**Ahmad Asad**, AI student at Nanchang University
