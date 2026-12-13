In this stage, I focused on identifying suitable postposition–dependency-relation combinations that could be withheld from the probing classifier's training data to evaluate compositional generalisation.

The main consideration was that withholding a combination should not also remove all the training evidence for its individual components. For example, if a combination involving a particular postposition and dependency relation is withheld, both the postposition and the relation should still occur in other combinations in the training data.

**Comparing Training and Development Combinations**

I started by comparing the postposition–dependency-relation combinations found in the training and development datasets.

The purpose of this comparison was to identify combinations that were represented in both datasets and had sufficient development examples to make evaluation meaningful.

Based on this comparison, I identified 33 candidate combinations. These combinations were shared between the training and development datasets and had at least 20 occurrences in the development data.

I chose this initial criterion because combinations with very few development examples would not provide a reliable basis for evaluating generalisation.

**Investigating Alternative Combinations**

After identifying the candidates, I examined whether their individual components occurred with other partners in the training data.

**I performed two types of analysis:** For each postposition, I examined which other dependency relations it occurred with.

For each dependency relation, I examined which other postpositions were associated with it.I also calculated the total frequency of these alternative combinations.

This step was important because I wanted to avoid selecting combinations whose removal would make a postposition or dependency relation completely unseen during probe training.

For example, when considering (पर, obl), I examined whether पर occurred with other dependency relations and whether obl occurred with other postpositions.

Preliminary Filtering

Initially, I used a minimum frequency of 50 examples as a practical filtering criterion for alternative postposition and dependency-relation combinations.

I applied this criterion to all 33 candidates. As a result, 26 combinations passed the initial filtering.

However, I realised that checking each candidate independently did not fully reflect what would happen if several combinations were withheld simultaneously.

**Checking the Effect of Joint Removal**

To investigate this, I recalculated the remaining alternative frequencies after excluding all 26 initially selected combinations from the training combination counts.

This analysis showed that some candidates depended on alternative combinations that were also included in the proposed held-out set. Consequently, removing all 26 together would leave insufficient alternative training evidence for certain postpositions or dependency relations.

After examining the remaining frequencies, I identified 22 provisional candidates that retained at least 50 alternative training examples for both components.

Four candidates did not meet this criterion:

(को, iobj)

(लिए, nmod)

(लिए, obl)

(से, iobj)

**Results and Interpretation**

The analysis showed me that selecting held-out combinations requires more than checking their individual frequencies in the training and development datasets.

It is also necessary to consider whether the individual postpositions and dependency relations remain sufficiently represented after the selected combinations are removed together.

The reduction from 26 to 22 candidates demonstrated why this joint analysis was necessary.

At this stage, the 22 combinations were considered provisional candidates. The threshold of 50 examples was a preliminary practical choice rather than a statistically established requirement.
I then checked the occurrence of these 22 candidates in the test dataset to assess their evaluation coverage. All 22 combinations were present in the test data although two had relatively low frequencies: (के, nsubj) occurred 13 times and (बीच, obl) occurred 19 times. These counts were recorded as a coverage check and were not used to modify the candidate selection.
