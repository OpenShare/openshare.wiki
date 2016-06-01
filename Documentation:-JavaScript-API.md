## JavaScript API Reference

OpenShare JavaScript API reference.

### `new OpenShare.share(options, element)`

#### Share Options

You can use the last word from all the data attributes in the [data attributes API](https://github.com/dsurgeons/OpenShare/wiki/Documentation:-Data-Attributes) as Share options in the JS API.

`type`: Name of the service. e.g. 'Twitter', 'Facebook', 'Github', etc..

`url`: URL being shared.

`bindClick`: Boolean. Set true to allow Share Node to share when clicked.

`appendTo`: Element to append the Share Node to.

`innerHTML`: Sets a string as innerHtml to the Share Node.

`element`: Element to create the Share Node as.

`classes`: An array of classes to be added to the Share Node.

`text`:  (Twitter) String to tweet.

`via`: (Twitter) via @{twitter user}

`hashtags`: (Twitter) List of hashtags to tweet.

`related`: (Twitter) Sets related items to url.

`tweetId`: (Twitter) Tweet to retweet.

`screenName`: (Twitter) User to follow.

`userId`: (Twitter) User to follow.

`link`: (Facebook, Pinterest) Link to share.

`picture`: (Facebook) Photo to share.

`caption`: (Facebook) Caption for picture.

`description`: (Facebook, Pinterest) Description of picture.

`video`: (Youtube) Video ID to share.

`user`: (Youtube) User to subscribe to.

`media`: (Pinterest) Photo to share.

`to`: (Email) Email address to send to.

`subject`: (Email) Subject of the email.

`body`: (Email, Github) Body of the email or Github issue.

`username`: (Flickr, Codepen, Instagram, Snapchat) Set the username to follow or share.

`type`: (Google Maps) 'display', 'search', or 'directions'.

`search`: (Google Maps) Sets a search query in Google Maps.

`center`: (Google Maps) comma separated string of latitude,longitude.

`views`: (Google Maps) 'satellite', 'traffic', or 'transit'.

`zoom`: (Google Maps) An integer that specifies the zoom level of the map.

`saddr`: (Google Maps) This can be a latitude,longitude or a query formatted address.

`dadd`: (Google Maps) Sets the end point for directions searches. Has the same format and behavior as saddr.

`directions-mode`: (Google Maps) Method of transportation. Can be set to: driving, transit, bicycling or walking.

`repo`: (Github) Sets a repo to share or post a Github issue in.

`issue`: (Github) Sets the issue title for a Github issue.

`shot`: (Dribbble) Sets the Dribbble shot to share.

`view`: (Codepen) Sets the view to open Codepen in.

`pen`: (Codepen) Sets the pen to open.


### `new OpenShare.count(options, element)`

#### Count Options

`type`: The service to get a count from.

`url`: URL to get a count from.

`element`: Element to create a count node of. (Default: `<span>`)

`classes`: Array of classes to give the count node.

`appendTo`: Element to append the count node to.

