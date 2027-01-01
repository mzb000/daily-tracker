# 🧠 Machine Learning & Data Science Daily Lab

Welcome to the **Machine Learning & Data Science Daily Lab**! This repository is an open-source, daily-updated educational resource featuring interactive Jupyter Notebooks (`.ipynb`) with step-by-step mathematical derivations, clean runnable code, line-by-line breakdowns, and interview prep designed to help practitioners master machine learning from first principles.

---

## 📚 Complete Curriculum Index

### 📍 Week 1: Foundations of Scientific Computing & Math
- 📓 **[01_numpy_basics_and_memory.ipynb](01-python-data-science/01_numpy_basics_and_memory.ipynb)**: Contiguous memory, SIMD vectorization, float32 vs float64.
- 📓 **[02_broadcasting_and_indexing.ipynb](01-python-data-science/02_broadcasting_and_indexing.ipynb)**: Array shape alignment and high-speed Boolean masking.
- 📓 **[03_vectorization_benchmarks.ipynb](01-python-data-science/03_vectorization_benchmarks.ipynb)**: Pure Python loops vs C-compiled NumPy arrays benchmark.
- 📓 **[04_matrix_operations_linear_algebra.ipynb](01-python-data-science/04_matrix_operations_linear_algebra.ipynb)**: Dot products, matrix multiplication ($A @ B$), determinants, and inverses.
- 📓 **[05_random_sampling_distributions.ipynb](01-python-data-science/05_random_sampling_distributions.ipynb)**: Seed reproducibility, Gaussian distributions, and train/test shuffling.
- 📓 **[06_einsum_and_tensor_contractions.ipynb](01-python-data-science/06_einsum_and_tensor_contractions.ipynb)**: Einstein summation convention, tensor contractions, and batched multi-head attention scores.
- 📓 **[07_memory_strides_and_c_vs_fortran_layout.ipynb](01-python-data-science/07_memory_strides_and_c_vs_fortran_layout.ipynb)**: Array memory strides, C-order vs Fortran layout, zero-copy views, and cache line locality.
- 📓 **[08_numpy_memory_mapping_and_memmap.ipynb](01-python-data-science/08_numpy_memory_mapping_and_memmap.ipynb)**: Out-of-core processing with `np.memmap`, OS virtual memory page faults, and chunked binary I/O.
- 📓 **[09_numpy_c_api_and_cython_acceleration.ipynb](01-python-data-science/09_numpy_c_api_and_cython_acceleration.ipynb)**: Typed memoryviews, C-stride pointers, Amdahl's law speedup, and GIL release acceleration.


- 🔬 **[10_numpy_ufuncs_and_vectorize_internals.ipynb](01-python-data-science/10_numpy_ufuncs_and_vectorize_internals.ipynb)**: Universal functions (`ufunc`), fast loop dispatch, C-level type loops, and custom `@np.vectorize` kernels.
- 🔬 **[11_sparse_matrices_csr_csc_coo_scratch.ipynb](01-python-data-science/11_sparse_matrices_csr_csc_coo_scratch.ipynb)**: Sparse matrix storage formats (CSR, CSC, COO) and Sparse Matrix-Vector Multiplication (SpMV) from scratch.
- 🔬 **[12_svd_singular_value_decomposition_scratch.ipynb](01-python-data-science/12_svd_singular_value_decomposition_scratch.ipynb)**: Singular Value Decomposition ($A = U \Sigma V^T$), Eckart-Young low-rank approximation, and image compression.
- 🔬 **[13_pseudo_inverse_moore_penrose_scratch.ipynb](01-python-data-science/13_pseudo_inverse_moore_penrose_scratch.ipynb)**: Moore-Penrose Pseudoinverse ($A^+$), condition numbers, and SVD numerical regularization.
- 📓 **[NumPy_Mastery_Lab.ipynb](01-python-data-science/NumPy_Mastery_Lab.ipynb)**: Beginner lab: vectorization benchmark, array shapes, broadcasting rules, and a linear layer forward pass.
---

### 📍 Week 2: Advanced Data Wrangling & Cleaning
- 📓 **[01_series_and_dataframes.ipynb](02-pandas-data-wrangling/01_series_and_dataframes.ipynb)**: Dataframe anatomy, `loc` vs `iloc` selection mechanics.
- 📓 **[02_missing_data_imputation.ipynb](02-pandas-data-wrangling/02_missing_data_imputation.ipynb)**: Median vs Mean vs Mode imputation for null hygiene.
- 📓 **[03_groupby_and_aggregations.ipynb](02-pandas-data-wrangling/03_groupby_and_aggregations.ipynb)**: Split-Apply-Combine patterns and pivot tables.
- 📓 **[04_outlier_detection_and_remediation.ipynb](02-pandas-data-wrangling/04_outlier_detection_and_remediation.ipynb)**: IQR outlier bounds, Z-Score, and Winsorization (capping).
- 📓 **[05_merging_and_joining_datasets.ipynb](02-pandas-data-wrangling/05_merging_and_joining_datasets.ipynb)**: Relational joins (Inner, Left, Outer) for multi-table features.
- 📓 **[06_advanced_datetime_and_window_functions.ipynb](02-pandas-data-wrangling/06_advanced_datetime_and_window_functions.ipynb)**: Rolling windows, Exponentially Weighted Moving Averages (EWMA), and lag feature engineering.
- 📓 **[07_memory_optimization_categorical_and_downcasting.ipynb](02-pandas-data-wrangling/07_memory_optimization_categorical_and_downcasting.ipynb)**: Integer/float downcasting, Categorical dictionary encoding, and chunked CSV streaming.
- 📓 **[08_pandas_to_arrow_and_polars_interop.ipynb](02-pandas-data-wrangling/08_pandas_to_arrow_and_polars_interop.ipynb)**: Apache Arrow zero-copy memory layout, PyArrow string dtypes, and Polars lazy query plan optimization.
- 📓 **[09_custom_rolling_apply_and_numba.ipynb](02-pandas-data-wrangling/09_custom_rolling_apply_and_numba.ipynb)**: High-performance rolling window analytics, Welford's algorithm for rolling variance, and Numba JIT acceleration.


- 🔬 **[10_multiindex_hierarchical_dataframes.ipynb](02-pandas-data-wrangling/10_multiindex_hierarchical_dataframes.ipynb)**: MultiIndex hierarchical indexing, tuple keys, level cross-section slicing (`xs`), and `unstack` reshaping.
- 🔬 **[11_time_series_resampling_and_asof_joins.ipynb](02-pandas-data-wrangling/11_time_series_resampling_and_asof_joins.ipynb)**: Financial time-series resampling, custom calendar frequencies, and point-in-time `merge_asof` without lookahead bias.
- 🔬 **[12_string_vectorization_and_regex_wrangling.ipynb](02-pandas-data-wrangling/12_string_vectorization_and_regex_wrangling.ipynb)**: High-speed vectorized string methods (`.str`), regex pattern extraction, and Unicode normalization (`NFKD`).
- 🔬 **[13_streaming_chunked_etl_pipelines.ipynb](02-pandas-data-wrangling/13_streaming_chunked_etl_pipelines.ipynb)**: Out-of-core chunked ETL pipelines, memory-bounded batch processing, and generator-based streaming aggregations.
- 📓 **[Pandas_Data_Cleaning_Lab.ipynb](02-pandas-data-wrangling/Pandas_Data_Cleaning_Lab.ipynb)**: Beginner lab: missing-value imputation, IQR outliers and Winsorization, multi-metric GroupBy, and category dtype memory savings.
---

### 📍 Week 3: Exploratory Data Analysis & Feature Engineering
- 📓 **[01_eda_descriptive_stats_and_distributions.ipynb](03-exploratory-data-analysis/01_eda_descriptive_stats_and_distributions.ipynb)**: Central tendency, skewness, kurtosis, and distribution shapes.
- 📓 **[02_correlation_matrices_and_heatmaps.ipynb](03-exploratory-data-analysis/02_correlation_matrices_and_heatmaps.ipynb)**: Pearson vs Spearman correlation, Multicollinearity, and VIF.
- 📓 **[03_categorical_encoding_onehot_label.ipynb](03-exploratory-data-analysis/03_categorical_encoding_onehot_label.ipynb)**: One-Hot Encoding, Dummy Variable Trap ($K-1$), and Frequency Encoding.
- 📓 **[04_feature_scaling_standard_vs_minmax.ipynb](03-exploratory-data-analysis/04_feature_scaling_standard_vs_minmax.ipynb)**: StandardScaler vs MinMaxScaler vs RobustScaler and Data Leakage prevention.
- 📓 **[05_eda_capstone_churn_case_study.ipynb](03-exploratory-data-analysis/05_eda_capstone_churn_case_study.ipynb)**: End-to-end Telecom Churn EDA workflow and feature engineering.
- 📓 **[06_target_encoding_and_leakage_prevention.ipynb](03-exploratory-data-analysis/06_target_encoding_and_leakage_prevention.ipynb)**: Out-of-fold target encoding, M-estimate empirical Bayes smoothing, and leakage prevention.
- 📓 **[07_automated_data_profiling_and_drift_inspection.ipynb](03-exploratory-data-analysis/07_automated_data_profiling_and_drift_inspection.ipynb)**: Programmatic statistical health audit, zero-variance alerts, and kurtosis thresholds.
- 📓 **[08_copula_and_multivariate_dependence.ipynb](03-exploratory-data-analysis/08_copula_and_multivariate_dependence.ipynb)**: Copulas for non-linear feature correlation, Sklar's theorem, Clayton lower-tail dependence, and synthetic generation.
- 📓 **[09_umap_uniform_manifold_approximation.ipynb](03-exploratory-data-analysis/09_umap_uniform_manifold_approximation.ipynb)**: Uniform Manifold Approximation and Projection (UMAP), fuzzy simplicial sets, and local metric learning.


- 🔬 **[10_feature_interactions_polynomial_and_crosses.ipynb](03-exploratory-data-analysis/10_feature_interactions_polynomial_and_crosses.ipynb)**: Polynomial interaction features, categorical Cartesian crosses, and sparsity-aware interaction selection.
- 🔬 **[11_weight_of_evidence_and_information_value.ipynb](03-exploratory-data-analysis/11_weight_of_evidence_and_information_value.ipynb)**: Weight of Evidence (WoE) and Information Value (IV) for credit risk modeling and monotonic binning.
- 🔬 **[12_missingness_mechanisms_mcar_mar_mnar.ipynb](03-exploratory-data-analysis/12_missingness_mechanisms_mcar_mar_mnar.ipynb)**: Little's MCAR statistical test, missingness mechanisms (MCAR, MAR, MNAR), and pattern indicators.
- 🔬 **[13_distribution_testing_shapiro_and_anderson.ipynb](03-exploratory-data-analysis/13_distribution_testing_shapiro_and_anderson.ipynb)**: Shapiro-Wilk, Anderson-Darling normality hypothesis testing, and automated Box-Cox power transforms.
---

### 📍 Week 4: Supervised Learning (Linear & Logistic Models)
- 📓 **[01_linear_regression_scratch.ipynb](04-supervised-learning/01_linear_regression_scratch.ipynb)**: Linear hypothesis, MSE loss surface, and Gradient Descent from scratch.
- 📓 **[02_regularization_ridge_lasso.ipynb](04-supervised-learning/02_regularization_ridge_lasso.ipynb)**: L1 Lasso (Feature Selection) vs L2 Ridge penalties.
- 📓 **[03_regression_evaluation_metrics.ipynb](04-supervised-learning/03_regression_evaluation_metrics.ipynb)**: MAE, MSE, RMSE, and $R^2$ score mathematical derivations.
- 📓 **[04_logistic_regression_scratch.ipynb](04-supervised-learning/04_logistic_regression_scratch.ipynb)**: Sigmoid activation function and Binary Cross-Entropy loss.
- 📓 **[05_classification_metrics_and_confusion_matrix.ipynb](04-supervised-learning/05_classification_metrics_and_confusion_matrix.ipynb)**: Confusion Matrix, Precision, Recall, and F1-Score.
- 📓 **[06_elastic_net_regularization_from_scratch.ipynb](04-supervised-learning/06_elastic_net_regularization_from_scratch.ipynb)**: Combining L1 and L2 penalties with Coordinate Descent soft-thresholding from scratch.
- 📓 **[07_cost_sensitive_classification_and_bayes_decision_theory.ipynb](04-supervised-learning/07_cost_sensitive_classification_and_bayes_decision_theory.ipynb)**: Asymmetric cost matrices, Bayes decision theory, and financially optimal probability thresholds.
- 📓 **[08_quantile_regression_scratch.ipynb](04-supervised-learning/08_quantile_regression_scratch.ipynb)**: Pinball loss function, conditional quantiles, subgradient descent, and heteroscedastic prediction intervals.
- 📓 **[09_ordinal_logistic_regression.ipynb](04-supervised-learning/09_ordinal_logistic_regression.ipynb)**: Ordinal Logistic Regression, proportional odds model, cumulative logits, and monotonic cutpoint optimization.


- 🔬 **[10_poisson_and_negative_binomial_regression.ipynb](04-supervised-learning/10_poisson_and_negative_binomial_regression.ipynb)**: Generalized Linear Models (GLMs) for count data: Poisson log-linear regression and Negative Binomial overdispersion.
- 🔬 **[11_huber_and_ransac_robust_regression.ipynb](04-supervised-learning/11_huber_and_ransac_robust_regression.ipynb)**: Robust regression against severe outliers: Huber loss piecewise gradient and RANSAC consensus fitting.
- 🔬 **[12_multinomial_logistic_regression_scratch.ipynb](04-supervised-learning/12_multinomial_logistic_regression_scratch.ipynb)**: Softmax regression for multi-class classification, Cross-Entropy loss gradients, and Hessian updates.
- 🔬 **[13_isotonic_regression_nonparametric_calibration.ipynb](04-supervised-learning/13_isotonic_regression_nonparametric_calibration.ipynb)**: Non-parametric monotonic regression via Pool Adjacent Violators Algorithm (PAVA) and probability calibration.
- 📓 **[Supervised_Learning_Complete_Lab.ipynb](04-supervised-learning/Supervised_Learning_Complete_Lab.ipynb)**: Beginner lab: linear regression with gradient descent, regression metrics, Ridge vs Lasso, sigmoid, and classification metrics.
---

### 📍 Week 5: Tree-Based Algorithms & Ensemble Methods
- 📓 **[01_decision_trees_entropy_gini_scratch.ipynb](05-ensemble-algorithms/01_decision_trees_entropy_gini_scratch.ipynb)**: Shannon Entropy, Gini Impurity, and recursive Information Gain splitting.
- 📓 **[02_random_forests_and_bagging_mechanics.ipynb](05-ensemble-algorithms/02_random_forests_and_bagging_mechanics.ipynb)**: Bootstrap aggregating, feature subsampling, and Out-of-Bag (OOB) scoring.
- 📓 **[03_adaboost_sequential_weighting.ipynb](05-ensemble-algorithms/03_adaboost_sequential_weighting.ipynb)**: Sequential boosting, sample reweighting, and weak learner aggregation.
- 📓 **[04_gradient_boosting_and_xgboost_scratch.ipynb](05-ensemble-algorithms/04_gradient_boosting_and_xgboost_scratch.ipynb)**: Residual error fitting, shrinkage learning rate, and second-order gradients.
- 📓 **[05_hyperparameter_tuning_grid_vs_random.ipynb](05-ensemble-algorithms/05_hyperparameter_tuning_grid_vs_random.ipynb)**: GridSearchCV vs RandomizedSearchCV vs Bayesian Optimization.
- 📓 **[06_catboost_ordered_boosting_and_target_statistics.ipynb](05-ensemble-algorithms/06_catboost_ordered_boosting_and_target_statistics.ipynb)**: Ordered boosting principle, oblivious symmetric trees, and prediction shift elimination.
- 📓 **[07_stacking_and_blending_ensembles_from_scratch.ipynb](05-ensemble-algorithms/07_stacking_and_blending_ensembles_from_scratch.ipynb)**: Multi-model stacking meta-learners and out-of-fold cross-validation blending from scratch.
- 📓 **[08_lightgbm_goss_and_efb_scratch.ipynb](05-ensemble-algorithms/08_lightgbm_goss_and_efb_scratch.ipynb)**: LightGBM Gradient-based One-Side Sampling (GOSS), histogram binning, and variance gain estimation from scratch.
- 📓 **[09_isolation_forest_path_derivation.ipynb](05-ensemble-algorithms/09_isolation_forest_path_derivation.ipynb)**: Isolation Forest BST average path length $c(n)$ derivation, random hyperplane cuts, and anomaly score thresholding.


