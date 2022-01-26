
#### Clone repository

```
git clone https://github.com/pawelWritesCode/godog-example-setup.git
```
Note, that cloned repository **should not be inside GOPATH** (type `go env` to see value of `GOPATH`)!

#### Download go packages & godog CLI

```shell
make download-dependencies
```

Afterwards, `godog` CLI (represented as binary file) will be downloaded to `$GOPATH/bin` directory. This directory should be added to
your [$PATH](https://en.wikipedia.org/wiki/PATH_(variable))! 
You can check whether `godog` CLI is globally available by:

```shell
godog --version
```

#### Create .env file

```shell
make env
```

This file contains godog environment variables. Adjust it to your needs.

#### ✂ Remove unnecessary files and directories

**Warning**: If you play with repo for first time, see Wiki's `Usage` section first!

**Warning**: This command removes `.git/`, `.github/`, `bin/`, `assets/`, `.gitignore` and example test suites from `features/` dir. If you want to keep any of these (for example, you want to keep example tests to examine how provided steps works),
then **do not run this command!**
```shell
make clean
```

![usage gif 1](https://github.com/pawelWritesCode/godog-example-setup/blob/main/assets/gifs/usage_1.gif)
