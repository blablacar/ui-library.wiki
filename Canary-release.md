When you want to test a release of ui-library without publish a final version, you can deploy a canary release.

In order to do that, run the following command in your ui-library folder. 

```sh
npm run publish-canary
```

This will publish a release on npm with the format `0.0.0-<hash-commit>`. The release is flagged as a canary release in order to warn users of the unstable status.

