## General structure

To extract features you need two types of classes (implemented in ```ambiruptor/library/preprocessors/feature_extractors```)
* One interface (```python AmbiguousExtractor``` or ```python CorpusExtractor```)
* Several features (subclasses of ```python ambiruptor.base.core.FeatureExtractor```)

#### ```python AmbiguousExtractor```

## Different features implemented

#### Close words
Feature extractor that outputs the vector of the count for each word that is typically around the given word. At first use, builds the list of typical 'close words', and writes it in corpus/close_words/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical words, take k/s words from each backlink, where s is the number of backlinks (?).

#### Collocation
Feature extractor that outputs the vector of the count for each collocation that is typically around the given word. At first use, builds the list of typical collocations, and writes it in corpus/collocation/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical collocations, take k/s words from each backlink, where s is the number of backlinks (?).