* Audit the extracted data for repeated records, multiple postposition associations and potential data leakage.
* Clarify the experimental unit before preparing the probing datasets.
1. Investigation of Repeated Records
* Found three repeated nominal records when comparing sentence text and token ID.
* These came from two sentence texts, each appearing twice in the training dataset.
* One pair had a morphological difference (case=Acc vs. Case=Nom on की) the other pair had identical annotations.
* Decided to preserve a unique sentence_index to distinguish sentence occurrences.

2. Audit of Held-out combinations
* Checked the 22 provisional held-out combinations in the training data.
* Out of 44,800 nominal records, 41,181 contained at least one candidate combination.
* Distribution
  * One association: 39,861 records
  * Two associations: 1,313 records
  * Three associations: 7 records
* Removing all these records simultaneously would leave only 3,619 records.
* Therefore considered holding out one combination at a time instead.

3. Multiple Postposition Associations
Identified 1,320 records containing multiple candidate associations:
  . Two associations: 1313 records
  . Three associations: 7 records
Examples included में से, के बीच, and के साथ.
This highlighted the need to handle multiple ADPs associated with the same nominal carefully.

4. Preserving and verifying Nominal Identifiers
* Updated the training, dev, test extraction procedures to preserve sentence_index.
* Each nominal occurrence is identified by (sentence_index, id)
* No duplicate nominal identifiers were found within any dataset.

5. Cross-Dataset Sentence Overlap
* Found two identical sentence texts shared between training and development.
* No exact sentence-text overlap was found between training and test or dev and test.
* The two overlapping sentences contained no. NOUN/PROPN with an associated ADP.
* Therefore, they do not occur in the extracted nominal datasets, and no filtering was necessary.

6. Defining the Experimental Unit
* The probe predicts the dependency relation of a nominal token.
* Its associated ADP form identifies the postposition-dependency-relation combination being evaluated.
* Since one nominal can have multiple associated ADPs, the same nominal record must not appear in both training and held-out evaluation data.
* Adopted a provisional leave-one-combination-out-approach: hold out one combination at a time and exclude every training record containing that combination.
* The handling of records with multiple postpositions must be checked carefully to prevent data leakage.
