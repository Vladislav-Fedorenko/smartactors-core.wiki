### 0. Fork [smartactors-core repository](https://github.com/SmartTools/smartactors-core).
### 1. Branch from develop.
### 2. Make your changes. Don't forget about unit tests.
### 3. Update version of changed features and all actors inside ones.
Pay attention that versions of feature and actors inside one should matches.

* Update the feature version using following command.
```
$ das ufv -fn <FeatureName> -v <new-version>
```
* Update version of actors inside the feature using following command.
```
$ das uav -fn <FeatureName> -an all -v <new-version> 
```
* Update plugins version manually.

### 4. Test all changes, make sure that building or the project works without errors.
### 5. Push changes to your repository.
### 6. Create pull request from "fork-repo:your-branch" to "base repo:develop". Describe in details what you have done so they could easier.
### 7. Notify reviewers about your PR in PR-comment, in slack, email or somewhere else.
### 8. After approving and merging the PR, add this feature to version 0.7.0 by following the instructions ["How to contribute to version 0.7.0"](https://github.com/Vladislav-Fedorenko/smartactors-core/wiki/How-to-contribute-to-0.7.0)