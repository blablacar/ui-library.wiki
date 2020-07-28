> Releasing BlaBlaCar UI-Library is a task for maintainers (@blablacar/spa)

## Be up-to-date
First of all, go on `master` branch
```
git checkout master
```

Get `master` up-to-date
```
git pull --ff-only origin master
```

Create a release branch
```
git checkout -b release/<VERSION_NUMBER> 
```
Where VERSION_NUMBER is the new version you want to release (see below) e.g. '8.7.0'


## Changelog
You should have something like that in the `CHANGELOG.md`
```
# Unreleased
- [FIX 1]...
- [FIX 2]...
- [NEW FEATURE]...

# v0.X.X (XX/XX/2018)
- [...]...

```
Update the changelog with replacing `Unreleased` with the version you're going to publish and don't forget to put the date within `()` just after. And put back an `Unreleased` section on top.
```
# Unreleased
- [...]

# v0.X.X (XX/XX/2018)
- [FIX 1]...
- [FIX 2]...
- [NEW FEATURE]...

# v0.X.X (XX/XX/2018)
- [...]...

```

Commit the updated changelog
```
git commit -am "Changelog updated"
```

## Semver versioning
Then use this
```
npm version <major|minor|patch>
```
This will create a new commit with the version update in `package.json`.
We follow [semver 2.0](https://semver.org/)

- `major` version when you make incompatible API changes,
- `minor` version when you add functionality in a backwards compatible manner,
- `patch` version when you make backwards compatible bug fixes.

> If you are looking for a canary release, follow the [instructions](https://github.com/blablacar/ui-library/wiki/Canary-release) 

## Push everything
Push the **release** branch and its commits _(Updated changelog and New version)_

```
git push origin release/<VERSION_NUMBER>
```

Also, push the version (the new tag that has been created)
```
git push origin v<VERSION_NUMBER>

OR

git push --tags
```

## Create the Pull Request & Merge

Create the Pull Request & Merge. Once it's merged, then you are able to **publish** a new version.

```
npm publish
```

To check if the new version has been deployed goes to [npm registry](https://www.npmjs.com/package/@blablacar/ui-library)

## Publish the Release on GH (optional)
You can create a release on GitHub by visiting [Releases Page](https://github.com/blablacar/ui-library/releases/new)
- **Name** it with the version `vX.X.X` and pick the right **tag**
- **Highlight** what has changed on this version _(basically copy/paste this part of the changelog.md file)_


## Storybook
And, lastly, update the static Storybook
```
npm run storybook-deploy
```

## Don't forget
Copy the changelog of the version you published to the right **Slack channels** to inform people and move the **Jira tickets** to Done