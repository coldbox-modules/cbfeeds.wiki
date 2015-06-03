To implement any of the 15 Dublin Core Metadata Element Set elements, you create a dcmiterm structure. The example below uses 2 of the 15 available DC elements.

```javaascript
<cfset rc.feed["dcmiterm"] = structNew(); />
<cfset rc.feed["dcmiterm"].creator = "Joe Blogs" />
<cfset rc.feed["dcmiterm"].publisher = "The Company" />
```

