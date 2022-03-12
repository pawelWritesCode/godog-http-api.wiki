## Creating custom steps

This repository contains only skeleton with low-level methods for testing JSON/YAML API. As you start testing your unique project, most likely you will create new steps matching your business logic. To do so, first, you have to add it in `defs/scenario.go` and later, use it to map it with reg-exp - english sentence in `main_test.go`.

This setup supports you with adding new steps by exposing internal [State's services](https://github.com/pawelWritesCode/gdutils/blob/master/state.go#L18). 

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
            "email": "admin@gmail.com",
            "password": "admin123"
        },
        "headers": {}
    }
    """
    Then the response status code should be 200
    And the response body should have type "JSON"
    And the "JSON" response should have node "access_token"
    And I save from the last response "JSON" node "access_token" as "USER_TOKEN"
```

Quickly, you realize, that each scenario need to contain that steps. You try to figure out how to minimize amount of steps required in each scenario and you come up with idea of writing equivalent high-level step:
```cucumber
Given I log in user with email "admin@gmail.com" and password "admin123" and save its access token in scenario cache as "ADMIN_ACCESS_TOKEN"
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

At this moment, we have pending step. Now, we need to fulfill method body.

First what you want to do is to use `State.TemplateEngine` service to obtain data from possible template values from first and second argument. Some users want to pass fixed email and password, but some may want to generate data, register user with it and then pass template values of new user. For example:
```cucumber
Given I log in user with email "admin@gmail.com" and password "admin123" and ...
Given I log in user with email "{{.RANDOM_EMAIL}}" and password "{{.RANDOM_PASSWORD}}" and ...
``` 
So you have to add following methods to do this task:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.State.TemplateEngine.Replace(emailTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.State.TemplateEngine.Replace(passwordTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}
}
```

Next, you need to send HTTP(s) request. To do so, you use already written method:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.State.TemplateEngine.Replace(emailTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.State.TemplateEngine.Replace(passwordTemplate, s.State.Cache.All())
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
	email, err := s.State.TemplateEngine.Replace(emailTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.State.TemplateEngine.Replace(passwordTemplate, s.State.Cache.All())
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

Now, you only need to save `access_token` node:
```go
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.State.TemplateEngine.Replace(emailTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.State.TemplateEngine.Replace(passwordTemplate, s.State.Cache.All())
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

As last step, don't forget to write short description of your method, so other developers will find working with your code a little bit easier.

```go
// ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs logs in user in my app and save it's access token in provided cacheKey
func (s *Scenario) ILogInUserWithEmailAndPasswordAndSaveItsAccessTokenInScenarioCacheAs(emailTemplate, passwordTemplate, cacheKey string) error {
	email, err := s.State.TemplateEngine.Replace(emailTemplate, s.State.Cache.All())
	if err != nil {
		return err
	}

	password, err := s.State.TemplateEngine.Replace(passwordTemplate, s.State.Cache.All())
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
