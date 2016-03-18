[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Retrieve Users**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/getUsers
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Retrieve Users - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_"
	}
```

##Retrieve Users - body content in detail

"**apiCode**" and "**user**" are strictly required property.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.

##Retrieve Users - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Retrieve Users - Response content in detail

* "**result**": Can be of two types:
	* "**success**": The userlist was retrieved successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains the userlist in an array if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)