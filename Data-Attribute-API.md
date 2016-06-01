
## Data Attributes API Reference

Here is the complete OpenShare Data Attributes API reference. Each OpenShare instance can be initialized with `data-open-share="{platform}"`.

### Facebook ####

Initialize an OpenShare Facebook instance with `data-open-share="facebook"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-link           | Required
| data-open-share-picture        | 
| data-open-share-caption        | 
| data-open-share-description    |
| data-open-share-dynamic        | Fetch new attribute values on every share			

### Twitter ####

Initialize an OpenShare Twitter instance with `data-open-share="twitter"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-text           | 
| data-open-share-via            | Username without @
| data-open-share-hashtags       | Comma separated
| data-open-share-dynamic        | Fetch new attribute values on every share


### Google ####

Initialize an OpenShare Google instance with `data-open-share="google"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-dynamic        | Fetch new attribute values on every share

### Google Maps ####

Initialize an OpenShare Google Maps instance with `data-open-share="google-maps"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-type           | 'display' or 'search' or 'directions'
| data-open-share-center         | comma separated string of latitude,longitude.
| data-open-share-views          | 'satellite', 'traffic', or 'transit'
| data-open-share-zoom           | An integer that specifies the zoom level of the map.
| data-open-share-search         | A Google Maps search query.
| data-open-share-saddr          | This can be a latitude,longitude or a query formatted address.
| data-open-share-dadd           | Sets the end point for directions searches. Has the same format and behavior as saddr.
| data-open-share-directions-mode| Method of transportation. Can be set to: driving, transit, bicycling or walking.

### Pinterest ####

Initialize an OpenShare Pinterest instance with `data-open-share="pinterest"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-media          | Required. URL of image to pin
| data-open-share-url            | URL to share with image
| data-open-share-description    |		
| data-open-share-dynamic        | Fetch new attribute values on every share	

### LinkedIn ####

Initialize an OpenShare LinkedIn instance with `data-open-share="linkedIn"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-title          | 
| data-open-share-dynamic        | Fetch new attribute values on every share

### Buffer ####

Initialize an OpenShare Buffer instance with `data-open-share="buffer"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-text           |
| data-open-share-dynamic        | Fetch new attribute values on every share	


### Tumblr ####

Initialize an OpenShare Tubmlr instance with `data-open-share="tumblr"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-title          |
| data-open-share-caption        |
| data-open-share-dynamic        | Fetch new attribute values on every share

### Reddit ####

Initialize an OpenShare Reddit instance with `data-open-share="reddit"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-title          |
| data-open-share-dynamic        | Fetch new attribute values on every share

### Email ####

Initialize an OpenShare Email instance with `data-open-share="email"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-to             | Required. Email address
| data-open-share-subject        | 
| data-open-share-body           |
| data-open-share-dynamic        | Fetch new attribute values on every share

### Flickr ###

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-username       | Required. Username
| data-open-share-dynamic        | Fetch new attribute values on every share

### whatsapp ###

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-text           | Required. Text message.
| data-open-share-dynamic        | Fetch new attribute values on every share

### Github ###

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Full Github repo url
| data-open-share-repo           | user/repo  (for use instead of full Github repo url)
| data-open-share-issue          | Issue title
| data-open-share-body           | Issue body
| data-open-share-dynamic        | Fetch new attribute values on every share

### Dribbble ###

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Full Dribbble shot url
| data-open-share-shot           | shot  (for use instead of full Dribbble url)
| data-open-share-dynamic        | Fetch new attribute values on every share

### Codepen ###

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Full Codepen url
| data-open-share-username       | (for use instead of full codepen url)
| data-open-share-view           | (for use instead of full codepen url)
| data-open-share-pen            | (for use instead of full codepen url)
| data-open-share-dynamic        | Fetch new attribute values on every share