# Zulia 
## Distributed Lucene with deep object searching

Zulia is a real-time distributed search and storage system. Zulia is designed to scale both vertically and horizontally across servers. 

## Zulia is:
* Realtime
* Distributed
* Pure Java with [[rich Java client|Java-Client]]
* Open Source
* Based on Lucene 10.5.1

## Zulia supports:
* [[Searching multiple indexes (including wildcard patterns) with a single query|Java-Client#search-multiple-indexes]]
* [[Storing associated files with the documents (images, pdfs, ...)|Java-Client#storing-associated-documents]]
* [[Sorting|Java-Client#sorting]]
* [[Facet Counts|Java-Client#count-facets]]
* [[Statistics|Java-Client#numeric-stat]] and [[Facet Statistics|Java-Client#stat-facet]]
* [[Vector and Hybrid Search (BM25 + vector)|Java-Client#vector-queries]]
* [[Vector Quantization (INT8, INT4, BBQ) with full-precision rescoring|Java-Client#vector-quantization]]
* [[More-Like-This Queries (lexical, vector, and hybrid)|Java-Client#more-like-this-queries]]
* [[Geo Point Search|Java-Client#geo-point-fields]]
* [[Multi-index Aliases with a designated Write Index|Java-Client#index-aliases]]
* [[Transient Indexes with lazy loading and eviction|Java-Client#transient-indexes]]
* [[Lucene Segment Replication across nodes|Install#replication]]
* [[Rich Query Syntax|Query Syntax]]
* [[Usage signals and search analytics with the Signals Library (beta)|Signals-Library]]

## Learn more
* [[Install|Install]]
* [[Sharding and Replication|Sharding]]
* [[Command Line Client|Command Line Client]]
* [[Java Client|Java Client]]
* [[Rest Service|Rest Service]]
* [[Query Syntax|Query Syntax]]
* [[Testing|Testing]]
* [[Data Library|Data-Library]]
* [[Signals Library (beta)|Signals-Library]]


## Requirements
* Java 25
* MongoDB (for cluster mode)

## Latest Release
* Version 5.5.1 - [Download](https://github.com/zuliaio/zuliasearch/releases)
