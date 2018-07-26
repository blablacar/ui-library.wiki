UI library
==========

## Release process

* `git pull --ff-only origin master`
* Update the changelog
* `npm version <major|minor|patch>`
* `npm publish`
* `git push origin master`
* `npm run storybook-deploy`

Then copy the updated changelog in the slack channels and move the Jira tickets