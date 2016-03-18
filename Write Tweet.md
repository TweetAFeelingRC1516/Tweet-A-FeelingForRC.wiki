[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Write Tweet**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/sendTweet
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Write Tweet - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"tweet": "_text_",
		"topic": "_topic_",
		"feeling": "_feeling_"
	}
```

##Write Tweet - body content in detail

All 5 fields are mandatory.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username. It will obviously be the author of the tweet.
* "**tweet**" contains the text you want to post.
* "**topic**" must be one of the supported topics.
* "**feeling**" must be one of the supported feeling.

##Write Tweet - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Write Tweet - Response content in detail

* "**result**": Can be of two types:
	* "**success**": The tweet was sent successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains the id of the tweet created if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)