- 🔬 **[10_quantile_regression_forests.ipynb](05-ensemble-algorithms/10_quantile_regression_forests.ipynb)**: Quantile Regression Forests (QRF) for conditional prediction intervals and non-parametric epistemic uncertainty.
- 🔬 **[11_extremely_randomized_trees_extratrees.ipynb](05-ensemble-algorithms/11_extremely_randomized_trees_extratrees.ipynb)**: ExtraTrees architecture: fully randomized split thresholds, variance reduction, and bias-variance analysis.
- 🔬 **[12_partial_dependence_and_ale_plots.ipynb](05-ensemble-algorithms/12_partial_dependence_and_ale_plots.ipynb)**: Explainable AI (XAI): Partial Dependence Plots (PDP) vs Accumulated Local Effects (ALE) from scratch.
- 🔬 **[13_xgboost_regularization_gamma_lambda.ipynb](05-ensemble-algorithms/13_xgboost_regularization_gamma_lambda.ipynb)**: XGBoost regularization mechanics: L1 ($alpha$), L2 ($lambda$), tree complexity ($gamma$), and split gain math.
- 📓 **[01_entropy_and_information_gain.ipynb](05-ensemble-algorithms/01_entropy_and_information_gain.ipynb)**: Short intro: entropy and Gini impurity of pure vs mixed nodes.
- 📓 **[02_decision_tree_scratch.ipynb](05-ensemble-algorithms/02_decision_tree_scratch.ipynb)**: Short intro: decision nodes, leaf nodes, and a minimal tree `Node` class.
- 📓 **[03_random_forest_bagging.ipynb](05-ensemble-algorithms/03_random_forest_bagging.ipynb)**: Short intro: bootstrap sampling and majority voting across trees.
- 📓 **[04_adaboost_sequential_weighting.ipynb](05-ensemble-algorithms/04_adaboost_sequential_weighting.ipynb)**: Short intro: raising the weight of misclassified samples.
- 📓 **[05_gradient_boosting_xgboost_guide.ipynb](05-ensemble-algorithms/05_gradient_boosting_xgboost_guide.ipynb)**: Short intro: fitting residuals from an initial average prediction.
---

### 📍 Week 6: Unsupervised Learning & Dimensionality Reduction
- 📓 **[01_kmeans_clustering_from_scratch.ipynb](06-unsupervised-learning/01_kmeans_clustering_from_scratch.ipynb)**: Lloyd algorithm, Euclidean centroids, and convergence loops in NumPy.
- 📓 **[02_elbow_method_and_silhouette_analysis.ipynb](06-unsupervised-learning/02_elbow_method_and_silhouette_analysis.ipynb)**: Inertia curves, elbow detection, and silhouette cohesion scores.
- 📓 **[03_pca_covariance_eigenvectors_from_scratch.ipynb](06-unsupervised-learning/03_pca_covariance_eigenvectors_from_scratch.ipynb)**: Covariance matrix, eigenvector decomposition, and explained variance.
- 📓 **[04_hierarchical_clustering_and_dendrograms.ipynb](06-unsupervised-learning/04_hierarchical_clustering_and_dendrograms.ipynb)**: Agglomerative bottom-up clustering, linkage criteria, and dendrogram cuts.
- 📓 **[05_tsne_and_high_dimensional_visualization.ipynb](06-unsupervised-learning/05_tsne_and_high_dimensional_visualization.ipynb)**: Non-linear manifold embedding, Student-t distribution, and perplexity tuning.
- 📓 **[06_dbscan_density_based_clustering_from_scratch.ipynb](06-unsupervised-learning/06_dbscan_density_based_clustering_from_scratch.ipynb)**: Density-based clustering, $\epsilon$ neighborhoods, core/border/noise points from scratch.
- 📓 **[07_gaussian_mixture_models_em_algorithm_scratch.ipynb](06-unsupervised-learning/07_gaussian_mixture_models_em_algorithm_scratch.ipynb)**: Soft probabilistic clustering and the Expectation-Maximization (EM) algorithm from scratch.
- 📓 **[08_hdbscan_hierarchical_density_clustering.ipynb](06-unsupervised-learning/08_hdbscan_hierarchical_density_clustering.ipynb)**: HDBSCAN mutual reachability distance, core distances, condensed cluster trees, and persistence stability selection.
- 📓 **[09_spectral_clustering_normalized_cuts.ipynb](06-unsupervised-learning/09_spectral_clustering_normalized_cuts.ipynb)**: Normalized Graph Laplacian cuts, RBF affinity matrices, Fiedler eigenvector projections, and manifold clustering.


- 🔬 **[10_kernel_pca_nonlinear_manifolds.ipynb](06-unsupervised-learning/10_kernel_pca_nonlinear_manifolds.ipynb)**: Non-linear dimensionality reduction: Kernel trick ($K_{ij} = k(x_i, x_j)$), Gram matrix centering, and manifold unfolding.
- 🔬 **[11_gaussian_random_projection_johnson_lindenstrauss.ipynb](06-unsupervised-learning/11_gaussian_random_projection_johnson_lindenstrauss.ipynb)**: Johnson-Lindenstrauss lemma and Gaussian random projection for ultra-high-dimensional feature compression.
- 🔬 **[12_optics_density_ordering_clustering.ipynb](06-unsupervised-learning/12_optics_density_ordering_clustering.ipynb)**: OPTICS clustering: Core distances, reachability distances, and cluster extraction across variable densities.
- 🔬 **[13_mean_shift_clustering_scratch.ipynb](06-unsupervised-learning/13_mean_shift_clustering_scratch.ipynb)**: Non-parametric mode-seeking: Kernel Density Estimation (KDE) gradient ascent and bandwidth tuning from scratch.
---

### 📍 Week 7: Deep Learning Foundations & Neural Networks
- 📓 **[01_single_layer_perceptron_scratch.ipynb](07-deep-learning-foundations/01_single_layer_perceptron_scratch.ipynb)**: Artificial neuron, threshold activation, boolean logic gates, and the XOR problem.
- 📓 **[02_activation_functions_relu_sigmoid_tanh_gelu.ipynb](07-deep-learning-foundations/02_activation_functions_relu_sigmoid_tanh_gelu.ipynb)**: Vanishing gradients, dying ReLU, and modern GELU activations.
- 📓 **[03_feedforward_neural_network_numpy_scratch.ipynb](07-deep-learning-foundations/03_feedforward_neural_network_numpy_scratch.ipynb)**: Multi-Layer Perceptron (MLP) forward pass, matrix shapes, and cross-entropy in pure NumPy.
- 📓 **[04_backpropagation_calculus_chain_rule.ipynb](07-deep-learning-foundations/04_backpropagation_calculus_chain_rule.ipynb)**: Calculus chain rule, partial derivatives, and complete XOR training loop.
- 📓 **[05_pytorch_tensor_fundamentals_and_autograd.ipynb](07-deep-learning-foundations/05_pytorch_tensor_fundamentals_and_autograd.ipynb)**: PyTorch tensors, GPU acceleration, automatic differentiation, and `nn.Module`.
- 📓 **[06_optimizers_sgd_momentum_rmsprop_adam.ipynb](07-deep-learning-foundations/06_optimizers_sgd_momentum_rmsprop_adam.ipynb)**: SGD with momentum, RMSProp adaptive rates, and Adam optimizer implementation.
- 📓 **[07_regularization_dropout_batchnorm_weight_decay.ipynb](07-deep-learning-foundations/07_regularization_dropout_batchnorm_weight_decay.ipynb)**: Inverted dropout from scratch, batch normalization, and weight decay.
- 📓 **[08_convolutional_neural_networks_cnn_basics.ipynb](07-deep-learning-foundations/08_convolutional_neural_networks_cnn_basics.ipynb)**: 2D convolution from scratch, Sobel edge filter kernels, stride, padding, and pooling.
- 📓 **[09_recurrent_neural_networks_and_lstm_from_scratch.ipynb](07-deep-learning-foundations/09_recurrent_neural_networks_and_lstm_from_scratch.ipynb)**: Long Short-Term Memory cell gating equations ($f, i, \tilde{C}, o$) and constant error carousel from scratch.
- 📓 **[10_gru_gated_recurrent_unit_scratch.ipynb](07-deep-learning-foundations/10_gru_gated_recurrent_unit_scratch.ipynb)**: Gated Recurrent Unit (GRU) forward pass, reset and update gates, and BPTT math from scratch.
- 📓 **[11_weight_initialization_xavier_he.ipynb](07-deep-learning-foundations/11_weight_initialization_xavier_he.ipynb)**: Variance preservation math across deep layers, Xavier Glorot vs He Kaiming initialization derivation.


- 🔬 **[12_layer_normalization_vs_batch_norm.ipynb](07-deep-learning-foundations/12_layer_normalization_vs_batch_norm.ipynb)**: Deep learning normalization comparative audit: LayerNorm vs BatchNorm vs GroupNorm vs RMSNorm mechanics.
- 🔬 **[13_learning_rate_schedulers_cosine_warmup.ipynb](07-deep-learning-foundations/13_learning_rate_schedulers_cosine_warmup.ipynb)**: Modern learning rate scheduling: Linear warmup with Cosine Annealing decay and cyclical restarts.
- 🔬 **[14_gradient_clipping_norm_vs_value.ipynb](07-deep-learning-foundations/14_gradient_clipping_norm_vs_value.ipynb)**: Vanishing and exploding gradients: Global L2 norm clipping vs value threshold clamping.
- 🔬 **[15_residual_connections_and_identity_mapping.ipynb](07-deep-learning-foundations/15_residual_connections_and_identity_mapping.ipynb)**: Deep residual architectures: Identity mapping proofs, gradient highways, and degradation mitigation.
---

### 📍 Week 8: Natural Language Processing (NLP) & Text Embeddings
- 📓 **[01_text_preprocessing_tokenization_lemmatization.ipynb](08-nlp-and-text-embeddings/01_text_preprocessing_tokenization_lemmatization.ipynb)**: Regex cleaning, tokenization, stop word filtering, and stemming vs lemmatization.
- 📓 **[02_bag_of_words_and_tfidf_from_scratch.ipynb](08-nlp-and-text-embeddings/02_bag_of_words_and_tfidf_from_scratch.ipynb)**: Term frequency, inverse document frequency, and L2 normalization from scratch.
- 📓 **[03_word_embeddings_word2vec_cosine_similarity.ipynb](08-nlp-and-text-embeddings/03_word_embeddings_word2vec_cosine_similarity.ipynb)**: Dense semantic vectors, Word2Vec skip-gram intuition, and vector arithmetic (King - Man + Woman = Queen).
- 📓 **[04_sentiment_analysis_naive_bayes_nlp.ipynb](08-nlp-and-text-embeddings/04_sentiment_analysis_naive_bayes_nlp.ipynb)**: Bayes theorem, Laplace smoothing, and multinomial spam classification.
- 📓 **[05_recurrent_neural_networks_rnn_and_lstm.ipynb](08-nlp-and-text-embeddings/05_recurrent_neural_networks_rnn_and_lstm.ipynb)**: Sequence memory, hidden state propagation, and LSTM gating mechanics.
- 📓 **[06_subword_tokenization_sentencepiece_and_unigram.ipynb](08-nlp-and-text-embeddings/06_subword_tokenization_sentencepiece_and_unigram.ipynb)**: SentencePiece Unigram tokenization model, Viterbi segmentation, and vocabulary pruning.
- 📓 **[07_fasttext_subword_embeddings.ipynb](08-nlp-and-text-embeddings/07_fasttext_subword_embeddings.ipynb)**: FastText subword character n-gram hashing, FNV-1a hash buckets, and Out-of-Vocabulary (OOV) generalization.
- 📓 **[08_bert_masked_language_model_scratch.ipynb](08-nlp-and-text-embeddings/08_bert_masked_language_model_scratch.ipynb)**: BERT Masked Language Modeling (MLM) 80/10/10 masking rule, Cloze cross-entropy loss, and bidirectional pretraining.


- 🔬 **[09_textrank_keyword_and_summary_extraction.ipynb](08-nlp-and-text-embeddings/09_textrank_keyword_and_summary_extraction.ipynb)**: Graph-based unsupervised NLP: PageRank random walks on word co-occurrence graphs for keyword extraction.
- 🔬 **[10_edit_distance_levenshtein_and_damerau.ipynb](08-nlp-and-text-embeddings/10_edit_distance_levenshtein_and_damerau.ipynb)**: Dynamic programming string metrics: Levenshtein distance, Damerau transposition, and fuzzy matching.
- 🔬 **[11_bpe_vs_wordpiece_tokenization_comparison.ipynb](08-nlp-and-text-embeddings/11_bpe_vs_wordpiece_tokenization_comparison.ipynb)**: Modern LLM subword tokenizers: Byte-Pair Encoding (BPE) vs WordPiece likelihood merge criteria.
- 🔬 **[12_cross_lingual_embeddings_alignment_procrustes.ipynb](08-nlp-and-text-embeddings/12_cross_lingual_embeddings_alignment_procrustes.ipynb)**: Multilingual embedding alignment: Orthogonal Procrustes problem, SVD rotation, and bilingual lexicons.
---

### 📍 Week 9: Transformers, Attention & Large Language Models (LLMs)
- 📓 **[01_self_attention_mechanism_from_scratch.ipynb](09-transformers-and-llms/01_self_attention_mechanism_from_scratch.ipynb)**: Queries ($Q$), Keys ($K$), Values ($V$), and Scaled Dot-Product Attention in NumPy.
- 📓 **[02_multi_head_attention_and_positional_encoding.ipynb](09-transformers-and-llms/02_multi_head_attention_and_positional_encoding.ipynb)**: Multi-Head attention splitting and sinusoidal positional encodings.
- 📓 **[03_transformer_encoder_decoder_architecture.ipynb](09-transformers-and-llms/03_transformer_encoder_decoder_architecture.ipynb)**: Encoder (BERT) vs Decoder (GPT), LayerNorm, and Residual skip connections.
- 📓 **[04_tokenization_bpe_byte_pair_encoding.ipynb](09-transformers-and-llms/04_tokenization_bpe_byte_pair_encoding.ipynb)**: Subword tokenization and Byte-Pair Encoding (BPE) algorithm from scratch.
- 📓 **[05_prompt_engineering_and_rag_foundations.ipynb](09-transformers-and-llms/05_prompt_engineering_and_rag_foundations.ipynb)**: Chain-of-Thought prompting, vector database retrieval, and RAG architecture.
- 📓 **[06_rotary_positional_embeddings_rope_math.ipynb](09-transformers-and-llms/06_rotary_positional_embeddings_rope_math.ipynb)**: Rotary Positional Embeddings (RoPE), complex rotation matrices, and relative distance invariance.
- 📓 **[07_flash_decoding_and_multi_query_attention.ipynb](09-transformers-and-llms/07_flash_decoding_and_multi_query_attention.ipynb)**: Multi-Query Attention (MQA), KV cache memory bandwidth bottlenecks, and FlashDecoding parallel sequence reductions.
- 📓 **[08_grouped_query_attention_gqa.ipynb](09-transformers-and-llms/08_grouped_query_attention_gqa.ipynb)**: Grouped-Query Attention (GQA), head projection broadcasting, and LLaMA 2/3 inference optimizations.


- 🔬 **[09_alibi_attention_with_linear_biases.ipynb](09-transformers-and-llms/09_alibi_attention_with_linear_biases.ipynb)**: Attention with Linear Biases (ALiBi): Eliminating positional embeddings for extrapolation to longer contexts.
- 🔬 **[10_swiglu_activation_mechanisms.ipynb](09-transformers-and-llms/10_swiglu_activation_mechanisms.ipynb)**: Gated Linear Units: SwiGLU activation formula, gradient flow, and LLaMA FFN blocks.
- 🔬 **[11_sliding_window_attention_mistral.ipynb](09-transformers-and-llms/11_sliding_window_attention_mistral.ipynb)**: Mistral-style Local Attention: Sliding Window Attention, rolling KV cache buffers, and theoretical receptive field.
- 🔬 **[12_speculative_sampling_rejection_criteria.ipynb](09-transformers-and-llms/12_speculative_sampling_rejection_criteria.ipynb)**: Speculative Sampling: Modified rejection sampling distribution proof and theoretical speedup formulas.
---

