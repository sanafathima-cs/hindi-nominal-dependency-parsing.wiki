Explored development dataset using the same extraction procedure as the training dataset and compare the distribution of postposition–dependency-relation combinations across both datasets.

I applied the same CoNLL-U reading and nominal–postposition extraction procedures to the development dataset.

The extraction produced 5,592 nominal records with at least one associated postposition and 6,374 nominal–postposition associations. Of these associations, 6,262 had AdpType annotations, while 112 had missing annotations.

I also counted the postposition–dependency-relation combinations and identified 186 unique combinations in the development dataset.

Train–Development Comparison

I compared the combination inventories of the training and development datasets to identify shared and dataset-specific combinations.

The comparison revealed 20 combinations that occurred in the development dataset but were absent from the training dataset. However, these combinations were very rare, with only 22 occurrences in total.

This comparison helped me understand how postposition–dependency-relation combinations are distributed across the two datasets. It also showed that naturally occurring development-only combinations are too rare to provide a reliable evaluation set on their own.

This motivates a more controlled selection of held-out combinations for the compositional generalisation experiment.