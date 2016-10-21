The application runs as a RESTful API, with the following commands:

### GET <hostname>/switches/
Retreive public/index.html.

### GET <hostname>/resources/
List all resources.

### GET <hostname>/resources/:id
List a specific resource, specified by the id.

### PUT <hostname>/resources/
Replace entire collection (not yet implemented)

### PUT <hostname>/resources/:id
Replace a resource, specified by the id.

### POST <hostname>/resources/
Create a new resource. Specified by json object in request body.

### DELETE <hostname>/resources/:id
Delete a resource, specified by the id.