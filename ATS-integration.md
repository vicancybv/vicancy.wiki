## Basic job publishing workflow and integration points

1. User writes job posting
2. User publishes job posting **(integration point 1)**
3. Job post gets published on job site and multiposted on job boards **(integration point 2)**

### Integration point 1 - "Add Video" button

When user is presented with a job publish screen, there would be additional "Add Video" button. Clicking on it user sends request to create video job ad. The system will display a window telling if the operation was successful and the amount of credits left.

### Integration point 2 - embedded video

When the job gets published to job site, we need to show the video on the job page once it's available. 

## Integration code

### "Add Video" button

### Embed code

Add the following code in the place of where you want your video to be:
```
<div data-vicancy-mode="embed_video" data-vicancy-api-token="xxx" data-vicancy-client-id="xxx" data-vicancy-job-id="xxx"></div>
```

 



 