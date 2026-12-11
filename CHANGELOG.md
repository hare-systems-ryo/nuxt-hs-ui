# Changelog


## v5.1.4

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.1.3...v5.1.4)

### 🏡 Chore

- Remove pnpm-only .npmrc settings ([0f1bb36](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/0f1bb36))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v5.1.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.1.2...v5.1.3)

## v5.1.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.1.1...v5.1.2)

## v5.1.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.1.0...v5.1.1)

## v5.1.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.0.3...v5.1.0)

### 🚀 Enhancements

- Make Select / Radio focusable and keyboard-operable ([ff2b41b](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/ff2b41b))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v5.0.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.0.2...v5.0.3)

### 🩹 Fixes

- Keep ModalBg visible when a shown Modal survives route change ([d51f2f8](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/d51f2f8))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v5.0.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.0.1...v5.0.2)

## v5.0.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v5.0.0...v5.0.1)

### 🩹 Fixes

- Resolve type errors in dialog types and modal composable ([75ff450](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/75ff450))

### 🎨 Styles

- Adjust Playground CSS for testing ([03ada8a](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/03ada8a))

### ❤️ Contributors

- Hare-systems-ryo <ryo@hare-systems.net>

## v5.0.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.2.1...v5.0.0)

This is the start of the **v5** line, released alongside the existing **v4** line (which continues to receive its own fixes on the `v4` branch/npm dist-tag history). v5 changes how theme colors are wired up and is a breaking change for anyone consuming `--color-*` CSS variables — see the README's "CSS" and "Dark mode" setup sections before upgrading.

### 🚀 Enhancements

- Add color mode (light/dark) support: theme colors now resolve at runtime via `--color-<key>` CSS custom properties instead of being injected by the module, so a single `.dark` class / `prefers-color-scheme` switch can swap the whole palette
- Add `GetColorVar()` / `GetColorVarAlpha()` utils for referencing theme colors as CSS variables (with optional alpha) instead of a fixed hex from `GetColorCode()`
- Add `back0` theme color token, rounding out the `back0`–`back4` background scale

### ⚠️ Breaking Changes

- The module no longer injects `--color-<key>` CSS custom properties. Apps must now declare them explicitly in their own CSS under `@theme static` (and again under `.dark` / `prefers-color-scheme: dark` for dark mode) — see [README.md](https://github.com/hare-systems-ryo/nuxt-hs-ui/blob/v5/README.md#2-css-eg-assetscssmaincss)

### 🩹 Fixes

- Correct color issues in dark mode for ColorMode ([fcee7ac](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/fcee7ac))
- Prevent rare ValueBox freeze when digit props are omitted ([be549c6](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/be549c6))
- Scope Reka UI popper z-index override to active modals ([0caaa6a](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/0caaa6a))
- Constrain select popup height to available viewport space ([c1d8306](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/c1d8306))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.2.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.2.0...v4.2.1)

### 🩹 Fixes

- Scope Reka UI popper z-index override to active modals ([8ef20f7](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/8ef20f7))
- Prevent rare ValueBox freeze when digit props are omitted ([804c629](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/804c629))
- Constrain select popup height to available viewport space ([7c547ab](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/7c547ab))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.2.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.1.0...v4.2.0)

### 🚀 Enhancements

- Add classPlaceholder prop to style input placeholders ([302812f](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/302812f))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.1.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.8...v4.1.0)

### 🚀 Enhancements

- **datepicker:** Add disable-dates prop to prevent specific date selections ([7afb51d](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/7afb51d))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.8

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.7...v4.0.8)

### 🎨 Styles

- Set Select dropdown max height to 400px ([3a2acb3](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/3a2acb3))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.7

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.6...v4.0.7)

### 🩹 Fixes

- Keep Select component height fixed when label text overflows ([debcc3a](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/debcc3a))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.6

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.5...v4.0.6)

### 🩹 Fixes

- Add unbuild to package-lock.json to resolve missing module error ([6470e01](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/6470e01))
- Prevent readonly Select component from applying background color ([6852b3c](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/6852b3c))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.5

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.4...v4.0.5)

## v4.0.4

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.3...v4.0.4)

### 📖 Documentation

- Update README ([9535d5f](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/9535d5f))

### 🏡 Chore

- Update Node packages and remove unused dependencies ([5933161](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/5933161))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui/compare/v4.0.2...v4.0.3)

