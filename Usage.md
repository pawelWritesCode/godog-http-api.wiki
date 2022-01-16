## Usage:

### First time:

At first **clone repository**
```
git clone https://github.com/pawelWritesCode/godog-example-setup.git
```

Then, **download go packages & godog CLI**. You can do it by

```shell
make download-dependencies
```

Afterwards, `godog` CLI (represented as binary file) will be downloaded to `$GOPATH/bin` directory. This directory should be added to
your [$PATH](https://en.wikipedia.org/wiki/PATH_(variable))! 
You can check whether `godog` CLI is globally available by:

```shell
godog --version
```

Note, that project directory **should not be inside GOPATH** !

Next, create `.env` file by
```shell
make env
```

This file contains godog environment variables. Adjust it to your needs.

Finally, remove unnecessary files and directories ✂ (**run it just once**).

**Warning**: This command removes `.git/`, `.github/`, `bin/`, `assets/`, `.gitignore` and example test suite from `features/` dir. If you want 
to keep any of these (for example if you want to use `features/users_crud.feature` as example for your test suites),
then **do not run this command!**
```shell
make clean
```

![usage gif 1](https://github.com/pawelWritesCode/godog-example-setup/blob/main/assets/gifs/usage_1.gif)

### Regular:

Following commands run from local terminal in main project directory:

##### Running **all tests** directly by `godog` CLI

```
godog
```

##### Running **all tests** from console using **go** binary:

```
go test
```

##### Run **single test** directly by `godog` CLI

```
godog features/users_crud.feature
```

##### Run tests with parallelization (many at once)

```
godog --concurrency=X --format=progress
```
where X is level of concurrency (int)

![usage gif 2](https://github.com/pawelWritesCode/godog-example-setup/blob/main/assets/gifs/usage_2.gif)