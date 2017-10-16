XGBoost还可以定义验证数据集，验证算法的性能

      evallist = [(dtrain, 'train'), (dvalid, 'valid'), (doot, 'oot')]