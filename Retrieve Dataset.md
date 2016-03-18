[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Retrieve Dataset**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/getDataset
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Retrieve Dataset - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"author": "_senderUsername_",
		"topic": "_topic_",
		"feeling": "_feeling_"
	}
```

##Retrieve Dataset - body content in detail

"**apiCode**" and "**user**" are strictly required property.
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.

All the others are optional.
  
* "**author**" must be the username of an user of Tweet-A-Feeling.
* "**topic**" must be one of the supported topics.
* "**feeling**" must be one of the supported feeling.

Using one or more of these three fields in your request sets the _scope_ of the returned **dataset**

##Retrieve Dataset - Response

```json
	{
		"result": "_result_",
		"message": "_description/info_"
	}
```

##Retrieve Dataset - Response content in detail

* "**result**": Can be of two types:
	* "**success**": The tweet was sent successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains an object of **key**-**value** couples if result is a **success**.  
(The **key** is a word and the **value** is the number of times said word occurs in all the tweets that fall in the scope of the dataset.)
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)