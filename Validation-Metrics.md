## Selecting the best metrics for evaluating a model:
This is a multi output regression problem, thus we can only train/evaluate our models using **regression** losses/metrics.

With _tf.keras_ we have the option of using the following built in losses/metrics:
- [Accuracy](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/Accuracy)
- [RootMeanSquaredError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/RootMeanSquaredError)
- [MeanAbsoluteError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/MeanAbsoluteError)
- [MeanAbsolutePercentageError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/MeanAbsolutePercentageError)
- [MeanSquaredError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/MeanSquaredError)
- [MeanSquaredLogarithmicError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/MeanSquaredLogarithmicError)
- [CosineSimilarity](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/CosineSimilarity)
- [KLDivergence](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/KLDivergence)
- [LogCoshError](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/LogCoshError)

A possible strategy for selecting a set of metrics which can objectively measure a model's performance could be as follows:
- Plot training and validation error curves of the default DNN model in tensorboard **_for all of the above metrics_**.
- Select a subset of metrics which are not being minimized to a sufficient degree (relative to others). The idea is to correspond the poor performance of the default model with the relevant metric values. Metrics which are already converging to a very low value are not useful and can be discarded. 


Using the above strategy, we have four candidate metrics as follows: `RootMeanSquaredError`, `MeanAbsoluteError`, `MeanAbsolutePercentageError`, and `MeanSquaredError`.

We can now set any one of these four metrics as our loss function whilst also tracking the values of the other three in tensorboard. 

_Model A_ will be objectively better than _Model B_ if _Model A_ manages to minimize a majority of these metrics better than _Model B_. 

Here's an example of the plots we obtain when setting each of these metrics (excluding `MeanAbsolutePercentageError`) as our loss function (orange line is train curve, blue line is validation curve):

- RMSE loss:

![alt text](images/rmse_vs_all.png "Minimizing RMSE")


- MAE loss:

![alt text](images/mae_vs_all.png "Minimizing MAE")


- MSE loss:

![alt text](images/mse_vs_all.png "Minimizing MSE")

The above plots suggest that `RootMeanSquaredError`, `MeanAbsoluteError` and `MeanSquaredError` are all good options for the loss function.

Overall, it is recommended to set any one of these three options as the loss whilst also simultaneously checking the curves of the other three metrics (including `MeanAbsolutePercentageError`) in tensorboard.

- `RootMeanSquaredError` or `MeanSquaredError` is a good & popular choice when we want to minimize the average error. 
- `MeanAbsoluteError` is a good choice when we want to optimize the median error i.e. there should be as many positive errors as there are negative errors.


## Example of validation strategy:

- Comparing train curves of default UNet model trained on 900 events (orange) against the same model trained on 4000 events (red) using RMSE loss:

![alt text](images/train_curves_comparison.png "Comparison of train curves")

- Comparing validation curves of default UNet model trained on 900 events (dark blue) against the same model trained on 4000 events (light blue) using RMSE loss:

![alt text](images/validation_curves_comparison.png "Comparison of validation curves")

As we can see from the above plots, an objectively better model will be produce lower error curves across a majority of the aforementioned four metrics. Since different metrics measure errors differently, some will be minimized to a greater degree than others and thus show much starker differences in a comparison.