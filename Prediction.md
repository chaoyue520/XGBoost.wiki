After you training a model and preparing the data, you can start to do prediction.And if early stopping is enabled during training, you can predict with the best interaion.

      bst.prediction(data_prob , ntree_limit = bst.best_interation)