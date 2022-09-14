## This section explains each step and how to use it.

### Table of contents
1. [data generation](#dataGeneration) - steps that allows to generate mostly random data.
* [I generate a random bool value and save it as "([^"]*)"](#iGenerateARandomBoolValue)
* [I generate a random word having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" characters and save it as "([^"]*)"](#iGenerateARandomWord)
* [I generate a random sentence having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" words and save it as "([^"]*)"](#iGenerateARandomSentence)
* [I generate a random "(int|float)" in the range from "([^"]*)" to "([^"]*)" and save it as "([^"]*)"](#iGenerateARandomNumber)
* [I generate current time and travel "(backward|forward)" "([^"]*)" in time and save it as "([^"]*)"](#iGenerateCurrentTime)
2. [sending HTTP(s) request](#httpRequest) - steps that allows to prepare and send HTTP(s) request.
* [I send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" with body and headers:](#iSendRequestToWithBodyAndHeaders)
* [I prepare new "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" and save it as "([^"]*)"](#iPrepareNewRequest)
* [I set following headers for prepared request "([^"]*)":](#iSetFollowingHeaders)
* [I set following form for prepared request "([^"]*)":](#iSetFollowingForm)
* [I set following cookies for prepared request "([^"]*)":](#iSetFollowingCookies)
* [I set following body for prepared request "([^"]*)":](#iSetFollowingBody)
* [I send request "([^"]*)"](#iSendRequest)
3. [assertions](#assertions) - steps that allows to assert against last HTTP(s) response.
* [the response should (not )?have header "([^"]*)"](#theResponseShouldHaveHeader)
* [the response should have header "([^"]*)" of value "([^"]*)"](#theResponseShouldHaveHeaderOfValue)
* [the response should (not )?have cookie "([^"]*)"](#theResponseShouldHaveCookie)
* [the response should have cookie "([^"]*)" of value "([^"]*)"](#theResponseShouldHaveCookieOfValue)
* [the response cookie  "([^"]*)" should (not )?match regExp "([^"]*)"](#theResponseCookieShouldMatchRegExp)
* [the response status code should (not )?be (\d+)](#theResponseStatusCode)
* [the "(JSON|YAML|XML|HTML)" response should (not )?have node "([^"]*)"](#theResponseShouldHaveNode)
* [the "(JSON|YAML|XML|HTML)" response should have nodes "([^"]*)"](#theResponseShouldHaveNodes)
* [the "(JSON|YAML|XML|HTML)" node "([^"]*)" should be "(bool|boolean|float|int|integer|number|scalar|string)" of value "([^"]*)"](#theNodeShouldBeOfValue)
* [the "(JSON|YAML|XML|HTML)" node "([^"]*)" should be "(bool|boolean|float|int|integer|number|scalar|string)" and contain one of values "([^"]*)"](#theNodeShouldBeOneOfValues)
* [the "(JSON|YAML|XML|HTML)" node "([^"]*)" should (not )?contain sub string "([^"]*)](#theNodeShouldContainSubString)
* [the "(JSON|YAML|XML)" node "([^"]*)" should (not )?be "(array|bool|boolean|float|int|integer|map|mapping|nil|null|number|object|sequence|scalar|slice|string)"](#theNodeShouldBe)
* [the "(JSON|YAML|XML)" node "([^"]*)" should (not )?be slice of length "(\d+)"](#theNodeShouldBeSlice)
* [the "(JSON|YAML|XML|HTML)" node "([^"]*)" should (not )?match regExp "([^"]*)"](#theNodeShouldMatch)
* [the response body should (not )?have format "(JSON|YAML|XML|HTML|plain text)"](#theResponseBodyShouldHaveFormat)
* [the response body should be valid according to schema "([^"]*)"](#theResponseBodyShouldBeValid)
* [the response body should be valid according to schema:](#theResponseBodyShouldBeValidAccording)
* [the "(JSON)" node "([^"]*)" should be valid according to schema "([^"]*)"](#theNodeShouldBeValidAccording)
* [the "(JSON)" node "([^"]*)" should be valid according to schema:](#theNodeShouldBeValidAccordingTo)
* [time between last request and response should be less than or equal to "([^"]*)"](#timeBetween)
4. [preserving data](#preservingData) -  steps that allows to save data in scenario.
* [I save "([^"]*)" as "([^"]*)"](#iSave)
* [I save as "([^"]*)":](#iSaveAs)
* [I save from the last response header "([^"]*)" as "([^"]*)"](#ISaveHeader)
* [I save from the last response "(JSON|YAML|XML)" node "([^"]*)" as "([^"]*)"](#iSaveFromThe)
5. [debugging](#debugging) - steps that helps create tests.
* [I print last response body](#iPrint)
* [I print cache data](#iPrintCache)
* [I start debug mode](#iStartDebug)
* [I stop debug mode](#iStopDebug)
6. [flow control](#flowControl) - steps that allows to manipulate scenario.
* [I wait "([^"]*)"](#iWait)
* [I stop scenario execution](#iStopScenario)

<a name="dataGeneration"></a>
### Data generation
Steps from this section allows to generate random data and save it in scenario cache under provided cache key for future use.
To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. Usually it will look something
like this: `{{.YOUR-VARIABLE-NAME}}`.

<a name="iGenerateARandomBoolValue"></a>
#### ^I generate a random bool value and save it as "([^"]*)"$
This step allows to generate random boolean value and save it in scenario cache.

The only one argument `it as "([^"]*)"` allows you to pick name under which generated boolean value will be saved in scenario cache.

Example:
```cucumber
Given I generate a random bool value and save it as "IS_WATER_BOILING"
```

<a name="iGenerateARandomWord"></a>
#### ^I generate a random word having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" characters and save it as "([^"]*)"$
This step generates random word and save it in scenario cache. First two arguments:
`from "(\d+)" to "(\d+)" of`
allows to set length of the word. For example, 
`from "2" to "4" of`
will generate word having between 2 and 4 characters. If you want to generate word of fixed length simply pass two times the same value: 
`from "4" to "4" of`
This will generate word having 4 characters.

Next argument `of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" characters` allows to pick charset from which word will be generated. At the moment of writing this guide, there are only few available:
* ASCII - basic set of [characters](https://www.w3schools.com/charsets/ref_html_ascii.asp) like: a, b
* UNICODE - contains multi byte [characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters) like: a, b, ą, ⚔, 🐞
* polish - characters that exist in [polish alphabet](https://pl.wikipedia.org/wiki/Alfabet_polski)
* english - characters that exist in english alphabet
* russian - characters that exist in russian alphabet
* japanese - characters that exist in japanese alphabet
* emoji - small subset of emojis

If you want to add ability to generate word from your custom charset, see `IGenerateARandomRunesOfLengthWithCharactersAndSaveItAs` method (located in _scenario.go_ file). You have to add another `case` with your charset. You have to add it also to step definition. For example, lets say you want to add ability to generate word from german characters, then - in method, add
```
case "german":
		generateWordFunc = s.APIContext.IGenerateARandomRunesInTheRangeToAndSaveItAs("aAäÄ...")
```
and update step definition: `of "(ASCII|UNICODE|polish|english|russian|german)" characters`.
Subpackage [stringutils](https://github.com/pawelWritesCode/gdutils/blob/master/pkg/stringutils/stringutils.go) holds many pre-defined charsets, you can use any if you want and add it to your step definition.

Last argument `and save it as "([^"]*)"$` allows you to pick name under which generated word will be saved in scenario cache.

Examples:
```cucumber
Given I generate a random word having from "5" to "10" of "russian" characters and save it as "RANDOM_FIRST_NAME"
Given I generate a random word having from "5" to "15" of "UNICODE" characters and save it as "RANDOM_LAST_NAME"
```

<a name="iGenerateARandomSentence"></a>
#### ^I generate a random sentence having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" words and save it as "([^"]*)"$
This step generates stence and save it in scenario cache. To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. This step is something like lorem-ipsum generator.

Similary like previously, first two arguments `from "(\d+)" to "(\d+)" of` allows to pick length of sentence. Each word is defined to have between 3 and 10 characters. You can change it, by passing another values to step's definition method in `main_test.go`:
```
scenario.IGenerateARandomSentenceInTheRangeFromToWordsAndSaveItAs(3, 10)
```
Again, argument `of "(ASCII|UNICODE|polish|english|russian|japanese|emoji)" words` tells charset from which word will be generated. Last argument `save it as "([^"]*)"$` allows to pick name under which randomly generated sentence will be saved in scenario cache.

Examples:
```cucumber
Given I generate a random sentence having from "2" to "2" of "english" words and save it as "NAME_AND_SURNAME"
Given I generate a random sentence having from "1" to "4" of "polish" words and save it as "RANDOM_DESCRIPTION"
```

<a name="iGenerateARandomNumber"></a>
#### ^I generate a random "(int|float)" in the range from "([^"]*)" to "([^"]*)" and save it as "([^"]*)"$
This step generates random number and save it in scenario cache. To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. 

First argument `random "(int|float)" in` allows to pick type of number.

Second argument `from "([^"]*)" to "([^"]*)" and` allows to pick interval from which number will be generated.

Last argument `and save it as "([^"]*)"$` allows you to pick name under which generated number will be saved in scenario cache.

**Tip**: Later, if you want to use generated float, you can format it using functions from [text/template](https://pkg.go.dev/text/template#hdr-Functions) package, for example
```cucumber
    Given I generate a random "float" in the range from "34.5" to "39.4" and save it as "RANDOM_TEMPERATURE_C"
    When I send "POST" request to "{{.MY_APP_URL}}/data" with body and headers:
    """
    {
        "body": {
            "temperature": {{printf `%.2f` .RANDOM_TEMPERATURE_C}}
        },
        "headers": {
            "Content-Type": "{{.CONTENT_TYPE_JSON}}"
        }
    }
    """
```

Examples:
```cucumber
Given I generate a random "int" in the range from "18" to "48" and save it as "RANDOM_AGE"
Given I generate a random "float" in the range from "35.5" to "38.3" and save it as "RANDOM_TEMPERATURE_C"
```

<a name="iGenerateCurrentTime"></a>
#### ^I generate current time and travel "(backward|forward)" "([^"]*)" in time and save it as "([^"]*)"$
This step allows to generate time object, moved backward/forward in time and save it to scenario cache.

First argument `and travel "(backward|forward)"` tells whether user want to move forward or backward in time. If you want to simply get current time object just pass any of both. 

Second argument `"([^"]*)" in time` should be string acceptable by [time.ParseDuration](https://pkg.go.dev/time#ParseDuration). It tells how much time should we travel in time. 

Last argument `and save it as "([^"]*)"$` allows you to pick name under which generated time object will be saved in scenario cache.

Futher use of this saved time object should be done through templates. You most probably want to format it according to your needs. Syntax is:
`{{.CACHE-KEY-OF-TIME-OBJECT.Format "time-format"}}`. See avaialble [time-formats](https://pkg.go.dev/time#pkg-constants). 
Examples:
```cucumber
Given I generate current time and travel "forward" "0s" in time and save it as "CURRENT_TIME"
Given I generate current time and travel "forward" "31d" in time and save it as "NEXT_MONTH"
Given I generate current time and travel "backward" "5m" in time and save it as "5_MINUTES_AGO"
```

Examples of usage in Docstring (assuming, that time object is saved under `TIME` key in scenario cache): 
```go
`{{.TIME}}`
`{{.TIME.Format "2006-01-02T15:04:05Z07:00"}}`
`{{.TIME.Format "2006-01-02"}}`
```

<a name="httpRequest"></a>
### Sending HTTP(s) requests
Steps from this section allows to send HTTP(s) request. 

You can use one of two ways to send HTTP(s) request:

First, composed but less customisable:

Simply use step `I send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" with body and headers:`
As last argument pass docstring in JSON or YAML format with keys "body" and "headers".
If you pick JSON format - request body will be send in JSON, if you pick YAML format - request body will be send in YAML.

Second, more customisable:

First prepare request with `^I prepare new "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" and save it as "([^"]*)"$`, then set headers if required with step `^I set following headers for prepared request "([^"]*)":$`, next set cookies if required with step `^I set following cookies for prepared request "([^"]*)":$` next set request body with step `^I set following body for prepared request "([^"]*)":$`, finally send request with step `^I send request "([^"]*)"$`.

<a name="iSendRequestToWithBodyAndHeaders"></a>
#### ^I send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" with body and headers:$
This steps allows to send HTTP(s) request.

First argument `send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request` is one of well known HTTP request methods.

Second argument `to "([^"]*)" with` should be full valid URL. Argument accepts template values. For example `to "{{.MY_APP_URL}}/api/user" with` or `to "https://www.example.com" with`. Of course `{{.MY_APP_URL}}` should be previously saved in scenario cache.

Last argument, should be Docstring in form of YAML or JSON with keys: `body`, `headers`. For example
```cucumber
    """
    {
        "body": {
            "firstName": "{{.RANDOM_FIRST_NAME}}",
            "lastName": "{{.RANDOM_LAST_NAME}}",
            "age": {{.RANDOM_AGE}}
        },
        "headers": {
            "Content-Type": "application/json"
        }
    }
    """
```
or YAML equivalent
```cucumber
"""
---
body:
  firstName: "{{.RANDOM_FIRST_NAME}}"
  lastName: "{{.RANDOM_LAST_NAME}}"
  age: {{.RANDOM_AGE}}
headers:
  Content-Type: application/json
"""
```

Examples:
```cucumber
    When I send "POST" request to "{{.MY_APP_URL}}/users" with body and headers:
    """
    {
        "body": {
            "firstName": "{{.RANDOM_FIRST_NAME}}",
            "lastName": "{{.RANDOM_LAST_NAME}}",
            "age": {{.RANDOM_AGE}}
        },
        "headers": {
            "Content-Type": "application/json"
        }
    }
    """
```

```cucumber
    When I send "DELETE" request to "{{.MY_APP_URL}}/users/{{.USER_ID}}" with body and headers:
    """
    {
        "body": {},
        "headers": {
            "Content-Type": "application/json"
        }
    }
    """
```

<a name="iPrepareNewRequest"></a>
#### ^I prepare new "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" and save it as "([^"]*)"
This step prepares new HTTP(s) request.

First argument `send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request` is one of well known HTTP request methods.

Second argument `to "([^"]*)" with` should be full valid URL. Argument accepts template values. For example `to "{{.MY_APP_URL}}/api/user" with` or `to "https://www.example.com" with`. Of course `{{.MY_APP_URL}}` should be previously saved in scenario cache.

Last argument `and save it as "([^"]*)"$` allows you to pick name under which prepared request will be saved in scenario cache.

Example:
```cucumber
Given I prepare new "POST" request to "{{.MY_APP_URL}}/users" and save it as "CREATE_USER"
```

<a name="iSetFollowingHeaders"></a>
#### ^I set following headers for prepared request "([^"]*)":$
This step allows to set headers for previously prepared request

First argument `request "([^"]*)"` should be name under which request is saved in scenario cache. For example `request "CREATE_USER"`.

Second argument should be Docstring in form of YAML or JSON with headers. It accepts template values.

Example:
```cucumber
Given I set following headers for prepared request "CREATE_USER":
"""
---
Content-Type: application/json
"""
```

```cucumber
Given I set following headers for prepared request "CREATE_USER":
"""
{
   "Content-Type": "application/json"
}
"""
```

<a name="iSetFollowingForm"></a>
#### ^I set following form for prepared request "([^"]*)":$
This step allows to set form for prepared request.

First argument `request "([^"]*)"` should be name under which request is saved in scenario cache. For example `request "CREATE_USER"`.

Second argument should be Docstring in YAML or JSON with form fields and their corresponding values. To attach any file, use following syntax: `file://path/to/file` as key value.

Its worth to mention that method automatically sets `Content-Type: multipart/form-data` header with proper boundary. If you want to change
`Content-Type` header to `application/x-www-form-urlencoded`, afterwards use step for setting headers to overwrite it.

Example:
```cucumber
Given I set following form for prepared request "AVATAR_REQUEST":
"""
{
    "name": "{{.RANDOM_AVATAR_NAME}}.gif",
    "avatar": "file://{{.CWD}}/assets/gifs/hand-pointing-left.gif"
}
"""
```

<a name="iSetFollowingCookies"></a>
#### ^I set following cookies for prepared request "([^"]*)":$
This step allows to set cookies for prepared request. 

First argument `request "([^"]*)"` should be name under which request is saved in scenario cache. For example `request "CREATE_USER"`.

Second argument should be Docstring in YAML or JSON with list of elements having keys `name` and `value`.

Examples:
```cucumber
Given I set following cookies for prepared request "CREATE_USER":
"""
[
  {
     "name": "csrf_token",
     "value": "this_cookie_is_unnecessary_just_added_for_demonstration"
  }
]
"""
```

<a name="iSetFollowingBody"></a>
#### ^I set following body for prepared request "([^"]*)":$
This step allows to set request body in any format.

First argument `request "([^"]*)"` should be name under which request is saved in scenario cache. For example `request "CREATE_USER"`.

Second argument should be Docstring in any form. It accepts template values.

Examples:
```cucumber
Given I set following body for prepared request "CREATE_USER":
"""
{
    "firstName": "{{.RANDOM_FIRST_NAME}}",
    "lastName": "{{.RANDOM_LAST_NAME}}",
    "age": {{.RANDOM_AGE}}
}
"""
```

```cucumber
Given I set following body for prepared request "CREATE_USER":
"""
plain text
"""
```

```cucumber
Given I set following body for prepared request "CREATE_USER":
"""
---
firstName: {{.RANDOM_FIRST_NAME}}
age: {{.RANDOM_AGE}}
"""
```

<a name="iSendRequest"></a>
#### ^I send request "([^"]*)"$
This step sends previously prepared request. May be used many times for one request.

Example:
```cucumber
When I send request "CREATE_USER"
```

<a name="assertions"></a>
### Assertions
This section contains steps that allow to assert against last HTTP(s) response. 

Some steps will accept as arguments "json-path" syntax from following libraries:
* https://github.com/tidwall/gjson or https://github.com/oliveagle/jsonpath (JSON) or https://github.com/antchfx/jsonquery
* https://github.com/goccy/go-yaml (YAML)
* https://github.com/antchfx/xmlquery (XML)
* https://github.com/antchfx/htmlquery

If you would like to use your own(custom) json-path library, then you have to do following:

Notice that APIContext's field `PathFinders` is responsible for finding nodes from last HTTP(s) response body.
```go
// PathFinders is container for different data types pathfinders.
type PathFinders struct {
	// JSON is entity that has ability to obtain data from bytes in JSON format.
	JSON pathfinder.PathFinder

	// YAML is entity that has ability to obtain data from bytes in YAML format.
	YAML pathfinder.PathFinder

	// XML is entity that has ability to obtain data from bytes in XML format.
	XML pathfinder.PathFinder

	// HTML is entity that has ability to obtain data from bytes in HTML format.
	HTML pathfinder.PathFinder
}
```

To change it, use one of setter method:
```go
// SetJSONPathFinder sets new JSON pathfinder for APIContext
func (apiCtx *APIContext) SetJSONPathFinder(r pathfinder.PathFinder)

// SetYAMLPathFinder sets new YAML pathfinder for APIContext
func (apiCtx *APIContext) SetYAMLPathFinder(r pathfinder.PathFinder)

// SetXMLPathFinder sets new XML pathfinder for APIContext.
func (apiCtx *APIContext) SetXMLPathFinder(r pathfinder.PathFinder)

// SetHTMLPathFinder sets new HTML pathfinder for APIContext.
func (apiCtx *APIContext) SetHTMLPathFinder(r pathfinder.PathFinder)
```

So, you have to create struct, implement on it interface `pathfinder.PathFinder` with your json-path implementation. Then simply add small piece of code into `main_test.go` file in `InitializeScenario` method after `Scenario` initialization:
```go
scenario.APIContext.SetJSONPathFinder(myPathFinder)
```
or 
```go
scenario.APIContext.SetYAMLPathFinder(myPathFinder)
```

From now on, every method that allows to use json-path to find nodes, will use your implementation.

<a name="theResponseShouldHaveHeader"></a>
#### ^the response should (not )?have header "([^"]*)"$
This step checks whether last HTTP(s) response has/doesn't have given header. Argument `have header "([^"]*)"` is case sensitive.

Examples: 
```cucumber
And the response should have header "Content-Length"
And the response should not have header "Content-Type"
```

<a name="theResponseShouldHaveHeaderOfValue"></a>
#### ^the response should have header "([^"]*)" of value "([^"]*)"$
This step checks whether last HTTP(s) response has given header of given value. 

First argument `header "([^"]*)" of` should be name of header and is case sensitive, second argument `of value "([^"]*)"` should be value of header, it may contain template values.

Examples:
```cucumber
And the response should have header "Content-Type" of value "{{.CONTENT_TYPE_JSON}}; charset=UTF-8"
```

<a name="theResponseShouldHaveCookie"></a>
#### ^the response should (not )?have cookie "([^"]*)"$
This step checks whether last  HTTP(s) response has/doesn't have given cookie.

The only one argument `have cookie "([^"]*)"` should be name of cookie.

Examples:
```cucumber
And the response should have cookie "session_id"
And the response should not have cookie "csrf_token"
```

<a name="theResponseShouldHaveCookieOfValue"></a>
#### ^the response should have cookie "([^"]*)" of value "([^"]*)"$
This step checks whether last HTTP(s) response has given cookie of given value.

First argument `cookie "([^"]*)" of` should be cookie name.

Second argument `value "([^"]*)"` should be cookie value. This argument accepts template values.

Examples:
```cucumber
And the response should have cookie "mobile_format" of value "false"
And the response should have cookie "user_name" of value "{{.RANDOM_USER_FIRST_NAME}}_{{.RANDOM_USER_LAST_NAME}}"
```

<a name="theResponseCookieShouldMatchRegExp"></a>
#### ^the response cookie  "([^"]*)" should (not )?match regExp "([^"]*)"$
This step checks whether last HTTP(s) response has given cookie and compares it to provided regExp.

First argument `cookie "([^"]*)" of` should be cookie name.

Second argument `regExp "([^"]*)"` should be valid regular expression acceptable by standard go library.

Examples:
```cucumber
And the response cookie  "user_name" should match regExp "john.*"
```

<a name="theResponseStatusCode"></a>
#### ^the response status code should (not )?be (\d+)$
This step checks against last HTTP(s) response [status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

Examples:
```cucumber
Then the response status code should be 201
But the response status code should not be 200
```

<a name="theResponseShouldHaveNode"></a>
#### ^the "(JSON|YAML|XML|HTML)" response should (not )?have node "([^"]*)"$
This step checks whether last HTTP(s) response body has/doesn't have given JSON/YAML/XML/HTML node. Argument use APIContext's PathFinders field. Default setup allows to use syntax from three different libraries (for JSON) and one for YAML, XML and HTML, which are described above.

Examples: 
```cucumber
And the "JSON" response should have node "data.0.firstName"
But the "JSON" response should not have node "$.data[0].firstName"
And the "YAML" response should have node "$.data[0].firstName"
And the "XML" response should have node "//data[0]//firstName"
And the "HTML" response should have node "//head//title"
```

Last argument accepts template values.

<a name="theResponseShouldHaveNodes"></a>
#### ^the "(JSON|YAML|XML|HTML)" response should have nodes "([^"]*)"$
This step checks whether last HTTP(s) response body has given JSON/YAML/XML/HTML nodes.

Argument should contain list of expressions-strings pointing at JSON/YAML/XML/HTML nodes, acceptable by APIContext's PathFinders, separated by comma. Last argument may also contain template values.

Examples:
```cucumber
And the "JSON" response should have nodes "$.data[0].firstName, data.0.lastName, data.1.age"
And the "JSON" response should have nodes "id"
And the "YAML" response should have nodes "$.users[{{.USER1_ID}}], $.users[{{.USER2_ID}}]"
And the "XML" response should have nodes "//id"
And the "HTML" response should have nodes "//i[1],//i[2]"
```

<a name="theNodeShouldBeOfValue"></a>
#### ^the "(JSON|YAML|XML|HTML)" node "([^"]*)" should be "(bool|boolean|float|int|integer|number|scalar|string)" of value "([^"]*)"$
This step allows to check last HTTP(s) response JSON/YAML/XML/HTML node against given value.

First argument `the "(JSON|YAML|XML|HTML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from three different libraries for JSON and one for YAML, XML and HTML, which are described above. Argument accepts template values.

Third argument `be "(bool|boolean|float|int|integer|number|scalar|string)" of` should be one of available data types that you expect.

Last argument `value "([^"]*)"` should be value of given node. Argument accepts template values.

Examples:
```cucumber
And the "JSON" node "firstName" should be "string" of value "{{.RANDOM_FIRST_NAME}}"
And the "YAML" node "$.lastName" should be "scalar" of value "{{.RANDOM_LAST_NAME}}"
And the "JSON" node "{{.AGE_KEY}}" should be "int" of value "{{.RANDOM_AGE}}"
And the "JSON" node "$.age" should be "number" of value "18"
And the "XML" node "//age" should be "int" of value "18"
And the "HTML" node "//head//title" should be "string" of value "my page title"
```

<a name="theNodeShouldBeOneOfValues"></a>
#### ^the "(JSON|YAML|XML|HTML)" node "([^"]*)" should be "(bool|boolean|float|int|integer|number|scalar|string)" and contain one of values "([^"]*)"$
This step allows to check last HTTP(s) response `JSON/YAML/XML/HTML` node against given set of values.

First argument `the "(JSON|YAML|XML|HTML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from three different libraries for JSON and one for YAML, XML and HTML, which are described above. Argument accepts template values.

Third argument `be "(bool|boolean|float|int|integer|number|scalar|string)" of` should be one of available data types that you expect.

Last argument `"([^"]*)"` should be string containing values separated by comma (,).

Examples:
```cucumber
And the "JSON" node "$.age" should be "number" and contain one of values "18, 19, 20"
```

<a name="theNodeShouldContainSubString"></a>
#### ^the "(JSON|YAML|XML|HTML)" node "([^"]*)" should (not )?contain sub string "([^"]*)$
This step allows to check whether string node value contains/ does not contain provided substring.

First argument `the "(JSON|YAML|XML|HTML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from three different libraries for JSON and one for YAML, XML and HTML, which are described above. Argument accepts template values.

Last argument `sub string "([^"]*)` should be any substring to check against.

Examples:
```cucumber
And the "JSON" node "$.lastName" should not contain sub string "smith"
But the "JSON" node "$.lastName" should contain sub string "doe"
And the "HTML" node "//head//title" should contain sub string "App"
```

<a name="theNodeShouldBeSlice"></a>
#### ^the "(JSON|YAML|XML)" node "([^"]*)" should (not )?be slice of length "(\d+)"$
This step allows to check whether given last HTTP(s) response body JSON/YAML/XML node is/is not slice of given length.

First argument `the "(JSON|YAML|XML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from two different libraries (for JSON) and one for YAML and XML, which are described above. Argument accepts template values.

Third argument `of length "(\d+)"` should be non-negative integer.

Example:
```cucumber
And the "JSON" node "users" should be slice of length "3"
And the "YAML" node "$.users" should be slice of length "3"
And the "XML" node "//users" should be slice of length "3"
But the "XML" node "//users" should not be slice of length "3"
```

<a name="theNodeShouldBe"></a>
#### ^the "(JSON|YAML|XML)" node "([^"]*)" should (not )?be "(array|bool|boolean|float|int|integer|map|mapping|nil|null|number|object|sequence|scalar|slice|string)"$
This step allows to check whether given last HTTP(s) response body JSON/YAML node has given type.

First argument `the "(JSON|YAML|XML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from two different libraries (for JSON) and one for YAML, which are described above. Argument accepts template values.

Third, `be "(array|bool|boolean|float|int|integer|map|mapping|nil|null|number|object|sequence|scalar|slice|string)"` should be one of predefined types.

Examples:
```cucumber
And the "JSON" node "users" should be "slice"
And the "JSON" node "$.data" should be "nil"
And the "YAML" node "$.data" should be "nil"
And the "JSON" node "data.users.{{.USER_ID}}.description" should be "string"
And the "JSON" node "users" should not be "int"
And the "JSON" node "$.data" should not be "null"
And the "YAML" node "$.data" should not be "nil"
And the "JSON" node "data.users.{{.USER_ID}}.description" should not be "bool"
And the "JSON" node "data.users.0.description" should not be "map"
```

<a name="theNodeShouldMatch"></a>
#### ^the "(JSON|YAML|XML|HTML)" node "([^"]*)" should (not )?match regExp "([^"]*)"$
This step allows to check whether given last HTTP(s) response body JSON/YAML/XML/HTML node matches/doesn't match given regExp.

First argument `the "(JSON|YAML|XML|HTML)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from three different libraries for JSON and one for YAML, XML and HTML, which are described above. Argument accepts template values.

Third argument `match regExp "([^"]*)"` should be valid [regular expression](https://pkg.go.dev/regexp#pkg-overview).

Examples:
```cucumber
And the "JSON" node "lastName" should match regExp "doe-.*"
And the "YAML" node "$.lastName" should not match regExp "doe-.*"
And the "XML" node "//lastName" should match regExp "doe-.*"
And the "HTML" node "//head//title" should match regExp "app-.*"
```

<a name="theResponseBodyShouldHaveFormat"></a>
#### ^the response body should (not )?have format "(JSON|YAML|XML|HTML|plain text)"$
This step allows to check whether given last HTTP(s) response body has/doesn't have given format.

First argument `format "(JSON|YAML|XML|HTML|plain text)"` should be one of available data formats.

Example:
```cucumber
And the response body should have format "JSON"
And the response body should not have format "YAML"
And the response body should have format "XML"
And the response body should have format "plain text"
And the response body should have format "HTML"
```

<a name="theResponseBodyShouldBeValid"></a>
#### ^the response body should be valid according to schema "([^"]*)"$
This step allows to check wheter given last HTTP(s) response body is valid according to schema. In tesitng, it is common to do that type of assertions. Schema may be used not only in tests, but also in documentation. That kind of step allows to check not only last response body but also helps keep documentation up to date.

Argument `schema "([^"]*)"` may be:
* full OS path to schema
* relative OS path to schema. During default setup, command `make env` creates `.env` file with env variable `GODOG_JSON_SCHEMA_DIR=./assets/test_server/doc/schema`. Let's assume, you keep your schemas in `your-project-root-dir/docs/schemas/` and placed godog-example-setup in `your-project-root-dir/tests/godog/`. Then, you have to change environment variable to: `GODOG_JSON_SCHEMA_DIR=./../../docs/schemas`. From now on, you need to pass relative path as you were in `schemas/` directory.
* full valid URL to schema.
Also this argument accepts template values.

Examples:
```cucumber
And the response body should be valid according to schema "/usr/local/schemas/user/get_user.json"
And the response body should be valid according to schema "user/get_user.json"
And the response body should be valid according to schema "{{.CWD}}/assets/test_server/doc/schema/user/user.json"
And the response body should be valid according to schema "https://raw.githubusercontent.com/pawelWritesCode/godog-example-setup/main/assets/test_server/doc/schema/user/get_user.json"
```

<a name="theResponseBodyShouldBeValidAccording"></a>
#### ^the response body should be valid according to schema:$
This step allows to check wheter given last HTTP(s) response body is valid according to schema. 

The only one argument, should be Docstring with schema and may contain template values.

Example:
```cucumber
And the response body should be valid according to schema:
"""
{
   "$schema": "https://json-schema.org/draft/2020-12/schema",
   "title": "create user",
   "description": "Valid response from create user endpoint",
   "type": "object"
}
"""
```

<a name="theNodeShouldBeValidAccording"></a>
#### ^the "(JSON)" node "([^"]*)" should be valid according to schema "([^"]*)"$
This step allows to check whether given JSON node is valid according to provided as reference schema

First argument `the "(JSON)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from two different libraries (for JSON), which are described above. Argument accepts template values.

Argument `schema "([^"]*)"` may be:
* full OS path to schema
* relative OS path to schema. During default setup, command `make env` creates `.env` file with env variable `GODOG_JSON_SCHEMA_DIR=./assets/test_server/doc/schema`. Let's assume, you keep your schemas in `your-project-root-dir/docs/schemas/` and placed godog-example-setup in `your-project-root-dir/tests/godog/`. Then, you have to change environment variable to: `GODOG_JSON_SCHEMA_DIR=./../../docs/schemas`. From now on, you need to pass relative path as you were in `schemas/` directory.
* full valid URL to schema.
Argument also accepts template values

Examples:
```cucumber
And the "JSON" node "user[0].address" should be valid according to schema "https://www.json-schemas.com/adress.json"
And the "JSON" node "user[{{.USER_ID}}].address" should be valid according to schema "{{.MY_APP_URL}}/adress.json"
```

<a name="theNodeShouldBeValidAccordingTo"></a>
#### ^the "(JSON)" node "([^"]*)" should be valid according to schema:$
This step allows to check whether given JSON node is valid according to provided as docstring schema

First argument `the "(JSON)" node` should be expected data format of response body.

Second argument `node "([^"]*)" should` use APIContext's PathFinders field. Default setup allows to use syntax from two different libraries (for JSON), which are described above. Argument accepts template values.

Third argument should be Docstring with schema. Argument accepts template values.

Examples:
```cucumber
And the "JSON" node "$.data" should be valid according to schema:
"""
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "title": "users data",
    "description": "users data",
    "type": "array",
    "items": {
        "type": "object",
        "properties": {
            "name": {
                "type": "string"
            },
	    "age": {
                "type": "integer"
            }
        }
    }
}
"""
```

<a name="timeBetween"></a>
#### ^time between last request and response should be less than or equal to "([^"]*)"$
This step allows to make assertions on time between sending HTTP(s) request and receiving response.

The only one argument `to "([^"]*)"` should be string acceptable by [time.ParseDuration](https://pkg.go.dev/time#ParseDuration).

Examples:
```cucumber
And time between last request and response should be less than or equal to "2s"
And time between last request and response should be less than or equal to "5ms"
```

<a name="preservingData"></a>
### Preserving data
Steps from this section allows to save data into scenario cache.

<a name="iSave"></a>
#### ^I save "([^"]*)" as "([^"]*)"$
This step allows to save arbitrary data from first argument into scenario cache under any key passed as second argument. Argument accepts template values.

Example:
```cucumber
Given I save "application/json" as "CONTENT_TYPE_JSON"
Given I save "Paweł" as "MY_NAME"
```

<a name="iSaveAs"></a>
#### ^I save as "([^"]*)":$
This step allows to save arbitrary multiline data into scenario cache under any key passed as first argument. DocString accepts template values.

Example:
```cucumber
Given I save as "EMPTY_HEADER_AND_BODY":
"""
{
    "body": {},
    "headers": {}
}
"""
``` 

<a name="iSaveFromThe"></a>
#### ^I save from the last response "(JSON|YAML|XML)" node "([^"]*)" as "([^"]*)"$
This steps allows to obtain JSON/YAML/XML node from last HTTP(s) response and save it in scenario chace under given key.

First argument `the "(JSON|YAML|XML)" node` should be expected data format of response body.

Second argument `node "([^"]*)"` use APIContext's PathFinders field. Default setup allows to use syntax from two different libraries (for JSON) and one for YAML and XML, which are described above. Argument accepts template values.

Last argument `as "([^"]*)"` allows you to pick name under which picked node value will be saved in scenario cache.

Example:
```cucumber
And I save from the last response "JSON" node "id" as "USER_ID"
And I save from the last response "YAML" node "$.id" as "USER_ID"
And I save from the last response "XML" node "//id" as "USER_ID"
And I save from the last response "JSON" node "@this.size" as "TOWN_SIZE"
And I save from the last response "JSON" node "@this.{{.SIZE_KEY}}" as "TOWN_SIZE"
```

<a name="ISaveHeader"></a>
#### ^I save from the last response header "([^"]*)" as "([^"]*)"$
This step allows to save given header value from last response.

First argument `header "([^"]*)" as` should be upper case sensitive name of header from last HTTP(s) response.

Last argument `as "([^"]*)"` allows you to pick name under which picked header value will be saved in scenario cache.

<a name="debugging"></a>
### Debugging
Steps from this section allows to debug scenario.

Globally, you can turn on debugging mode by changing environment variable `GODOG_DEBUG` to `true` or `false` from `.env` file.
Under the hood, some methods contains code like this:
```go
if s.Debugger.IsOn() {
	...
}
```
where `...` represents some code that usually prints additional info.

<a name="iPrint"></a>
#### ^I print last response body$
This step simply prints to console last HTTP(s) response body.

Example:

```cucumber
Given I print last response body
```

<a name="iPrintCache"></a>
#### ^I print cache data$
This step simply prints current scenario cache data to console.

Example:
```cucumber
Given I print cache data
```

<a name="iStartDebug"></a>
#### ^I start debug mode$
This step temporarily turns on debugging mode in given scenario. You can think of it as setting `GODOG_DEBUG` to `true` for a while.

Example:

```cucumber
Given I start debug mode
```

<a name="iStopDebug"></a>
#### ^I stop debug mode$
This step turns off debugging mode in given scenario. 

Example:

```cucumber
Given I stop debug mode
```

<a name="flowControl"></a>
### Flow control
Steps from this section allows to manipulate flow of scenario.

<a name="iWait"></a>
#### ^I wait "([^"]*)"$
This step allows to stop scenario execution for some time. Sometimes, if you know, that API does not process your request imidiately, and you want to wait for short amount of time before sending another HTTP(s) request you can do it with this method.

The only one argument, should be string acceptable by [time.ParseDuration](https://pkg.go.dev/time#ParseDuration). 

Example:

```cucumber
Given I wait "3s"
Given I wait "20ms"
```

<a name="iStopScenario"></a>
#### ^I stop scenario execution$
This step stops scenario execution

Example:
```cucumber
And I stop scenario execution
```