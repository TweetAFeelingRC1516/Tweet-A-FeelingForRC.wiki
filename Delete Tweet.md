[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Delete Tweet**

Property | value
--- | ---
HTTP method: |  DELETE
resource: | /api/delTweet
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Delete Tweet - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"id": "_Message-id_"
	}
```

##Delete Tweet - body content in detail

"**apiCode**" and "**user**" are strictly required property; "**id**" is mandatory too.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.
* "**id**" is the identification code of the tweet to be deleted.  

Obviously the message you want to delete must have been created by you.  

##Delete Tweet - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Delete Tweet - Response content in detail

* "**result**": Can be of two types:
	* "**success**": Tweet deleted successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains a string telling you all went well if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)