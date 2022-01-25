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
2. `rm .husky/commit-msg` which runs `commitlint`.

### TailwindCSS
1. `yarn remove prettier-plugin-tailwindcss && yarn remove tailwindcss && yarn remove postcss && yarn remove autoprefixer && yarn remove @tailwindcss/typography && yarn remove @tailwindcss/forms`
2. `rm tailwind.config.js && rm postcss.config.js`
3. remove `import 'tailwindcss/tailwind.css'` from `pages/_app.tsx`

### Markdown (.mdx) Support
1. `yarn remove @mdx-js/loader && yarn remove @next/mdx && yarn remove next-mdx-remote && yarn remove gray-matter`
2. `rm -r content && rm pages/content-example.tsx`
3. remove `withMDX` from `next.config.js`
4. remove `'md', 'mdx'` from pageExtensions property in `next.config.js`
    
   