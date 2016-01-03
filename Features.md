## General structure

To extract features you need two types of classes (implemented in ```ambiruptor/library/preprocessors/feature_extractors```)
* One interface (```AmbiguousExtractor``` or ```CorpusExtractor```)
* Several features (subclasses of ```ambiruptor.base.core.FeatureExtractor```)

You first need two build one instance of each feature you want to use:
```python
import ambiruptor.library.preprocessors.feature_extractors as feature_extractors
import ambiruptor.library.preprocessors.data_structures as data_structures
feature1 = feature_extractors.FeatureExtractor1()
feature2 = feature_extractors.FeatureExtractor2()
```
Then just add those features to the interface.

#### CorpusExtraction
```python
corpus_extractor = feature_extractors.CorpusExtraction()
corpus_extractor.add_feature(feature1)
corpus_extractor.add_feature(feature2)
```
In order to extract features in the corpus, you just have to run:
```python
# corpus is the object returned by the data miner
# for example with the sentence "This bass used to play bass."
corpus = ["This ", ("bass", "Bass_(fish)"), " used to play ", ("bass", "Bass_(instrument)"), "."]
train_data = corpus_extractor.extract_features(corpus)
```
The object ```train_data``` is an instance of the class ```data_structures.TrainData```.

#### AmbiguousExtraction
```python
ambiguous_extractor = feature_extractors.AmbiguousExtraction()
ambiguous_extractor.add_feature(feature1)
ambiguous_extractor.add_feature(feature2)
```
In order to extract features from an ambiguous text, you just have to run:
```python
# text is a plain text string
text = "This bass used to play bass."
ambiguous_data = ambiguous_extractor.extract_features(text, "bass")
```
The object ```ambiguous_data``` is an instance of the class ```data_structures.AmbiguousData```.

## Different features implemented

#### Close words
Feature extractor that outputs the vector of the count for each word that is typically around the given word. At first use, builds the list of typical 'close words', and writes it in corpus/close_words/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical words, take k/s words from each backlink, where s is the number of backlinks (?).

#### Collocation
Feature extractor that outputs the vector of the count for each collocation that is typically around the given word. At first use, builds the list of typical collocations, and writes it in corpus/collocation/. TODO : make it so that the list is build according to the right corpus (-> backlinks). TODO : instead of taking the k most typical collocations, take k/s words from each backlink, where s is the number of backlinks (?).