### 📍 Week 10: Model Evaluation, Explainable AI (XAI) & MLOps
- 📓 **[01_cross_validation_stratified_kfold_time_series.ipynb](10-mlops-and-explainable-ai/01_cross_validation_stratified_kfold_time_series.ipynb)**: Stratified K-Fold and TimeSeriesSplit to prevent lookahead leakage.
- 📓 **[02_roc_curves_auc_and_precision_recall_curves.ipynb](10-mlops-and-explainable-ai/02_roc_curves_auc_and_precision_recall_curves.ipynb)**: ROC-AUC vs PR-AUC curves, threshold calibration, and business cost matrices.
- 📓 **[03_shap_and_lime_explainable_ai.ipynb](10-mlops-and-explainable-ai/03_shap_and_lime_explainable_ai.ipynb)**: Shapley values from cooperative game theory and feature attributions.
- 📓 **[04_data_drift_and_concept_drift_detection.ipynb](10-mlops-and-explainable-ai/04_data_drift_and_concept_drift_detection.ipynb)**: Covariate shift, Kolmogorov-Smirnov test, and Population Stability Index (PSI).
- 📓 **[05_model_serialization_onnx_and_fastapi_serving.ipynb](10-mlops-and-explainable-ai/05_model_serialization_onnx_and_fastapi_serving.ipynb)**: ONNX runtime export and low-latency FastAPI REST microservice schemas.
- 📓 **[06_model_calibration_platt_scaling_isotonic.ipynb](10-mlops-and-explainable-ai/06_model_calibration_platt_scaling_isotonic.ipynb)**: Expected Calibration Error (ECE), Reliability Diagrams, and Platt Scaling from scratch.
- 📓 **[07_ab_testing_bayesian_vs_frequentist.ipynb](10-mlops-and-explainable-ai/07_ab_testing_bayesian_vs_frequentist.ipynb)**: Frequentist two-proportion z-tests vs Bayesian Beta-Binomial conjugate updating, and the peeking problem.
- 📓 **[08_evidently_drift_monitoring.ipynb](10-mlops-and-explainable-ai/08_evidently_drift_monitoring.ipynb)**: Production data drift monitoring, Population Stability Index (PSI), and Wasserstein-1 Earth Mover's Distance.


- 🔬 **[09_feature_importance_permutation_vs_tree.ipynb](10-mlops-and-explainable-ai/09_feature_importance_permutation_vs_tree.ipynb)**: Model Interpretability: Permutation Feature Importance vs Mean Decrease in Impurity (MDI) bias.
- 🔬 **[10_fairness_metrics_disparate_impact_scratch.ipynb](10-mlops-and-explainable-ai/10_fairness_metrics_disparate_impact_scratch.ipynb)**: Algorithmic Fairness: Demographic Parity, Equalized Odds, and Disparate Impact ratio from scratch.
- 🔬 **[11_shadow_deployments_and_canary_routing.ipynb](10-mlops-and-explainable-ai/11_shadow_deployments_and_canary_routing.ipynb)**: Safe ML Deployments: Shadow testing, canary traffic splitting, and automated rollback triggers.
- 🔬 **[12_prometheus_grafana_model_telemetry.ipynb](10-mlops-and-explainable-ai/12_prometheus_grafana_model_telemetry.ipynb)**: Production Observability: Real-time Prometheus metrics, request latency histograms, and drift counters.
---

### 📍 Week 11: Specialized Topics & Advanced Machine Learning
- 📓 **[01_imbalanced_data_smote_and_class_weights.ipynb](11-advanced-specialized-ml/01_imbalanced_data_smote_and_class_weights.ipynb)**: SMOTE synthetic interpolation and cost-sensitive balanced class weighting.
- 📓 **[02_feature_selection_rfe_lasso_boruta.ipynb](11-advanced-specialized-ml/02_feature_selection_rfe_lasso_boruta.ipynb)**: Recursive Feature Elimination (RFE) and Boruta random shadow feature testing.
- 📓 **[03_anomaly_detection_isolation_forest.ipynb](11-advanced-specialized-ml/03_anomaly_detection_isolation_forest.ipynb)**: Isolation Forest average path length and unsupervised outlier scoring.
- 📓 **[04_recommender_systems_collaborative_filtering.ipynb](11-advanced-specialized-ml/04_recommender_systems_collaborative_filtering.ipynb)**: User-Item interaction matrix, Collaborative Filtering, and Cosine similarity.
- 📓 **[05_time_series_forecasting_arima_and_seasonality.ipynb](11-advanced-specialized-ml/05_time_series_forecasting_arima_and_seasonality.ipynb)**: Stationarity testing, differencing, and ARIMA $(p, d, q)$ parameters.
- 📓 **[06_causal_inference_propensity_score_matching.ipynb](11-advanced-specialized-ml/06_causal_inference_propensity_score_matching.ipynb)**: Rubin Potential Outcomes model, confounder isolation, and Propensity Score Matching (PSM).
- 📓 **[07_synthetic_data_ctgan_copulas.ipynb](11-advanced-specialized-ml/07_synthetic_data_ctgan_copulas.ipynb)**: CTGAN tabular data synthesis, Mode-Specific Normalization with Variational Gaussian Mixtures, and conditional WGANs.
- 📓 **[08_two_tower_recommender_embeddings.ipynb](11-advanced-specialized-ml/08_two_tower_recommender_embeddings.ipynb)**: Two-Tower user/item neural retrieval, in-batch negative contrastive loss, and sub-millisecond MIPS ANN candidate generation.


- 🔬 **[09_survival_analysis_kaplan_meier_cox.ipynb](11-advanced-specialized-ml/09_survival_analysis_kaplan_meier_cox.ipynb)**: Time-to-event modeling: Kaplan-Meier non-parametric survival curve and Cox Proportional Hazards regression.
- 🔬 **[10_conformal_prediction_valid_prediction_sets.ipynb](11-advanced-specialized-ml/10_conformal_prediction_valid_prediction_sets.ipynb)**: Conformal prediction sets: Finite-sample valid prediction sets and distribution-free coverage guarantees.
- 🔬 **[11_matrix_factorization_als_scratch.ipynb](11-advanced-specialized-ml/11_matrix_factorization_als_scratch.ipynb)**: Recommender Systems: Alternating Least Squares (ALS) with implicit feedback confidence weighting.
- 🔬 **[12_genetic_algorithms_feature_selection.ipynb](11-advanced-specialized-ml/12_genetic_algorithms_feature_selection.ipynb)**: Evolutionary Optimization: Genetic algorithms, crossover, mutation, and roulette selection for feature subsets.
---

### 📍 Week 12: Generative AI, Multimodal Architectures & Diffusion
- 📓 **[01_autoencoders_and_variational_autoencoders_vae.ipynb](12-generative-ai-and-diffusion/01_autoencoders_and_variational_autoencoders_vae.ipynb)**: Latent bottleneck compression, reparameterization trick, and KL-divergence loss from scratch.
- 📓 **[02_generative_adversarial_networks_gan_from_scratch.ipynb](12-generative-ai-and-diffusion/02_generative_adversarial_networks_gan_from_scratch.ipynb)**: Min-max zero-sum game, Generator vs. Discriminator adversarial loss, and mode collapse.
- 📓 **[03_diffusion_models_ddpm_and_denoising_math.ipynb](12-generative-ai-and-diffusion/03_diffusion_models_ddpm_and_denoising_math.ipynb)**: Forward Markov noise schedule, reverse score denoising, and U-Net epsilon prediction math.
- 📓 **[04_vision_transformers_vit_patch_projection.ipynb](12-generative-ai-and-diffusion/04_vision_transformers_vit_patch_projection.ipynb)**: Image patch flattening, linear projection, [CLS] token classification, and self-attention in CV.
- 📓 **[05_clip_and_multimodal_contrastive_learning.ipynb](12-generative-ai-and-diffusion/05_clip_and_multimodal_contrastive_learning.ipynb)**: OpenAI CLIP dual-encoders, cross-modal cosine similarity, and zero-shot image classification.
- 📓 **[06_classifier_free_guidance_cfg_diffusion.ipynb](12-generative-ai-and-diffusion/06_classifier_free_guidance_cfg_diffusion.ipynb)**: Classifier-Free Guidance (CFG) equation, conditioning dropout, and prompt alignment extrapolation.
- 📓 **[07_latent_consistency_models_lcm.ipynb](12-generative-ai-and-diffusion/07_latent_consistency_models_lcm.ipynb)**: Latent Consistency Models (LCM), PF-ODE trajectory distillation, and 1-to-4 step fast diffusion generation.
- 📓 **[08_flow_matching_rectified_flows.ipynb](12-generative-ai-and-diffusion/08_flow_matching_rectified_flows.ipynb)**: Continuous Normalizing Flows, Rectified Flow Matching with straight vector fields, and fast ODE Euler integration.


- 🔬 **[09_dpm_solver_fast_ode_diffusion.ipynb](12-generative-ai-and-diffusion/09_dpm_solver_fast_ode_diffusion.ipynb)**: Diffusion Acceleration: High-order exponential integrators (DPM-Solver) for 10-15 step sampling.
- 🔬 **[10_score_based_generative_sde_foundations.ipynb](12-generative-ai-and-diffusion/10_score_based_generative_sde_foundations.ipynb)**: Score-based Generative Modeling: Forward/reverse Stochastic Differential Equations (SDEs) and Langevin dynamics.
- 🔬 **[11_controlnet_spatial_conditioning_zero_conv.ipynb](12-generative-ai-and-diffusion/11_controlnet_spatial_conditioning_zero_conv.ipynb)**: Controllable Diffusion: ControlNet architecture, locked weights, and Zero Convolution layers.
- 🔬 **[12_ip_adapter_image_prompt_cross_attention.ipynb](12-generative-ai-and-diffusion/12_ip_adapter_image_prompt_cross_attention.ipynb)**: Multimodal Conditioning: IP-Adapter decoupled cross-attention for image prompt conditioning.
---

### 📍 Week 13: Reinforcement Learning (RL) & Human Alignment (RLHF)
- 📓 **[01_reinforcement_learning_markov_decision_process_mdp.ipynb](13-reinforcement-learning-and-rlhf/01_reinforcement_learning_markov_decision_process_mdp.ipynb)**: Markov Decision Processes (MDP), Bellman optimality equations, and state-value iteration.
- 📓 **[02_q_learning_and_temporal_difference_from_scratch.ipynb](13-reinforcement-learning-and-rlhf/02_q_learning_and_temporal_difference_from_scratch.ipynb)**: Model-free tabular Q-learning, Temporal Difference (TD) updates, and epsilon-greedy exploration.
- 📓 **[03_deep_q_networks_dqn_experience_replay.ipynb](13-reinforcement-learning-and-rlhf/03_deep_q_networks_dqn_experience_replay.ipynb)**: Deep Q-Networks, experience replay memory buffers, and frozen target networks.
- 📓 **[04_policy_gradients_reinforce_and_actor_critic.ipynb](13-reinforcement-learning-and-rlhf/04_policy_gradients_reinforce_and_actor_critic.ipynb)**: REINFORCE policy gradient theorem, log-derivative trick, and Advantage Actor-Critic (A2C).
- 📓 **[05_rlhf_reinforcement_learning_human_feedback.ipynb](13-reinforcement-learning-and-rlhf/05_rlhf_reinforcement_learning_human_feedback.ipynb)**: 3-step RLHF pipeline: SFT, Bradley-Terry reward modeling, and PPO alignment with KL penalties.
- 📓 **[06_proximal_policy_optimization_ppo_clipped_objective.ipynb](13-reinforcement-learning-and-rlhf/06_proximal_policy_optimization_ppo_clipped_objective.ipynb)**: PPO-Clip mathematical surrogate objective, probability ratio clamping, and trust region stability.
- 📓 **[07_direct_preference_optimization_vs_kto.ipynb](13-reinforcement-learning-and-rlhf/07_direct_preference_optimization_vs_kto.ipynb)**: Kahneman-Tversky Optimization (KTO), human loss aversion modeling, and alignment with unpaired binary feedback.
- 📓 **[08_multi_agent_reinforcement_learning_marl.ipynb](13-reinforcement-learning-and-rlhf/08_multi_agent_reinforcement_learning_marl.ipynb)**: Centralized Training Decentralized Execution (CTDE), QMIX monotonic value factorization, and hypernetwork mixing.


- 🔬 **[09_sac_soft_actor_critic_maximum_entropy.ipynb](13-reinforcement-learning-and-rlhf/09_sac_soft_actor_critic_maximum_entropy.ipynb)**: Continuous RL: Soft Actor-Critic (SAC), maximum entropy objective, and adaptive temperature tuning.
- 🔬 **[10_td3_twin_delayed_deep_deterministic.ipynb](13-reinforcement-learning-and-rlhf/10_td3_twin_delayed_deep_deterministic.ipynb)**: Continuous Control: Twin Delayed DDPG (TD3), clipped double Q-learning, and target policy smoothing.
- 🔬 **[11_orpo_odds_ratio_preference_optimization.ipynb](13-reinforcement-learning-and-rlhf/11_orpo_odds_ratio_preference_optimization.ipynb)**: Monolithic Alignment: Odds Ratio Preference Optimization (ORPO) without reference models or SFT warmup.
- 🔬 **[12_constitutional_ai_critique_revision.ipynb](13-reinforcement-learning-and-rlhf/12_constitutional_ai_critique_revision.ipynb)**: Self-Supervised Alignment: Anthropic Constitutional AI critique-revision loops and RLAIF.
---

### 📍 Week 14: LLM Fine-Tuning (PEFT), Quantization & AI Agents
- 📓 **[01_lora_low_rank_adaptation_from_scratch.ipynb](14-llm-finetuning-and-peft/01_lora_low_rank_adaptation_from_scratch.ipynb)**: Low-Rank Adaptation (LoRA) weight decomposition $W + B \cdot A$, rank $r$ bottleneck, and parameter savings.
- 📓 **[02_qlora_and_4bit_quantization_nf4.ipynb](14-llm-finetuning-and-peft/02_qlora_and_4bit_quantization_nf4.ipynb)**: 4-bit NormalFloat (NF4) quantization, double quantization, and paged optimizers for consumer GPUs.
- 📓 **[03_direct_preference_optimization_dpo.ipynb](14-llm-finetuning-and-peft/03_direct_preference_optimization_dpo.ipynb)**: Direct Preference Optimization (DPO) mathematical derivation, closed-form objective, and bypassing separate reward models.
- 📓 **[04_speculative_decoding_and_kv_cache.ipynb](14-llm-finetuning-and-peft/04_speculative_decoding_and_kv_cache.ipynb)**: KV-Cache memory mechanics, memory bandwidth bottlenecks, and Speculative Decoding draft verification.
- 📓 **[05_ai_agents_function_calling_and_tool_use.ipynb](14-llm-finetuning-and-peft/05_ai_agents_function_calling_and_tool_use.ipynb)**: ReAct (Reason + Act) loop, JSON tool schemas, multi-step tool execution, and error handling.
- 📓 **[06_unsloth_and_flash_attention_mechanics.ipynb](14-llm-finetuning-and-peft/06_unsloth_and_flash_attention_mechanics.ipynb)**: FlashAttention IO-awareness, GPU SRAM memory tiling, and online streaming softmax from scratch.
- 📓 **[07_bitnet_1bit_llm_quantization.ipynb](14-llm-finetuning-and-peft/07_bitnet_1bit_llm_quantization.ipynb)**: BitNet b1.58 ternary weight quantization $\{-1, 0, 1\}$, BitLinear layer, and multiplication-free matrix multiplication.
- 📓 **[08_prefix_tuning_and_prompt_tuning.ipynb](14-llm-finetuning-and-peft/08_prefix_tuning_and_prompt_tuning.ipynb)**: Prefix Tuning vs Prompt Tuning, virtual Key/Value attention prefixes, and MLP parameterization.


