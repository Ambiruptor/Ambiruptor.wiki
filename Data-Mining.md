## Wiki miner

### XML dump files
The Wiki miner (wiki_miner.py) works using a wikipedia dump file

**Example** : http://dumps.wikimedia.org/enwiki/20151201/

The xml file **enwiki-YYYMMDD-pages-meta-current.xml.bz2** uses the following syntax:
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