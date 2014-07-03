***Production Workflow***

This document outlines how Vicancy videos are produced.

# Basic workflow

Producing a video takes place in the `video production` board on Trello. Cards move from list to list over the board. ***Cards can only go to the right***. 

The proces is composed of the following steps:

### 1. Sales :: Creating a New Entry

If a new video is ordered the account manager / sales agent will create a new entry on the Trello board on the `To Do` list. This card should contain at least:

* Link to the vacancy text
* Name of the company / user 'slug' (see below, at 'description of fields')

### 2. Editors

When a project is available on `To Do` an animator can assign himself to the card (click card > assign member) and drag the card to the `Editors` list.

Then the Editor will open the Wufoo form ([available here](https://vicancy.wufoo.eu/forms/vicancy-without-character-limit/)) and fill out the form. 

Upon completion the form is submitted. The Editor is now done.

### 3. Control & Revise

Once the form is submitted a new Card will be created for the project in the `Control / Revise` list. 

This might take up to 15 minutes to happen after submission of the form. 

The card contains all info that is needed for the animator to work:

* Text fields etc. are available in the card description
* Images are attached to the card
* Extra comments from the editor are in the top of the description

A controller / account manager will check the card. He can edit the texts, update images (don't forget to delete the old ones) and consider the comments of the editor. 

Before pushing further the Controller needs to input the `user` field with the user's slug. This can be obtained from the Admin panel on [vicancy.com/admin](http://www.vicancy.com/admin/users). 

**Example slug**: r7pj6yvn

Once done the card can be dragged into `Ready for Animators`. 

If a persistant problem occurs the card can be put on `Problems`. If you tag another user (like Loet) in the comment field of the card then someone else can have a look.

### 4. Animation

Animators can grab cards from `Ready for Animators` and assign themselves to the project. 

After the project is put on `Animators` the animator can do his work. 

If the animator is done he will attach the video file (.mp4) to the Trello Card. Then the Card is dragged into `Ready for Upload`. Now the animator's job is done.

**NOTE**: It is necessary to have a 'Gold' account on Trello to do this. 12 months of free gold accounts can be obtained by *inviting* new (non-existent) users with fake email addresses. 

### 5. Uploading

Once put into `Ready for Upload` the video will automatically be uploaded to YouTube, Vimeo & Wistia. After that an entry is created in the user's videomanager. During the uploading state the card is put in `Processing`. ***You shouldn't touch cards in `Processing`.***

If successful the card will be put into `Processed`. 

Upon errors it will be put in `Errors` (more info below).

### 6. Final steps

Once the video is online there are a couple small steps that still require manual attention:

* Adding a outro-link in Vimeo.
* Mailing the client that their video is ready



# Description of fields

These fields are available in the Trello cards and are used for the automated uploads. Other fields are just entries into the videos.

**Required** fields:

* `User`: The user that the video belows to. This uploads the video to the right videomanager. (e.g. r7pj6yvn)

* `Job Title`: Title of the job 

* `Company`: Company name of the client

* `Url`: URL to link to within the video (CTA) and in descriptions. This is normally a **Bitly link**

**Optional** fields (can be left open):

* `Place`: Location of the job opening

* `Youtube`: allows for excluding uploading to YouTube. Values: `yes` or `no`. Default to `yes`

* `Language`: Language used for descriptions etc. Values: `nl` or `en`. Default to `nl`

* `Tags`: Tags to include with YouTube & Vimeo. Comma-separated. Tags can't be shorter then 3 characters.

* `Summary`: When provided this will override descriptions in Vimeo, YouTube & Wistia

* `Title`: When provided this will override video titles in Vimeo, YouTube & Wistia

# Updating

If something needs to change about an Entry but ***no new video file*** is needed proceed as follows:

1. Find the Card in the `Processed` list
2. Update the fields that need to be updated
3. Drag the card into `Ready to Update`. It will then automatically be put in `Processing`, and changes will take effect.

If a ***new video file is needed***, proceed as follows:

1. Find the Card in the `Processed` list
2. Update the fields / images / etc. that need to change
3. Put the card in `Ready for Animator` again
4. Animator updates the video, deletes the old .mp4 file, and uploads the new .mp4 file
5. Drag the card into `Ready for Update`

**NOTE**: Video files cannot automatically be updated by YouTube and Vimeo. Therefore a new Video will be uploaded to all providers if a new video file is detected. In the videomanager this will replace the old video. For more info see below (Errors: *Replacing a faulty video*).


# Errors & FAQ

If a video is not correctly processed during the automated uploading steps the video will end up in the `Error` list. This also automatically ***triggers a notification on HipChat***. 

In the description of the card an error-message will be available for troubleshooting.

Below is a quick list of other things that might go wrong or cause confusion. These are common situations + suitable solutions:

### - Replacing a faulty video  (orphaned videos problem)

**Situation:** 

A new video file needs to replace an old video file (e.g. because of a wrong image used)

**Solution:** 

See 'updating' above. A new video file will be uploaded to all providers to replace the old video. On the videomanager this new entry will override the old video.

**Comments:** 

This solution creates '*orphaned videos*' -- uploaded videos that are no longer belonging to a video entry in the videomanager. 

### - Double videos in Wistia

**Situation:** 

Sometimes Wistia uploads videos twice. First time without proper name & description, the second time as a correct entry.

**Solution:** 

No worries! The second video will be used, so clients won't really see this problem. Occasionally we'll clear up these false entries.

**Comments:** 

This problem is triggered by the Wistia gem. We can't really do much to fix it.




## Reporting new Errors / Bugs

New errors can be reported to Pieter. Please be as specific as possible, using the following format:

* Name:  -- name of the problem
* Situation: -- When did the problem occur? In what circumstances
* Actions: -- What exactly did you do, when you triggered the error?
* Expected result: -- What did you expect to happen?
* Actual result: -- What did happen? What error occured?
* Frequency: (always | sometimes | once) -- how often does the problem occur
* Comments: -- Any comments / suggestions / more info you might have