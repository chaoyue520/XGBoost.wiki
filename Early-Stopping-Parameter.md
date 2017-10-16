如果有评价数据，可以提前终止程序，这样可以找到最优的迭代次数。XGBoost模型和其他模型一样，如果迭代次数过多，也会进入过拟合。表现就是你随着迭代次数的增加，测试集上的测试误差开始下降。当开始过拟合时，测试集上的测试误差开始上升或者波动。

>>>
XGBoost可以通过设置参数 `early_stopping_rounds` 来解决因为迭代次数过多而过拟合的状态。

      xgb.train( ... , evals=evals , early_stopping_rounds = 100 )

说明：设置early_stopping_rounds=100，当评价指标在100轮迭代之内都没有提升的话，就终止迭代。如果eval_metric有很多个指标，就以最后一个指标为准。

>>>
经验上，选择 early_stopping_rounds = 10%*(总迭代次数)

>>>
当使用了 early_stopping_rounds 参数时，可以通过 `best_interation` 属性来提取出最适合的迭代次数，然后[预测](https://github.com/chaoyue520/XGBoost/wiki/Prediction)的时候就使用stop之前训练的树来[预测](https://github.com/chaoyue520/XGBoost/wiki/Prediction)。