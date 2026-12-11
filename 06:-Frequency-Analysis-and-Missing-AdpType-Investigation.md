In this stage, I examined the distribution of postposition–dependency-relation combinations in the training dataset and investigated ADP tokens with missing `AdpType` annotations.

Frequency Analysis:- I counted the occurrences of postposition–dependency-relation combinations to identify frequent and rare combinations. The analysis revealed a highly uneven frequency distribution.

There were 365 unique combinations in the training dataset. Of these, 209 occurred 1–5 times, 70 occurred 6–20 times, 34 occurred 21–50 times, 12 occurred 51–100 times, and 40 occurred more than 100 times. Overall, only 52 combinations occurred more than 50 times.

Investigation of Missing Annotations:-
I examined the distribution of `AdpType` among ADP tokens and inspected examples with missing annotations, including their sentence and local contexts.

I also calculated the frequencies of commonly occurring forms with missing `AdpType` annotations, such as `कारण`, `खिलाफ`, `रूप`, `वजह`, and `समय`. Manual inspection suggested that several of these forms participate in multiword postpositional constructions, for example, `के कारण` (because of) and `के खिलाफ` (against).

The frequency analysis showed that postposition–dependency-relation combinations are highly unevenly distributed, which is an important consideration when selecting combinations for the generalisation experiment.

The contextual investigation suggested that missing `AdpType` annotations do not necessarily mean that an ADP is irrelevant to a postpositional construction. Therefore, retaining these tokens under the dependency-based extraction criteria was a reasonable initial decision.