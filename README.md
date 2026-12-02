# Random Forests - Neuronal Cells Dendrite Type Classification

Random Forest implementation for classifying the dendrite type of mouse neurons based on their morphological features from the [Allen Cell Types Database](https://brain-map.org/support/documentation/cell-types-database-api).

## Overview
This repository contains one Jupyter notebook, Random_Forest_Dendrite_Type_Classification.ipynb, which
1. Downloads cell metadata and morphology geatures from the Allen Cell Types Database using the AllenSDK.
2. Keeps the 510 mouse neurons that have both a dendrite-type label and a 3D morphologicla reconstruction.
3. Trains a random forest to predict each neuron's dendrite type: aspiny, spiny, or sparely spiny
4. Evaluates the model and retrains it on only the top 10 most important features.

## Method
- Split: 80% train / 20% Test
- Model: scikit-learn RandomForestClassifier with 150 trees, max_depth = 10, min_sample_leaf = 5, and class_weight = "balanced"

## Time and Space Complexity Analysis
Time - The time complexity of training a random forest depends on the following variables:
- Number of decision trees (T)
- Number of samples (N)
- Number of features (M)
- Depth of the tree (log(N))
Approximate time complexity for random forest training: O(T*√M*N*log(N))
Our model uses 150 decision trees, on 510 cells, with 43 total features
150 * √43 * 510 * log2(510) = ~4511964

Space - Dataset consists of 510 cells and 43 features:
- O(N * M)
- 510 * 43 = 21930
- 21930 * 8 = 175440 bytes 
- Assuming all values in matrix are 8 bytes
The Random Forest space complexity is O(T*N): 150 * 510 = 76500
Total: O(N*M + T*N)
175440 + 76500 = 251900 bytes

Feature Selection
We reduced the number of features to determine if performance of our model can be kept with only a subset of the morphological features in our dataset. Because not all morphological features contribute to the prediction of dendrite type equally, we sorted the features by importance and retrained the model only using the top 10 most important features. This lead to a  reduction of ~77%.

Reducing the number of features used lowers both the Time and Space Complexity as we are now training the model with fewer features:
Time Complexity: 2,179,960 vs 4,511,964
Space Complexity: 117300 bytes vs 251900 bytes
Time and space complexity both cut by more than 50%

## Usage

To install dependencies for running the notebook, please create your environment with:

```
conda env create -f environment.yml
```

And to activate the environment:
```
conda activate allensdk
```

