The item category element has two inputs; category_tag to supply tag information and category_domain to supply domain. If you wanted to supply multiple categories, then you would supply the data with a comma separated, list in the category_tag. The same is done for category_domain but seeing that is an option element, individual list items can be ignored by using a - (hyphen). In the example below we have three tags and one domain. The single domain value is linked to the *Business/Food_and_Related_Products/Produce/Fruits/* category tag thanks to the use of hyphens.

```javascript
<cfset QuerySetCell(feed.items, "category_tag", "fruit,Business/Food_and_Related_Products/Produce/Fruits/,produce", 1) />
<cfset QuerySetCell(feed.items, "category_domain", "-,dmoz,-", 1) />
```