### 🏡 Chore

- Adjust GitHub configuration for module ([fda4b38](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/fda4b38))

### 🤖 CI

- Adjust GitHub Actions environment ([aa526cd](https://github.com/hare-systems-ryo/nuxt-hs-ui/commit/aa526cd))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v4.0.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v4.0.1...v4.0.2)

## v4.0.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v2.12.7...v4.0.0)

### 🚀 Enhancements

- ⚠️  Migrate from v2 to v3 (previously published as nuxt-hs-ui-next) ([4b303d7](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/4b303d7))
- **text-box:** Ctrl押下中にRedoボタンを表示する機能を追加 ([60ceb82](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/60ceb82))
- Add redo support to Datepicker, Radio, Select, Textarea, and ValueBox ([78ca6d2](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/78ca6d2))
- Add grouped display support to Select component ([2d1211d](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/2d1211d))
- Add ComboBox form component with text input and selectable options ([abbc110](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/abbc110))

### 🩹 Fixes

- Improve type errors in Datepicker component ([52d33a9](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/52d33a9))

### 📖 Documentation

- Update README ([28ee7c1](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/28ee7c1))

#### ⚠️ Breaking Changes

- ⚠️  Migrate from v2 to v3 (previously published as nuxt-hs-ui-next) ([4b303d7](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/4b303d7))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.5

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.3.4...v3.3.5)

### 🩹 Fixes

- Update Radio localization display for List and NullText ([c0b58eb](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/c0b58eb))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.4

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.3.3...v3.3.4)

### 🏡 Chore

- Remove unused v-select related code ([36b9b94](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/36b9b94))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.3.2...v3.3.3)

### 🩹 Fixes

- Ensure appendIcon prop is correctly applied in Select component ([e3ae700](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/e3ae700))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.3.1...v3.3.2)

### 🩹 Fixes

- Prevent duplicate selection events in Select component when searchable is enabled ([5ac13cf](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/5ac13cf))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.3.0...v3.3.1)

### 🩹 Fixes

- Emit 'value-change' event correctly in Select component ([26fa82e](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/26fa82e))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.3.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.13...v3.3.0)

### 🚀 Enhancements

- Update Nuxt packages and add fallback text prop to Select component ([034c92e](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/034c92e))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.13

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.12...v3.2.13)

## v3.2.12

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.11...v3.2.12)

### 🩹 Fixes

- Ensure value of 0 is displayed correctly in Valuebox ([380a4e1](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/380a4e1))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.11

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.10...v3.2.11)

## v3.2.10

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.9...v3.2.10)

### 🩹 Fixes

- Preserve trailing zeros in integer part when decimals are omitted in ValueBox ([7387d28](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/7387d28))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.9

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.8...v3.2.9)

## v3.2.8

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.7...v3.2.8)

### 🎨 Styles

- Improve decimal visibility in Valuebox display mode ([07de6ae](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/07de6ae))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.7

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.6...v3.2.7)

### 🩹 Fixes

- Unify remaining character count color between Textbox and Textarea ([d03c29b](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/d03c29b))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.6

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.5...v3.2.6)

### 🩹 Fixes

- Trim trailing zeros after decimal in ValueBox display ([db905fb](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/db905fb))
- Prevent double emission of 'update:data' in select component ([f4be362](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/f4be362))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.5

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.4...v3.2.5)

## v3.2.4

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.3...v3.2.4)

### 🩹 Fixes

- Adjust alignment between textarea and input text ([2346130](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/2346130))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.2...v3.2.3)

### 🩹 Fixes

- Allow multiline placeholder in Textarea component ([ecb9f4f](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/ecb9f4f))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.0...v3.2.2)

### 🏡 Chore

- **release:** V3.2.1 ([94aef95](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/94aef95))

### 🎨 Styles

- Clarify text color for readonly select component ([ca74a80](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/ca74a80))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.2.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.2.0...v3.2.1)

## v3.2.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.1.2...v3.2.0)

### 🚀 Enhancements

- Emit scroll target HTMLElement for external reference ([613f395](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/613f395))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.1.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.1.1...v3.1.2)

### 🩹 Fixes

- Prevent overlap between placeholder and unit in valuebox ([df7880d](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/df7880d))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.1.1

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.1.0...v3.1.1)

### 🩹 Fixes

