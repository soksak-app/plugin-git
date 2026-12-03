# Changelog

[한국어](CHANGELOG.ko.md)

- G6: Version 0.0.3 is released.
- G7: `@soksak/plugin-api` comes from the release file of core v0.0.61, which accepts the `maker` field of `plugin.json`.
- G8: The engine range is `^0.0.61`, the first core that reads the `maker` field, because core 0.0.60 refuses a manifest with a member its table does not list.
- G6: The version is 0.0.3, which releases the `maker` field of `plugin.json` for the registry format 4 build, which reads it from the newest listed version.
- G5: The package.json repository field is https://github.com/soksak-app/plugin-git, the form that the registry requires.
- F1250-6: `plugin.json` declares `maker` as `soksak`, the publisher of the release organisation.
- G4: The version is 0.0.2, so the release run publishes G3.
- G3: The page `status.html` take the text, line and error colors from the theme tokens `--fg`, `--edge` and `--fail` instead of a palette of the system color scheme, so a dark window draws them light on its dark card.
- G2: The workflows `ci.yml` and `release.yml` test, check and release the plugin; the version is 0.0.1.
- G1: The repository has the git section `git.status`, the programs of git and xcode-select, the commands `git.install`, `git.init` and `git.check`, the status `git.state`, the three buttons of the section and the state rules of `ui/git-state.js`, with tests in `test/git-state.test.mjs` and `test/manifest-shape.test.mjs`. `git init` runs only from its button. The plugin requires core 0.0.53 (F1152).