- 🔬 **[09_dora_weight_decomposed_low_rank.ipynb](14-llm-finetuning-and-peft/09_dora_weight_decomposed_low_rank.ipynb)**: Parameter-Efficient Fine-Tuning: Weight-Decomposed Low-Rank Adaptation (DoRA) magnitude and direction decoupling.
- 🔬 **[10_fp8_e4m3_e5m2_mixed_precision_training.ipynb](14-llm-finetuning-and-peft/10_fp8_e4m3_e5m2_mixed_precision_training.ipynb)**: Hardware Acceleration: FP8 formats (E4M3 vs E5M2), dynamic scaling factors, and Hopper Tensor Cores.
- 🔬 **[11_gguf_llama_cpp_quantization_formats.ipynb](14-llm-finetuning-and-peft/11_gguf_llama_cpp_quantization_formats.ipynb)**: Edge Inference: GGUF binary format, block quantization (Q4_K, Q8_0), and SIMD integer dot products.
- 🔬 **[12_mcp_model_context_protocol_tool_calling.ipynb](14-llm-finetuning-and-peft/12_mcp_model_context_protocol_tool_calling.ipynb)**: AI Agent Architecture: Model Context Protocol (MCP) JSON-RPC 2.0 schemas, dynamic tool discovery, and SSE transport.
---

### 📍 Week 15: Graph Neural Networks & Geometric Deep Learning
- 📓 **[01_graph_fundamentals_adjacency_laplacian_scratch.ipynb](15-graph-neural-networks-and-geometric-dl/01_graph_fundamentals_adjacency_laplacian_scratch.ipynb)**: Adjacency matrix, degree matrix, unnormalized and symmetric normalized Laplacian from scratch.
- 📓 **[02_graph_convolutional_networks_gcn_scratch.ipynb](15-graph-neural-networks-and-geometric-dl/02_graph_convolutional_networks_gcn_scratch.ipynb)**: Kipf & Welling first-order spectral propagation rule and semi-supervised node classification.
- 📓 **[03_graph_attention_networks_gat.ipynb](15-graph-neural-networks-and-geometric-dl/03_graph_attention_networks_gat.ipynb)**: Graph Attention Networks, masked dynamic neighbor attention, and multi-head projection.
- 📓 **[04_graphsage_neighborhood_sampling.ipynb](15-graph-neural-networks-and-geometric-dl/04_graphsage_neighborhood_sampling.ipynb)**: Inductive representation learning and fixed-size neighborhood mini-batch sampling.
- 📓 **[05_link_prediction_and_molecular_graphs.ipynb](15-graph-neural-networks-and-geometric-dl/05_link_prediction_and_molecular_graphs.ipynb)**: TransE knowledge graph embeddings, negative edge sampling, and molecular property ranking.
- 📓 **[06_graph_pooling_diffpool_and_graph_classification.ipynb](15-graph-neural-networks-and-geometric-dl/06_graph_pooling_diffpool_and_graph_classification.ipynb)**: Differentiable Graph Pooling (DiffPool), soft cluster assignment matrices, and whole-graph classification.
- 📓 **[07_heterogeneous_graph_neural_networks.ipynb](15-graph-neural-networks-and-geometric-dl/07_heterogeneous_graph_neural_networks.ipynb)**: Relational Graph Convolutional Networks (RGCN), basis decomposition, and heterogeneous metapath message passing.
- 📓 **[08_temporal_graph_networks_tgn.ipynb](15-graph-neural-networks-and-geometric-dl/08_temporal_graph_networks_tgn.ipynb)**: Temporal Graph Networks (TGN) for continuous-time dynamic graphs, node memory banks, and Bochner Fourier time encoding.


- 🔬 **[09_weisfeiler_lehman_isomorphism_gnn_expressive.ipynb](15-graph-neural-networks-and-geometric-dl/09_weisfeiler_lehman_isomorphism_gnn_expressive.ipynb)**: Geometric Expressiveness: 1-Weisfeiler-Lehman (1-WL) graph isomorphism test and Graph Isomorphism Networks (GIN).
- 🔬 **[10_edge_convolution_point_clouds_dgcnn.ipynb](15-graph-neural-networks-and-geometric-dl/10_edge_convolution_point_clouds_dgcnn.ipynb)**: 3D Deep Learning: Dynamic Graph CNN (DGCNN) and EdgeConv operations in dynamic feature space.
- 🔬 **[11_oversquashing_and_oversmoothing_in_gnns.ipynb](15-graph-neural-networks-and-geometric-dl/11_oversquashing_and_oversmoothing_in_gnns.ipynb)**: Graph Bottlenecks: Dirichlet energy decay, Ricci curvature bottlenecks, and DropEdge mitigation.
- 🔬 **[12_se3_equivariant_graph_neural_networks.ipynb](15-graph-neural-networks-and-geometric-dl/12_se3_equivariant_graph_neural_networks.ipynb)**: Equivariant Architectures: SE(3) and SO(3) equivariant message passing for molecular physics.
---

### 📍 Week 16: Advanced MLOps, Distributed Training & Model Optimization
- 📓 **[01_data_parallelism_ddp_and_gradient_allreduce.ipynb](16-distributed-training-and-model-optimization/01_data_parallelism_ddp_and_gradient_allreduce.ipynb)**: Distributed Data Parallel (DDP), Ring-AllReduce ring topology, and multi-GPU scaling mechanics.
- 📓 **[02_tensor_parallelism_and_pipeline_parallelism.ipynb](16-distributed-training-and-model-optimization/02_tensor_parallelism_and_pipeline_parallelism.ipynb)**: Megatron-LM 1D tensor splitting (Column & Row parallel) and pipeline bubble scheduling.
- 📓 **[03_zero_redundancy_optimizer_deepspeed.ipynb](16-distributed-training-and-model-optimization/03_zero_redundancy_optimizer_deepspeed.ipynb)**: ZeRO Stage 1, 2, 3 memory breakdown and FSDP sharding calculations.
- 📓 **[04_model_pruning_and_knowledge_distillation.ipynb](16-distributed-training-and-model-optimization/04_model_pruning_and_knowledge_distillation.ipynb)**: Hinton knowledge distillation loss with temperature and weight magnitude pruning.
- 📓 **[05_feature_stores_feast_and_realtime_inference.ipynb](16-distributed-training-and-model-optimization/05_feature_stores_feast_and_realtime_inference.ipynb)**: Point-in-time correctness as-of joins and dual-store architecture preventing data leakage.
- 📓 **[06_activation_checkpointing_and_cpu_offload.ipynb](16-distributed-training-and-model-optimization/06_activation_checkpointing_and_cpu_offload.ipynb)**: Activation Checkpointing, gradient recomputation, and $O(\sqrt{L})$ memory scaling.
- 📓 **[07_pipeline_parallel_interleaved_1f1b.ipynb](16-distributed-training-and-model-optimization/07_pipeline_parallel_interleaved_1f1b.ipynb)**: Pipeline Parallelism 1F1B schedule, peak activation memory reduction, and interleaved virtual stages.
- 📓 **[08_fsdp_hybrid_sharding_strategies.ipynb](16-distributed-training-and-model-optimization/08_fsdp_hybrid_sharding_strategies.ipynb)**: Fully Sharded Data Parallel (FSDP), Hybrid Sharding (HSDP), All-Gather and Reduce-Scatter collective memory dynamics.


- 🔬 **[09_megatron_sequence_parallelism.ipynb](16-distributed-training-and-model-optimization/09_megatron_sequence_parallelism.ipynb)**: Megatron-LM Sequence Parallelism, LayerNorm activation sharding, and Ring Attention.
- 🔬 **[10_expert_parallelism_moe_distributed.ipynb](16-distributed-training-and-model-optimization/10_expert_parallelism_moe_distributed.ipynb)**: Distributed Mixture of Experts (MoE), Top-2 router gating, All-to-All dispatch, and balance loss.
- 🔬 **[11_lora_distributed_fsdp_integration.ipynb](16-distributed-training-and-model-optimization/11_lora_distributed_fsdp_integration.ipynb)**: Large-Scale PEFT: Fully Sharded Data Parallel (FSDP) integration with LoRA adapter modules.
- 🔬 **[12_kv_cache_offloading_and_pinning.ipynb](16-distributed-training-and-model-optimization/12_kv_cache_offloading_and_pinning.ipynb)**: High-Throughput LLM Serving: PagedAttention block tables and CUDA pinned memory host offloading.
---

### 📍 Week 17: Production Retrieval-Augmented Generation (Advanced RAG) & Vector Search
- 📓 **[01_vector_indexing_hnsw_and_ivf_pq.ipynb](17-advanced-rag-and-vector-search/01_vector_indexing_hnsw_and_ivf_pq.ipynb)**: Approximate Nearest Neighbor search with HNSW and IVF-PQ quantization from scratch.
- 📓 **[02_hybrid_search_bm25_dense_reciprocal_rank_fusion.ipynb](17-advanced-rag-and-vector-search/02_hybrid_search_bm25_dense_reciprocal_rank_fusion.ipynb)**: BM25 lexical keyword search, dense cosine embeddings, and Reciprocal Rank Fusion (RRF).
- 📓 **[03_reranking_cross_encoders_and_colbert.ipynb](17-advanced-rag-and-vector-search/03_reranking_cross_encoders_and_colbert.ipynb)**: Bi-Encoder vs Cross-Encoder reranking and ColBERT late interaction MaxSim.
- 📓 **[04_chunking_strategies_and_contextual_retrieval.ipynb](17-advanced-rag-and-vector-search/04_chunking_strategies_and_contextual_retrieval.ipynb)**: Semantic boundary splitting and hierarchical parent-child indexing.
- 📓 **[05_rag_triad_evaluation_ragas_and_truelens.ipynb](17-advanced-rag-and-vector-search/05_rag_triad_evaluation_ragas_and_truelens.ipynb)**: Automated context relevance, faithfulness, and answer groundedness scoring.
- 📓 **[06_graph_rag_knowledge_graphs_with_llm.ipynb](17-advanced-rag-and-vector-search/06_graph_rag_knowledge_graphs_with_llm.ipynb)**: GraphRAG entity-relationship extraction, Leiden community clustering, and hierarchical global summaries.
- 📓 **[07_raptor_recursive_abstractive_processing.ipynb](17-advanced-rag-and-vector-search/07_raptor_recursive_abstractive_processing.ipynb)**: RAPTOR recursive abstractive summarization trees, hierarchical clustering, and multi-level thematic retrieval.
- 📓 **[08_self_rag_adaptive_retrieval.ipynb](17-advanced-rag-and-vector-search/08_self_rag_adaptive_retrieval.ipynb)**: Self-RAG adaptive retrieval gating (`[Retrieve]`), groundedness verification (`[IsSup]`), and reflection tokens.


- 🔬 **[09_parent_document_retrieval_split_indexing.ipynb](17-advanced-rag-and-vector-search/09_parent_document_retrieval_split_indexing.ipynb)**: Advanced RAG: Hierarchical chunking, child vector indexing, and parent document resolution.
- 🔬 **[10_hypothetical_document_embeddings_hyde.ipynb](17-advanced-rag-and-vector-search/10_hypothetical_document_embeddings_hyde.ipynb)**: Zero-Shot Retrieval: Hypothetical Document Embeddings (HyDE) pseudo-passage generation.
- 🔬 **[11_contextual_compression_and_embedding_filtering.ipynb](17-advanced-rag-and-vector-search/11_contextual_compression_and_embedding_filtering.ipynb)**: RAG Noise Reduction: Contextual compression, cross-encoder re-ranking, and sentence relevance filtering.
- 🔬 **[12_agentic_rag_query_routing_and_decomposition.ipynb](17-advanced-rag-and-vector-search/12_agentic_rag_query_routing_and_decomposition.ipynb)**: Multi-Hop RAG: Sub-query decomposition, dynamic routing across SQL/Vector stores, and synthesis.
---

### 📍 Week 18: Modern Autonomous AI Systems & Multi-Agent Architectures
- 📓 **[01_planning_and_reasoning_tree_of_thoughts.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/01_planning_and_reasoning_tree_of_thoughts.ipynb)**: Tree of Thoughts heuristic search, state-space exploration, and BFS state pruning.
- 📓 **[02_multi_agent_collaboration_and_debate.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/02_multi_agent_collaboration_and_debate.ipynb)**: Society of Mind multi-agent debate, critique-refinement loops, and consensus scoring.
- 📓 **[03_memory_systems_episodic_semantic_working_memory.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/03_memory_systems_episodic_semantic_working_memory.ipynb)**: Short-term working memory, episodic vector retrieval, and exponential recency decay.
- 📓 **[04_code_generation_execution_and_sandboxing.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/04_code_generation_execution_and_sandboxing.ipynb)**: AST validation, isolated sandboxed execution, and automated error reflection.
- 📓 **[05_structured_outputs_json_grammar_constrained_sampling.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/05_structured_outputs_json_grammar_constrained_sampling.ipynb)**: Grammar-constrained decoding, pushdown automata, and logit masking for 100% valid JSON.
- 📓 **[06_ai_safety_guardrails_prompt_injection_defense.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/06_ai_safety_guardrails_prompt_injection_defense.ipynb)**: Defenses against direct and indirect prompt injection, canary token verification, and input-output boundaries.
- 📓 **[07_agent_benchmarking_and_swe_bench_evaluation.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/07_agent_benchmarking_and_swe_bench_evaluation.ipynb)**: Autonomous software agent evaluation (SWE-bench), unified git diff patches, and sandbox regression testing.
- 📓 **[08_langgraph_cyclic_agent_state_machines.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/08_langgraph_cyclic_agent_state_machines.ipynb)**: Cyclic agent state machines, state reducer functions, conditional edge routing, and human-in-the-loop checkpoints.
- 📓 **[09_reflexion_reinforcement_learning_verbal.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/09_reflexion_reinforcement_learning_verbal.ipynb)**: Reflexion verbal reinforcement learning, evaluator failure diagnosis, and episodic self-reflection memory loops.


- 🔬 **[10_dynamic_scratchpad_and_chain_of_code.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/10_dynamic_scratchpad_and_chain_of_code.ipynb)**: Program-Aided Language Models (PAL), Chain of Code (CoC), and safe AST sandboxed execution.
- 🔬 **[11_human_in_the_loop_approval_workflows.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/11_human_in_the_loop_approval_workflows.ipynb)**: Agent Governance: Human-In-The-Loop (HITL) approval gates, durable checkpoints, and rollback logs.
- 🔬 **[12_agent_eval_llm_as_a_judge_mechanics.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/12_agent_eval_llm_as_a_judge_mechanics.ipynb)**: Automated LLM Evaluation: G-Eval calibration, position/verbosity bias mitigation, and Cohen's Kappa.
- 🔬 **[13_swarm_orchestration_hierarchical_agents.ipynb](18-autonomous-ai-agents-and-multi-agent-systems/13_swarm_orchestration_hierarchical_agents.ipynb)**: Multi-Agent Swarms: Hierarchical orchestrator-worker architectures and decoupled message bus coordination.
---

### 📍 Week 19: Time-Series Deep Learning, State Space Models (SSMs) & Mamba
- 📓 **[01_time_series_decomposition_fourier_wavelets.ipynb](19-time-series-ssm-and-mamba/01_time_series_decomposition_fourier_wavelets.ipynb)**: Fourier transform, spectral time-series decomposition, and frequency-domain noise filtering from scratch.
- 📓 **[02_temporal_convolutional_networks_tcn.ipynb](19-time-series-ssm-and-mamba/02_temporal_convolutional_networks_tcn.ipynb)**: Temporal Convolutional Networks (TCN), causal dilated convolutions, and exponential receptive fields.
- 📓 **[03_neural_prophet_and_nbeats_forecasting.ipynb](19-time-series-ssm-and-mamba/03_neural_prophet_and_nbeats_forecasting.ipynb)**: Neural Basis Expansion (N-BEATS), interpretable trend/seasonality blocks, and backcast residual loops.
- 📓 **[04_state_space_models_s4_foundations.ipynb](19-time-series-ssm-and-mamba/04_state_space_models_s4_foundations.ipynb)**: Structured State Space Models (S4), continuous-time ODE discretization, and HiPPO memory initialization.
- 📓 **[05_mamba_selective_state_spaces_scratch.ipynb](19-time-series-ssm-and-mamba/05_mamba_selective_state_spaces_scratch.ipynb)**: Mamba Selective State Spaces, input-dependent parameters ($B_t, C_t, \Delta_t$), and linear-time inference.
- 📓 **[06_time_series_anomaly_detection_vae_flow.ipynb](19-time-series-ssm-and-mamba/06_time_series_anomaly_detection_vae_flow.ipynb)**: Multivariate time-series reconstruction error, PCA subspace projection, and rolling Z-score anomaly thresholds.
- 📓 **[07_patchtst_patching_channel_independence.ipynb](19-time-series-ssm-and-mamba/07_patchtst_patching_channel_independence.ipynb)**: PatchTST subseries patching, channel-independent Transformer backbones, and $O(S^2)$ attention memory reduction.
- 📓 **[08_crossformer_cross_dimension_attention.ipynb](19-time-series-ssm-and-mamba/08_crossformer_cross_dimension_attention.ipynb)**: Crossformer Two-Stage Attention (TSA) alternating Cross-Time and Cross-Dimension self-attention passes.


