XGBoost还可以定义验证数据集，验证算法的性能

* 把原始数据集拆分成三份

      train_set = data_set[(data_set.data_set_tag == 1)]
      valid_set = data_set[(data_set.data_set_tag == 2)]
      oot_set = data_set[(data_set.data_set_tag == 3)]

* 转换成DMatrix格式

      train_data = train_set[col_x].as_matrix()
      train_label = train_set['risk_tag_union'].as_matrix()
      dtrain = xgb.DMatrix(train_data, label = train_label)

      valid_data = valid_set[col_x].as_matrix()
      valid_label = valid_set['risk_tag_union'].as_matrix()
      dvalid = xgb.DMatrix(valid_data, label = valid_label)

      oot_data = oot_set[col_x].as_matrix()
      oot_label = oot_set['risk_tag_union'].as_matrix()
      doot = xgb.DMatrix(oot_data, label = oot_label)

* 定义验证数据集

      evallist = [(dtrain, 'train'), (dvalid, 'valid'), (doot, 'oot')]