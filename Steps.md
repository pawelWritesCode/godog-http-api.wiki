## This section explains each step and how to use it.

### Data generation
Steps from this section allows to generate random data and save it in scenario cache under provided cache key for future use.
To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. Usually it will look something
like this: `{{.YOUR-VARIABLE-NAME}}`. Note that not every method allow to use template values!

#### ^I generate a random word having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian)" characters and save it as "([^"]*)"$
This step generates random word and save it in scenario cache. First two arguments:
`from "(\d+)" to "(\d+)" of`
allows to set length of the word. For example, 
`from "2" to "4" of`
will generate word having between 2 and 4 characters. If you want to generate word of fixed length simply pass two times the same value: 
`from "4" to "4" of`
This will generate word having 4 characters.

Next argument `of "(ASCII|UNICODE|polish|english|russian)" characters` allows to pick charset from which word will be generated. At the moment of writing this guide, there are only few available:
* ASCII - basic set of [characters](https://www.w3schools.com/charsets/ref_html_ascii.asp) like: a, b
* UNICODE - contains multi byte [characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters) like: a, b, ą, ⚔, 🐞
* polish - characters that exist in [polish alphabet](https://pl.wikipedia.org/wiki/Alfabet_polski)
* english - characters that exist in english alphabet
* russian - characters that exist in russian alphabet

If you want to add ability to generate word from your custom charset, see `IGenerateARandomRunesOfLengthWithCharactersAndSaveItAs` method. You have to add another `case` with your charset. You have also add it to step definition. For example, lets say you want to add ability to generate word from german characters, then - in method, add
```
case "german":
		generateWordFunc = s.State.IGenerateARandomRunesInTheRangeToAndSaveItAs("aAäÄ...")
```
and update step definition: `of "(ASCII|UNICODE|polish|english|russian|german)" characters`.

Last argument `and save it as "([^"]*)"$` allows you to pick name under which generated word will be saved in scenario cache.

Examples:
```cucumber
Given I generate a random word having from "5" to "10" of "russian" characters and save it as "RANDOM_FIRST_NAME"
Given I generate a random word having from "5" to "15" of "UNICODE" characters and save it as "RANDOM_LAST_NAME"
```

#### ^I generate a random sentence having from "(\d+)" to "(\d+)" of "(ASCII|UNICODE|polish|english|russian)" words and save it as "([^"]*)"$
This step generates stence and save it in scenario cache. To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. This step is something like lorem-ipsum generator.

Similary like previously, first two arguments `from "(\d+)" to "(\d+)" of` allows to pick length of sentence. Each word is defined to have between 3 and 10 characters. You can change it, by passing another values to step's definition method in `main_test.go`:
```
scenario.IGenerateARandomSentenceInTheRangeFromToWordsAndSaveItAs(3, 10)
```
Again, argument `of "(ASCII|UNICODE|polish|english|russian)" words` tells charset from which word will be generated. Last argument `save it as "([^"]*)"$` allows to pick name under which randomly generated sentence will be saved in scenario cache.

Examples:
```cucumber
Given I generate a random sentence having from "2" to "2" of "english" words and save it as "NAME_AND_SURNAME"
Given I generate a random sentence having from "1" to "4" of "polish" words and save it as "RANDOM_DESCRIPTION"
```

#### ^I generate a random "(int|float)" in the range from "(\d+)" to "(\d+)" and save it as "([^"]*)"$
This step generates random number and save it in scenario cache. To obtain once saved value, use syntax from [text/template](https://pkg.go.dev/text/template) package. 

First argument `random "(int|float)" in` allows to pick type of number. Note, that floats will be presented to two digits after dot. For example: 3.14 or -323,10. This is going to change most probably in future and there will be ability to round it to any place after dot.

Second argument `from "(\d+)" to "(\d+)" and` allows to pick interval from which number will be generated. At this moment, there is only ability to pass "int" range, for example: `from "1" to "3" and` or `from "-3" to "0" and`, you can't do something like this: `from "3.14" to "9.11" and`.
Lets assume, you wrote: `from "1" to "3" and`, then if you picked previously:
* float - you may obtain 2,15 or 1.33, 1.00, 3.00
* int   - you may obtain 1, 2 or 3

Last argument `and save it as "([^"]*)"$` allows you to pick name under which generated number will be saved in scenario cache.

Examples:
```cucumber
Given I generate a random "int" in the range from "18" to "48" and save it as "RANDOM_AGE"
Given I generate a random "float" in the range from "35" to "38" and save it as "RANDOM_TEMPERATURE_C"
```

### Sending HTTP(s) requests
Steps from this section allows to send HTTP(s) request. 

You can use one of two ways to send HTTP(s) request:

First, composed but less customisable:

Simply use step `I send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" with body and headers:`
As last argument pass docstring in JSON or YAML format with keys "body" and "headers".
Internally, no matter which format you choose, data will be serialized to JSON and send in this format.

Second, more customisable:

First prepare request with `^I prepare new "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" and save it as "([^"]*)"$`, then set headers if required with step `^I set following headers for prepared request "([^"]*)":$`, next set request body with step `^I set following body for prepared request "([^"]*)":$`, finally send request with step `^I send request "([^"]*)"$`.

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

No matter which data format you choose, internally it will be serialized to JSON and send in this format. You have to choose second flow described previously to send HTTP(s) request with request body in any format.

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

#### ^I prepare new "(GET|POST|PUT|PATCH|DELETE|HEAD)" request to "([^"]*)" and save it as "([^"]*)"
This step prepares new HTTP(s) request.

First argument `send "(GET|POST|PUT|PATCH|DELETE|HEAD)" request` is one of well known HTTP request methods.

Second argument `to "([^"]*)" with` should be full valid URL. Argument accepts template values. For example `to "{{.MY_APP_URL}}/api/user" with` or `to "https://www.example.com" with`. Of course `{{.MY_APP_URL}}` should be previously saved in scenario cache.

Last argument `and save it as "([^"]*)"$` allows you to pick name under which prepared request will be saved in scenario cache.

Example:
```cucumber
Given I prepare new "POST" request to "{{.MY_APP_URL}}/users" and save it as "CREATE_USER"
```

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

#### ^I send request "([^"]*)"$
This step sends previously prepared request. May be used many times for one request.

Example:
```cucumber
When I send request "CREATE_USER"
```

### Preserving data
Steps from this section allows to save data into scenario cache.

#### ^I save "([^"]*)" as "([^"]*)"$
This step allows to save arbitrary data from first argument into scenario cache under any key passed as second argument.

Example:
```cucumber
Given I save "application/json" as "CONTENT_TYPE_JSON"
Given I save "Paweł" as "MY_NAME"
```

#### ^I save from the last response JSON node "([^"]*)" as "([^"]*)"$
This steps allows to obtain JSON node from last HTTP(s) response and save it in scenario chace under given key.

First argument `node "([^"]*)" as` should have syntax acceptable by one of json-path libraries:
* https://github.com/pawelWritesCode/qjson
* https://github.com/oliveagle/jsonpath

Example of available syntax:
* `data[0].firstName` or `$.data[0].firstName` to get `abc` from `{"data": [{"firstName": "abc", "lastName": "cdf", age:30}, {...}]}`
* `root[0].size` to get `20000` from `[{"name": "Lublin", "size": 10000}, {"name": "Warsaw", "size": 20000}]`
* `firstName` or `$.firstName ` to get `abc` from `{"firstName": "abc", "lastName": "cdf", age:30}`

Last argument `as "([^"]*)"` allows you to pick name under which picked node value will be saved in scenario cache.

Example:
```cucumber
And I save from the last response JSON node "id" as "USER_ID"
And I save from the last response JSON node "$.id" as "USER_ID"
And I save from the last response JSON node "root[0].size" as "TOWN_SIZE"
```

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

#### ^I print last response body$
This step simply prints to console last HTTP(s) response body.

Example:

```cucumber
Given I print last response body
```

#### ^I start debug mode$
This step temporarily turns on debugging mode in given scenario. You can think of it as setting `GODOG_DEBUG` to `true` for a while.

Example:

```cucumber
Given I start debug mode
```

#### ^I stop debug mode$
This step turns off debugging mode in given scenario. 

Example:

```cucumber
Given I stop debug mode
```

### Flow control
Steps from this section allows to manipulate flow of scenario.

#### ^I wait "([^"]*)"
This step allows to stop scenario execution for some time. Sometimes, if you know, that API does not process your request imidiately, and you want to wait for short amount of time before sending another HTTP(s) request you can do it with this method.

The only one argument, should be string acceptable by [time.ParseDuration](https://pkg.go.dev/time#ParseDuration). 

Example:

```cucumber
Given I wait "3s"
Given I wait "20ms"
```