- 🔬 **[09_hippo_high_order_polynomial_projection.ipynb](19-time-series-ssm-and-mamba/09_hippo_high_order_polynomial_projection.ipynb)**: State Space Foundations: HiPPO orthogonal Legendre polynomial projection and continuous memory dynamics.
- 🔬 **[10_conformal_time_series_interval_forecasting.ipynb](19-time-series-ssm-and-mamba/10_conformal_time_series_interval_forecasting.ipynb)**: Non-Stationary Uncertainty: Adaptive Conformal Inference (ACI) and finite-sample prediction intervals.
- 🔬 **[11_transformer_vs_linear_dlinear_forecasting.ipynb](19-time-series-ssm-and-mamba/11_transformer_vs_linear_dlinear_forecasting.ipynb)**: Are Transformers Effective for Time Series? DLinear trend-seasonality decomposition vs temporal attention.
- 🔬 **[12_bidirectional_mamba_vision_and_dna.ipynb](19-time-series-ssm-and-mamba/12_bidirectional_mamba_vision_and_dna.ipynb)**: Non-Causal Sequence Modeling: Bidirectional Selective SSMs (Vim / BiMamba) for 2D images and genomics.
---

### 📍 Week 20: Advanced Computer Vision, 3D Vision & NeRFs
- 📓 **[01_object_detection_yolo_and_anchor_boxes.ipynb](20-computer-vision-and-nerfs/01_object_detection_yolo_and_anchor_boxes.ipynb)**: YOLO object detection mechanics, Intersection over Union (IoU), and Non-Maximum Suppression (NMS) from scratch.
- 📓 **[02_semantic_and_instance_segmentation_unet_maskrcnn.ipynb](20-computer-vision-and-nerfs/02_semantic_and_instance_segmentation_unet_maskrcnn.ipynb)**: U-Net architecture, skip connections, and Soft Dice Loss for class-imbalanced image segmentation.
- 📓 **[03_neural_radiance_fields_nerf_scratch.ipynb](20-computer-vision-and-nerfs/03_neural_radiance_fields_nerf_scratch.ipynb)**: Neural Radiance Fields (NeRF), continuous volumetric rendering equation, and ray marching from scratch.
- 📓 **[04_3d_gaussian_splatting_foundations.ipynb](20-computer-vision-and-nerfs/04_3d_gaussian_splatting_foundations.ipynb)**: 3D Gaussian Splatting, 3D to 2D covariance projection (EWA Splatting), and real-time rasterization.
- 📓 **[05_optical_flow_and_motion_estimation.ipynb](20-computer-vision-and-nerfs/05_optical_flow_and_motion_estimation.ipynb)**: Lucas-Kanade optical flow, brightness constancy constraint, and motion vector field estimation.
- 📓 **[06_depth_estimation_and_stereo_vision.ipynb](20-computer-vision-and-nerfs/06_depth_estimation_and_stereo_vision.ipynb)**: Stereo vision triangulation ($Z = f B / d$), epipolar geometry, and block-matching disparity estimation.
- 📓 **[07_segment_anything_sam_prompt_encoder.ipynb](20-computer-vision-and-nerfs/07_segment_anything_sam_prompt_encoder.ipynb)**: Segment Anything (SAM) architecture, Fourier coordinate prompt encoders, and two-way cross-attention mask decoders.
- 📓 **[08_depth_anything_monocular_depth.ipynb](20-computer-vision-and-nerfs/08_depth_anything_monocular_depth.ipynb)**: Depth Anything foundation models, Scale-and-Shift Invariant (SSI) depth loss, and large-scale unlabeled distillation.


- 🔬 **[09_feature_pyramid_networks_fpn_scratch.ipynb](20-computer-vision-and-nerfs/09_feature_pyramid_networks_fpn_scratch.ipynb)**: Multi-Scale Object Detection: Feature Pyramid Networks (FPN) top-down pathway and lateral connections.
- 🔬 **[10_panoptic_segmentation_mechanics.ipynb](20-computer-vision-and-nerfs/10_panoptic_segmentation_mechanics.ipynb)**: Unified Vision: Panoptic Quality (PQ) metric, Hungarian matching, and Stuff vs Thing unification.
- 🔬 **[11_nerf_positional_encoding_high_frequencies.ipynb](20-computer-vision-and-nerfs/11_nerf_positional_encoding_high_frequencies.ipynb)**: 3D Representations: Neural Radiance Fields (NeRF), volumetric rendering, and Fourier positional encoding.
- 🔬 **[12_dino_self_supervised_vision_transformers.ipynb](20-computer-vision-and-nerfs/12_dino_self_supervised_vision_transformers.ipynb)**: Emergent Vision Transformers: DINO self-distillation, centering, sharpening, and unsupervised segmentation.
---

### 📍 Week 21: High-Performance ML Inference, Compilers & Serving
- 📓 **[01_tensorrt_cuda_graphs_and_kernel_fusion.ipynb](21-high-performance-inference-and-compilers/01_tensorrt_cuda_graphs_and_kernel_fusion.ipynb)**: TensorRT operator fusion, CPU launch overhead elimination via CUDA Graphs, and latency profiling.
- 📓 **[02_vllm_paged_attention_from_scratch.ipynb](21-high-performance-inference-and-compilers/02_vllm_paged_attention_from_scratch.ipynb)**: vLLM PagedAttention, OS-style virtual memory paging for KV-cache, and fragmentation elimination.
- 📓 **[03_quantization_mechanics_gptq_awq_smoothquant.ipynb](21-high-performance-inference-and-compilers/03_quantization_mechanics_gptq_awq_smoothquant.ipynb)**: Activation-aware Weight Quantization (AWQ), activation channel outliers, and SmoothQuant transformation.
- 📓 **[04_continuous_batching_and_cellular_inference.ipynb](21-high-performance-inference-and-compilers/04_continuous_batching_and_cellular_inference.ipynb)**: Continuous (iteration-level) batching, dynamic request insertion, and zero idle GPU execution.
- 📓 **[05_triton_gpu_programming_fundamentals.ipynb](21-high-performance-inference-and-compilers/05_triton_gpu_programming_fundamentals.ipynb)**: OpenAI Triton block-level GPU programming model, SRAM memory tiling, and vector kernel execution.
- 📓 **[06_model_speculative_decoding_and_medusa.ipynb](21-high-performance-inference-and-compilers/06_model_speculative_decoding_and_medusa.ipynb)**: Medusa multi-head speculative decoding, tree-based attention verification, and multi-token acceleration.
- 📓 **[07_vllm_chunked_prefill_scheduling.ipynb](21-high-performance-inference-and-compilers/07_vllm_chunked_prefill_scheduling.ipynb)**: vLLM Chunked Prefill, mixed prefill/decode batching, and eliminating inter-token latency spikes.
- 📓 **[08_cuda_shared_memory_tiling_matmul.ipynb](21-high-performance-inference-and-compilers/08_cuda_shared_memory_tiling_matmul.ipynb)**: CUDA shared memory 2D block tiling, barrier synchronization, DRAM access reduction, and arithmetic intensity scaling.


- 🔬 **[09_speculative_decoding_tree_attention.ipynb](21-high-performance-inference-and-compilers/09_speculative_decoding_tree_attention.ipynb)**: Speculative Decoding: Tree Attention candidate branching and 2D causal ancestor masks in Medusa/Eagle.
- 🔬 **[10_prefix_caching_and_radix_tree_vllm.ipynb](21-high-performance-inference-and-compilers/10_prefix_caching_and_radix_tree_vllm.ipynb)**: Prefill Optimization: Radix Tree KV Cache prefix indexing and LRU eviction in vLLM/SGLang.
- 🔬 **[11_cuda_graph_replay_and_variable_shapes.ipynb](21-high-performance-inference-and-compilers/11_cuda_graph_replay_and_variable_shapes.ipynb)**: Latency Optimization: CUDA Graph execution replay, launch overhead elimination, and padding buckets.
- 🔬 **[12_torch_compile_inductor_code_generation.ipynb](21-high-performance-inference-and-compilers/12_torch_compile_inductor_code_generation.ipynb)**: PyTorch 2.0 Compilers: TorchInductor loop fusion, Triton kernel generation, and memory bus traffic reduction.
---

### 📍 Week 22: Multimodal Foundation Models & Vision-Language Architectures
- 📓 **[01_llava_visual_instruction_tuning.ipynb](22-multimodal-foundation-models/01_llava_visual_instruction_tuning.ipynb)**: LLaVA visual instruction tuning, projection projector bridging vision and language, and token alignment.
- 📓 **[02_cross_attention_in_diffusion_and_multimodal.ipynb](22-multimodal-foundation-models/02_cross_attention_in_diffusion_and_multimodal.ipynb)**: Cross-attention mechanics in text-to-image diffusion, latent conditioning, and prompt guidance.
- 📓 **[03_audio_transformers_whisper_scratch.ipynb](22-multimodal-foundation-models/03_audio_transformers_whisper_scratch.ipynb)**: Whisper speech transcription architecture, Log-mel spectrogram extraction, and audio transformer encoders.
- 📓 **[04_speech_language_models_speech_tokens.ipynb](22-multimodal-foundation-models/04_speech_language_models_speech_tokens.ipynb)**: Discrete speech tokens, Residual Vector Quantization (RVQ), and native audio language modeling.
- 📓 **[05_video_diffusion_and_temporal_attention.ipynb](22-multimodal-foundation-models/05_video_diffusion_and_temporal_attention.ipynb)**: Video diffusion models, factorized spatio-temporal attention, and cross-frame physical consistency.
- 📓 **[06_multimodal_rag_colpali_pdf_indexing.ipynb](22-multimodal-foundation-models/06_multimodal_rag_colpali_pdf_indexing.ipynb)**: ColPali OCR-free multimodal document retrieval, visual page screenshot embeddings, and late interaction MaxSim.


- 🔬 **[07_siglip_and_sigmoid_contrastive_pretraining.ipynb](22-multimodal-foundation-models/07_siglip_and_sigmoid_contrastive_pretraining.ipynb)**: Contrastive Pretraining: SigLIP pairwise sigmoid loss vs CLIP InfoNCE, batch-size independence, negative bias init, and chunked scaling.
- 🔬 **[08_anyres_dynamic_high_resolution_tiling.ipynb](22-multimodal-foundation-models/08_anyres_dynamic_high_resolution_tiling.ipynb)**: High-Resolution Vision: AnyRes dynamic aspect-ratio tiling, 2D spatial unpadding, visual token budgets, and NaViT Patch n' Pack.
- 🔬 **[09_perceiver_resampler_and_qformer_token_compression.ipynb](22-multimodal-foundation-models/09_perceiver_resampler_and_qformer_token_compression.ipynb)**: Visual Bottlenecks: Perceiver Resampler and Q-Former cross-attention compression, ITC/ITM/ITG masking, and KV-cache reduction.
- 🔬 **[10_unified_autoregressive_multimodal_vq_tokenization.ipynb](22-multimodal-foundation-models/10_unified_autoregressive_multimodal_vq_tokenization.ipynb)**: Unified Early-Fusion: VQ-VAE discrete visual codebooks, straight-through gradient estimator, interleaved sequences, and QK-Norm stability.
- 🔬 **[11_audio_visual_alignment_and_speech_tokenizers.ipynb](22-multimodal-foundation-models/11_audio_visual_alignment_and_speech_tokenizers.ipynb)**: Omni-Modal Audio-Visual: Hann-windowed Log-Mel spectrograms, multi-stage RVQ delay patterns, and temporal lag synchronization.
- 🔬 **[12_multimodal_hallucination_mitigation_and_vcd_decoding.ipynb](22-multimodal-foundation-models/12_multimodal_hallucination_mitigation_and_vcd_decoding.ipynb)**: Grounding & Safety: Visual Contrastive Decoding (VCD) with Adaptive Plausibility Constraint, CHAIR/POPE benchmarks, and temperature calibration.
---

### 📍 Week 23: Next-Gen AI Reasoning, MCTS & Test-Time Compute
- 📓 **[01_monte_carlo_tree_search_mcts_scratch.ipynb](23-nextgen-reasoning-and-test-time-compute/01_monte_carlo_tree_search_mcts_scratch.ipynb)**: Monte Carlo Tree Search (MCTS), UCB1 exploration vs exploitation, and AlphaGo-style tree rollouts from scratch.
- 📓 **[02_process_supervision_prm_vs_outcome_supervision.ipynb](23-nextgen-reasoning-and-test-time-compute/02_process_supervision_prm_vs_outcome_supervision.ipynb)**: Process Reward Models (PRMs) scoring intermediate reasoning steps vs Outcome Reward Models (ORMs).
- 📓 **[03_self_consistency_and_majority_voting.ipynb](23-nextgen-reasoning-and-test-time-compute/03_self_consistency_and_majority_voting.ipynb)**: Self-Consistency with majority voting across diverse sampled chains of thought and entropy confidence.
- 📓 **[04_test_time_compute_scaling_laws.ipynb](23-nextgen-reasoning-and-test-time-compute/04_test_time_compute_scaling_laws.ipynb)**: Test-Time Compute scaling laws, internal thinking tokens, and Pareto trade-off frontiers (OpenAI o1 / DeepSeek-R1).
- 📓 **[05_self_correction_and_backtracking_agents.ipynb](23-nextgen-reasoning-and-test-time-compute/05_self_correction_and_backtracking_agents.ipynb)**: Automated reasoning reflection, state backtracking, and hypothesis pruning from scratch.
- 📓 **[06_synthetic_reasoning_data_generation_rejection_sampling.ipynb](23-nextgen-reasoning-and-test-time-compute/06_synthetic_reasoning_data_generation_rejection_sampling.ipynb)**: Synthetic reasoning data generation, deterministic verifier rejection sampling, and golden SFT curation.


- 🔬 **[07_grpo_group_relative_policy_optimization_rlvr.ipynb](23-nextgen-reasoning-and-test-time-compute/07_grpo_group_relative_policy_optimization_rlvr.ipynb)**: DeepSeek-R1 RLVR: GRPO critic-free group-relative advantage estimation, clipped surrogate optimization, and Schulman $k_3$ KL regularization.
- 🔬 **[08_beam_search_and_lookahead_with_process_reward_models.ipynb](23-nextgen-reasoning-and-test-time-compute/08_beam_search_and_lookahead_with_process_reward_models.ipynb)**: Test-Time Tree Search: PRM-guided step-level beam search, non-myopic lookahead rollouts, and compute-optimal difficulty scaling.
- 🔬 **[09_budget_forcing_and_adaptive_thinking_tokens.ipynb](23-nextgen-reasoning-and-test-time-compute/09_budget_forcing_and_adaptive_thinking_tokens.ipynb)**: Adaptive Thinking Budgets: s1 budget forcing ("Wait" continuation vs early stopping), entropy-triggered deliberation, and latency-accuracy Pareto frontiers.
- 🔬 **[10_latent_space_reasoning_and_continuous_thought.ipynb](23-nextgen-reasoning-and-test-time-compute/10_latent_space_reasoning_and_continuous_thought.ipynb)**: Latent-Space Reasoning: Coconut continuous thought superposition, weight-tied recurrent depth extrapolation, and end-to-end BPTT vs discrete CoT.
- 🔬 **[11_self_consistency_weighted_voting_and_best_of_n.ipynb](23-nextgen-reasoning-and-test-time-compute/11_self_consistency_weighted_voting_and_best_of_n.ipynb)**: Scaling Estimators: Unbiased Codex $\text{pass@}k$ MVUE vs $\text{maj@}k$, PRM-weighted self-consistency, and Best-of-$N$ Goodhart collapse mitigation.
- 🔬 **[12_neuro_symbolic_verification_and_formal_proof_search.ipynb](23-nextgen-reasoning-and-test-time-compute/12_neuro_symbolic_verification_and_formal_proof_search.ipynb)**: Formal Verification: Trusted natural deduction kernel, neuro-symbolic best-first proof search, and verifier-guided step-level self-correction.
---

