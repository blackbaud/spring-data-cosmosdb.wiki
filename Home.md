# Blackbaud/spring-data-cosmosdb
This is Blackbaud's fork of [spring-data-cosmosdb](https://github.com/microsoft/spring-data-cosmosdb). If you've come here for information on how to contribute back to the upstream library, look no further!

The reason we have forked the upstream repository is to maintain our own internal code review standards while being able to iterate and get internal feedback. This is v1.0 of this process and we are certainly open to improving it/making it easier to contribute, so please share any ideas you may have on this front!

## So you want to raise a PR to fix/enhance something upstream
### Getting collaborator rights
The first thing is that you will need to be added as a collaborator to the upstream project. Unfortunately the Travis CI breaks if you simply raise a PR from this fork targeting upstream (see discussion in this [issue](https://github.com/microsoft/spring-data-cosmosdb/issues/363)). Since Github doesn't have a simple communication channel, try tagging [sophiaso](https://github.com/sophiaso) in an associated issue or raising a PR from this fork and tagging him directly, asking for collaborator rights.

### Implementing fix/enhancement
1. First clone the two repositories and make sure to add the fork as a remote in your local copy of the upstream: 
```
git clone https://github.com/microsoft/spring-data-cosmosdb
mkdir fork && cd fork && git clone https://github.com/blackbaud/spring-data-cosmosdb
git remote add blackbaud https://github.com/blackbaud/spring-data-cosmosdb
```
After executing the above, if you type `git remote -v` when in the directory of `microsoft/spring-data-cosmosdb`, you should see something like the following:
```
$ git remote -v
blackbaud	git@github.com:blackbaud/spring-data-cosmosdb.git (fetch)
blackbaud	git@github.com:blackbaud/spring-data-cosmosdb.git (push)
origin	git@github.com:microsoft/spring-data-cosmosdb.git (fetch)
origin	git@github.com:microsoft/spring-data-cosmosdb.git (push)
```

2. Implement your changes! You can follow [Microsoft's guide](https://github.com/microsoft/spring-data-cosmosdb/blob/master/HowToContribute.md) to get your local environment ready to build from source. In order to be able to run integration tests, follow the steps outlined [here](https://github.com/blackbaud/spring-data-cosmosdb/pull/1#issue-284694895).

### Raising the PR
1. Raise a PR in the fork to solicit internal feedback. You can tag the @blackbaud/java-internal-tooling team. For now, you _**DO NOT**_ want this PR to be merged. You simply want to collect all feedback, address it, push any changes _back_ to your branch at which point someone will approve your PR. At this point you're ready to raise a PR back in the upstream project!
For anyone reviewing PRs in this fork... _**DO NOT**_ merge the PR!!! If the code submitted meets our internal quality standards and you believe it's ready to be contributed back to Microsoft's own library, simply approve it.

2. Now that your branch has been approved, you can raise a PR against the upstream for Microsoft to review/merge.
```
cd directory/where/you/cloned/microsoft/spring-data-cosmosdb
git fetch blackbaud
git checkout <branch that was approved>
git push origin <branch that was approved>
```
3. Open up a pull request in https://github.com/microsoft/spring-data-cosmosdb. As part of this, you will be required to sign a CLA agreement. A github bot should automatically post in a comment on your PR linking you to said agreement, which you can then sign.
4. Profit
## PR Reviewer Checklist
* Run unit tests `mvn clean test`
* Run integration tests (see below)
* Once all feedback on PR is resolved
 * Approve and close PR, but do not merge
 * Have person who opened PR, open the PR at https://github.com/microsoft/spring-data-cosmosdb
## So you want to run the project's integration tests
NOTE: There is very likely a better way to do this, using command line switches and what-not.  This was quick and easy for someone who's not familiar with maven - if someone gets annoyed with having to update this stuff, please update this doc to a better method.

1. Comment out everything in the setup target in build.xml
2. Update Constants and TestConstants, setting DEFAULT_REQUEST_UNIT = "400" (optional but will cost 10x less than default)
3. Update src/test/application.properties, set
```
cosmosdb.database=testdb-<username> (this is optional but if not set, will result in a new database + set of collections being created on every test run (so $$$).
cosmosdb.uri=<...> - i use https://common-cosmos.documents.azure.com:443/
cosmosdb.key=<...> found in the portal
cosmosdb.connection-string=<..> you shouldn't need both the uri and key but at least at one point, some things used one and some another
```
`mvn -P integration-test-azure clean verify`