Welcome to the grails-cucumber wiki!

## What's this? ##
grails-cucumber is a [Grails][] plugin for [Cucumber][] based on [Cucumber-JVM][]. Cucumber-JVM
is the JVM implementation of cucumber with support for many JVM languages.

[grails]: http://grails.org
[cucumber]: http://cukes.info
[cucumber-jvm]: https://github.com/cucumber/cucumber-jvm

see [README.md](http://github.com/hauner/grails-cucumber) or the documentation below for more details.

## Documentation ##

* [[Plugin Guide]]

### Articles

(from newest to oldest...)

* [Grails: Using fork mode with grails-cucumber plugin](http://softnoise.wordpress.com/2014/06/29/grails-using-fork-mode-with-grails-cucumber-plugin/)
* [Grails: Cucumber with HTTPBuilder & RemoteControl](http://softnoise.wordpress.com/2014/01/27/grails-cucumber-with-httpbuilder-remotecontrol/)
* [Grails & Cucumber: Compiled Steps](http://softnoise.wordpress.com/2013/05/20/grails-grails-cucumber-and-compiled-steps/)
* [Cucumber & Grails: Transaction Rollback](http://softnoise.wordpress.com/2012/05/28/cucumber-grails-transaction-rollback/)
* [[Testing Grails with Cucumber and Geb]]
* [[Automating Specification with Cucumber and Grails]]

The full code of the examples used in the above articles can be found [here](https://github.com/hauner/grails-cucumber/tree/master/test/projects). The examples use the plugin as an inline plugin. So you should pull the repository from the root or you have to adjust `BuildConfig.groovy` to explicitly load the plugin.

All examples have been updated to run with version 0.11.0 of the plugin and grails 2.3.7. So the code will probably not match to 100 percent to what is described in the (older) articles.