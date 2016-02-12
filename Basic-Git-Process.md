## Branch Management

* master shall contain production ready code
    * **_NO DEVELOPMENT SHOULD BE DONE ON MASTER UNDER ANY CIRCUMSTANCES_**
* beta shall contain code that is to be tested for the next release
    * Note: All these names are subject for discussion, we can change them as we please in this early phase
* Each contributor must create their own development branch "devname_development"
    * Example: Steve will develop on a branch named "steve_development"
    * Each developer branch should be kept in sync with the beta branch
        * Make sure you do a git pull/merge from beta regularly
* New features/development should be done on a separate branch "feature_descriptiveTitle". These feature branches should be branched from the developer's development branch.
    * Not all feature branches need to be uploaded to the repository. Let's say that only features with a ticket assigned to them from the Issue Tracker are required to be uploaded.

## Release Process

* As features are completed, merge them into the developer branch
* Each developer will test for functionality in their developer branch.
* Merge developer branch into the beta branch for integration testing
* Once all developer branches are merged into the beta branch, tag the commit as "Beta_Release_version"
* Once integration/beta testing is complete, merge the beta branch into master. Tag the commit as "Release_version"

## Commit Message Style

* Let's try to follow the guide described on this page: http://chris.beams.io/posts/git-commit/
* **_BRIEFLY_** summarize the commit in a subject line in 50 characters or less
* The body of the message should contain a more detailed explanation of _what_ and _how_
* The body should be separated from the subject line by a blank space. Keep each line in the body to 72 characters.