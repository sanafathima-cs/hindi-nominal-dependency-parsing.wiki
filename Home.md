Title: Beyond Seen Associations: Compositional Generalisation in Hindi Nominal Dependency Probing

01: Motivation and Objective

The objective of this initial stage was to identify a research direction within probing of pretrained language models, with a particular interest in understanding the linguistic information encoded in their contextual representations.

Motivation
My interest in this project developed from a broader question about what pretrained transformer models actually learn about language. Although these models often achieve strong performance on downstream NLP tasks, their performance alone does not necessarily reveal whether they have learned general linguistic patterns or mainly rely on frequently occurring associations in their training data.
I became particularly interested in probing methods because they provide a way to investigate the linguistic information contained in pretrained model representations without necessarily fine-tuning the underlying language model.
While exploring this area, I became interested in compositional generalisation: the ability to generalise to combinations of linguistic elements that have not been encountered together during supervised training.
This raised an important question for me: if a probing classifier learns to predict syntactic dependency relations, does it learn information that generalises across different linguistic combinations, or does it rely heavily on familiar associations between particular linguistic markers and dependency relations?
I decided to investigate this question in Hindi, focusing on nominal dependency relations and their associated postpositions.

