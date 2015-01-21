## Basic job publishing workflow and integration points

1. User writes job posting
2. User publishes job posting **(integration - "Add Video" button)**
3. Job post gets published on job site and multiposted on job boards **(integration - Embedded video)**
4. User can see vicancy video thumbnails in the list of his job posts **(integration - Thumbnails)** 

#### Integration point 1 - "Add Video" button

When user is presented with a job publish screen, he should be able to order vicancy video for the published job post. There should be additional "Add Video" button. Clicking on it user sends request to create video job ad. The system will display a window telling if the operation was successful.

#### Integration point 2 - Embedded video

When the job gets published to job site, video should be shown on the job page once it's available. 

#### Integration point 3 - Thumbnails

When user lists his job posts, he needs to see vicancy video thumbnails associated with specific job post. 

## Integration code

#### "Add Video" button

Add the "add video" handling code to the link or a button:
```html
<a href='#' onclick='vicancy.order_video({...params...});return false;'>Add Video</a>
```

**Params:**
* _apiToken_ - Your api token (can be found on your reseller's page)
* _clientId_ - The unique identifier that a client has in your database. This could be a number, or a slug. This identifier should not change.
* _clientName_ - Client's name
* _clientEmail_ - The email that is used to reach the client. Used to notify the client that the video is ready, answer support requests, etc.
* _clientLanguage_ - (optional) Client's language. Can be either 'en' or 'nl'. Other values default to 'en'
* _clientLogo_ - (optional) Link to client's logo
* _jobId_ - The unique identifier that a job post has in your database. 
* _jobUrl_ - The url of the job post, where user would be redirected after the video
* _jobTitle_ - (optional) The job post title (or the vacancy's position)
* _jobBody_ - (optional) The contents of the job post

**Example:**
```html
<a href='#' onclick='vicancy.order_video({ apiToken: "dhjj46d12hbczhtSna", clientId: "100313", clientName: "Rabobank", clientEmail: "rabobank@example.com", clientLanguage: "nl", clientLogo: "http://www.rabobank.com/logo.jpg", jobId: "100076271", jobUrl: "", jobTitle: "Senior Manager", jobBody: "Senior Manager wanted!\nLooking for senior manager" }); return false;'>Add Video</a>
``` 

Add the following `<script>` tag before the closing `</body>` tag:
```html
<script async src="//vicancy.herokuapp.com/assets/widget-api.js" type="text/javascript"></script>
```

#### Embed code

Add the following code in the place of where you want your video to be inserted:
```html
<div data-vicancy-mode="embed_video" data-vicancy-api-token="xxx" data-vicancy-client-id="xxx" data-vicancy-job-id="xxx"></div>
```

**Params:**
* _data-vicancy-mode_ - should be "embed_video"
* _data-vicancy-api-token_ - your api token (can be found on your reseller's page)
* _data-vicancy-client-id_ - your internal client id (it shouldn't change for that particular client)
* _data-vicancy-job-id_ - your internal job id for this client

Add the following `<script>` tag before the closing `</body>` tag:
```html
<script async src="//vicancy.herokuapp.com/assets/widget-api.js" type="text/javascript"></script>
```

 



 