### 📍 Week 24: Mechanistic Interpretability & AI Safety
- 📓 **[01_superposition_and_polysemantic_neurons.ipynb](24-mechanistic-interpretability-and-ai-safety/01_superposition_and_polysemantic_neurons.ipynb)**: Toy models of superposition, feature sparsity regimes, and interference geometry in bottleneck linear networks.
- 📓 **[02_sparse_autoencoders_sae_feature_dictionary.ipynb](24-mechanistic-interpretability-and-ai-safety/02_sparse_autoencoders_sae_feature_dictionary.ipynb)**: Sparse Autoencoders (SAEs), overcomplete dictionary learning, L1/Top-K sparsity, and dead-feature resampling.
- 📓 **[03_activation_patching_and_causal_tracing.ipynb](24-mechanistic-interpretability-and-ai-safety/03_activation_patching_and_causal_tracing.ipynb)**: Activation patching, causal mediation analysis, clean-vs-corrupted runs, and isolating decisive circuit components.
- 📓 **[04_induction_heads_and_in_context_learning.ipynb](24-mechanistic-interpretability-and-ai-safety/04_induction_heads_and_in_context_learning.ipynb)**: Induction head circuits, QK/OV composition across attention layers, and mechanistic emergence of in-context learning.
- 📓 **[05_logit_lens_and_tuned_lens_probing.ipynb](24-mechanistic-interpretability-and-ai-safety/05_logit_lens_and_tuned_lens_probing.ipynb)**: Residual stream decoding with Logit Lens, learned affine Tuned Lens translators, and layerwise KL divergence tracking.
- 📓 **[06_linear_probing_and_representation_geometry.ipynb](24-mechanistic-interpretability-and-ai-safety/06_linear_probing_and_representation_geometry.ipynb)**: Linear Representation Hypothesis, logistic probes, selectivity control tasks, and truth/sentiment direction geometry.


- 🔬 **[07_transcoders_and_mlp_circuit_attribution.ipynb](24-mechanistic-interpretability-and-ai-safety/07_transcoders_and_mlp_circuit_attribution.ipynb)**: Sparse Transcoders: Replacing opaque MLP blocks with interpretable input-to-output feature graphs for circuit tracing.
- 🔬 **[08_path_patching_and_automated_circuit_discovery.ipynb](24-mechanistic-interpretability-and-ai-safety/08_path_patching_and_automated_circuit_discovery.ipynb)**: Circuit Discovery: Edge-level path patching, ACDC iterative pruning, and faithfulness-vs-minimality trade-offs.
- 🔬 **[09_attribution_patching_gradient_approximations.ipynb](24-mechanistic-interpretability-and-ai-safety/09_attribution_patching_gradient_approximations.ipynb)**: Scalable Interpretability: First-order Taylor Attribution Patching reducing O(N) forward passes to two backward passes.
- 🔬 **[10_activation_steering_and_contrastive_vectors.ipynb](24-mechanistic-interpretability-and-ai-safety/10_activation_steering_and_contrastive_vectors.ipynb)**: Representation Engineering: Contrastive Activation Addition (CAA), steering multipliers, and directional ablation.
- 🔬 **[11_grokking_and_modular_arithmetic_circuits.ipynb](24-mechanistic-interpretability-and-ai-safety/11_grokking_and_modular_arithmetic_circuits.ipynb)**: Mechanistic Grokking: Memorization-to-generalization phase transitions, weight decay pressure, and Fourier circuits.
- 🔬 **[12_scalable_oversight_and_weak_to_strong_generalization.ipynb](24-mechanistic-interpretability-and-ai-safety/12_scalable_oversight_and_weak_to_strong_generalization.ipynb)**: AI Alignment Theory: Weak-to-strong generalization, auxiliary confidence losses, and Performance Gap Recovered (PGR).
---

### 📍 Week 25: Post-Training, Reward Modeling & Alignment Engineering
- 📓 **[01_bradley_terry_reward_modeling_scratch.ipynb](25-post-training-and-alignment-engineering/01_bradley_terry_reward_modeling_scratch.ipynb)**: Pairwise Bradley-Terry reward modeling, preference margin objectives, and reward score centering from scratch.
- 📓 **[02_reward_hacking_and_goodharts_law_kl_control.ipynb](25-post-training-and-alignment-engineering/02_reward_hacking_and_goodharts_law_kl_control.ipynb)**: Goodhart's Law in RLHF, proxy-vs-gold reward overoptimization curves, and adaptive KL divergence regularization.
- 📓 **[03_simpo_length_normalized_preference_optimization.ipynb](25-post-training-and-alignment-engineering/03_simpo_length_normalized_preference_optimization.ipynb)**: Simple Preference Optimization (SimPO), reference-free length-normalized log-likelihoods, and target margin tuning.
- 📓 **[04_ipo_and_cpo_preference_loss_families.ipynb](25-post-training-and-alignment-engineering/04_ipo_and_cpo_preference_loss_families.ipynb)**: Comparing DPO, Identity Preference Optimization (IPO), and Contrastive Preference Optimization (CPO) under noisy pairs.
- 📓 **[05_rloo_reinforce_leave_one_out_alignment.ipynb](25-post-training-and-alignment-engineering/05_rloo_reinforce_leave_one_out_alignment.ipynb)**: REINFORCE Leave-One-Out (RLOO) baselines, critic-free variance reduction, and multi-sample sequence-level RL.
- 📓 **[06_online_iterative_dpo_and_self_play_spin.ipynb](25-post-training-and-alignment-engineering/06_online_iterative_dpo_and_self_play_spin.ipynb)**: Offline vs online preference shift, iterative DPO data refresh loops, and Self-Play Fine-Tuning (SPIN).


- 🔬 **[07_multi_objective_rlhf_pareto_alignment.ipynb](25-post-training-and-alignment-engineering/07_multi_objective_rlhf_pareto_alignment.ipynb)**: Multi-Objective Alignment: Helpfulness vs harmlessness Pareto frontiers, Rewarded Soups, and dynamic preference conditioning.
- 🔬 **[08_sft_data_curation_deita_and_quality_filtering.ipynb](25-post-training-and-alignment-engineering/08_sft_data_curation_deita_and_quality_filtering.ipynb)**: Post-Training Data Engineering: Complexity-quality scoring (DEITA), semantic deduplication, and curriculum mixing.
- 🔬 **[09_model_merging_ties_dare_and_slerp.ipynb](25-post-training-and-alignment-engineering/09_model_merging_ties_dare_and_slerp.ipynb)**: Weight-Space Composition: Task arithmetic, TIES sign election, DARE sparsification, and SLERP spherical merging.
- 🔬 **[10_synthetic_preference_generation_ultrafeedback.ipynb](25-post-training-and-alignment-engineering/10_synthetic_preference_generation_ultrafeedback.ipynb)**: Alignment Data Flywheels: UltraFeedback-style multi-aspect preference synthesis, calibration, and margin filtering.
- 🔬 **[11_catastrophic_forgetting_and_ewc_regularization.ipynb](25-post-training-and-alignment-engineering/11_catastrophic_forgetting_and_ewc_regularization.ipynb)**: Continual Post-Training: Diagonal Fisher Information approximation, Elastic Weight Consolidation (EWC), and alignment tax.
- 🔬 **[12_verifiable_reward_shaping_and_curriculum_rl.ipynb](25-post-training-and-alignment-engineering/12_verifiable_reward_shaping_and_curriculum_rl.ipynb)**: RLVR Engineering: Dynamic difficulty sampling to avoid zero-variance reward groups and format-correctness shaping.
---

### 📍 Week 26: World Models, VLA Architectures & Embodied AI
- 📓 **[01_rssm_recurrent_state_space_world_models.ipynb](26-world-models-and-embodied-ai/01_rssm_recurrent_state_space_world_models.ipynb)**: Dreamer-style Recurrent State-Space Models (RSSM), prior-vs-posterior KL balancing, and latent imagination rollouts.
- 📓 **[02_jepa_joint_embedding_predictive_architecture.ipynb](26-world-models-and-embodied-ai/02_jepa_joint_embedding_predictive_architecture.ipynb)**: I-JEPA and V-JEPA latent predictive learning, exponential moving average target encoders, and variance-covariance regularization.
- 📓 **[03_action_chunking_transformers_act_imitation.ipynb](26-world-models-and-embodied-ai/03_action_chunking_transformers_act_imitation.ipynb)**: Action Chunking with Transformers (ACT), reducing imitation compounding errors, and smooth temporal ensembling.
- 📓 **[04_diffusion_policy_visuomotor_control.ipynb](26-world-models-and-embodied-ai/04_diffusion_policy_visuomotor_control.ipynb)**: Diffusion Policy: Modeling multimodal action distributions without mode averaging via receding-horizon denoising.
- 📓 **[05_vision_language_action_vla_tokenization.ipynb](26-world-models-and-embodied-ai/05_vision_language_action_vla_tokenization.ipynb)**: RT-2 / OpenVLA action tokenization: Quantizing continuous 7-DoF end-effector deltas into autoregressive language tokens.
- 📓 **[06_model_predictive_control_mpc_cem_planning.ipynb](26-world-models-and-embodied-ai/06_model_predictive_control_mpc_cem_planning.ipynb)**: Sampling-based Model Predictive Control (MPC) using the Cross-Entropy Method (CEM) and elite trajectory refitting.


- 🔬 **[07_behavioral_cloning_and_dagger_covariate_shift.ipynb](26-world-models-and-embodied-ai/07_behavioral_cloning_and_dagger_covariate_shift.ipynb)**: Imitation Learning Theory: Proving O(T^2) compounding error in Behavioral Cloning and O(T) reduction via DAgger.
- 🔬 **[08_sim_to_real_domain_randomization_transfer.ipynb](26-world-models-and-embodied-ai/08_sim_to_real_domain_randomization_transfer.ipynb)**: Sim-to-Real Robotics: Friction/mass domain randomization, implicit system identification, and worst-case robustness.
- 🔬 **[09_inverse_kinematics_jacobian_damped_least_squares.ipynb](26-world-models-and-embodied-ai/09_inverse_kinematics_jacobian_damped_least_squares.ipynb)**: Embodied Geometry: Multi-link forward kinematics, Jacobian pseudoinverse, and damped least-squares singularity handling.
- 🔬 **[10_occupancy_grids_and_3d_spatial_scene_graphs.ipynb](26-world-models-and-embodied-ai/10_occupancy_grids_and_3d_spatial_scene_graphs.ipynb)**: Embodied Spatial Memory: Log-odds Bayesian occupancy grids, sensor ray updates, and semantic object relation graphs.
- 🔬 **[11_hierarchical_skill_chaining_and_options_framework.ipynb](26-world-models-and-embodied-ai/11_hierarchical_skill_chaining_and_options_framework.ipynb)**: Long-Horizon Control: Sutton's Options Framework, temporal abstraction, and language-grounded subgoal planners.
- 🔬 **[12_interactive_video_world_simulators_genie_style.ipynb](26-world-models-and-embodied-ai/12_interactive_video_world_simulators_genie_style.ipynb)**: Interactive World Models: Genie-style unsupervised latent action discovery and controllable frame-to-frame rollout dynamics.
---

### 📍 Week 27: Advanced Diffusion, Flow Matching & Consistency Models
- 📓 **[01_diffusion_transformers_dit_adaln_zero.ipynb](27-advanced-diffusion-and-flow-matching/01_diffusion_transformers_dit_adaln_zero.ipynb)**: Diffusion Transformers (DiT), timestep/class modulation via adaLN-Zero, and compute-vs-FID scaling properties.
- 📓 **[02_optimal_transport_conditional_flow_matching.ipynb](27-advanced-diffusion-and-flow-matching/02_optimal_transport_conditional_flow_matching.ipynb)**: Optimal Transport Conditional Flow Matching (OT-CFM), Sinkhorn minibatch pairing, and low-curvature trajectories.
- 📓 **[03_rectified_flow_reflow_straightening.ipynb](27-advanced-diffusion-and-flow-matching/03_rectified_flow_reflow_straightening.ipynb)**: Rectified Flow Reflow iterations eliminating crossing ODE trajectories for 1-to-2 step generative sampling.
- 📓 **[04_mm_dit_multimodal_joint_attention_sd3.ipynb](27-advanced-diffusion-and-flow-matching/04_mm_dit_multimodal_joint_attention_sd3.ipynb)**: Multimodal Diffusion Transformers (MM-DiT) using modality-specific QKV weights with unified bidirectional attention.
- 📓 **[05_discrete_masked_diffusion_language_models.ipynb](27-advanced-diffusion-and-flow-matching/05_discrete_masked_diffusion_language_models.ipynb)**: Discrete Masked Diffusion Language Models (MDLM), absorbing-state forward corruption, and iterative confidence unmasking.
- 📓 **[06_consistency_training_and_shortcut_models.ipynb](27-advanced-diffusion-and-flow-matching/06_consistency_training_and_shortcut_models.ipynb)**: Consistency Training and Shortcut Models conditioning directly on step size d to bridge 1-step and multi-step flows.


- 🔬 **[07_ddim_and_rectified_flow_inversion_editing.ipynb](27-advanced-diffusion-and-flow-matching/07_ddim_and_rectified_flow_inversion_editing.ipynb)**: Generative Editing: Deterministic DDIM and RF-Inversion, reconstruction drift bounds, and guided trajectory manipulation.
- 🔬 **[08_autoguidance_and_guidance_interval_scheduling.ipynb](27-advanced-diffusion-and-flow-matching/08_autoguidance_and_guidance_interval_scheduling.ipynb)**: Precision Guidance: Karras Autoguidance and limited-interval CFG boosting sample fidelity without diversity collapse.
- 🔬 **[09_score_distillation_sampling_sds_3d_generation.ipynb](27-advanced-diffusion-and-flow-matching/09_score_distillation_sampling_sds_3d_generation.ipynb)**: Text-to-3D Foundations: Score Distillation Sampling (SDS), omitting the U-Net Jacobian, and VSD over-saturation fixes.
- 🔬 **[10_noise_schedules_cosine_lognorm_snr_weighting.ipynb](27-advanced-diffusion-and-flow-matching/10_noise_schedules_cosine_lognorm_snr_weighting.ipynb)**: Diffusion Optimization: Log-SNR parameterization, Min-SNR loss weighting, logit-normal sampling, and resolution shifting.
- 🔬 **[11_diffusion_dpo_preference_alignment_for_images.ipynb](27-advanced-diffusion-and-flow-matching/11_diffusion_dpo_preference_alignment_for_images.ipynb)**: Aligning Generative Vision: Diffusion-DPO objective derivation over noisy latent pairs and human aesthetic preference tuning.
- 🔬 **[12_generative_eval_fid_precision_recall_and_vbench.ipynb](27-advanced-diffusion-and-flow-matching/12_generative_eval_fid_precision_recall_and_vbench.ipynb)**: Evaluating Generators: Frechet Inception Distance (FID) matrix math, manifold precision/recall, and mode-collapse detection.
---

