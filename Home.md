## Release process

* `git pull --ff-only origin master`
* Update the changelog
* `git commit -a -m 'Updated CHANGELOG'`
* `npm version <major|minor|patch>`
* `npm publish`
* `git push origin master`
* `git push origin v<RELEASE_VERSION>`
* `npm run storybook-deploy`

Then copy the updated changelog in the **slack** channels and move the **Jira** tickets