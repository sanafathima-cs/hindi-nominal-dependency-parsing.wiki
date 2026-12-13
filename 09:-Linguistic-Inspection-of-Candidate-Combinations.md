In this stage I examine the linguistic plausibility of the 22 provisional postposition–dependency-relation combinations selected for the compositional generalisation experiment.
I inspected five examples for each candidate combination using the Hindi-HDTB training dataset. For each example, I examined the nominal, its associated postposition, its dependency relation, and the surrounding sentence context. This qualitative inspection helped me understand how different postpositions occur with different nominal dependency relations and whether the selected combinations represent linguistically meaningful constructions.

The inspection revealed several recurring linguistic patterns. For example, `ने` frequently appeared with `nsubj` in ergative subject constructions, while `को` occurred with `obj` in object-marking constructions. Similarly, `पर` and `में` frequently appeared in spatial or locative constructions with `obl`.
However, some postpositions occurred in different syntactic and semantic contexts. For example, `से` appeared in spatial, temporal, manner-related, and other constructions across different dependency relations.

An important observation was that Hindi frequently uses complex or multiword postpositional expressions, such as `के बीच`, `के साथ`, `की तरह`, and `को छोड़कर`. In these constructions, individual ADP tokens may form part of a larger postpositional expression.

Since the current extraction procedure identifies individual ADP tokens based on their dependency relation (`case`) and syntactic head, this raised a question about whether individual ADP forms always represent the complete postpositional construction.

This inspection helped identify potential linguistic and annotation-related issues that may affect the definition of postposition–dependency-relation combinations.

Although several candidates showed relatively consistent linguistic patterns, others contained multiple construction types or components of complex postpositions. Therefore, the initial qualitative inspection was not sufficient to finalise all candidates.

Before proceeding with the probing experiments, the dependency annotations of selected examples need to be examined in greater detail to understand how complex postpositional expressions are represented in the treebank.

To investigate this issue further, I examined the original CoNLL-U annotations of selected examples containing complex postpositional expression. The inspection showed that multiple ADP tokens can be attached directly to the same nominal with the dependency relation case. For example, in expressions such as के बीच, की तरह, and की वजह से, multiple ADP tokens are associated with the same nominal. This confirmed that the current extraction procedure identifies individual ADP tokens even when they form part of a larger postpositional expression. Therefore, the definition of the experiment unit requires further consideration before finalising the candidate combinations.