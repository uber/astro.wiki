**Releasing a new version**

1. Make sure the CHANGELOG is updated
2. Create and push a new tag named `x.x.x` (following [semver](https://semver.org/))
3. You will need a GitHub Token to publish new release to GitHub. Generate it on [https://github.com/settings/tokens](https://github.com/settings/tokens).
4. Run from your local astro repo:
```
docker run --rm --privileged -v $PWD:/go/src/github.com/uber/astro \
-v /var/run/docker.sock:/var/run/docker.sock \
-w /go/src/github.com/uber/astro -e GITHUB_TOKEN=<your token> \
goreleaser/goreleaser release --rm-dist --skip-validate
``` 
This will publish a new release to GitHub.

**Making and testing changes to the release process based on github actions**

Note: [#60](https://github.com/uber/astro/pull/60) disabled running GitHub Actions as it is currently not supported by Uber billing plan.

1. Make your changes to the [release GitHub action workflow file](https://github.com/uber/astro/actions?workflow=release) and push it to a branch
2. Create a new tag pointing to the tip of the branch (name it: `0.0.0-dev`)
3. Push the tag to trigger the action. The action will use the updated config.
4. Delete the tag after testing (`git tag -d 0.0.0-dev; git push --delete origin 0.0.0-dev`)