According to https://coderwall.com/p/pkyhwq:

```

While running the Mahout Wikipedia examples, I found I had to call the example applications by full path:

$MAHOUT_HOME/bin/mahout org.apache.mahout.text.wikipedia.WikipediaXmlSplitter -d $MAHOUT_HOME/examples/temp/enwiki-latest-pages-articles.xml -o wikipedia/chunks -c 64

rather than just WikipediaXmlSplitter. Also be aware of case - the docs currently list wikipediaXMLSplitter.

```