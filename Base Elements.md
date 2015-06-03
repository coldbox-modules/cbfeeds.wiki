These are the bread and butter elements of your feed. They are used to describe and identify your feed.

| Element | sub-Element | Type | Required | Description | More |
| --- | --- | --- | --- | --- | --- |
| description |  | string | required | Sentence or paragraph describing the feed | [link](http://www.rssboard.org/rss-profile#element-channel-description) |
| link |  | string | required | The URL to the HTML website corresponding to the feed | [link](http://www.rssboard.org/rss-profile#element-channel-link) |
| title |  | string | required | The name of the feed | [link]() |
| category |  | array |  | Words used for the classification of the feed | [link](http://www.rssboard.org/rss-profile#element-channel-category) |
|  | domain | string |  | Taxonomy of the categorization |  |
|  | tag | string | required | Feed categorization |  |
| copyright |  | string |  | Feed copyright notice | [link](http://www.rssboard.org/rss-profile#element-channel-copyright) |
| image |  | strut |  | A logo or image related to the feed which will be displayed in the feed reader | [link](http://www.rssboard.org/rss-profile#element-channel-image) |
|  | description | string |  | Brief description of the image |  |
|  | link | string | required | URL to go to if the image is clicked |  |
|  | title | string | required | The name of the image |  |
|  | url | string | required | Online location of the image |  |
|  | height | numeric |  | Image height in pixels |  |
|  | width | numeric |  | Image width in pixels |  |
| language |  | string |  | WC3 or Netscape defined language code | [link](http://www.rssboard.org/rss-profile#element-channel-language) |
| lastbuilddate |  | string |  | Date and time the feed was last compiled, usually should contain a #now()# CFML function | [link](http://www.rssboard.org/rss-profile#element-channel-lastbuilddate) |
| managingeditor |  | string |  | E-mail address of the feed editor. An e-mail address must be provided but you can include a name in brackets. *example: joeblogs@example.com (Joe Blogs)* | [link](http://www.rssboard.org/rss-profile#element-channel-managingeditor) |
| pubdate |  | string |  | Date and time the feed in its current form was published | [link](http://www.rssboard.org/rss-profile#element-channel-pubdate) |
| webmaster |  | string |  | E-mail address of the technical manager of the feed. An e-mail address must be provided but you can include a name in brackets. *example: joeblogs@example.com (Joe Blogs)* | [link](http://www.rssboard.org/rss-profile#element-channel-webmaster) |
