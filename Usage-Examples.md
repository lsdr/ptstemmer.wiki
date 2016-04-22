### Creating a new stemmer instance

```py
stemmer = OrengoStemmer() # or PorterStemmer() or SavoyStemmer()
```

### Simple usage

```py
print stemmer.getWordStem("extremamente")
```

### A more complex usage (ignoring stopwords and known entities) 

```py
stemmer.enableCaching(1000)
stemmer.ignore(PTStemmerUtilities.fileToSet("data/stopwords.txt"))
stemmer.ignore(PTStemmerUtilities.fileToSet("data/namedEntities.txt")) 

stem = stemmer.getWordStem("ciências") print PTStemmerUtilities.removeDiacritics(stem)
```