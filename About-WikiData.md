# What is Wikidata?

Wikidata is a free, open knowledge base that everyone can use and edit.
Wikidata Query Service is a service of Wikidata for examining the results of queries.

```SQL
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
|     Item      |    Cat Name   |
| ------------- | ------------- |
|               |               |
|               |               |

In https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples, there are lots of sample queries, projects and showcases.

There are also other tools of Wikidata which are Wikidata Image Positions tjhat is a tool that shows relative position within image qualifiers on depicts statements on Wikidata items, and also allows users to add new qualifiers for depicts statements that don’t have them yet, Wikidata Browse which browses through items and shows photos, facts, and translations of the items in several languages.
