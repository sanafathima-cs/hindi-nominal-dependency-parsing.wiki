In this stage I investigated whether a pretrained multilingual BERT model (mBERT) can provide useful information about Hindi nominal dependency relations, even when a particular postposition-dependency relation combination has not been used to train the classifier.
For the first experiment, I selected the combination:
* postposition: पर
* Dependency relation: obl
The important point is that I removed this combination from the probes supervised training data but I didnt remove it from mBERT's original pretraining data. I used frozen mBERT representations and trained separate logistic regression classifiers for the 12 transformer layers. The classifiers predict the dependency relation of each nominal.

## Extracting representations from mBERT
I used the pretrained Bert-base-multilingual-cased model. It has 12 transformer layers and each layer produces a representations with 768 dimensions. I kept the model frozen because I wanted to examine the information already present in its pretrained representation, rather than changing the model through fine-tuning.
For each nominal, I collected its representation from all 12 layers. Some Hindi words are split into several subword tokens by the tokenizer, so I used mean pooling to combine their subword representations into one vector.
Before extracting all the representations, I tested the extraction function on 20 training records. I checked that the shapes were correct, the labels matched the records, and all values were finite. I also checked the sentence lengths to make sure that none of the sentences exceeded mBERT's 512 token limit. Then the full extraction was completed for all four datasets. I saved the representations separately so that I would not need to run mBERT extraction again whenever I restart the notebook. One thing I clarified during this stage was that 49,765 is the total number of records across all four datasets. Among this only 42,341 records are used to train the logistic regression probes.

Training the logistic regression probes
After extracting the representations, I trained 12 separate logistic regression classifiers, one for each transformer layer. Each classifier received only the 768-dimensional representation from its corresponding layer and learned to predict the nominals dependency relation.
I used a pipeline with StandardScaler and LOgisticRegression. I tested 6 values of the regularization parameter C: [0.001, 0.01, 0.1, 1, 10, 100]. For every layer I selected the C value that gave the highest macro-F1 on the development data. I did not use class weighting in this experiment.
The development reseults showed some differences between layers. Layer 7 achieved the highest accuracy(83.31%) while layer 8 achieved the highest macro-F1(58.43%).
The difference made me realize why we should not look at accuracy alone. Our dependency labels are imbalanced and macro-F1 gives more equal importance to the different classes. The training process involved 72 candidate models (12 layers and 6 C values). After selecting the best C for each layer I saved the 12 final probes and the development results. 

* Testing the held-out combination
Once the probes were traced and the hyper parameters were selected, I evaluated them on two test groups.The first group contained 292 nominal records with the held-out combination पर + obl.
The second group contained 1860 records with the gold relation obl where the postposition  relation combinations had been seen during training.
I used the same gold dependency relation in both groups so that the comparison would not be affected by different mixtures of dependency labels.
Among those results layer 8 gave the highest accuracy on the held-out group: 84.25%. It correctly predicted 246 out of 292 records. Layer 7 performed slightly better not he seen comparison group with 87.96% accuracy.
One thing I noticed was that the first two layers performed quite poorly on the held-out examples. Performance improved considerably in the middle layers especially layers 7 and 8. The results was encouraging because the probe could predict obl for many examples even though the specific पर + obl combination had been excluded from its supervised training data.
However this is only one held-out combination, so I cannot yet say that the same behavior will occur with other postpositions.

*Bootstrap analysis
After obtaining the test results, I wanted to understand how much uncertainty there might be around the accuracy estimates. Reporting only one accuracy value does not tell us how much the result might vary under different samples of evaluation data. I first performed a record-level bootstrap with 500 repetitions. in this procedure, nominal records were sampled with replacement and I calculated accuracy and the difference between seen and held-out accuracy for each repetition. for layer 8, the record-level bootstrap gave:
Held-out accuracy: 84.25%
Seen accuracy: 87.31%
Difference: 3.07 percentage points
95% confidence interval for the difference: -1.40 to 7.59 percentage points. 
The interval included zero, so this analysis did not provide clear evidence of a difference between the two accuracies.

I Realized that we needed a sentence-level Bootstrap because while reviewing the data, I found that several nominal records can come from the same sentence. These records may be related to each other so treating every nominal as an entirely independent observation might underestimate uncertainty. I therefore carried out a sentence-level cluster bootstrap again using 5000 repetitions.
Instead of sampling individual nominal records independently this procedure samples sentences and keeps the records belonging to each selected sentence together. When a sentence contains records from both test groups they are sampled together. I fund that 169 sentences were shared between the held-out and seen groups. There were 101 sentences containing only held-out records and 924 containing only seen records.
The Layer 8 gap confidence interval still includes zero. Layer 7's interval does not include zero.
This is an important result to report. Layer 8 has the highest held-out accuracy and the smallest observed accuracy gap, but we cannot confidently say that its seen and held-out accuracies are different based on this bootstrap interval.
The bootstrap analysis is conditional on the trained probes and their predictions. It does not include the uncertainly that would arise from training the probes again with different training samples.I saved this  results in sentence_cluster_ bootstrap_results.csv file.

After completing the bootstrap analysis I moved on to understanding the incorrect predictions.
I selected layer 8 because it had the highest held-out accuracy. Out of 292 held-out records, it predicted 246 correctly and made 46 incorrect predictions. All 292 gold labels were obl. The main errors were obl being predicted as nmod or obj. together these 2 labels account for 38 of the 46 incorrect predictions.
I wanted to understand whether these mistakes were connected to particular linguistic contexts rather than just looking at the accuracy score.


## Inspecting the incorrect examples:
I extracted the sentences, nominal forms, postpositions, gold labels and predicted labels for all 46 incorrect examples. These examples show that the same postposition पर occurs in different contexts. Some expressions are related to topics or subjects, some to activities and others to location or time. I noticed that the probe often confused obl with nmod and obj. However I should not assume that these predictions are linguistically unreasonable without examining the actual dependency structures.


## Further error analysis: Head dependency relations:
I compared the head dependency relations of the 246 correctly predicted examples and the 46 incorrectly predicted examples in the held-out (पर, obl) test group.
The most frequent head relation was root, with 133 examples of these, 21 were incorrectly predicted, giving an error rate of 15.8%. The conj relation had the highest observed error rate (33.3%, 6 out of 18 examples), followed by acl:relcl(27.3%, 3 out of 11) and obj (22.2%, 8 out of 36).
Although these differences are intresting some relations have relatively few examples. Therefore the error rates should be treated as descriptive observations rather than reliable evidence that a particular head relation makes prediction more difficult. This completes the main error analysis for the first held-out combination,(पर, obl). The next step is to select and evaluate additional held-out postposition-dependency combinations. This is necessary to determine whether the observed generalisation pattern also appears with other combinations.
