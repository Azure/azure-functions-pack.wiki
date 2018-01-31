Writing this down for next time

- Feature branch -> run tests
- Dev branch -> run tests -> npm publish --tag next
    - verify with `npm dist-tag ls azure-functions-pack`. Next should reflect your version.
- master branch -> run tests -> `npm dist-tag add azure-functions-pack@<version> latest`

Note that we don't publish a new version for master, we just promote the previous version.