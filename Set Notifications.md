[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Set Notifications**

Property | value
--- | ---
HTTP method: | POST or DELETE
resource: | /api/setNotifications
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object


##Set Notifications - HTTP Method

Method | -
--- | ---
POST | Specified values are notifications we want to receive
DELETE | Specified values are notifications we don't want anymore


##Set Notifications - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"feelings": [ Array-of-Feelings ],
		"topics": [ Array-of-Topics ]
	}
```

##Set Notifications - body content in detail

"**apiCode**" and "**user**" are strictly required property.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.  

At least one of the following fields must be specified:
* "**feelings**" must be an **array** of valid _feeling_ strings
* "**topics**" must be an **array** of valid _topic_ strings

##Set Notifications - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Set Notifications - Response content in detail

* "**result**": Can be of two types:
	* "**success**": Wanted notifications were set (or unset) successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains an object representing which kind of messages we currently want notifications for if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.

##Set Notifications - Response message (success)

```json
	"message": {
	    "feelings": [ "feeling-1" , "..." , "feeling-i"],
	    "topics": [ "topic-1" , "..." , "topic-j"]
	}
```
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)