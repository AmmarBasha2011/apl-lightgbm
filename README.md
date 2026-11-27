# مكتبة lightgbm للغة APL

كلمات عربية للغة APL تلف lightgbm, lightgbm.basic, lightgbm.callback, lightgbm.compat, lightgbm.dask, lightgbm.engine, lightgbm.plotting, lightgbm.sklearn.

## التثبيت

```
عمار مكتبة تحميل lightgbm
```

أو من داخل مشروعك:

```apl
استورد lightgbm
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها lightgbm، lightgbm.basic، lightgbm.callback، lightgbm.compat، lightgbm.dask، lightgbm.engine، lightgbm.plotting، lightgbm.sklearn، فلازم تكون متسطبة:

```
pip install lightgbm lightgbm.basic lightgbm.callback lightgbm.compat lightgbm.dask lightgbm.engine lightgbm.plotting lightgbm.sklearn
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `لايت_جي_بي_إم_باسيك_LGBM_ديبريكاتيون_وارنينج` | `lightgbm.basic.LGBMDeprecationWarning` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير` | `lightgbm.basic.Booster` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_أضف_فاليد` | `lightgbm.basic.Booster.add_valid` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_بريديكت` | `lightgbm.basic.Booster.predict` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_تريس_إلى_داتافرام` | `lightgbm.basic.Booster.trees_to_dataframe` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_جلب_قسّم_قيمة_هيستوجرام` | `lightgbm.basic.Booster.get_split_value_histogram` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_جلب_ليف_اوتبوت` | `lightgbm.basic.Booster.get_leaf_output` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_حدّث` | `lightgbm.basic.Booster.update` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_رولباك_واحد_تكرار` | `lightgbm.basic.Booster.rollback_one_iter` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ريسيت_باراميتير` | `lightgbm.basic.Booster.reset_parameter` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ريفيت` | `lightgbm.basic.Booster.refit` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ساف_موديل` | `lightgbm.basic.Booster.save_model` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_شوفل_موديلس` | `lightgbm.basic.Booster.shuffle_models` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ضبط_ترين_بيانات_اسم` | `lightgbm.basic.Booster.set_train_data_name` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ضبط_ليف_اوتبوت` | `lightgbm.basic.Booster.set_leaf_output` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_ضبط_نيتورك` | `lightgbm.basic.Booster.set_network` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_فري_داتاسيت` | `lightgbm.basic.Booster.free_dataset` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_فري_نيتورك` | `lightgbm.basic.Booster.free_network` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_فرّغ_موديل` | `lightgbm.basic.Booster.dump_model` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_فيتور_اسم` | `lightgbm.basic.Booster.feature_name` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_فيتور_يمبورتانك` | `lightgbm.basic.Booster.feature_importance` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_كورينت_يتيراتيون` | `lightgbm.basic.Booster.current_iteration` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_لوير_باوند` | `lightgbm.basic.Booster.lower_bound` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_موديل_إلى_نص` | `lightgbm.basic.Booster.model_to_string` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_موديل_فروم_نص` | `lightgbm.basic.Booster.model_from_string` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_نوم_تريس` | `lightgbm.basic.Booster.num_trees` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_نوم_فيتور` | `lightgbm.basic.Booster.num_feature` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_نوم_موديل_بير_يتيراتيون` | `lightgbm.basic.Booster.num_model_per_iteration` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_وبير_باوند` | `lightgbm.basic.Booster.upper_bound` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_يفال` | `lightgbm.basic.Booster.eval` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_يفال_ترين` | `lightgbm.basic.Booster.eval_train` | دالة |
| `لايت_جي_بي_إم_باسيك_بوستير_يفال_فاليد` | `lightgbm.basic.Booster.eval_valid` | دالة |
| `لايت_جي_بي_إم_باسيك_تسلسل` | `lightgbm.basic.Sequence` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت` | `lightgbm.basic.Dataset` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_أضف_فيتوريس_فروم` | `lightgbm.basic.Dataset.add_features_from` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_إنشاء_فاليد` | `lightgbm.basic.Dataset.create_valid` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_بارامس` | `lightgbm.basic.Dataset.get_params` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_بوسيتيون` | `lightgbm.basic.Dataset.get_position` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_بيانات` | `lightgbm.basic.Dataset.get_data` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_جمّع` | `lightgbm.basic.Dataset.get_group` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_ريف_سلسلة` | `lightgbm.basic.Dataset.get_ref_chain` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_فيتور_اسم` | `lightgbm.basic.Dataset.get_feature_name` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_فيلد` | `lightgbm.basic.Dataset.get_field` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_لابيل` | `lightgbm.basic.Dataset.get_label` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_ويغت` | `lightgbm.basic.Dataset.get_weight` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_جلب_ينيت_سكور` | `lightgbm.basic.Dataset.get_init_score` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ساف_بيناري` | `lightgbm.basic.Dataset.save_binary` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_سوبسيت` | `lightgbm.basic.Dataset.subset` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_بوسيتيون` | `lightgbm.basic.Dataset.set_position` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_جمّع` | `lightgbm.basic.Dataset.set_group` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_ريفيرينك` | `lightgbm.basic.Dataset.set_reference` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_فيتور_اسم` | `lightgbm.basic.Dataset.set_feature_name` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_فيلد` | `lightgbm.basic.Dataset.set_field` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_كاتيجوريكال_فيتور` | `lightgbm.basic.Dataset.set_categorical_feature` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_لابيل` | `lightgbm.basic.Dataset.set_label` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_ويغت` | `lightgbm.basic.Dataset.set_weight` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_ضبط_ينيت_سكور` | `lightgbm.basic.Dataset.set_init_score` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_فيتور_نوم_بين` | `lightgbm.basic.Dataset.feature_num_bin` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_كونستروكت` | `lightgbm.basic.Dataset.construct` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_نوم_بيانات` | `lightgbm.basic.Dataset.num_data` | دالة |
| `لايت_جي_بي_إم_باسيك_داتاسيت_نوم_فيتور` | `lightgbm.basic.Dataset.num_feature` | دالة |
| `لايت_جي_بي_إم_باسيك_ريجيستير_لوجير` | `lightgbm.basic.register_logger` | دالة |
| `لايت_جي_بي_إم_باسيك_ليغت_GBM_خطأ` | `lightgbm.basic.LightGBMError` | دالة |
| `لايت_جي_بي_إم_باسيك_يفال_نتيجة` | `lightgbm.basic.EvalResult` | دالة |
| `لايت_جي_بي_إم_باسيك_يفال_نتيجة_هل_كف_نتيجة` | `lightgbm.basic.EvalResult.is_cv_result` | دالة |
| `لايت_جي_بي_إم_بلوتينج_إنشاء_تري_ديجراف` | `lightgbm.plotting.create_tree_digraph` | دالة |
| `لايت_جي_بي_إم_بلوتينج_بلوت_تري` | `lightgbm.plotting.plot_tree` | دالة |
| `لايت_جي_بي_إم_بلوتينج_بلوت_قسّم_قيمة_هيستوجرام` | `lightgbm.plotting.plot_split_value_histogram` | دالة |
| `لايت_جي_بي_إم_بلوتينج_بلوت_متري` | `lightgbm.plotting.plot_metric` | دالة |
| `لايت_جي_بي_إم_بلوتينج_بلوت_يمبورتانك` | `lightgbm.plotting.plot_importance` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير` | `lightgbm.dask.DaskLGBMRanker` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير_إلى_لوكال` | `lightgbm.dask.DaskLGBMRanker.to_local` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير_بريديكت` | `lightgbm.dask.DaskLGBMRanker.predict` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير_ضبط_بريديكت_ريكويست` | `lightgbm.dask.DaskLGBMRanker.set_predict_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير_ضبط_فيت_ريكويست` | `lightgbm.dask.DaskLGBMRanker.set_fit_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_رانكير_فيت` | `lightgbm.dask.DaskLGBMRanker.fit` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور` | `lightgbm.dask.DaskLGBMRegressor` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_إلى_لوكال` | `lightgbm.dask.DaskLGBMRegressor.to_local` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_بريديكت` | `lightgbm.dask.DaskLGBMRegressor.predict` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_ضبط_بريديكت_ريكويست` | `lightgbm.dask.DaskLGBMRegressor.set_predict_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_ضبط_سكور_ريكويست` | `lightgbm.dask.DaskLGBMRegressor.set_score_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_ضبط_فيت_ريكويست` | `lightgbm.dask.DaskLGBMRegressor.set_fit_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_ريجريسور_فيت` | `lightgbm.dask.DaskLGBMRegressor.fit` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير` | `lightgbm.dask.DaskLGBMClassifier` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_إلى_لوكال` | `lightgbm.dask.DaskLGBMClassifier.to_local` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_بريديكت` | `lightgbm.dask.DaskLGBMClassifier.predict` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_بريديكت_بروبا` | `lightgbm.dask.DaskLGBMClassifier.predict_proba` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_ضبط_بريديكت_بروبا_ريكويست` | `lightgbm.dask.DaskLGBMClassifier.set_predict_proba_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_ضبط_بريديكت_ريكويست` | `lightgbm.dask.DaskLGBMClassifier.set_predict_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_ضبط_ديسيسيون_فونكتيون_ريكويست` | `lightgbm.dask.DaskLGBMClassifier.set_decision_function_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_ضبط_سكور_ريكويست` | `lightgbm.dask.DaskLGBMClassifier.set_score_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_ضبط_فيت_ريكويست` | `lightgbm.dask.DaskLGBMClassifier.set_fit_request` | دالة |
| `لايت_جي_بي_إم_داسك_داسك_LGBM_كلاسيفير_فيت` | `lightgbm.dask.DaskLGBMClassifier.fit` | دالة |
| `لايت_جي_بي_إم_رد_نداء_رد_نداء_ينف` | `lightgbm.callback.CallbackEnv` | دالة |
| `لايت_جي_بي_إم_رد_نداء_ريسيت_باراميتير` | `lightgbm.callback.reset_parameter` | دالة |
| `لايت_جي_بي_إم_رد_نداء_ريكورد_يفالواتيون` | `lightgbm.callback.record_evaluation` | دالة |
| `لايت_جي_بي_إم_رد_نداء_سجل_يفالواتيون` | `lightgbm.callback.log_evaluation` | دالة |
| `لايت_جي_بي_إم_رد_نداء_يرلي_إيقاف_استثناء` | `lightgbm.callback.EarlyStopException` | دالة |
| `لايت_جي_بي_إم_رد_نداء_يرلي_ستوبينج` | `lightgbm.callback.early_stopping` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_رانكير` | `lightgbm.sklearn.LGBMRanker` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_رانكير_ضبط_بريديكت_ريكويست` | `lightgbm.sklearn.LGBMRanker.set_predict_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_رانكير_ضبط_فيت_ريكويست` | `lightgbm.sklearn.LGBMRanker.set_fit_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_رانكير_فيت` | `lightgbm.sklearn.LGBMRanker.fit` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_ريجريسور` | `lightgbm.sklearn.LGBMRegressor` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_ريجريسور_ضبط_بريديكت_ريكويست` | `lightgbm.sklearn.LGBMRegressor.set_predict_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_ريجريسور_ضبط_سكور_ريكويست` | `lightgbm.sklearn.LGBMRegressor.set_score_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_ريجريسور_ضبط_فيت_ريكويست` | `lightgbm.sklearn.LGBMRegressor.set_fit_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_ريجريسور_فيت` | `lightgbm.sklearn.LGBMRegressor.fit` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير` | `lightgbm.sklearn.LGBMClassifier` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_بريديكت` | `lightgbm.sklearn.LGBMClassifier.predict` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_بريديكت_بروبا` | `lightgbm.sklearn.LGBMClassifier.predict_proba` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ديسيسيون_فونكتيون` | `lightgbm.sklearn.LGBMClassifier.decision_function` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ضبط_بريديكت_بروبا_ريكويست` | `lightgbm.sklearn.LGBMClassifier.set_predict_proba_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ضبط_بريديكت_ريكويست` | `lightgbm.sklearn.LGBMClassifier.set_predict_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ضبط_ديسيسيون_فونكتيون_ريكويست` | `lightgbm.sklearn.LGBMClassifier.set_decision_function_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ضبط_سكور_ريكويست` | `lightgbm.sklearn.LGBMClassifier.set_score_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_ضبط_فيت_ريكويست` | `lightgbm.sklearn.LGBMClassifier.set_fit_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_كلاسيفير_فيت` | `lightgbm.sklearn.LGBMClassifier.fit` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل` | `lightgbm.sklearn.LGBMModel` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_بريديكت` | `lightgbm.sklearn.LGBMModel.predict` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_جلب_بارامس` | `lightgbm.sklearn.LGBMModel.get_params` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_ضبط_بارامس` | `lightgbm.sklearn.LGBMModel.set_params` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_ضبط_بريديكت_ريكويست` | `lightgbm.sklearn.LGBMModel.set_predict_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_ضبط_فيت_ريكويست` | `lightgbm.sklearn.LGBMModel.set_fit_request` | دالة |
| `لايت_جي_بي_إم_سكليرن_LGBM_موديل_فيت` | `lightgbm.sklearn.LGBMModel.fit` | دالة |
| `لايت_جي_بي_إم_ينجين_CV_بوستير` | `lightgbm.engine.CVBooster` | دالة |
| `لايت_جي_بي_إم_ينجين_CV_بوستير_ساف_موديل` | `lightgbm.engine.CVBooster.save_model` | دالة |
| `لايت_جي_بي_إم_ينجين_CV_بوستير_موديل_إلى_نص` | `lightgbm.engine.CVBooster.model_to_string` | دالة |
| `لايت_جي_بي_إم_ينجين_CV_بوستير_موديل_فروم_نص` | `lightgbm.engine.CVBooster.model_from_string` | دالة |
| `لايت_جي_بي_إم_ينجين_ترين` | `lightgbm.engine.train` | دالة |
| `لايت_جي_بي_إم_ينجين_كف` | `lightgbm.engine.cv` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `lightgbm_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي lightgbm، lightgbm.basic، lightgbm.callback، lightgbm.compat، lightgbm.dask، lightgbm.engine، lightgbm.plotting، lightgbm.sklearn، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
