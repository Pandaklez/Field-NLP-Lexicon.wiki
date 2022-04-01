This page is about a simple way to create ontology from any linguistic data.

This task is interesting because unlike ordinary dictionaries, ontologies of different languages are much easier to compare with one another and even get fast translations. This works, because in ontlogies one has to specify semantic meanins and semantic fields ideally for every word. On a pseudo-translation step we can match wors based on the same or similar semantic meanings\fields. 

For example, on the image below we can see a scheme of an ontology for Chukchi language:

![ontology scheme for Chukchi](https://photos.app.goo.gl/JoU3CVqabaoHdH1s5) or in our paper: https://docs.google.com/document/d/1uJWOf6fw32II6Ksc7XeiJv8Z8u2kpOt3T9w3Wix_veI/edit?usp=sharing 

Here you can see that each word, in other words each lexical entry, has word sense in both Chukchi and Russian. Therefore, if some other language ontology (in our case Andi) will have word sense in Russian too, it will give us an oppotunity to translate between Chukchi and Andi without having this dictionary.

In order to match up the words and make search queries one should use GraphDB and SPARQL. You can upload your RDF documents into the GraphBD database. GraphDB is compliant with RDF specifications.

In our case we used this SPARQL query to extract matching words of Andi and Chukchi:

```
PREFIX ckt: <http://example.org/ontolex/chukchi/>
PREFIX andi: <http://example.org/ontolex/andi/>
PREFIX ontolex: <http://www.w3.org/ns/lemon/ontolex#>
PREFIX dct: <http://purl.org/dc/terms/>

SELECT DISTINCT ?word_andi ?word_chukchi
WHERE
{
  ?entry1 ontolex:sense/ontolex:reference/^ontolex:reference/^ontolex:sense ?entry2 .
  ?entry1 dct:language <http://id.loc.gov/vocabulary/iso639-3/ani> .
  ?entry2 dct:language <http://id.loc.gov/vocabulary/iso639-3/ckt> .
  
  ?entry1 ontolex:canonicalForm/ontolex:writtenRep ?word_andi .
  ?entry2 ontolex:canonicalForm/ontolex:writtenRep ?word_chukchi .
  
} LIMIT 50
```

