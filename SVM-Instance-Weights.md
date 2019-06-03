This page describes our approach for incorporating instance weights into `e1071`.

This document is incomplete. 
For now, here are some useful links
* [SVM Weighted Samples Example from `sklearn`](https://scikit-learn.org/stable/auto_examples/svm/plot_weighted_samples.html)
* [libsvm page](https://www.csie.ntu.edu.tw/~cjlin/libsvm/)
* [libsvm patch for instance weights](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/#weights_for_data_instances)

In its present form, `e1071` ships with the `libsvm` library included in `src/`