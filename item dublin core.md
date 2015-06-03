To implement any of the 15 Dublin Core Metadata Element Set elements in an item, you use a dcmiterm_[term] input. The example below uses 2 of the 15 available DC elements. 

```javascript
<cfset QuerySetCell(feed.items, "dcmiterm_rights", "Public Domain", 1) />
<cfset QuerySetCell(feed.items, "dcmiterm_publisher", "The Company", 1) />
```