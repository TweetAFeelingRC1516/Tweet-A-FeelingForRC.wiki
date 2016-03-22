[Back to Home](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Home)  

To use API, first visit website, log in, go to your profile page and get you **apiCode**.  
You must include this code in every API request you send, and you can make API calls **only when logged in**.  
If you include fields **not** defined here in a request body they will be **ignored**.  
For every API function you must **always** define two specific fields: **user** and **apiCode**.

___

#REST API

* [Write Tweet](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Write-Tweet)  
	Sends a post (tweet) to the application and to Twitter.
* [Delete Tweet](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Delete-Tweet)  
	Removes a post (tweet) from the application, and from Twitter if not already deleted by other means.
* [Retrieve Tweets](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Retrieve-Tweets)  
	Retrieves a list of posts (tweets) from the application, all or only those matching specified conditions.
* [Retrieve Users](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Retrieve-Users)  
	Retrieves the list of users using the application.
* [Retrieve Dataset](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Retrieve-Dataset)  
	Retrieves a list of significant words used in posts (tweets), all or only those matching specified conditions, and the number of occurences of said words.
* [Retrieve Chart](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Retrieve-Chart)  
	Generates an URL to a `.png` chart, the type and scope of which are specified in the request.
* [Set Notifications](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Set-Notifications)  
	Sets or unsets the Feelings and or Topics for which notifications (see below) are wanted.
* [Retrieve Notifications](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/Retrieve-Notifications)  
	Retrieves a list of posts (tweets) matching notification's settings.
