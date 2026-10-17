# 環境

- R: 4.6.1
- tidymodels: 1.5.0

# データの取得と分割

## 学習データと検証データに分割

```r
# iris
df.iris <- tibble::tibble(iris) %>%
  dplyr::mutate(
    # 2 値分類に変更
    Species = factor(ifelse(Species == "setosa", "setosa", "others"))
  )

# 学習・検証用にデータを分割
data_split <- rsample::initial_split(df.iris, strata = "Species")
```

## CV の作成

```r
cv_folds <- rsample::training(data_split) %>%
  rsample::vfold_cv(v = 5, strata = "Species")
```

# 複数 workflow のサンプル

`workflowsets::workflow_set` を用いて下記それぞれが複数選択肢を持つパターンを試す
- モデル式
- レシピ(recipe)
- 学習アルゴリズム(モデル)
- ハイパーパラメータ

## モデル式

### 複数モデル式の定義

```r
formulas <- workflowsets::leave_var_out_formulas(Species ~ ., data = df.iris, full_model = T)
```

### 学習の実行

```r
results <- workflowsets::workflow_set(
    # 複数モデル式を設定
    preproc = formulas,
    # 単一モデルを設定
    models  = list(
      # ロジスティック回帰
      logistic = parsnip::logistic_reg(engine = "glm")
    )
  ) %>%

  # fit_resamples 関数を適用
  workflowsets::workflow_map(
    fn = "fit_resamples",
    resamples = cv_folds,
    metrics = yardstick::metric_set(mn_log_loss)
  )
```

### 評価の取得

```r
workflowsets::rank_results(
  results,
  rank_metric = "mn_log_loss",
  select_best = T
) %>%
  dplyr::select(
    rank,
    wflow_id,
    metric = .metric,
    mean
  )
```

## レシピ(recipe)

### 複数レシピの定義

```r
recipe_list <- list(
  base = recipes::recipe(Species ~ ., data = rsample::training(data_split)),
  pca  = recipes::recipe(Species ~ ., data = rsample::training(data_split)) %>%
    recipes::step_mutate(across(c(where(is.numeric)), identity, .names = "pca_{.col}")) %>%
    recipes::step_normalize(starts_with("pca_")) %>%
    recipes::step_pca(starts_with("pca_"), num_comp = 3)
)
```

### 学習の実行

```r
results <- workflowsets::workflow_set(
    # 複数レシピを設定
    preproc = recipe_list,
    # 単一モデルを設定
    models  = list(
      logistic = parsnip::logistic_reg(engine = "glm")
    )
  ) %>%
  workflowsets::workflow_map(
    fn = "fit_resamples",
    resamples = cv_folds,
    metrics = yardstick::metric_set(mn_log_loss)
  )
```

### 評価の取得

```r
workflowsets::rank_results(
  results,
  rank_metric = "mn_log_loss",
  select_best = T
) %>%
  dplyr::select(
    rank,
    wflow_id,
    metric = .metric,
    mean
  )
```

## アルゴリズム(モデル)

### 複数モデルの作成

```r
model_list <- list(
  logistic = parsnip::logistic_reg() %>%
    parsnip::set_engine("glm"),
  random_rorest = parsnip::rand_forest() %>%
    parsnip::set_mode("regression") %>%
    parsnip::set_engine("ranger")
)
```

### 学習の実行

```r
results <- workflowsets::workflow_set(
    # 単一レシピを設定
    preproc = list(
      base = recipes::recipe(Species ~ ., data = rsample::training(data_split))
    ),
    # 複数モデルを設定
    models  = model_list
  ) %>%
  workflowsets::workflow_map(
    fn = "fit_resamples",
    resamples = cv_folds,
    metrics = yardstick::metric_set(mn_log_loss)
  )
```

### 評価の取得

```r
workflowsets::rank_results(
  results,
  rank_metric = "mn_log_loss",
  select_best = T
) %>%
  dplyr::select(
    rank,
    wflow_id,
    metric = .metric,
    mean
  )
```

## ハイパーパラメータ

### 複数ハイパーパラメータの生成

```r
grid <- dials::grid_regular(
  # RandomForest を前提
  dials::mtry(range = c(2, 4)),
  dials::min_n(range = c(5, 20)),

  # 上記範囲を 5 分割(範囲が小さい場合は小さい方に合わせる)
  levels = 5
)
```

### 学習の実行

```r
results <- workflowsets::workflow_set(
  # 単一レシピを設定
  preproc = list(
    base = recipes::recipe(Species ~ ., data = rsample::training(data_split))
  ),
  # 単一モデルを設定
  models  = list(
    logistic = parsnip::rand_forest(
      engine = "ranger",
      mode = "classification"
    ) %>%
      parsnip::set_args(
        mtry  = tune(),
        min_n = tune()
      )
  )
) %>%
  workflowsets::option_add(
    grid = grid,
    id = "base_logistic"
  ) %>%
  workflowsets::workflow_map(
    fn = "tune_grid",
    resamples = cv_folds,
    metrics = yardstick::metric_set(mn_log_loss)
  )
```

### 評価の取得

```r
# rank_metrics で比較して最適なデータを取得する
best_rank <- workflowsets::rank_results(
  results,
  rank_metric = "mn_log_loss",
  select_best = T
)

# 見え方の調整
best_rank %>%
  dplyr::select(
    rank,
    wflow_id,
    metric = .metric,
    mean
  )
```

### 最適パラメータの抽出

```r
workflowsets::extract_workflow_set_result(
  results,
  id = best_rank$wflow_id[1]
) %>%

  # metric の平均で比較して最適なパラメータを選択
  tune::select_best(metric = "mn_log_loss")
```

# 参考

- [Rユーザのためのtidymodels[実践]入門](https://gihyo.jp/book/2023/978-4-297-13236-1)