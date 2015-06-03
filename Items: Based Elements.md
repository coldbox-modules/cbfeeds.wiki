

\* Each item only requires either a description or a title element.
\# Enclosures require all three enclosure elements, but enclosures themselves are not required in a feed item

| Element | Type | Required | Description | More |
| --- | --- | --- | --- | --- |
| description | string | required* | The item synopsis or the full item content | [link](http://www.rssboard.org/rss-profile#element-channel-item-description) |
| title | string | required* | The name of the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-title) |
| author | string |  | The e-mail address for the author of the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-author) |
| category_admin | list |  | A list containing the taxonomy of each individual categorization listed with category_tag | [link](http://www.rssboard.org/rss-profile#element-channel-item-category) |
| category_tag | list |  | A list of categorizations tagged for the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-category) |
| comments | string |  | URL to the reader comments page for the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-comments) |
| enclosure_length | list | required# | A list containing file attachment sizes, in bytes | [link](http://www.rssboard.org/rss-profile#element-channel-enclosure) |
| enclosure_type | list | required# | A list containing file attachment MIME types | [link](http://www.rssboard.org/rss-profile#element-channel-enclosure) |
| enclosure_url | list | required# | A list containing URLs pointing to file attachments | [link](http://www.rssboard.org/rss-profile#element-channel-item-enclosure) |
| link | string |  | URL to the HTML edition of the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-link) |
| guid_string | string |  | String that uniquely identifies the item | [link](http://www.rssboard.org/rss-profile#element-channel-item-guid) |
| guid_permalink | string |  | State whether the unique identifier guid_string is a permanent URL, either *'true','false'* | [link](http://www.rssboard.org/rss-profile#element-channel-item-guid) |
| pubDate | string |  | item published time date | [link](http://www.rssboard.org/rss-profile#element-channel-item-pubdate) |
| source_title | string |  | Title of the RSS feed where the item has been sourced or reproduced from | [link](http://www.rssboard.org/rss-profile#element-channel-item-source) |
| source_url | string |  | URL to a RSS feed where the item has been sourced or reproduced from | [link](http://www.rssboard.org/rss-profile#element-channel-item-source) |