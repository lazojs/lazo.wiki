Below are the steps for releasing a new version of Lazo.

1. Bump version in `package.json` following [http://semver.org/](http://semver.org/) guidelines.
2. [Tag release](https://github.com/walmartlabs/lazojs/releases/new) using version set in `package.json` and add release notes based on commits since the [last release](https://github.com/walmartlabs/lazojs/releases)
3. Pull Lazo master in local repo
4. `npm publish` from local repo
5. Verify the release on [npmjs.org](https://www.npmjs.org/package/lazo)
6. Tweet release announcement using [Lazo Twitter account](https://twitter.com/lazojs)
