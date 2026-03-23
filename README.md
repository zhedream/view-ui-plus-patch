# view-patch

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
pnpm install
```

### Compile and Hot-Reload for Development

```sh
pnpm dev
```

### Type-Check, Compile and Minify for Production

```sh
pnpm build
```

### Run Unit Tests with [Vitest](https://vitest.dev/)

```sh
pnpm test:unit
```

### Run End-to-End Tests with [Playwright](https://playwright.dev)

```sh
# Install browsers for the first run
npx playwright install

# When testing on CI, must build the project first
pnpm build

# Runs the end-to-end tests
pnpm test:e2e
# Runs the tests only on Chromium
pnpm test:e2e --project=chromium
# Runs the tests of a specific file
pnpm test:e2e tests/example.spec.ts
# Runs the tests in debug mode
pnpm test:e2e --debug
```

### Lint with [ESLint](https://eslint.org/)

```sh
pnpm lint
```

# 背景

有修改源码的需求：

1. clone view-ui-plus 到本地

2. 修改源码，构建打包

3. 项目中安装 view-ui-plus@1.3.24

4. pnpm patch view-ui-plus@1.3.24

```
pnpm patch view-ui-plus@1.3.24
  ⎿  Patch: You can now edit the package at:

       /home/user/workspace/view-patch/node_modules/.pnpm_patches/view-ui-plus@1.3.24

     To commit your changes, run:

       pnpm patch-commit '/home/user/workspace/view-patch/node_modules/.pnpm_patches/view-ui-plus@1.3.24'
```

5. 把修改源码和构建产物复制到 patch 编辑目录替换

6. 最后 pnpm patch-commit 可生成补丁

7. 删除 node_modules 重新 pnpm i

8. pnpm dev 即可使用打补丁后的库

## 其他

看 package.json 的 main 入口，是源码入口，还是打包产物入口（dist）

如果是产物入口 dist，就需要 clone 构建 dist 替换 dist，patch 源码可不用，但一起 dist 和 源码 一起 patch 更好

如果入口是源码 src， 可不需要 clone 构建 dist
