## Table of contents
1. [Creating custom steps](#customSteps)
2. [Utility services](#utilityServices)
* [debugger](#debugger) - service responsible for debugging scenario,
* [cache](#cache) - service responsible for preserving data,
* [request doer](#requestDoer) - service responsible for sending HTTP(s) requests,
* [template engine](#templateEngine) - service responsible for templating,
* [schema validators](#schemaValidators) - services responsible for schema validation,
* [path finders](#pathFinders) - services responsible for finding nodes in data,
* [formatters](#formatters) - services responsible for encoding/decoding data,
* [type mappers](#typeMappers) - services responsible for mapping internal data types onto different data types formats.

<a name="customSteps"></a>
## Creating custom steps

This repository contains only skeleton with low-level methods for testing JSON/YAML/XML/HTML/plain text API. As you start testing your unique project, most likely you will create new steps matching your business logic. To do so, first, you have to add it in `defs/scenario.go` and later, use it to map it with reg-exp - english sentence in `main_test.go`.

This setup supports you with adding new steps by exposing internal [APIContext's services](https://github.com/pawelWritesCode/gdutils/blob/master/context.go#L18). 

As an example, let's assume, before you can work with your API, you have to log-in user. Most probably, at first, you will write scenario like this:
```cucumber
Feature: Authentication

  Scenario: Successful login

    #---------------------------------------------------------------------------------
    # Successful authentication
    Given I send "POST" request to "{{.MY_APP_URL}}/auth/login" with body and headers:
    """
    {
        "body": {
            "email": "{{.ADMIN_EMAIL}}",
            "password": "{{.ADMIN_PASSWORD}}"
        },
        "headers": {}
    }
    """
    Then the response status code should be 200
    And the response body should have type "JSON"
    And the "JSON" response should have node "access_token"
    And I save from the last response "JSON" node "access_token" as "USER_TOKEN"
```

Naturally, previously you added environment variables similar to `GODOG_ADMIN_EMAIL` and `GODOG_ADMIN_PASSWORD` into `.env` file and then injected it, into all scenario caches with following directives (`main_test.go`):
```go
	ctx.Before(func(ctx context.Context, sc *godog.Scenario) (context.Context, error) {
		scenario.APIContext.ResetState(isDebug)

		// Here you can define more scenario-scoped values using scenario.APIContext.Cache.Save() method
		scenario.APIContext.Cache.Save("MY_APP_URL", os.Getenv(envMyAppURL))
		scenario.APIContext.Cache.Save("CWD", wd) // current working directory - full OS path to this file

                scenario.APIContext.Cache.Save("ADMIN_EMAIL", os.Getenv("GODOG_ADMIN_EMAIL"))
                scenario.APIContext.Cache.Save("ADMIN_PASSWORD", os.Getenv("GODOG_ADMIN_PASSWORD"))

		return ctx, nil
	})
```

Quickly, you realize, that each scenario need to contain above steps. You try to figure out, how to minimize amount of steps required in each scenario and you come up with idea of writing equivalent higher-level step:
```cucumber
Given I log in user with email "{{.ADMIN_EMAIL}}" and password "{{.ADMIN_PASSWORD}}" and save its access token in scenario cache as "ADMIN_ACCESS_TOKEN"
``` 

First, what you should do, is to write placeholder method in `scenario.go`:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	return godog.ErrPending
}
```

Then, you should map this func to sentence in `main_test.go`:
```go
ctx.Step(`^I log in user with email "([^"]*)" and password "([^"]*)" and save its access token in scenario cache as "([^"]*)"$`, scenario.ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs)
```

At this moment, you have pending step. Now, you need to fulfill method's body.

First what you want to do is to use `APIContext.TemplateEngine` service to obtain data from template values of first and second step argument. You may want to pass fixed email and password, but also you may want to generate data, register user with it and then pass template values of new user or obtain them from `.env` file like you did above. For example:
```cucumber
Given I log in user with email "admin@gmail.com" and password "admin123" and ...
Given I log in user with email "{{.RANDOM_EMAIL}}" and password "{{.RANDOM_PASSWORD}}" and ...
Given I log in user with email "{{.ADMIN_EMAIL}}" and password "{{.ADMIN_PASSWORD}}" and ...
``` 
So you have to add following code to make it happen:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.APIContext.TemplateEngine.Replace(emailTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.APIContext.TemplateEngine.Replace(passwordTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}
}
```

Next, you need to send HTTP(s) request. To do so, you use already written method (_ISendRequestToWithBodyAndHeaders_):
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.APIContext.TemplateEngine.Replace(emailTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.APIContext.TemplateEngine.Replace(passwordTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	docString := godog.DocString{Content: fmt.Sprintf(`{
	"body": {
		"email": "%s",
		"password": "%s"
	},
	headers: {}
}`, email, password)}
	if err = s.ISendRequestToWithBodyAndHeaders(http.MethodPost, "{{.MY_APP_URL}}/auth/login", &docString); err != nil {
		return err
	}
}
```

After that, you want to make few assertions:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.APIContext.TemplateEngine.Replace(emailTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.APIContext.TemplateEngine.Replace(passwordTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	docString := godog.DocString{Content: fmt.Sprintf(`{
	"body": {
		"email": "%s",
		"password": "%s"
	},
	headers: {}
}`, email, password)}
	if err = s.ISendRequestToWithBodyAndHeaders(http.MethodPost, "{{.MY_APP_URL}}/auth/login", &docString); err != nil {
		return err
	}

	if err = s.TheResponseStatusCodeShouldBe(200); err != nil {
		return err
	}

	if err = s.TheResponseBodyShouldHaveType("JSON"); err != nil {
		return err
	}

	if err = s.TheResponseShouldHaveNode("JSON", "access_token"); err != nil {
		return err
	}
}
```

Now, you only need to save `access_token` node and add short step documentation, to help others and future yourself work with that step:
```go
// ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs logs in user in my app and save it's access token in provided cacheKey
// internally method relies upon MY_APP_URL cache key.
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.APIContext.TemplateEngine.Replace(emailTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.APIContext.TemplateEngine.Replace(passwordTemplate, s.APIContext.Cache.All())
	if err != nil {
		return err
	}

	docString := godog.DocString{Content: fmt.Sprintf(`{
	"body": {
		"email": "%s",
		"password": "%s"
	},
	headers: {}
}`, email, password)}
	if err = s.ISendRequestToWithBodyAndHeaders(http.MethodPost, "{{.MY_APP_URL}}/auth/login", &docString); err != nil {
		return err
	}

	if err = s.TheResponseStatusCodeShouldBe(200); err != nil {
		return err
	}

	if err = s.TheResponseBodyShouldHaveType("JSON"); err != nil {
		return err
	}

	if err = s.TheResponseShouldHaveNode("JSON", "access_token"); err != nil {
		return err
	}

	if err = s.ISaveFromTheLastResponseNodeAs("JSON", "access_token", cacheKey); err != nil {
		return err
	}
	
	return nil
}
```

<a name="utilityServices"></a>
## Utility services
If you want to create new steps, most probably you would want to use one of utility services available through `APIContext` field
```go
// Scenario is entity that contains utility services and holds methods used behind godog steps.
type Scenario struct {
	// APIContext holds utility services and methods for working with HTTP(s) API.
	APIContext *gdutils.APIContext
}
```

All available services are:
```go
// APIContext holds utility services for working with HTTP(s) API.
type APIContext struct {
	// Debugger represents debugger.
	Debugger debugger.Debugger

	// Cache is storage for data.
	Cache cache.Cache

	// RequestDoer is service that has ability to send HTTP(s) requests.
	RequestDoer httpctx.RequestDoer

	// TemplateEngine is entity that has ability to work with template values.
	TemplateEngine template.Engine

	// SchemaValidators holds validators available to validate data against schemas.
	SchemaValidators SchemaValidators

	// PathFinders are entities that has ability to obtain data from different data formats.
	PathFinders PathFinders

	// Formatters are entities that has ability to format data in particular format.
	Formatters Formatters

	// TypeMappers are entities that has ability to map underlying data type into different format data type.
	TypeMappers TypeMappers
}
```

<a name="debugger"></a>
### Debugger of type debugger.Debugger
This service is useful for debugging. It is self aware service with mutate state.

```go
// Debugger represents debugger.
type Debugger interface {
	// Print prints provided info.
	Print(info string)

	// IsOn tells whether debugging mode is activated.
	IsOn() bool

	// TurnOn turns on debugging mode.
	TurnOn()

	// TurnOff turns off debugging mode.
	TurnOff()

	// Reset resets debugging mode to init state.
	Reset(isOn bool)
}
```
To replace it with your own implementation use following setter.
```go
// SetDebugger sets new debugger for State.
func (apiCtx *APIContext) SetDebugger(d debugger.Debugger)
```

Some examples of custom debugger may be: 
- one which do not print to console, but to file
- one which output is colored
- one which output may be prefixed or formatted differently

<a name="cache"></a>
### Cache of type cache.Cache
This service preserve data between steps in one scenario.

```go
// Cache is entity that has ability to store/retrieve arbitrary values.
type Cache interface {
	// Save preserve provided value under given key.
	Save(key string, value interface{})

	// GetSaved retrieve value from given key.
	GetSaved(key string) (interface{}, error)

	// Reset turns cache into init state - clears all entries.
	Reset()

	// All returns all cache entries.
	All() map[string]interface{}
}
```
To replace it with your own implementation use following setter.
```go
func (apiCtx *APIContext) SetCache(c cache.Cache)
```

Some examples of custom cache may be:
- one which stores data in database (Redis, mongoDB, any SQL-like)
- one which logs every saved value for debugging purposes

<a name="requestDoer"></a>
### RequestDoer of type httpctx.RequestDoer
This service is responsible for sending HTTP requests.

```go
// RequestDoer describes ability to make HTTP(s) requests.
type RequestDoer interface {
	Do(req *http.Request) (*http.Response, error)
}
```

To replace it with your own implementation use following setter:
```go
func (apiCtx *APIContext) SetRequestDoer(r httpctx.RequestDoer)
```

Some examples of custom RequestDoer may be:
- one with custom timeout 
- one with implemented tracing
- one with custom http.Transport field

<a name="templateEngine"></a>
### TemplateEngine of type template.Engine
This service is responsible for string templating. It allows to inject previously cached/generated data into step's arguments.
```go
// Engine is entity that has ability to work with templates.
type Engine interface {
	// Replace replaces template values using provided storage.
	Replace(templateValue string, storage map[string]interface{}) (string, error)
}
```

To replace it with your own implementation use following setter:
```go
func (apiCtx *APIContext) SetTemplateEngine(t template.Engine)
```

Some examples of custom template engine may be:
- one which uses different syntax for injecting variables
- one which logs somewhere injected values

<a name="schemaValidators"></a>
### SchemaValidators of struct type SchemaValidators
Schema validators are responsible for validating payload against json-schema

```go
// SchemaValidators is container for JSON schema validators.
type SchemaValidators struct {
	// StringValidator represents entity that has ability to validate document against string of containing schema.
	StringValidator validator.SchemaValidator

	// ReferenceValidator represents entity that has ability to validate document against string with reference
	// to schema, which may be URL or relative/full OS path for example.
	ReferenceValidator validator.SchemaValidator
}
```

To replace them with your own implementation use following setters:
```go
// SetSchemaStringValidator sets new schema StringValidator for APIContext.
func (apiCtx *APIContext) SetSchemaStringValidator(j validator.SchemaValidator) 

// SetSchemaReferenceValidator sets new schema ReferenceValidator for APIContext.
func (apiCtx *APIContext) SetSchemaReferenceValidator(j validator.SchemaValidator) 
```

Each validator has type 
```go
// SchemaValidator describes entity that can validate document against some kind of schema.
type SchemaValidator interface {
	// Validate validates document against some kind of schema located in schemaPath.
	Validate(document, schemaPath string) error
}
```

`StringValidator` validates document against provided schema string, `ReferenceValidator` validates document against provided schema as reference (path/url)

Some examples of custom schema validators  may be:
- one which validates JSON schema of different specification than default one
- one which has ability to accept different type of reference to JSON-schema
- one which has ability to validate schema in YAML format

<a name="pathFinders"></a>
### PathFinders of struct type PathFinders
Those services allows to query response body tree to obtain nodes.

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
To replace them with your own implementation use following setters:
```go
// SetJSONPathFinder sets new JSON pathfinder for APIContext.
func (apiCtx *APIContext) SetJSONPathFinder(r pathfinder.PathFinder)

// SetYAMLPathFinder sets new YAML pathfinder for APIContext.
func (apiCtx *APIContext) SetYAMLPathFinder(r pathfinder.PathFinder)

// SetXMLPathFinder sets new XML pathfinder for APIContext.
func (apiCtx *APIContext) SetXMLPathFinder(r pathfinder.PathFinder)

// SetHTMLPathFinder sets new HTML pathfinder for APIContext.
func (apiCtx *APIContext) SetHTMLPathFinder(r pathfinder.PathFinder)
```

`JSON` allows to query JSON nodes,
`YAML` allows to query YAML nodes,
`XML` allows to query XML nodes,
`HTML` allows to query HTML nodes.


Some examples of custom path finders may be:
- one that uses different syntax
- one that allows to work with many different json-path engines at once. (self aware)

<a name="formatters"></a>
### Formatters of struct type Formatters
Those service are responsible for serialization and deserialization data.

```go
// Formatters is container for entities that know how to serialize and deserialize data.
type Formatters struct {
	// JSON is entity that has ability to serialize and deserialize JSON bytes.
	JSON formatter.Formatter

	// YAML is entity that has ability to serialize and deserialize YAML bytes.
	YAML formatter.Formatter

	// XML is entity that has ability to serialize and deserialize XML bytes.
	XML formatter.Formatter
}
```

Each formatter has to implement
```go
// Formatter describes ability to serialize and deserialize data
type Formatter interface {
	// Deserialize deserializes data on v
	Deserialize(data []byte, v interface{}) error

	// Serialize serializes v
	Serialize(v interface{}) ([]byte, error)
}
```

To replace them with your own implementation use following setters:
```go
// SetJSONFormatter sets new JSON formatter for APIContext.
func (apiCtx *APIContext) SetJSONFormatter(jf formatter.Formatter) 

// SetYAMLFormatter sets new YAML formatter for APIContext.
func (apiCtx *APIContext) SetYAMLFormatter(yd formatter.Formatter)

// SetXMLFormatter sets new XML formatter for APIContext.
func (apiCtx *APIContext) SetXMLFormatter(xf formatter.Formatter)
```

`JSON` has ability to serialize/deserialize data in JSON format, `YAML` has ability to serialize/deserialize data in YAML format, `XML` has ability to serialize/deserialize data in XML format


Some examples of custom formatters may be:
- one that format with indentation

<a name="typeMappers"></a>
### TypeMappers of struct type TypeMappers
Those services are responsible for mapping internal data structures onto different formats data types.

```go
// TypeMappers is container for different data format mappers
type TypeMappers struct {
	// JSON is entity that has ability to map underlying data type into JSON data type
	JSON types.Mapper

	// YAML is entity that has ability to map underlying data type into YAML data type
	YAML types.Mapper

	// GO is entity that has ability to map underlying data type into GO-like data type
	GO types.Mapper
}
```

Each mapper has to implement following interface:
```go
// Mapper is entity that has ability to map data's type into corresponding DataType of given format.
type Mapper interface {
	// Map maps data type.
	Map(data any) DataType
}
```

To replace them with your own implementation use following setters:
```go
// SetJSONTypeMapper sets new type mapper for JSON.
func (apiCtx *APIContext) SetJSONTypeMapper(c types.Mapper) {
	apiCtx.TypeMappers.JSON = c
}

// SetYAMLTypeMapper sets new type mapper for YAML.
func (apiCtx *APIContext) SetYAMLTypeMapper(c types.Mapper) {
	apiCtx.TypeMappers.YAML = c
}

// SetGoTypeMapper sets new type mapper for Go.
func (apiCtx *APIContext) SetGoTypeMapper(c types.Mapper) {
	apiCtx.TypeMappers.GO = c
}
```