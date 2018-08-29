# TreeBased Model
## Decision Tree
DecisionTreeClassifier() 
* criterion='gini', 
* splitter='best', 
* max_depth=None, 
* min_samples_split=2, 
* min_samples_leaf=1, 
* min_weight_fraction_leaf=0.0, 
* max_features=None, 
* random_state=None, 
* leaf_nodes=None, 
* min_impurity_split=1e-07, 
* class_weight=None, 
* presort=False

[sklearn.tree.DecisionTreeClassifier](http://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

## RandomForest 
RandomForestClassifier() 
* n_estimators
* criterion
* max_features
* max_depth
* min_samples_split
* min_samples_leaf
* min_weight_fraction_leaf
* max_leaf_nodes
* min_impurity_split
* bootstrap
* oob_score
* n_jobs
* random_state
* verbose
* warm_start
* class_weight

[参考](https://data-science.gr.jp/implementation/iml_sklearn_random_forest.html)

## Gradient Boosting Decision Tree
GradientBoostingClassifier()

* loss 
* learning_rate 
* n_estimators 
* max_depth 
* criterion 
* min_samples_split
* min_samples_leaf 
* min_weight_fraction_leaf
* subsample 
* max_features
* max_leaf_nodes 
* min_impurity_split 
* min_impurity_decrease 
* init 
* verbose 
* warm_start 
* random_state 
* presort 

[sklearn.ensemble.GradientBoostingClassifier](http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)

## XGB (eXtreme Gradient Boosting)
XGBClassifier()
XGBRegressor()
1. 全体パラメーター
* booster：実行するモデルのタイプをツリーモデルか線形モデルのどちらかを指定できる。
* silent
* nthread
2. ブースターパラメータ
* eta：学習率を調整できる。小さくすることで、モデルの頑健性を高めることができる。
* min_child_weigh：子ノードにおいて観察されるデータの重み付けの合計値の最小の値で、過学習を避けるために用いられる。
* max_depth：木の深さの最大値。高いと過学習しやすくなる。
* max_leaf_nodes
* gamma
* max_delta_step
* subsample
* colsample_bytree：各木においてランダムに抽出される列の割合
* colsample_bylevel
* lambda
* alpha
* scale_pos_weight
3. 学習タスクパラメータ
* objective
* eval_metric
* seed



