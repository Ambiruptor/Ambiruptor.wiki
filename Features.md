## General structure

To extract features you need two types of classes (implemented in ```ambiruptor/library/preprocessors/feature_extractors```)
* One interface (```AmbiguousExtractor``` or ```CorpusExtractor```)
* Several features (subclasses of ```ambiruptor.base.core.FeatureExtractor```)

You first need two build one instance of each feature you want to use:
```python
import ambiruptor.library.preprocessors.feature_extractors as fe
feature1 = fe.FeatureExtractor1()
feature2 = fe.FeatureExtractor2()
```
Then just add those features to the interface.

#### ```CorpusExtraction```
```python
corpus_extractor = fe.CorpusExtraction()
corpus_extractor.add_feature(feature1)
corpus_extractor.add_feature(feature2)
```
In order to extract features in the corpus, you just have to run:
```python
train_data = corpus_extractor.extract_features(corpus)
```
Where ```corpus``` is the object returned by a data miner.
```python
# For example with the sentence "This bass used to play bass."
corpus = ["This ", ("bass", "Bass_(fish)"), " used to play ", ("bass", "Bass_(instrument)"), "."]
```

#### ```AmbiguousExtraction```

## Different features implemented

#### Close words
Feature extractor that outputs the vector of the count for each word that is typically around the given word. At first use, builds the list of typical 'close words', and writes it in corpus/close_words/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical words, take k/s words from each backlink, where s is the number of backlinks (?).

#### Collocation
Feature extractor that outputs the vector of the count for each collocation that is typically around the given word. At first use, builds the list of typical collocations, and writes it in corpus/collocation/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical collocations, take k/s words from each backlink, where s is the number of backlinks (?).