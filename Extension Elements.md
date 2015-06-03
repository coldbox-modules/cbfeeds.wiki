These are metadata (channel) elements that have been included by the use of RSS extensions. You are welcome to use any or all of these elements in your feeds. They will not conflict with any of the RSS base elements and ColdBox will handle all the code requirements behind the scenes.

| Element | sub-Element | Type | Required | Description | More |
| --- | --- | --- | --- | --- | --- |
| atomselfLink |  | string |  | URL pointing to the feed | [link](http://www.rssboard.org/rss-profile#namespace-elements-atom-link) |
| commonslicense |  | list |  | List of URLs pointing to the Creative Commons licenses in use by the feed | [link](http://creativecommons.org/about/licenses) |
| dcmiterm |  | struct |  | Dublin Core Metadata Element Set is a collection of 15 broad and generic elements used for resource description | [link](http://dublincore.org/documents/dces) |
|  | [term] | string |  | Multiple [term]s are allowed but they must be named one of the following; contributor, coverage, creator, date, description, format, identifier, language, publisher, relation, rights, source, subject, title, type. Please read the element set documentation for more detailed information on the purpose of these terms |  |
| itunes |  | struct |  | Apple iTunes extension used for media files and podcasts | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html) |
|  | block | string |  | If set as 'yes' this element prevents the podcast appearing in the iTunes podcast directory | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#block) |
| category |  | string |  | Apple iTunes specific categories for the podcast | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#category) |
|  | explicit | string |  | Indicate whether or not the podcast contains explicit material, must be either 'clean','yes','no' | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#explicit) |
| image |  | string |  | Indicate whether or not the podcast contains explicit material, must be either 'clean','yes','no' | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#explicit) |
| keywords |  | list |  | A comma separated list of up to 12 keywords used in podcast searches | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#keywords) |
|  | new_feed_url | string |  | URL pointing to the podcast. Only use this element when you need to tell the Apple iTunes Podcast directory to update your URL | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#newfeed) |
|  | owner | struct |  | Owner or author of the podcast | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#owner) |
|  | email | string |  | Owner's email-address |  |
|  | name | string |  | Owner's name |  |
|  | subtitle | string |  | A short description of the podcast which displays best if it is only a few words long | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#subtitle) |
|  | summary | string |  | Description of the podcast which can be up to 4000 characters long | [link](http://www.apple.com/itunes/whatson/podcasts/specs.html#summary) |
| opensearch |  | struct |  | OpenSearch is the collection of simple elements for the purpose of sharing search results | [link](http://www.opensearch.org/) |
|  | autodiscovery | string |  | URL to an OpenSearch description document | [link](http://www.opensearch.org/Specifications/OpenSearch/1.1#Autodiscovery) |
|  | itemsperpage | numeric |  | Number of search results returned per page | [link](http://www.opensearch.org/Specifications/OpenSearch/1.1#The_.22itemsPerPage.22_element) |
|  | startindex | numeric |  | Index of the first search result in the current set of search results | [link](http://www.opensearch.org/Specifications/OpenSearch/1.1#The_.22startIndex.22_element) |
|  | totalresults | numeric |  | Number of search results available for the current search | [link](http://www.opensearch.org/Specifications/OpenSearch/1.1#The_.22totalResults.22_element) |
| opensearchQuery |  | array |  | OpenSearch Query element can be used to define a specific search request that can be performed by a search client | [link](http://www.opensearch.org/Specifications/OpenSearch/1.1#The_.22Query.22_element_2) |
|  | role | string | required | Query interpretation, must be either 'request','example','related','correction','subset','superset' |  |
|  | title | string |  | Description of the request |  |
|  | totalResults | numeric |  | Expected number of results to be found if the search request were made |  |
|  | searchTerms | list |  | Search keywords |  |
|  | count | numeric |  | Number of search results per page desired by the search client |  |
|  | startIndex | numeric |  | Index of the first search result desired by the search client |  |
|  | startPage | numeric |  | Page number of the set of search results desired by the search client |  |
|  | language | string |  | Search engine supports search results in the specified language |  |
|  | inputEncoding | string |  | Search requests encoded with the specified character encoding |  |
|  | outputEncoding | string |  | Search responses encoded with the specified character encoding |  |