- Align placeholder position with text input alignment ([56aa623](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/56aa623))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.1.0

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.34...v3.1.0)

### 🚀 Enhancements

- Add placeholder support to textbox components ([08f890a](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/08f890a))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.34

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.33...v3.0.34)

## v3.0.33

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.32...v3.0.33)

## v3.0.32

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.31...v3.0.32)

### 🩹 Fixes

- Apply minimum size to input components without using !important in Tailwind ([863b189](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/863b189))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.31

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.30...v3.0.31)

### 🩹 Fixes

- Support inheriting size attribute for text inputs to avoid oversized auto width ([671eba0](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/671eba0))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.30

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.29...v3.0.30)

### 🩹 Fixes

- Ensure Form components correctly inherit slots from InputFrame ([427d0d5](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/427d0d5))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.29

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.28...v3.0.29)

### 🩹 Fixes

- Enable list toggle button when search is active on mobile Select ([905f23d](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/905f23d))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.28

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.27...v3.0.28)

### 🩹 Fixes

- Corrected text alignment issue in ValueBox display ([0c97bde](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/0c97bde))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.27

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.26...v3.0.27)

### 💅 Refactors

- Replace v-select with Nuxt UI Select to support modal workaround for mobile display issues ([4b2b67f](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/4b2b67f))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.26

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.25...v3.0.26)

### 🩹 Fixes

- Resolved issue preventing minute selection in Datepicker ([57dda65](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/57dda65))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.25

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.24...v3.0.25)

### 🩹 Fixes

- Wrap UPopover in ClientOnly to avoid hydration error in DatePicker ([6b2558a](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/6b2558a))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.24

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.23...v3.0.24)

## v3.0.23

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.22...v3.0.23)

### 💅 Refactors

- Replaced Flatpickr with NuxtUI calendar to fix DatePicker issue on iPhone ([16b5968](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/16b5968))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.22

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.21...v3.0.22)

## v3.0.21

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.20...v3.0.21)

### 🩹 Fixes

- Adjust calendar modal position to avoid overlapping input control ([3e6faef](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/3e6faef))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.20

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.19...v3.0.20)

## v3.0.19

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.18...v3.0.19)

## v3.0.18

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.17...v3.0.18)

## v3.0.17

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.16...v3.0.17)

### 🩹 Fixes

- Apply additional fix for mobile DatePicker issue ([c640e1f](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/c640e1f))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.16

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.15...v3.0.16)

## v3.0.15

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.14...v3.0.15)

### 🏡 Chore

- Remove unused and redundant code ([c588166](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/c588166))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.14

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.13...v3.0.14)

### 🩹 Fixes

- Prevent error when toggling DatePicker disabled state repeatedly ([b835383](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/b835383))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.13

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.12...v3.0.13)

### 🩹 Fixes

- Adjust DatePicker position on mobile devices ([c529c95](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/c529c95))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.12

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.11...v3.0.12)

## v3.0.11

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.10...v3.0.11)

### 🏡 Chore

- Remove incompatible Tailwind CSS extensions after v4 upgrade ([2b0bb0a](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/2b0bb0a))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.10

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.9...v3.0.10)

### 💅 Refactors

- Unify dayjs reference to apply consistent locale settings ([b8f2bc2](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/b8f2bc2))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.9

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.8...v3.0.9)

### 🩹 Fixes

- Correct label alignment issue in unselected Select component ([9905f6c](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/9905f6c))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.8

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.7...v3.0.8)

## v3.0.7

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.6...v3.0.7)

### 🩹 Fixes

- Adjust vertical alignment in banks breadcrumb layout ([f53e7f2](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/f53e7f2))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.6

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.5...v3.0.6)

### 🩹 Fixes

- Correct export settings for theme configuration ([468d42b](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/468d42b))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.5

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.4...v3.0.5)

### 🏡 Chore

- Remove unused and redundant code ([2f29529](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/2f29529))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.4

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.3...v3.0.4)

### 🩹 Fixes

- Ensure previously exported file is properly included ([df324a1](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/commit/df324a1))

### ❤️ Contributors

- Hare-systems-ryo ([@hare-systems-ryo](https://github.com/hare-systems-ryo))

## v3.0.3

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.2...v3.0.3)

## v3.0.2

[compare changes](https://github.com/hare-systems-ryo/nuxt-hs-ui-next/compare/v3.0.1...v3.0.2)

## v3.0.1

