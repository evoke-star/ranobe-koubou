# 开源组件与第三方材料清单

适用版本：1.12.9；生成日期：2026-11-29。

本清单根据当前 `package-lock.json` 与本机已安装包的许可证元数据整理。下列清单包括运行、构建和可选平台依赖，不代表所有条目均被打入 APK；许可标识是索引，不能代替所需的原版权及许可原文。没有进行逐份素材或每个依赖文件的法律审计。

## 应用和移植来源

组合应用及书架移植代码：**GPL-3.0-or-later**。完整文本见 `LICENSE` / `GPL-3.0.txt`。保留 `UPSTREAM_NOTICE.txt`、`UPSTREAM_NOTICE`、`UPSTREAM_LICENSE` 与 `upstream-reference/` 原文。

立体书架来自 [kyougoto/Wenku8_Flutter](https://github.com/kyougoto/Wenku8_Flutter/tree/104ec2ee76d42e4cd1c14575e650ac44d2f20c9b)，固定版本 `104ec2ee76d42e4cd1c14575e650ac44d2f20c9b`。上游原始 GPL-2.0-or-later 声明与组合发行 GPL v3 的 NOTICE 一并保留。原 NOTICE 提及的 JNI、语音、Flutter 字体等不代表均已移植至本应用。

## 独立词库和字体

- ECDICT 英汉精选词库：MIT；Copyright (c) 2025 Linwei；固定版本 `39cfb9672c0906b63569e0453c2e6abfb9ab182a`。参见 `THIRD_PARTY_ENGLISH_DICTIONARY.md` 与 `licenses/ECDICT-MIT.txt`。
- 日中精选词库：中文维基词典贡献者；Kaikki.org / Wiktextract（Tatu Ylönen 等）提取整理；2026-11-01 dump、2026-11-02 提取、本应用 2026-11-27 筛选改编。独立数据按 CC BY-SA 4.0 分发，保留 `licenses/JAPANESE_DICTIONARY_NOTICE.md`、`licenses/CC-BY-SA-4.0.txt` 及元数据；逐词来源与作者历史链接由词头确定。
- 本版字体使用本机字体栈；未因上游声明而取得或声称取得上游字体的再次分发权。新增随包字体须另附相应许可。
- 用户书籍、动漫封面、海报、参考图、开屏和背景等素材不是 npm 依赖，也不会因代码采用 GPL 自动获得再分发授权。现有展示素材的公开发布权利未逐项核验，发行前须确认授权或替换。

## 直接依赖（当前锁定版本）

`package.json` 将运行与构建依赖统一列于 devDependencies；此处按原结构列出，不将其误作全部仅构建使用。

| 包 | 锁定版本 | 许可元数据 |
| --- | --- | --- |
| @capacitor/android | 6.2.4 | MIT |
| @capacitor/app | 6.0.3 | MIT |
| @capacitor/cli | 6.2.4 | MIT |
| @capacitor/core | 6.2.4 | MIT |
| @capacitor/filesystem | 6.0.4 | MIT |
| @capacitor/share | 6.0.4 | MIT |
| @capacitor/status-bar | 6.0.3 | MIT |
| @types/react | 19.3.1 | MIT |
| @types/react-dom | 19.3.0 | MIT |
| @vitejs/plugin-react | 4.7.0 | MIT |
| fflate | 0.8.3 | MIT |
| opencc-js | 1.4.2 | MIT AND Apache-2.0 |
| react | 19.3.1 | MIT |
| react-dom | 19.3.1 | MIT |
| typescript | 5.9.3 | Apache-2.0 |
| vite | 6.4.6 | MIT |
| vite-plugin-singlefile | 2.3.4 | MIT |
| zustand | 5.1.0 | MIT |

Capacitor 原始许可文本另见 `licenses/CAPACITOR-NOTICES.txt`。React / React DOM / Zustand / fflate 等的原版权及完整许可须随实际再分发材料保留；opencc-js 的 MIT 与 Apache-2.0 材料不能只保留其中一项。

## 完整锁定依赖索引

共 230 个锁定安装位置，包含同名不同版本与不同平台的可选包。

| 包 | 版本 | 许可元数据 | 安装位置 |
| --- | --- | --- | --- |
| @babel/code-frame | 7.29.7 | MIT | `node_modules/@babel/code-frame` |
| @babel/compat-data | 7.29.7 | MIT | `node_modules/@babel/compat-data` |
| @babel/core | 7.29.13 | MIT | `node_modules/@babel/core` |
| @babel/generator | 7.29.15 | MIT | `node_modules/@babel/generator` |
| @babel/helper-compilation-targets | 7.29.13 | MIT | `node_modules/@babel/helper-compilation-targets` |
| @babel/helper-globals | 7.29.7 | MIT | `node_modules/@babel/helper-globals` |
| @babel/helper-module-imports | 7.29.7 | MIT | `node_modules/@babel/helper-module-imports` |
| @babel/helper-module-transforms | 7.29.14 | MIT | `node_modules/@babel/helper-module-transforms` |
| @babel/helper-plugin-utils | 7.29.7 | MIT | `node_modules/@babel/helper-plugin-utils` |
| @babel/helper-string-parser | 7.29.15 | MIT | `node_modules/@babel/helper-string-parser` |
| @babel/helper-validator-identifier | 7.29.7 | MIT | `node_modules/@babel/helper-validator-identifier` |
| @babel/helper-validator-option | 7.29.7 | MIT | `node_modules/@babel/helper-validator-option` |
| @babel/helpers | 7.29.15 | MIT | `node_modules/@babel/helpers` |
| @babel/parser | 7.29.15 | MIT | `node_modules/@babel/parser` |
| @babel/plugin-transform-react-jsx-self | 7.29.7 | MIT | `node_modules/@babel/plugin-transform-react-jsx-self` |
| @babel/plugin-transform-react-jsx-source | 7.29.7 | MIT | `node_modules/@babel/plugin-transform-react-jsx-source` |
| @babel/template | 7.29.7 | MIT | `node_modules/@babel/template` |
| @babel/traverse | 7.29.15 | MIT | `node_modules/@babel/traverse` |
| @babel/types | 7.29.15 | MIT | `node_modules/@babel/types` |
| @capacitor/android | 6.2.4 | MIT | `node_modules/@capacitor/android` |
| @capacitor/app | 6.0.3 | MIT | `node_modules/@capacitor/app` |
| @capacitor/cli | 6.2.4 | MIT | `node_modules/@capacitor/cli` |
| @capacitor/core | 6.2.4 | MIT | `node_modules/@capacitor/core` |
| @capacitor/filesystem | 6.0.4 | MIT | `node_modules/@capacitor/filesystem` |
| @capacitor/share | 6.0.4 | MIT | `node_modules/@capacitor/share` |
| @capacitor/status-bar | 6.0.3 | MIT | `node_modules/@capacitor/status-bar` |
| @esbuild/aix-ppc64 | 0.25.12 | MIT | `node_modules/@esbuild/aix-ppc64` |
| @esbuild/android-arm | 0.25.12 | MIT | `node_modules/@esbuild/android-arm` |
| @esbuild/android-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/android-arm64` |
| @esbuild/android-x64 | 0.25.12 | MIT | `node_modules/@esbuild/android-x64` |
| @esbuild/darwin-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/darwin-arm64` |
| @esbuild/darwin-x64 | 0.25.12 | MIT | `node_modules/@esbuild/darwin-x64` |
| @esbuild/freebsd-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/freebsd-arm64` |
| @esbuild/freebsd-x64 | 0.25.12 | MIT | `node_modules/@esbuild/freebsd-x64` |
| @esbuild/linux-arm | 0.25.12 | MIT | `node_modules/@esbuild/linux-arm` |
| @esbuild/linux-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/linux-arm64` |
| @esbuild/linux-ia32 | 0.25.12 | MIT | `node_modules/@esbuild/linux-ia32` |
| @esbuild/linux-loong64 | 0.25.12 | MIT | `node_modules/@esbuild/linux-loong64` |
| @esbuild/linux-mips64el | 0.25.12 | MIT | `node_modules/@esbuild/linux-mips64el` |
| @esbuild/linux-ppc64 | 0.25.12 | MIT | `node_modules/@esbuild/linux-ppc64` |
| @esbuild/linux-riscv64 | 0.25.12 | MIT | `node_modules/@esbuild/linux-riscv64` |
| @esbuild/linux-s390x | 0.25.12 | MIT | `node_modules/@esbuild/linux-s390x` |
| @esbuild/linux-x64 | 0.25.12 | MIT | `node_modules/@esbuild/linux-x64` |
| @esbuild/netbsd-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/netbsd-arm64` |
| @esbuild/netbsd-x64 | 0.25.12 | MIT | `node_modules/@esbuild/netbsd-x64` |
| @esbuild/openbsd-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/openbsd-arm64` |
| @esbuild/openbsd-x64 | 0.25.12 | MIT | `node_modules/@esbuild/openbsd-x64` |
| @esbuild/openharmony-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/openharmony-arm64` |
| @esbuild/sunos-x64 | 0.25.12 | MIT | `node_modules/@esbuild/sunos-x64` |
| @esbuild/win32-arm64 | 0.25.12 | MIT | `node_modules/@esbuild/win32-arm64` |
| @esbuild/win32-ia32 | 0.25.12 | MIT | `node_modules/@esbuild/win32-ia32` |
| @esbuild/win32-x64 | 0.25.12 | MIT | `node_modules/@esbuild/win32-x64` |
| @ionic/cli-framework-output | 2.2.8 | MIT | `node_modules/@ionic/cli-framework-output` |
| @ionic/utils-array | 2.1.5 | MIT | `node_modules/@ionic/utils-array` |
| @ionic/utils-fs | 3.1.6 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/@ionic/utils-fs` |
| @ionic/utils-fs | 3.1.7 | MIT | `node_modules/@ionic/utils-fs` |
| @ionic/utils-object | 2.1.5 | MIT | `node_modules/@ionic/utils-object` |
| @ionic/utils-process | 2.1.10 | MIT | `node_modules/@ionic/utils-process` |
| @ionic/utils-stream | 3.1.5 | MIT | `node_modules/@ionic/utils-stream` |
| @ionic/utils-subprocess | 2.1.11 | MIT | `node_modules/@ionic/utils-subprocess` |
| @ionic/utils-terminal | 2.3.3 | MIT | `node_modules/@ionic/utils-process/node_modules/@ionic/utils-terminal` |
| @ionic/utils-terminal | 2.3.3 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/@ionic/utils-terminal` |
| @ionic/utils-terminal | 2.3.5 | MIT | `node_modules/@ionic/utils-terminal` |
| @jridgewell/gen-mapping | 0.3.13 | MIT | `node_modules/@jridgewell/gen-mapping` |
| @jridgewell/remapping | 2.3.5 | MIT | `node_modules/@jridgewell/remapping` |
| @jridgewell/resolve-uri | 3.1.3 | MIT | `node_modules/@jridgewell/resolve-uri` |
| @jridgewell/sourcemap-codec | 1.6.0 | MIT | `node_modules/@jridgewell/sourcemap-codec` |
| @jridgewell/trace-mapping | 0.3.31 | MIT | `node_modules/@jridgewell/trace-mapping` |
| @rolldown/pluginutils | 1.0.0-beta.27 | MIT | `node_modules/@rolldown/pluginutils` |
| @rollup/rollup-android-arm-eabi | 4.68.8 | MIT | `node_modules/@rollup/rollup-android-arm-eabi` |
| @rollup/rollup-android-arm64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-android-arm64` |
| @rollup/rollup-android-x64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-android-x64` |
| @rollup/rollup-darwin-arm64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-darwin-arm64` |
| @rollup/rollup-darwin-x64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-darwin-x64` |
| @rollup/rollup-freebsd-arm64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-freebsd-arm64` |
| @rollup/rollup-freebsd-x64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-freebsd-x64` |
| @rollup/rollup-linux-arm-gnueabihf | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-arm-gnueabihf` |
| @rollup/rollup-linux-arm-musleabihf | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-arm-musleabihf` |
| @rollup/rollup-linux-arm64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-arm64-gnu` |
| @rollup/rollup-linux-arm64-musl | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-arm64-musl` |
| @rollup/rollup-linux-loong64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-loong64-gnu` |
| @rollup/rollup-linux-loong64-musl | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-loong64-musl` |
| @rollup/rollup-linux-ppc64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-ppc64-gnu` |
| @rollup/rollup-linux-ppc64-musl | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-ppc64-musl` |
| @rollup/rollup-linux-riscv64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-riscv64-gnu` |
| @rollup/rollup-linux-riscv64-musl | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-riscv64-musl` |
| @rollup/rollup-linux-s390x-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-s390x-gnu` |
| @rollup/rollup-linux-x64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-x64-gnu` |
| @rollup/rollup-linux-x64-musl | 4.68.8 | MIT | `node_modules/@rollup/rollup-linux-x64-musl` |
| @rollup/rollup-openbsd-x64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-openbsd-x64` |
| @rollup/rollup-openharmony-arm64 | 4.68.8 | MIT | `node_modules/@rollup/rollup-openharmony-arm64` |
| @rollup/rollup-win32-arm64-msvc | 4.68.8 | MIT | `node_modules/@rollup/rollup-win32-arm64-msvc` |
| @rollup/rollup-win32-ia32-msvc | 4.68.8 | MIT | `node_modules/@rollup/rollup-win32-ia32-msvc` |
| @rollup/rollup-win32-x64-gnu | 4.68.8 | MIT | `node_modules/@rollup/rollup-win32-x64-gnu` |
| @rollup/rollup-win32-x64-msvc | 4.68.8 | MIT | `node_modules/@rollup/rollup-win32-x64-msvc` |
| @types/babel__core | 7.20.5 | MIT | `node_modules/@types/babel__core` |
| @types/babel__generator | 7.27.0 | MIT | `node_modules/@types/babel__generator` |
| @types/babel__template | 7.4.4 | MIT | `node_modules/@types/babel__template` |
| @types/babel__traverse | 7.28.0 | MIT | `node_modules/@types/babel__traverse` |
| @types/estree | 1.0.10 | MIT | `node_modules/@types/estree` |
| @types/fs-extra | 8.1.5 | MIT | `node_modules/@ionic/utils-fs/node_modules/@types/fs-extra` |
| @types/fs-extra | 8.1.5 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/@types/fs-extra` |
| @types/node | 22.20.7 | MIT | `node_modules/@types/node` |
| @types/react | 19.3.1 | MIT | `node_modules/@types/react` |
| @types/react-dom | 19.3.0 | MIT | `node_modules/@types/react-dom` |
| @types/slice-ansi | 4.0.0 | MIT | `node_modules/@types/slice-ansi` |
| @vitejs/plugin-react | 4.7.0 | MIT | `node_modules/@vitejs/plugin-react` |
| @xmldom/xmldom | 0.8.15 | MIT | `node_modules/@xmldom/xmldom` |
| ansi-regex | 5.0.1 | MIT | `node_modules/ansi-regex` |
| ansi-styles | 4.3.0 | MIT | `node_modules/ansi-styles` |
| astral-regex | 2.0.0 | MIT | `node_modules/astral-regex` |
| at-least-node | 1.0.0 | ISC | `node_modules/at-least-node` |
| balanced-match | 1.0.2 | MIT | `node_modules/@capacitor/cli/node_modules/balanced-match` |
| base64-js | 1.5.1 | MIT | `node_modules/base64-js` |
| baseline-browser-mapping | 2.11.39 | Apache-2.0 | `node_modules/baseline-browser-mapping` |
| big-integer | 1.6.52 | Unlicense | `node_modules/big-integer` |
| bplist-parser | 0.3.2 | MIT | `node_modules/bplist-parser` |
| brace-expansion | 2.1.8 | MIT | `node_modules/@capacitor/cli/node_modules/brace-expansion` |
| browserslist | 4.29.6 | MIT | `node_modules/browserslist` |
| buffer-crc32 | 0.2.13 | MIT | `node_modules/buffer-crc32` |
| caniuse-lite | 1.0.30001828 | CC-BY-4.0 | `node_modules/caniuse-lite` |
| chownr | 2.0.0 | ISC | `node_modules/@capacitor/cli/node_modules/chownr` |
| color-convert | 2.0.1 | MIT | `node_modules/color-convert` |
| color-name | 1.1.4 | MIT | `node_modules/color-name` |
| commander | 9.5.0 | MIT | `node_modules/@capacitor/cli/node_modules/commander` |
| convert-source-map | 2.0.0 | MIT | `node_modules/convert-source-map` |
| cross-spawn | 7.0.6 | MIT | `node_modules/cross-spawn` |
| csstype | 3.2.4 | MIT | `node_modules/csstype` |
| debug | 4.4.3 | MIT | `node_modules/debug` |
| define-lazy-prop | 2.0.0 | MIT | `node_modules/define-lazy-prop` |
| electron-to-chromium | 1.5.493 | ISC | `node_modules/electron-to-chromium` |
| elementtree | 0.1.7 | Apache-2.0 | `node_modules/elementtree` |
| emoji-regex | 8.0.0 | MIT | `node_modules/emoji-regex` |
| env-paths | 2.2.1 | MIT | `node_modules/env-paths` |
| esbuild | 0.25.12 | MIT | `node_modules/esbuild` |
| escalade | 3.2.0 | MIT | `node_modules/escalade` |
| fd-slicer | 1.1.0 | MIT | `node_modules/fd-slicer` |
| fdir | 6.5.0 | MIT | `node_modules/fdir` |
| fflate | 0.8.3 | MIT | `node_modules/fflate` |
| fs-extra | 9.1.0 | MIT | `node_modules/@ionic/utils-fs/node_modules/fs-extra` |
| fs-extra | 9.1.0 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/fs-extra` |
| fs-minipass | 2.1.0 | ISC | `node_modules/fs-minipass` |
| fs.realpath | 1.0.0 | ISC | `node_modules/fs.realpath` |
| fsevents | 2.3.3 | MIT | `node_modules/fsevents` |
| gensync | 1.0.0-beta.2 | MIT | `node_modules/gensync` |
| glob | 9.3.5 | ISC | `node_modules/@capacitor/cli/node_modules/glob` |
| graceful-fs | 4.2.12 | BlueOak-1.0.0 | `node_modules/graceful-fs` |
| inherits | 2.0.4 | ISC | `node_modules/inherits` |
| ini | 4.1.3 | ISC | `node_modules/ini` |
| is-docker | 2.2.1 | MIT | `node_modules/is-docker` |
| is-fullwidth-code-point | 3.0.0 | MIT | `node_modules/is-fullwidth-code-point` |
| is-wsl | 2.2.0 | MIT | `node_modules/is-wsl` |
| isexe | 2.0.0 | ISC | `node_modules/cross-spawn/node_modules/isexe` |
| js-tokens | 4.0.0 | MIT | `node_modules/js-tokens` |
| jsesc | 3.1.0 | MIT | `node_modules/jsesc` |
| json5 | 2.2.3 | MIT | `node_modules/json5` |
| jsonfile | 6.2.1 | MIT | `node_modules/@ionic/utils-fs/node_modules/jsonfile` |
| jsonfile | 6.2.1 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/jsonfile` |
| kleur | 3.0.3 | MIT | `node_modules/prompts/node_modules/kleur` |
| kleur | 4.1.5 | MIT | `node_modules/kleur` |
| lru-cache | 10.4.3 | ISC | `node_modules/path-scurry/node_modules/lru-cache` |
| lru-cache | 5.1.1 | ISC | `node_modules/lru-cache` |
| minimatch | 8.0.7 | ISC | `node_modules/@capacitor/cli/node_modules/minimatch` |
| minipass | 3.3.6 | ISC | `node_modules/@capacitor/cli/node_modules/minizlib/node_modules/minipass` |
| minipass | 3.3.6 | ISC | `node_modules/fs-minipass/node_modules/minipass` |
| minipass | 4.2.8 | ISC | `node_modules/@capacitor/cli/node_modules/minipass` |
| minipass | 5.0.0 | ISC | `node_modules/@capacitor/cli/node_modules/tar/node_modules/minipass` |
| minipass | 7.1.3 | BlueOak-1.0.0 | `node_modules/minipass` |
| minizlib | 2.1.2 | MIT | `node_modules/@capacitor/cli/node_modules/minizlib` |
| mkdirp | 1.0.4 | MIT | `node_modules/@capacitor/cli/node_modules/mkdirp` |
| ms | 2.1.3 | MIT | `node_modules/ms` |
| nanoid | 3.3.20 | MIT | `node_modules/nanoid` |
| native-run | 2.1.0 | MIT | `node_modules/native-run` |
| node-releases | 2.0.65 | MIT | `node_modules/node-releases` |
| open | 8.4.2 | MIT | `node_modules/open` |
| opencc-js | 1.4.2 | MIT AND Apache-2.0 | `node_modules/opencc-js` |
| path-key | 3.1.1 | MIT | `node_modules/path-key` |
| path-scurry | 1.11.1 | BlueOak-1.0.0 | `node_modules/path-scurry` |
| pend | 1.2.0 | MIT | `node_modules/pend` |
| picocolors | 1.1.1 | ISC | `node_modules/picocolors` |
| picomatch | 4.0.7 | MIT | `node_modules/picomatch` |
| plist | 3.1.0 | MIT | `node_modules/plist` |
| postcss | 8.5.33 | MIT | `node_modules/postcss` |
| prompts | 2.4.2 | MIT | `node_modules/prompts` |
| react | 19.3.1 | MIT | `node_modules/react` |
| react-dom | 19.3.1 | MIT | `node_modules/react-dom` |
| react-refresh | 0.17.0 | MIT | `node_modules/react-refresh` |
| readable-stream | 3.6.2 | MIT | `node_modules/through2/node_modules/readable-stream` |
| rimraf | 4.4.1 | ISC | `node_modules/@capacitor/cli/node_modules/rimraf` |
| rollup | 4.68.8 | MIT | `node_modules/rollup` |
| safe-buffer | 5.1.2 | MIT | `node_modules/safe-buffer` |
| sax | 1.1.4 | ISC | `node_modules/elementtree/node_modules/sax` |
| sax | 1.6.1 | BlueOak-1.0.0 | `node_modules/sax` |
| scheduler | 0.28.0 | MIT | `node_modules/scheduler` |
| semver | 6.3.2 | ISC | `node_modules/semver` |
| semver | 7.8.6 | ISC | `node_modules/@capacitor/cli/node_modules/semver` |
| shebang-command | 2.0.0 | MIT | `node_modules/shebang-command` |
| shebang-regex | 3.0.0 | MIT | `node_modules/shebang-regex` |
| signal-exit | 3.0.7 | ISC | `node_modules/signal-exit` |
| sisteransi | 1.0.5 | MIT | `node_modules/sisteransi` |
| slice-ansi | 4.0.0 | MIT | `node_modules/slice-ansi` |
| source-map-js | 1.2.4 | BSD-3-Clause | `node_modules/source-map-js` |
| split2 | 4.2.0 | ISC | `node_modules/split2` |
| string-width | 4.2.3 | MIT | `node_modules/string-width` |
| string_decoder | 1.1.1 | MIT | `node_modules/string_decoder` |
| strip-ansi | 6.0.1 | MIT | `node_modules/strip-ansi` |
| tar | 6.2.1 | ISC | `node_modules/@capacitor/cli/node_modules/tar` |
| through2 | 4.0.2 | MIT | `node_modules/through2` |
| tinyglobby | 0.2.17 | MIT | `node_modules/tinyglobby` |
| tree-kill | 1.2.2 | MIT | `node_modules/tree-kill` |
| tslib | 2.9.1 | 0BSD | `node_modules/tslib` |
| typescript | 5.9.3 | Apache-2.0 | `node_modules/typescript` |
| undici-types | 6.21.0 | MIT | `node_modules/undici-types` |
| universalify | 2.0.1 | MIT | `node_modules/@ionic/utils-fs/node_modules/universalify` |
| universalify | 2.0.1 | MIT | `node_modules/@ionic/utils-subprocess/node_modules/universalify` |
| untildify | 4.0.0 | MIT | `node_modules/untildify` |
| update-browserslist-db | 1.4.0 | MIT | `node_modules/update-browserslist-db` |
| util-deprecate | 1.0.2 | MIT | `node_modules/util-deprecate` |
| vite | 6.4.6 | MIT | `node_modules/vite` |
| vite-plugin-singlefile | 2.3.4 | MIT | `node_modules/vite-plugin-singlefile` |
| which | 2.0.2 | ISC | `node_modules/cross-spawn/node_modules/which` |
| wrap-ansi | 7.0.0 | MIT | `node_modules/wrap-ansi` |
| xml2js | 0.5.0 | MIT | `node_modules/xml2js` |
| xmlbuilder | 11.0.1 | MIT | `node_modules/xml2js/node_modules/xmlbuilder` |
| xmlbuilder | 15.1.1 | MIT | `node_modules/xmlbuilder` |
| yallist | 3.1.1 | ISC | `node_modules/yallist` |
| yallist | 4.0.0 | ISC | `node_modules/@capacitor/cli/node_modules/yallist` |
| yallist | 4.0.0 | ISC | `node_modules/fs-minipass/node_modules/yallist` |
| yauzl | 2.10.0 | MIT | `node_modules/yauzl` |
| zustand | 5.1.0 | MIT | `node_modules/zustand` |
