运行XGBoost之前，必须设置三种[参数类型](http://xgboost.readthedocs.io/en/latest/parameter.html)：

* general parameters

该类参数控制在提升(boosting)过程中使用哪种booster，常用的booster有树模型(tree model)和线性模型(linear model)。`默认为gbtree`

* booster parameters
* task parameters