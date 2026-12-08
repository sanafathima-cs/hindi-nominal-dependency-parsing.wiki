The objective of this stage was to explore the Universal Dependencies Hindi-HDTB treebank and understand how its syntactic annotations could be used for Hindi nominal dependency probing.

I explored the Hindi-HDTB dataset, which is available in CoNLL-U format and contains separate training, development and test files.

I examined the CoNLL-U structure, focusing particularly on the following fields:

FORM: Surface form of the token.

UPOS: Universal part-of-speech tag.

FEATS: Morphological features.

HEAD: Syntactic head of the token.

DEPREL: Dependency relation between the token and its head.

These annotations are important for identifying nominal tokens, their associated postpositions and their syntactic dependency relations.

Initial Observations

I inspected sample sentences and their dependency annotations to understand how Hindi nominal constructions are represented.

One important observation was that postpositions are represented as separate tokens and are generally connected to their associated nominal through the case dependency relation.

I also observed that a single nominal can have multiple associated postpositions. Therefore, the extraction procedure needs to account for multiple postpositions rather than assuming that each nominal has only one.

