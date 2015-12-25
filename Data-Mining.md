### Wiki miner

The Wiki miner (wiki_miner.py) works using a wikipedia dump file

**Example** : http://dumps.wikimedia.org/enwiki/20151201/

The xml file **enwiki-YYYMMDD-pages-meta-current.xml.bz2** uses the following syntax:
```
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

