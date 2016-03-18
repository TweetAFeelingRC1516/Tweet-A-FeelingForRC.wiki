[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Retrieve Tweets**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/getTweets
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Retrieve Tweets - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"author": "_senderUsername_",
		"topic": "_topic_",
		"feeling": "_feeling_"
	}
```

##Retrieve Tweets - body content in detail

"**apiCode**" and "**user**" are strictly required property.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.

All the others are optional.
  
* "**author**" must be the username of an user of Tweet-A-Feeling.
* "**topic**" must be one of the supported topics.
* "**feeling**" must be one of the supported feeling.

##Retrieve Tweet - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Retrieve Tweet - Response content in detail

* "**result**": Can be of two types:
	* "**success**": The tweet was sent successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains an array with all the wanted tweets if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)