## Update to Laravel Version 5.3

The Laravel Framework doesn't follow semantic versioning. Most probably version `5.3` will bring breaking changes. So any service provider based on the framework must also follow this convention, since this new version has not been released yet, some of these things will likely change.

#### Update composer dependencies.
After cloning the repo, checkout to the `master` branch. On the `composer.json` file, change the framework dependencies to `5.3.*`.
```json
"illuminate/support": "5.3.*",
"illuminate/console": "5.3.*",
"illuminate/filesystem": "5.3.*"
```

The minimum php version will be `5.6.4`.
```json
"php": ">=5.6.4",
```

Update testbench to `3.3.*`
```json
"orchestra/testbench": "3.3.*"
```

Update dependencies
```bash
composer update
```

#### Create next version branch
After pushing your changes to `master` create a new branch `1.3` based on it and make it the default. Now any future fixes or patches for this specific version should be done on this `1.3` branch. Any future work for the next Laravel version (`5.4` or `6.0`) will be done on `master` and repeat this same process.

#### Make release on GitHub
- Make the `1.3.0` [release](https://github.com/Nobox/lazy-strings-laravel/releases) on GitHub.
- You can also update the `CHANGELOG.md` file with the update notes if you'd like.




