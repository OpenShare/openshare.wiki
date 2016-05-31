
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

| Attribute                      | Value
| ------------------------------ | ----------------------------
| data-open-share-type           | 'display' or 'search' or 'directions'
| data-open-share-center         | comma separated string of latitude,longitude.
| data-open-share-views          | 'satellite', 'traffic', or 'transit'
| data-open-share-zoom           | An integer that specifies the zoom level of the map.
| data-open-share-search         | A Google Maps search query.
| data-open-share-saddr          | Sets the starting point for directions searches. This can be a latitude,longitude or a query formatted address. If it is a query string that returns more than one result, the first result will be selected. If the value is left blank, then the user’s current location will be used.
| data-open-share-dadd           | Sets the end point for directions searches. Has the same format and behavior as saddr.
| data-open-share-directions-mode | Method of transportation. Can be set to: driving, transit, bicycling or walking.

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

### Digg ####

Initialize an OpenShare Digg instance with `data-open-share="digg"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-title          |
| data-open-share-dynamic        | Fetch new attribute values on every share

### StumbleUpon ####

Initialize an OpenShare Twitter instance with `data-open-share="digg"` and customize with the following.

| Attribute                      | Notes
| ------------------------------ | ----------------------------
| data-open-share-url            | Required
| data-open-share-title          |
| data-open-share-dynamic        | Fetch new attribute values on every share

### Delicious ####

Initialize an OpenShare Twitter instance with `data-open-share="digg"` and customize with the following.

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