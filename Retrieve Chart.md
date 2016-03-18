[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)  

#**Retrieve Chart**

Property | value
--- | ---
HTTP method: | POST
resource: | /api/getChart
headers: | Content-Type: application/json
 | Accept: application/json
body: | JSON object

##Retrieve Chart - body

```json
	{
		"apiCode": "_yourApiCode_",
		"user": "_yourUsername_",
		"chart": "_chartType",
		"scope": "_dataOfInterest_"
	}
```

##Retrieve Chart - body content in detail

All fields **must** be specified.  
* "**apiCode**" is your personal code for using the API.
* "**user**" must be equal to your username.  
* "**chart**" is the type of chart you're interested in.
* "**scope**" specifies the scope of the chart.

##Retrieve Chart - Chart Types

Determined by the **chart** field.

Value | -
--- | ---
Pie-Feelings | A Pie chart that compares the **Feelings** attached to messages
Pie-Topics | A Pie chart that compares the **Topics** attached to messages
Pie-_WantedFeeling_ | A Pie chart that compares the **Topics** attached to the specified _WantedFeeling_ messages
Pie-_WantedTopic_ | A Pie chart that compares the **Feelings** attached to the specified _WantedTopic_ messages
 - | -
Bar | A Bar chart that compares the most 20 used words in messages
Bar-_WantedFeeling_ | A Bar chart that compares the most 20 used words in the specified _WantedFeeling_ messages
Bar-_WantedTopic_ | A Bar chart that compares the most 20 used words in the specified _WantedTopic_ messages

##Retrieve Chart - Scope

Which data we're interested in.

Value | -
--- | ---
%% | All the messages (tweets)
_username_ | All the messages written by _username_ 
_user1_%_user2_ (**only** Bar and Bar-* chart types) | All the words in common in all messages posted by the two users. _user1_ and _user2_ must be two valid yet different usernames


##Retrieve Chart - Error Response

```json
	{
		"result": "error",
		"message": "_description/info_"
	}
```

##Retrieve Chart - Response content in detail

* "**result**": Can be of two types:
	* "**success**": The tweet was sent successfully.
	* "**error**": Some kind of error happened along the way.
* "**message**": Depends on the **result** field:
	* Contains an **url** (or an **empty string**) for the wanted chart if result is a **success**.
	* Contains a description of what kind of **error** you stumbled upon otherwise.
  

  
[Back to API](https://github.com/TweetAFeelingRC1516/Tweet-A-FeelingForRC/wiki/API)