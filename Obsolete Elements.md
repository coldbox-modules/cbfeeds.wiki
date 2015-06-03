

| Element | sub-Element | Type | Required | Description | More |
| --- | --- | --- | --- | --- | --- |
| cloud |  | struct |  | A long outdated RSS monitoring service | [link](http://www.rssboard.org/rss-profile#element-channel-cloud) |
|  | domain | string | required | URLs of RSS documents that the client seeks to monitor |  |
|  | path | string | required | Client remote procedure call path |  |
|  | port | numeric | required | Client TCP port |  |
|  | protocol | string | required | Online location of the image |  |
|  | registerProcedure | string | required | Name of the remote procedure the cloud should call |  |
| raiting |  | string |  | PICS rating for the feed | [link](http://www.rssboard.org/rss-profile#element-channel-rating) |
| skipdays |  | list |  | A list of days (represented as English values, Sunday,Monday ...) during the week which the feed is not updated | [link](http://www.rssboard.org/rss-profile#element-channel-skipdays) |
| skiphours |  | list |  | A list of hours during the day which the feed is not updated | [link](http://www.rssboard.org/rss-profile#element-channel-skiphours) |
| textInput |  | struct |  | The purpose of this element is not documented but it is meant to enable people to submit text queries using a CGI interface | [link](http://www.rssboard.org/rss-profile#element-channel-textinput) |
|  | description | string | required | The purpose of the form |  |
|  | linke | string | required | URL to the CGI script that is handling the query |  |
|  | name | strig | required | The form name |  |
|  | title | string | required | Labels the form button used to submit the query |  |
| ttl |  | numeric |  | Number of minutes to cache the data before a feed reader requests it again | [link](http://www.rssboard.org/rss-profile#element-channel-ttl) |