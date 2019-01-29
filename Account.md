# Properties

| Property | Type | Nullable 
| -------- | ---- | -------- 
| id | string | false
| username | string | false
| acct | string | false
| displayName | string | false
| locked | string | false
| createdAt | string | false
| followerCount | number | false
| followingCount | number | false
| statusesCount | number | false
| note | string | false
| url | string | false
| avatar | string | false
| avatarStatic | string | false
| header | string | false
| headerStatic | string | false
| emojis | [[Emoji](../emoji)] | true
| fields | [[Field](../field)] | true
| bot | boolean | true 

# Methods
* ## getFollowers

| Parameters | Default | Description
| ---------- | ------- | -----------
| limit | 40 | the number of accounts you want to get.

* ## getFollowing

| Parameters | Default | Description
| ---------- | ------- | -----------
| limit | 40 | the number of accounts you want to get.

* ## getStatuses

| Parameters | Default | Description
| ---------- | ------- | -----------
| limit | 20 | the number of statuses you will get from that account.

* ## followAccount

| Parameters | Default | Description |
| ---------- | ------- | -----------
| showReblogs | false | if you want to follow the reblogs of that user.

* ## unfollowAccount
* ## blockAccount
* ## unblockAccount
* ## endorsingAccount
* ## unendorsingAccount
* ## muteAccount 
* ## unmuteAccount
* ## getRelationship