### 📍 Week 28: Distributed ML Systems, Collectives & GPU Kernel Engineering
- 📓 **[01_roofline_model_and_arithmetic_intensity_analysis.ipynb](28-distributed-ml-systems-and-gpu-kernels/01_roofline_model_and_arithmetic_intensity_analysis.ipynb)**: Hardware Roofline modeling, FLOPs-to-byte ridge point analysis, and classifying LLM prefill vs decode bottlenecks.
- 📓 **[02_flash_attention_2_and_3_warp_tiling_math.ipynb](28-distributed-ml-systems-and-gpu-kernels/02_flash_attention_2_and_3_warp_tiling_math.ipynb)**: Exact FlashAttention block-wise tiling, numerically stable online softmax rescaling, and async warp-group overlap.
- 📓 **[03_ring_attention_and_context_parallelism.ipynb](28-distributed-ml-systems-and-gpu-kernels/03_ring_attention_and_context_parallelism.ipynb)**: Ring Attention across multi-GPU rings, causal triangular load imbalance, and Striped/Zig-Zag sequence partitioning.
- 📓 **[04_3d_parallelism_memory_and_comm_cost_model.ipynb](28-distributed-ml-systems-and-gpu-kernels/04_3d_parallelism_memory_and_comm_cost_model.ipynb)**: Analytical cluster planner combining Data, Tensor, and Pipeline Parallelism across intra-node NVLink and inter-node fabrics.
- 📓 **[05_zero_bubble_and_dualpipe_pipeline_scheduling.ipynb](28-distributed-ml-systems-and-gpu-kernels/05_zero_bubble_and_dualpipe_pipeline_scheduling.ipynb)**: Zero-Bubble Pipeline Parallelism (B/W backward split) and DeepSeek DualPipe bidirectional schedule simulation.
- 📓 **[06_nccl_collective_algorithms_ring_vs_tree.ipynb](28-distributed-ml-systems-and-gpu-kernels/06_nccl_collective_algorithms_ring_vs_tree.ipynb)**: Distributed collective communication modeling: Ring vs Tree All-Reduce, Reduce-Scatter, All-Gather, and All-to-All.


- 🔬 **[07_microscaling_fp8_fp4_mxfp4_quantization.ipynb](28-distributed-ml-systems-and-gpu-kernels/07_microscaling_fp8_fp4_mxfp4_quantization.ipynb)**: Next-Gen Hardware Numerics: OCP Microscaling (MXFP8/MXFP4) shared block exponents, stochastic rounding, and dynamic range.
- 🔬 **[08_multi_head_latent_attention_mla_kv_compression.ipynb](28-distributed-ml-systems-and-gpu-kernels/08_multi_head_latent_attention_mla_kv_compression.ipynb)**: DeepSeek Multi-Head Latent Attention (MLA): Low-rank KV compression, decoupled RoPE, and up-projection absorption.
- 🔬 **[09_disaggregated_prefill_and_decode_serving.ipynb](28-distributed-ml-systems-and-gpu-kernels/09_disaggregated_prefill_and_decode_serving.ipynb)**: LLM Serving Architecture: Disaggregated prefill/decode pools eliminating prefill interference on Time-Per-Output-Token.
- 🔬 **[10_moe_auxiliary_free_load_balancing_and_capacity.ipynb](28-distributed-ml-systems-and-gpu-kernels/10_moe_auxiliary_free_load_balancing_and_capacity.ipynb)**: Large-Scale MoE Systems: Auxiliary-loss-free bias load balancing, capacity factor overflow, and hot-expert mitigation.
- 🔬 **[11_elastic_checkpointing_and_cluster_goodput.ipynb](28-distributed-ml-systems-and-gpu-kernels/11_elastic_checkpointing_and_cluster_goodput.ipynb)**: Cluster Reliability: Effective training goodput under GPU failures, Young-Daly optimal checkpoint intervals, and async snapshots.
- 🔬 **[12_selective_activation_checkpointing_solver.ipynb](28-distributed-ml-systems-and-gpu-kernels/12_selective_activation_checkpointing_solver.ipynb)**: Memory Optimization: Formulating selective activation checkpointing as a cost-benefit knapsack over transformer ops.
---

### 📍 Week 29: Causal Inference, Do-Calculus & Bayesian Machine Learning
- 📓 **[01_structural_causal_models_and_d_separation.ipynb](29-causal-inference-and-bayesian-ml/01_structural_causal_models_and_d_separation.ipynb)**: Structural Causal Models (SCMs), chains/forks/colliders, Berkson's bias, and automated graph d-separation.
- 📓 **[02_do_calculus_backdoor_and_frontdoor_adjustment.ipynb](29-causal-inference-and-bayesian-ml/02_do_calculus_backdoor_and_frontdoor_adjustment.ipynb)**: Observational vs interventional distributions $P(Y \mid do(X))$, Backdoor adjustment, and unobserved-confounder Frontdoor formula.
- 📓 **[03_instrumental_variables_and_two_stage_least_squares.ipynb](29-causal-inference-and-bayesian-ml/03_instrumental_variables_and_two_stage_least_squares.ipynb)**: Instrumental Variables (IV), exclusion restriction, weak-instrument F-statistic diagnostics, and 2SLS from scratch.
- 📓 **[04_double_debiased_machine_learning_dml.ipynb](29-causal-inference-and-bayesian-ml/04_double_debiased_machine_learning_dml.ipynb)**: Double Machine Learning (DML), Neyman-orthogonal score equations, and K-fold cross-fitting for unbiased treatment effects.
- 📓 **[05_difference_in_differences_and_synthetic_controls.ipynb](29-causal-inference-and-bayesian-ml/05_difference_in_differences_and_synthetic_controls.ipynb)**: Quasi-Experimental ML: Difference-in-Differences (DiD), parallel-trends diagnostics, and convex Synthetic Control weighting.
- 📓 **[06_uplift_modeling_and_cate_meta_learners.ipynb](29-causal-inference-and-bayesian-ml/06_uplift_modeling_and_cate_meta_learners.ipynb)**: Uplift Modeling: S-, T-, X-, and Doubly Robust (DR) CATE meta-learners evaluated via Qini/AUUC targeting curves.


- 🔬 **[07_variational_inference_and_elbo_mean_field.ipynb](29-causal-inference-and-bayesian-ml/07_variational_inference_and_elbo_mean_field.ipynb)**: Bayesian Inference: Deriving the ELBO, reverse-KL mode-seeking behavior, and Coordinate Ascent Variational Inference (CAVI).
- 🔬 **[08_mcmc_metropolis_hastings_and_hmc_leapfrog.ipynb](29-causal-inference-and-bayesian-ml/08_mcmc_metropolis_hastings_and_hmc_leapfrog.ipynb)**: Exact Posterior Sampling: Detailed balance, Metropolis-Hastings acceptance, HMC leapfrog integration, and effective sample size.
- 🔬 **[09_gaussian_processes_kernels_and_marginal_likelihood.ipynb](29-causal-inference-and-bayesian-ml/09_gaussian_processes_kernels_and_marginal_likelihood.ipynb)**: Non-Parametric Bayes: Gaussian Process Regression, RBF/Matern kernels, Cholesky posterior conditioning, and lengthscale selection.
- 🔬 **[10_bayesian_optimization_expected_improvement.ipynb](29-causal-inference-and-bayesian-ml/10_bayesian_optimization_expected_improvement.ipynb)**: Sample-Efficient Optimization: GP surrogate loops comparing Expected Improvement (EI), UCB, and Probability of Improvement.
- 🔬 **[11_bayesian_neural_networks_and_laplace_approximation.ipynb](29-causal-inference-and-bayesian-ml/11_bayesian_neural_networks_and_laplace_approximation.ipynb)**: Deep Uncertainty Quantification: Post-hoc Laplace approximation, linearized predictive variance, and OOD calibration.
- 🔬 **[12_causal_discovery_pc_algorithm_and_notears.ipynb](29-causal-inference-and-bayesian-ml/12_causal_discovery_pc_algorithm_and_notears.ipynb)**: Learning Causal Graphs: Conditional independence testing (PC algorithm) and NOTEARS differentiable acyclicity optimization.
---

## 🚀 Getting Started
```bash
git clone https://github.com/mzb000/daily-tracker.git
cd daily-tracker
pip install -r requirements.txt
jupyter lab
```

PyTorch is a large download and only `07-deep-learning-foundations/05_pytorch_tensor_fundamentals_and_autograd.ipynb` needs it. Remove `torch` from `requirements.txt` to skip it.

---

### 📍 Week 30: Geometric Deep Learning, Equivariance & Graph Transformers
- 📓 **[01_symmetry_groups_invariance_and_equivariance.ipynb](30-geometric-dl-and-advanced-gnns/01_symmetry_groups_invariance_and_equivariance.ipynb)**: Bronstein's Geometric Deep Learning blueprint: Group actions, invariance vs equivariance proofs, and weight-sharing constraints.
- 📓 **[02_graph_transformers_and_laplacian_pe.ipynb](30-geometric-dl-and-advanced-gnns/02_graph_transformers_and_laplacian_pe.ipynb)**: Graph Transformers (GraphGPS): Global attention over graphs, sign-invariant Laplacian PEs, and Random Walk Structural Encodings.
- 📓 **[03_egnn_e_n_equivariant_graph_neural_networks.ipynb](30-geometric-dl-and-advanced-gnns/03_egnn_e_n_equivariant_graph_neural_networks.ipynb)**: E(n) Equivariant GNNs (EGNN): Scalar invariant message passing coupled with equivariant 3D coordinate updates.
- 📓 **[04_hypergraph_neural_networks_incidence_conv.ipynb](30-geometric-dl-and-advanced-gnns/04_hypergraph_neural_networks_incidence_conv.ipynb)**: Higher-Order Graphs: Modeling multi-way interactions via hypergraph incidence convolution and hyperedge attention.
- 📓 **[05_simplicial_complexes_and_topological_dl.ipynb](30-geometric-dl-and-advanced-gnns/05_simplicial_complexes_and_topological_dl.ipynb)**: Topological Deep Learning: Simplicial complexes, boundary matrices $B_1, B_2$, and Hodge Laplacian edge-flow convolution.
- 📓 **[06_neural_sheaf_diffusion_heterophilic_graphs.ipynb](30-geometric-dl-and-advanced-gnns/06_neural_sheaf_diffusion_heterophilic_graphs.ipynb)**: Heterophilic GNNs: Cellular sheaf Laplacians, learned restriction maps, and overcoming oversmoothing on disassortative graphs.


- 🔬 **[07_spectral_graph_wavelets_and_chebnet_filters.ipynb](30-geometric-dl-and-advanced-gnns/07_spectral_graph_wavelets_and_chebnet_filters.ipynb)**: Spectral Graph Theory: Chebyshev polynomial approximation (ChebNet) for localized bandpass spectral graph filters.
- 🔬 **[08_scalable_gnn_training_clustergcn_graphsaint.ipynb](30-geometric-dl-and-advanced-gnns/08_scalable_gnn_training_clustergcn_graphsaint.ipynb)**: Billion-Edge GNN Systems: Subgraph mini-batching in Cluster-GCN and GraphSAINT importance sampling bias correction.
- 🔬 **[09_discrete_graph_diffusion_digress_generation.ipynb](30-geometric-dl-and-advanced-gnns/09_discrete_graph_diffusion_digress_generation.ipynb)**: Generative Graphs: DiGress discrete categorical diffusion over adjacency tensors respecting molecular valency constraints.
- 🔬 **[10_invariant_point_attention_alphafold_geometry.ipynb](30-geometric-dl-and-advanced-gnns/10_invariant_point_attention_alphafold_geometry.ipynb)**: Protein Structure Geometry: AlphaFold-style rigid backbone frames and SE(3)-invariant Invariant Point Attention (IPA).
- 🔬 **[11_graph_contrastive_learning_dgi_and_grace.ipynb](30-geometric-dl-and-advanced-gnns/11_graph_contrastive_learning_dgi_and_grace.ipynb)**: Self-Supervised Graphs: Deep Graph Infomax (DGI) and GRACE dual-view contrastive pretraining without node labels.
- 🔬 **[12_knowledge_graph_reasoning_rotate_and_complex.ipynb](30-geometric-dl-and-advanced-gnns/12_knowledge_graph_reasoning_rotate_and_complex.ipynb)**: Relational Reasoning: RotatE complex-space rotations and ComplEx Hermitian dot products for multi-hop KG completion.
---

### 📍 Week 31: Reinforcement Learning Theory, Offline RL & Exploration
- 📓 **[01_multi_armed_bandits_ucb_and_thompson_sampling.ipynb](31-reinforcement-learning-theory-and-offline-rl/01_multi_armed_bandits_ucb_and_thompson_sampling.ipynb)**: Exploration Theory: Lai-Robbins logarithmic regret lower bounds, UCB1 optimism, and Bayesian Thompson Sampling.
- 📓 **[02_contextual_bandits_linucb_disjoint_models.ipynb](31-reinforcement-learning-theory-and-offline-rl/02_contextual_bandits_linucb_disjoint_models.ipynb)**: Contextual Bandits: Disjoint LinUCB ridge confidence ellipsoids and Sherman-Morrison online covariance updates.
- 📓 **[03_off_policy_evaluation_ips_and_doubly_robust.ipynb](31-reinforcement-learning-theory-and-offline-rl/03_off_policy_evaluation_ips_and_doubly_robust.ipynb)**: Offline Policy Evaluation: Direct Method, Inverse Propensity Scoring (IPS), Weighted IPS, and Doubly Robust (DR) estimators.
- 📓 **[04_conservative_q_learning_cql_offline_rl.ipynb](31-reinforcement-learning-theory-and-offline-rl/04_conservative_q_learning_cql_offline_rl.ipynb)**: Offline RL Foundations: Extrapolation error on unseen actions and Conservative Q-Learning (CQL) lower-bound penalties.
- 📓 **[05_implicit_q_learning_iql_expectile_regression.ipynb](31-reinforcement-learning-theory-and-offline-rl/05_implicit_q_learning_iql_expectile_regression.ipynb)**: In-Sample Offline RL: Implicit Q-Learning (IQL) avoiding out-of-sample action queries via expectile regression and AWR.
- 📓 **[06_decision_transformer_return_conditioned_rl.ipynb](31-reinforcement-learning-theory-and-offline-rl/06_decision_transformer_return_conditioned_rl.ipynb)**: RL as Sequence Modeling: Return-to-Go conditioning in Decision Transformers and trajectory stitching failure modes.


- 🔬 **[07_distributional_rl_c51_and_quantile_dqn.ipynb](31-reinforcement-learning-theory-and-offline-rl/07_distributional_rl_c51_and_quantile_dqn.ipynb)**: Distributional Bellman Operators: Categorical C51 projection, Wasserstein QR-DQN, and risk-sensitive CVaR control.
- 🔬 **[08_model_based_rl_dyna_q_and_muzero_planning.ipynb](31-reinforcement-learning-theory-and-offline-rl/08_model_based_rl_dyna_q_and_muzero_planning.ipynb)**: Sample-Efficient RL: Dyna-Q planning loops, compounding model bias, and MuZero value-equivalent latent dynamics.
- 🔬 **[09_hindsight_experience_replay_her_sparse_rewards.ipynb](31-reinforcement-learning-theory-and-offline-rl/09_hindsight_experience_replay_her_sparse_rewards.ipynb)**: Sparse-Reward RL: Universal Value Function Approximators (UVFA) and Hindsight Experience Replay (HER) goal relabeling.
- 🔬 **[10_inverse_rl_maxent_and_gail_reward_recovery.ipynb](31-reinforcement-learning-theory-and-offline-rl/10_inverse_rl_maxent_and_gail_reward_recovery.ipynb)**: Inverse Reinforcement Learning: Resolving reward ambiguity with Maximum Entropy IRL and occupancy-measure matching.
- 🔬 **[11_intrinsic_motivation_rnd_and_count_exploration.ipynb](31-reinforcement-learning-theory-and-offline-rl/11_intrinsic_motivation_rnd_and_count_exploration.ipynb)**: Deep Exploration: Count-based bonuses, Random Network Distillation (RND) novelty signals, and stochastic trap failure modes.
- 🔬 **[12_safe_rl_constrained_mdp_lagrangian_dual.ipynb](31-reinforcement-learning-theory-and-offline-rl/12_safe_rl_constrained_mdp_lagrangian_dual.ipynb)**: Safe Control Theory: Constrained Markov Decision Processes (CMDPs), Lagrangian relaxation, and safety-constraint tracking.
---

