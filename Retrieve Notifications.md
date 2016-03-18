[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Retrieve Notifications**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/getNotifications
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Retrieve Notifications - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_"
	}
```

##Retrieve Notifications - body content in detail

"**apiCode**" and "**user**" are strictly required property.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.

##Retrieve Notifications - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Retrieve Notifications - Response content in detail

* "**result**": Can be of two types:
	* "**success**": Notification's messages were retrieved successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains an array with all the notification's messages if result is a **success**
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)