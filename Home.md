Welcome to the godog-example-setup wiki!

* [Overview](https://github.com/pawelWritesCode/godog-example-setup/wiki/Overview) - general information about repository,
* [Project structure](https://github.com/pawelWritesCode/godog-example-setup/wiki/Project-structure) - describes folder structure of repository,
* [Setup](https://github.com/pawelWritesCode/godog-example-setup/wiki/Set-up) - guide how to bootstrap repository on your machine,
* [Steps](https://github.com/pawelWritesCode/godog-example-setup/wiki/Steps) - describes each available step and how to use it in tests,
* [Steps debugging](https://github.com/pawelWritesCode/godog-example-setup/wiki/Steps-debugging) - how to debug tests,
* [Steps development](https://github.com/pawelWritesCode/godog-example-setup/wiki/Steps-development) - how to create your custom steps using internal services,
* [Usage](https://github.com/pawelWritesCode/godog-example-setup/wiki/Usage) - how to use repository (run tests).

Properly coded solution and tests proving it are equally important if we aim for reliable code, that is maintanable, easy to understand and modify.

One of mandatory tasks to achieve it, is to find proper tool, which will be used to write tests. 

Godog is one of possibilities. It is implementation of [gherkin](https://cucumber.io/docs/gherkin/) syntax in GoLang. Tests following gherkin syntax are easy to read for anyone, because they are like common, well known sentences.

If developer finds it useful, first task is to read about cucumber/gherkin syntax and [godog](https://github.com/cucumber/godog) documentation to understand basic contepts. Next, framework needs to be bootstraped and developed - for example to test HTTP API. This usually takes time and in the reality it is continuous - never ending process.

And that is why this repository exists. It defines folder structure, bootstrap basic components of framework, gives for free over 40 well documented methods for working with HTTP API over YAML/JSON/XML/HTML/plain text. On top of that, framework is developed with debugging in mind, to help anyone write reliable tests. Also repository contain binary with example API server and tests written for it (and for other publicly available APIs). 

To understand this repository start with `Overview` and `Project structure` sections. Next move to `Setup` and try to follow steps to get your local copy. Afterwards read `Usage` section, to run tests and prove you can work with them. Finally, read `Steps` to familiarize yourself with available steps, how to debug them through `Steps debugging` and `Steps development` to understand how to create your own custom steps.