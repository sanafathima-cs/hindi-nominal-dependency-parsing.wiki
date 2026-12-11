In this stage I tried to identify the nominal tokens and their adp postpositions in the Hindi-HDTB training dataset.

I focused on tokens which are tagged as NOUN and PROPN as the nominal targets.

For each nominal, I searched for associated tokens tagged as ADP whose dependency relation was case and whose syntactic head matched the nominal's token ID.

Initially investigated the AdpType=Post morphological feature. However, I found that some ADP tokens had missing AdpType annotations. Therefore, I retained ADP tokens satisfying the dependency-based extraction criteria rather than excluding all tokens with missing feature values.

The extraction procedure also allowed multiple postpositions to be associated with a single nominal.

Initial Results

The extraction from the training dataset produced the following results:

Nominal records with at least one associated postposition: 44,800

Total nominal–postposition associations: 50,593

Associations with AdpType present: 49,924

Associations with AdpType missing: 669

Nominal records with multiple associated postpositions: 5,131

Reflection

The results showed that nominal–postposition associations are not always one-to-one. Some nominal tokens have multiple associated ADPs, which needs to be considered when analysing postposition–dependency-relation combinations.

The missing AdpType annotations also required further investigation before deciding how to handle these tokens.
