# Configuration:

## PrawSettings
- `PRAW_CLIENT_ID`
- `PRAW_CLIENT_SECRET`
- `PRAW_USERNAME`
- `PRAW_PASSWORD`
- `SubredditDestinationFallbacks`: An array of strings containing the name of the subreddit you would like the submissions to be posted to. The fallback system will consider the subreddits in order, first to last, meaning that if the submission already exists in the first subreddit, the second will be used instead. If the submission is detected in all subreddits, the last one in the list will be used. 
- `NotificationDestinationUsername`: The reddit username to send notifications to.
- `Notify`: A boolean indicating whether to send notifications or not.

## S3Settings
- `PostHistoryFullFileName`: The name of the file containing the post history json file. This file will be used to store the previously-posted items.
- `S3_BucketName`: The name of the S3 bucket in which your post history file will be stored.

## GeneralSettings
- `footer_message`: The message to include in the submission footer. Markdown-formatted
- `XML_Urls`: Array of all RSS feeds we want to parse. Each item should be a url pointing to a XML file adoption the rss format
- `title_ignore_patterns`: An array of regular expressions to match against the title, allowing us to skip any submission that matches the regex. Useful for hotfixes that don't deserve their own standalone post
- `title_replace`: A nested table with a `pattern` and `substitution` key for replacing text in the title. Useful if we want to strip certain items from the title to follow subreddit guidelines
- `body_replace`: A nested table with a `pattern` and `substitution` key for replacing text in the body. Might come in handy if we need to strip special characters and this sort of things
