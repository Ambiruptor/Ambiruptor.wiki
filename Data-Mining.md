## Wiki miner

### XML dump files
The Wiki miner (wiki_miner.py) works using a wikipedia dump file

**Example** : http://dumps.wikimedia.org/enwiki/20151201/

The xml file **enwiki-YYYYMMDD-pages-meta-current.xml.bz2** uses the following syntax:
```xml
<mediawiki>
  <page>
    <title>[TITLE]</title>
    <ns>[NAMESPACE]</ns>
    ...
    <revision>
      <text>
        [ARTICLE]
      </text>
    <revision>
  </page>
  ...
<mediawiki>
```
We use the **title** of a page as his identifier (see https://en.wikipedia.org/wiki/Wikipedia:Article_titles)
The **namespace** is the type of the page (see https://en.wikipedia.org/wiki/Wikipedia:Namespace)

### SQLite

A dump from wikipedia takes a huge amount of memory (120GB for the .xml file). So we need an efficient datastructure which will be stored on the hard drive. We choosed SQLite as it's quite easy to use with Python (see https://docs.python.org/3/library/sqlite3.html)

Here is the architecture of our database.
```sql
CREATE TABLE articles (id TEXT, text TEXT, namespace INTEGER)
CREATE TABLE links (id_from TEXT, id_to TEXT)
CREATE INDEX index_articles ON articles(id)
CREATE INDEX index_links_from ON links(id_from)
CREATE INDEX index_links_to ON links(id_to)
```
The indexes are created after having inserted the values (more efficient). The following configuration is used:
```sql
PRAGMA main.synchronous  = OFF
PRAGMA main.locking_mode = EXCLUSIVE
PRAGMA main.journal_mode = OFF
PRAGMA main.auto_vacuum  = NONE
PRAGMA main.page_size    = 65536
```

### How to use the python API ?
To get the corpus for the ambiguous word "Bar", you have to provide the path to the wikidump file and the path where the database (is / will be) stored.
```python
from ambiruptor.library.miners.wiki_miners import DataMining
data = DataMining()
data.set_wikidump_filename("data/wikidump.xml")
data.set_database_filename("data/wikidump.db")
data.build()
corpus = data.get_corpus("Bar")
```
You can also try to look at the database (in a command line):
```bash
sqlite3 data/wikidump.db
```
Then try one of the following queries:
```sql
SELECT COUNT(*) FROM articles;                               # Number of articles
SELECT COUNT(*) FROM links;                                  # Number of links
SELECT id_to FROM links WHERE id_from="Bar"                  # Links from the "Bar" wikipage
SELECT id_from FROM links WHERE id_to="Bar_(establishment)"  # Links to the "Bar_(establishment)" wikipage
SELECT text FROM articles WHERE id="Drink";                  # Text of the "Drink" wikipage
EXPLAIN QUERY PLAN SELECT text FROM articles WHERE id=?;     # Check that requests are processed efficiently
```