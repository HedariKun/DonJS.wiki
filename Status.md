# Properties

| Property | Type | Nullable 
| -------- | ---- | -------- 
| id | string | false
| uri | string | false
| url | string | true
| account | [Account](/account) | false
| inReplyTo | string | true
| inReplyToAccount | string | true
| reblog | Status | true
| content | string | false
| createdAt | string | false
| emojis | [[Emojis](/emoji)] | false
| repliesCount | number | false
| reblogsCount | number | false
| favouritesCount | number | false
| reblogged | boolean | true
| favourited | boolean | true
| muted | boolean | true
| sensetive | boolean | true
| visibility | string([enum](#visibilityTypes)) | false
| mediaAttachments | [[Attachment](/attachment)] | false
| mentions | [[Mention](/mention)] | false
| tags | [[Tag](/tag)] | false
| card | [Card](/card) | true
| application | [Application](/application) | false
| language | string | true
| pinned | boolean | true  

# visibilityTypes
* public
* unlisted
* private
* direct 

# Methods
* ## reply

| Parameters | Default | Type | Description
| ---------- | ------- | ---- | -----------
| status |  | string | a string that represent the status content
| sensetive | string | false | to set the status to sensetive
| spoiler | string | false | to set the status to spoiler

* ## delete
* ## reblogStatus
* ## unreblogStatus
* ## favouriteStatus
* ## unfavouriteStatus
* ## pinStatus
* ## unpinStatus
* ## muteAccount 
* ## unmuteAccount
* ## report

| Parameters | Default | Type | Description
| ---------- | ------- | ---- | -----------
| comment | | string | a string that represent the content of the report

* ## getContext
* ## getCard
