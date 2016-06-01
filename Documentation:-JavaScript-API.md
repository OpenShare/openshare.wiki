## JavaScript API Reference

OpenShare JavaScript API reference.

### `new OpenShare.share(options, element)`

#### Share Options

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