### 📍 Week 32: Privacy-Preserving Machine Learning & Federated Systems
- 📓 **[01_differential_privacy_laplace_and_gaussian_mechanisms.ipynb](32-privacy-preserving-and-federated-ml/01_differential_privacy_laplace_and_gaussian_mechanisms.ipynb)**: Mathematical $(\epsilon, \delta)$-Differential Privacy, sensitivity calibration, Laplace/Gaussian noise, and privacy composition.
- 📓 **[02_dp_sgd_per_sample_clipping_and_noise.ipynb](32-privacy-preserving-and-federated-ml/02_dp_sgd_per_sample_clipping_and_noise.ipynb)**: Differentially Private Deep Learning: Per-sample gradient clipping, noise multiplier $\sigma$, and batch-size amplification.
- 📓 **[03_renyi_dp_and_moments_accountant_composition.ipynb](32-privacy-preserving-and-federated-ml/03_renyi_dp_and_moments_accountant_composition.ipynb)**: Tight Privacy Accounting: Renyi Differential Privacy (RDP) orders $\alpha$, Poisson subsampling amplification, and $(\epsilon, \delta)$ conversion.
- 📓 **[04_federated_averaging_fedavg_and_non_iid_drift.ipynb](32-privacy-preserving-and-federated-ml/04_federated_averaging_fedavg_and_non_iid_drift.ipynb)**: Federated Learning Core: FedAvg communication rounds, Dirichlet non-IID heterogeneity, and local-epoch client drift.
- 📓 **[05_fedprox_and_scaffold_variance_reduction.ipynb](32-privacy-preserving-and-federated-ml/05_fedprox_and_scaffold_variance_reduction.ipynb)**: Heterogeneous FL Algorithms: FedProx proximal term $\mu$ and SCAFFOLD client/server control variates correcting drift.
- 📓 **[06_secure_aggregation_and_additive_secret_sharing.ipynb](32-privacy-preserving-and-federated-ml/06_secure_aggregation_and_additive_secret_sharing.ipynb)**: Private Aggregation: Pairwise mask cancellation over finite fields and Shamir secret-sharing dropout recovery.


- 🔬 **[07_homomorphic_encryption_for_private_linear_inference.ipynb](32-privacy-preserving-and-federated-ml/07_homomorphic_encryption_for_private_linear_inference.ipynb)**: Encrypted Inference: Modular additive homomorphic encryption, ciphertext linear layers, and polynomial activation approximations.
- 🔬 **[08_vertical_federated_learning_and_private_set_intersection.ipynb](32-privacy-preserving-and-federated-ml/08_vertical_federated_learning_and_private_set_intersection.ipynb)**: Cross-Silo Privacy: Private Set Intersection (PSI) entity alignment and Vertical FL SplitNN gradient exchange.
- 🔬 **[09_machine_unlearning_sisa_and_gradient_ascent.ipynb](32-privacy-preserving-and-federated-ml/09_machine_unlearning_sisa_and_gradient_ascent.ipynb)**: Right to Be Forgotten: Exact SISA sharded unlearning, approximate influence/gradient-ascent scrubbing, and retain-set utility.
- 🔬 **[10_membership_inference_attacks_and_lira_auditing.ipynb](32-privacy-preserving-and-federated-ml/10_membership_inference_attacks_and_lira_auditing.ipynb)**: Empirical Privacy Auditing: Loss-based Membership Inference, Likelihood Ratio Attack (LiRA), and TPR@0.1%FPR risk.
- 🔬 **[11_llm_statistical_watermarking_green_red_tokens.ipynb](32-privacy-preserving-and-federated-ml/11_llm_statistical_watermarking_green_red_tokens.ipynb)**: Provenance & Attribution: Kirchenbauer et al. green/red token watermarking, soft logit boost $\delta$, and one-proportion z-test.
- 🔬 **[12_synthetic_data_privacy_dcr_and_disclosure_audit.ipynb](32-privacy-preserving-and-federated-ml/12_synthetic_data_privacy_dcr_and_disclosure_audit.ipynb)**: Safe Data Sharing: Distance to Closest Record (DCR), Nearest Neighbor Distance Ratio (NNDR), and singling-out audits.
---

### 📍 Week 33: AI Security, Adversarial Robustness & Automated Red-Teaming
- 📓 **[01_adversarial_attacks_fgsm_and_pgd_scratch.ipynb](33-ai-security-and-red-teaming/01_adversarial_attacks_fgsm_and_pgd_scratch.ipynb)**: Adversarial ML Foundations: $\ell_\infty$-bounded FGSM and iterative PGD attacks exposing linear decision-boundary fragility.
- 📓 **[02_adversarial_training_and_robustness_tradeoff.ipynb](33-ai-security-and-red-teaming/02_adversarial_training_and_robustness_tradeoff.ipynb)**: Robust Optimization: Madry min-max adversarial training, TRADES loss decomposition, and clean-vs-robust frontiers.
- 📓 **[03_certified_robustness_randomized_smoothing.ipynb](33-ai-security-and-red-teaming/03_certified_robustness_randomized_smoothing.ipynb)**: Provable Defenses: Cohen et al. Randomized Smoothing, Neyman-Pearson certified $\ell_2$ radius, and abstention thresholds.
- 📓 **[04_data_poisoning_and_backdoor_badnets_mechanics.ipynb](33-ai-security-and-red-teaming/04_data_poisoning_and_backdoor_badnets_mechanics.ipynb)**: Training-Time Threats: Triggered backdoor injection (BadNets), poison-rate sensitivity, and stealthy target-class hijacking.
- 📓 **[05_backdoor_defenses_spectral_signatures_and_pruning.ipynb](33-ai-security-and-red-teaming/05_backdoor_defenses_spectral_signatures_and_pruning.ipynb)**: Sanitizing ML Pipelines: Spectral Signature SVD outlier detection, activation clustering, and neuron fine-pruning.
- 📓 **[06_llm_jailbreak_optimization_gcg_mechanics.ipynb](33-ai-security-and-red-teaming/06_llm_jailbreak_optimization_gcg_mechanics.ipynb)**: LLM Threat Modeling: Greedy Coordinate Gradient (GCG) discrete suffix search math and refusal-basin vulnerability.


- 🔬 **[07_indirect_prompt_injection_and_privilege_separation.ipynb](33-ai-security-and-red-teaming/07_indirect_prompt_injection_and_privilege_separation.ipynb)**: Agentic Security: Indirect prompt injection in retrieved documents, Dual-LLM privilege separation, and data-control firewalls.
- 🔬 **[08_model_extraction_and_query_budget_defenses.ipynb](33-ai-security-and-red-teaming/08_model_extraction_and_query_budget_defenses.ipynb)**: IP Protection in ML APIs: Black-box active model stealing, fidelity metrics, and top-k/rounding perturbation defenses.
- 🔬 **[09_perplexity_filters_and_input_output_guardrails.ipynb](33-ai-security-and-red-teaming/09_perplexity_filters_and_input_output_guardrails.ipynb)**: Layered LLM Defenses: N-gram/perplexity adversarial suffix detectors, false-positive calibration, and guardrail cascades.
- 🔬 **[10_automated_red_teaming_and_asr_evaluation_harness.ipynb](33-ai-security-and-red-teaming/10_automated_red_teaming_and_asr_evaluation_harness.ipynb)**: Continuous Security Eval: Automated red-teaming harnesses, taxonomy coverage, multi-turn escalation, and Wilson CI for ASR.
- 🔬 **[11_circuit_breakers_and_representation_rerouting.ipynb](33-ai-security-and-red-teaming/11_circuit_breakers_and_representation_rerouting.ipynb)**: Internal Safety Controls: Circuit Breakers (RR) interrupting harmful hidden trajectories before unsafe token generation.
- 🔬 **[12_ml_supply_chain_security_safetensors_and_signing.ipynb](33-ai-security-and-red-teaming/12_ml_supply_chain_security_safetensors_and_signing.ipynb)**: Artifact Security: Why Pickle enables RCE, parsing SafeTensors JSON headers safely, and cryptographic model attestation.
---

### 📍 Week 34: Scientific Machine Learning, PINNs & Neural Operators
- 📓 **[01_physics_informed_neural_networks_pinn_scratch.ipynb](34-scientific-ml-and-pinns/01_physics_informed_neural_networks_pinn_scratch.ipynb)**: Physics-Informed Neural Networks (PINNs): Embedding governing differential equations and boundary conditions into loss functions.
- 📓 **[02_higher_order_autodiff_and_dual_numbers.ipynb](34-scientific-ml-and-pinns/02_higher_order_autodiff_and_dual_numbers.ipynb)**: Exact Scientific Differentiation: Dual numbers, truncated Taylor jets, and avoiding finite-difference cancellation error.
- 📓 **[03_spectral_bias_and_fourier_feature_networks.ipynb](34-scientific-ml-and-pinns/03_spectral_bias_and_fourier_feature_networks.ipynb)**: NTK Spectral Bias: Why standard MLPs struggle with high-frequency physics and how Random Fourier Features resolve it.
- 📓 **[04_neural_odes_rk4_and_adjoint_sensitivity.ipynb](34-scientific-ml-and-pinns/04_neural_odes_rk4_and_adjoint_sensitivity.ipynb)**: Continuous-Depth Models: Neural ODEs with Runge-Kutta (RK4) solvers and constant-memory reverse-time adjoint gradients.
- 📓 **[05_hamiltonian_neural_networks_energy_conservation.ipynb](34-scientific-ml-and-pinns/05_hamiltonian_neural_networks_energy_conservation.ipynb)**: Physics-Preserving Dynamics: Hamiltonian Neural Networks (HNNs) enforcing symplectic phase-space conservation over long rollouts.
- 📓 **[06_symplectic_integrators_vs_euler_long_rollouts.ipynb](34-scientific-ml-and-pinns/06_symplectic_integrators_vs_euler_long_rollouts.ipynb)**: Numerical Dynamics Stability: Phase-space volume preservation and bounded energy error in symplectic Verlet integrators.


- 🔬 **[07_fourier_neural_operator_fno_spectral_conv.ipynb](34-scientific-ml-and-pinns/07_fourier_neural_operator_fno_spectral_conv.ipynb)**: Operator Learning: Fourier Neural Operators (FNO), truncated frequency-mode weights, and zero-shot super-resolution.
- 🔬 **[08_deeponet_branch_trunk_operator_learning.ipynb](34-scientific-ml-and-pinns/08_deeponet_branch_trunk_operator_learning.ipynb)**: Universal Operator Networks: DeepONet branch-and-trunk architecture mapping entire input functions to continuous outputs.
- 🔬 **[09_sindy_sparse_identification_nonlinear_dynamics.ipynb](34-scientific-ml-and-pinns/09_sindy_sparse_identification_nonlinear_dynamics.ipynb)**: Equation Discovery: SINDy candidate polynomial libraries and STLSQ sparsity recovering governing laws from measurements.
- 🔬 **[10_differentiable_physics_and_trajectory_control.ipynb](34-scientific-ml-and-pinns/10_differentiable_physics_and_trajectory_control.ipynb)**: Differentiable Simulators: End-to-end gradient descent through multi-step physical dynamics for inverse design and control.
- 🔬 **[11_active_learning_surrogates_for_expensive_sims.ipynb](34-scientific-ml-and-pinns/11_active_learning_surrogates_for_expensive_sims.ipynb)**: Multi-Fidelity SciML: Residual co-kriging/surrogate modeling and variance-driven active sampling for costly simulations.
- 🔬 **[12_conservation_laws_and_hard_physical_constraints.ipynb](34-scientific-ml-and-pinns/12_conservation_laws_and_hard_physical_constraints.ipynb)**: Guaranteed Physics Compliance: Soft PINN penalties vs hard projection layers ensuring zero mass/conservation violation.
---

### 📍 Week 35: Production MLOps, LLM Evaluation & Reliability Engineering
- 📓 **[01_statistical_eval_paired_bootstrap_significance.ipynb](35-mlops-and-llm-evaluation-engineering/01_statistical_eval_paired_bootstrap_significance.ipynb)**: Rigorous Model Comparison: Paired bootstrap tests, McNemar discordance significance, and benchmark sample-size power.
- 📓 **[02_arena_elo_and_bradley_terry_leaderboards.ipynb](35-mlops-and-llm-evaluation-engineering/02_arena_elo_and_bradley_terry_leaderboards.ipynb)**: Preference Leaderboards: Why online Elo depends on match order and how Bradley-Terry MLE yields stable confidence intervals.
- 📓 **[03_rubric_judge_calibration_and_bias_correction.ipynb](35-mlops-and-llm-evaluation-engineering/03_rubric_judge_calibration_and_bias_correction.ipynb)**: Calibrated Auto-Evals: Position-swap consensus, Krippendorff's alpha, and Rogan-Gladen estimator correction for judge error.
- 📓 **[04_unbiased_pass_at_k_and_agent_trajectory_grading.ipynb](35-mlops-and-llm-evaluation-engineering/04_unbiased_pass_at_k_and_agent_trajectory_grading.ipynb)**: Coding & Agent Benchmarks: Numerically stable combinatorial pass@k, trajectory milestone grading, and step-cost ratios.
- 📓 **[05_benchmark_contamination_detection_mink_and_ngrams.ipynb](35-mlops-and-llm-evaluation-engineering/05_benchmark_contamination_detection_mink_and_ngrams.ipynb)**: Eval Integrity: Detecting benchmark memorization using MinHash n-gram overlap, Min-K% probability, and canary strings.
- 📓 **[06_production_embedding_drift_mmd_and_failure_clusters.ipynb](35-mlops-and-llm-evaluation-engineering/06_production_embedding_drift_mmd_and_failure_clusters.ipynb)**: Post-Deployment Monitoring: Kernel Maximum Mean Discrepancy (MMD) drift alerts and unsupervised error-slice triage.


- 🔬 **[07_prompt_regression_suites_and_golden_release_gates.ipynb](35-mlops-and-llm-evaluation-engineering/07_prompt_regression_suites_and_golden_release_gates.ipynb)**: CI/CD for LLMs: Versioned prompt registries, non-inferiority regression gates, and automated rollback triggers.
- 🔬 **[08_cost_latency_quality_model_routing_cascades.ipynb](35-mlops-and-llm-evaluation-engineering/08_cost_latency_quality_model_routing_cascades.ipynb)**: Inference Economics: Query-difficulty routers and confidence-gated cascades cutting API/GPU spend by 60%+ at parity.
- 🔬 **[09_semantic_caching_and_threshold_optimization.ipynb](35-mlops-and-llm-evaluation-engineering/09_semantic_caching_and_threshold_optimization.ipynb)**: Low-Latency AI Systems: Vector semantic caching, ROC threshold selection for false-hit risk, and TTL invalidation.
- 🔬 **[10_ai_gateway_rate_limiting_and_circuit_breakers.ipynb](35-mlops-and-llm-evaluation-engineering/10_ai_gateway_rate_limiting_and_circuit_breakers.ipynb)**: Production Resilience: Dual RPM/TPM token-bucket limiters, sliding-window error circuit breakers, and fallback routing.
- 🔬 **[11_online_feedback_flywheels_and_hard_negative_mining.ipynb](35-mlops-and-llm-evaluation-engineering/11_online_feedback_flywheels_and_hard_negative_mining.ipynb)**: Continuous Improvement: Turning implicit user corrections and retrieval misses into high-leverage hard-negative data.
- 🔬 **[12_model_governance_cards_and_incident_slo_runbooks.ipynb](35-mlops-and-llm-evaluation-engineering/12_model_governance_cards_and_incident_slo_runbooks.ipynb)**: Enterprise AI Operations: Latency/quality SLO error budgets, multi-window burn-rate alerts, and automated model cards.
---

### 📍 Week 36: State Space Models, Linear Attention & Long-Context Architectures
- 📓 **[01_continuous_ssm_discretization.ipynb](36-state-space-models-and-long-context/01_continuous_ssm_discretization.ipynb)**: Implements continuous-time linear state space models and compares zero-order hold and bilinear discretization methods from scratch.

---

## 🎯 Daily Cadence & Code Quality
- **Pure Jupyter Notebook Format (`.ipynb`)**: Directly viewable in your browser on GitHub.
- **Deep Explanations**: Theory, math derivations, line-by-line commentary, and interview Q&As.
- **Sequential Commits**: Each notebook is committed and pushed individually with clean conventional commit messages.

---

*Authored by Muhammad Zabiullah ([@mzb000](https://github.com/mzb000))*
