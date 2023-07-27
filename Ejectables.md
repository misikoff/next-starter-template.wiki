If a package is not listed below, it can be removed by a simple `yarn remove <package name>`. The instructions detail removing more complex parts of the app.

### ESLint
1. Follow the instructions for removing Prettier
2. Follow the instructions for removing Lint-Staged
3. `yarn remove eslint && yarn remove eslint-config-next`
4. `rm .eslintrc.js`

### Prettier
1. `yarn remove eslint-config-prettier && yarn remove eslint-plugin-prettier && yarn remove prettier && yarn remove prettier-plugin-tailwindcss`
2.  `rm .prettierrc`

### Lint-Staged
1. `yarn remove lint-staged`
2. Remove the `lint-staged` property from `package.json`
3. `rm .husky/pre-commit` which runs `lint-staged`.

### Commitlint
1. `yarn remove @commitlint/cli && yarn remove @commitlint/config-conventional`
2. `rm commitlint.config.js`
3. `rm .husky/commit-msg` which runs `commitlint`.