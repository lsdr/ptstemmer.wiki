### Simple

```py
stemmer = OrengoStemmer()
print stemmer.getWordStem("extremamente")
```

### Complete

```py
stemmer = OrengoStemmer() # or PorterStemmer() or SavoyStemmer()

stemmer.enableCaching(1000)
stemmer.ignore(PTStemmerUtilities.fileToSet("data/stopwords.txt"))
stemmer.ignore(PTStemmerUtilities.fileToSet("data/namedEntities.txt")) 

stem = stemmer.getWordStem("ciências") print PTStemmerUtilities.removeDiacritics(stem)
```