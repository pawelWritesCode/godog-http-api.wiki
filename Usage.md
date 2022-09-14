### Usage:

If you play with repo for first time, run test server suitable for your architecture from `assets/test_server/bin/` dir.


Following commands run from local terminal in main project directory:


##### Running **all tests** directly by `godog` CLI

```
godog run
```

##### Running **all tests** using **go** binary

```
go test
```

##### Run **single test** directly by `godog` CLI

```
godog run features/test_server/json/create.feature
```

##### Run tests with parallelization (many at once)

```
godog run --concurrency=X --format=progress
```
where X is level of concurrency (int)

![usage gif 2](https://github.com/pawelWritesCode/godog-example-setup/blob/main/assets/gifs/usage_2.gif)