Writing this down for next time

- Feature branch -> run tests -> npm publish from branch
- Dev branch -> run tests -> npm publish --tag beta
- master branch -> run tests -> npm dist-tag azure-functions-pack@<version> latest

Note that we don't publish a new version for master, we just promote the previous version.