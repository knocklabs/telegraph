# @telegraph/style-engine

## 0.4.7

### Patch Changes

- [#1069](https://github.com/knocklabs/telegraph/pull/1069) [`55a4bdd`](https://github.com/knocklabs/telegraph/commit/55a4bdd0705a6a3c2a19c8e7583420f32a9f01ac) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.32 to 8.5.33

- [#1071](https://github.com/knocklabs/telegraph/pull/1071) [`dea6d7e`](https://github.com/knocklabs/telegraph/commit/dea6d7edfa32c85b48f88b94302f4f6d43f56b10) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.33 to 8.5.34

## 0.4.6

### Patch Changes

- [#1055](https://github.com/knocklabs/telegraph/pull/1055) [`7635d95`](https://github.com/knocklabs/telegraph/commit/7635d95e4081f882a584e9b1c8f0fcdb8b6a02ef) Thanks [@kylemcd](https://github.com/kylemcd)! - Publish from GitHub Actions through npm trusted publishing (OIDC) with signed provenance, and point each package's `repository` field at its directory in this repo.
- Updated dependencies [[`7635d95`](https://github.com/knocklabs/telegraph/commit/7635d95e4081f882a584e9b1c8f0fcdb8b6a02ef)]:
  - @telegraph/tokens@0.2.3

## 0.4.5

### Patch Changes

- [#1047](https://github.com/knocklabs/telegraph/pull/1047) [`e42d9f1`](https://github.com/knocklabs/telegraph/commit/e42d9f1f1a2f1d0fe5952cc0f7d470e23458824a) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.30 to 8.5.31

## 0.4.4

### Patch Changes

- [#1018](https://github.com/knocklabs/telegraph/pull/1018) [`83ed554`](https://github.com/knocklabs/telegraph/commit/83ed5544994312498c1c2e471c14faf414da0012) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.28 to 8.5.29

## 0.4.3

### Patch Changes

- [#996](https://github.com/knocklabs/telegraph/pull/996) [`b17c1d1`](https://github.com/knocklabs/telegraph/commit/b17c1d1664321ce7954e6b6f45ff887e7e6e67c2) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.27 to 8.5.28

- [#989](https://github.com/knocklabs/telegraph/pull/989) [`f88b8c0`](https://github.com/knocklabs/telegraph/commit/f88b8c08b36c10df0098702b9da85ff24be9d5c6) Thanks [@kylemcd](https://github.com/kylemcd)! - fix(layout): make directional border color props apply their token

  `borderTopColor`, `borderBottomColor`, `borderLeftColor` and
  `borderRightColor` expanded into `--border-color` with `0` in the sides they
  did not set. `border-color: 0 0 <color> 0` is invalid CSS, so the browser
  dropped the declaration and the border painted in `currentColor`.

  Directional expansion now picks the empty slot from the variable it writes:
  `transparent` for a color, `0` everywhere else. It also fills a value that is
  already there the way CSS fills a box shorthand, so a base `borderColor` keeps
  applying to the sides a directional prop leaves alone. No prop table or public
  type changes.

## 0.4.2

### Patch Changes

- [#953](https://github.com/knocklabs/telegraph/pull/953) [`62fed8b`](https://github.com/knocklabs/telegraph/commit/62fed8b588b7e8f7dd0836bfb0328803168a1896) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.25 to 8.5.26

## 0.4.1

### Patch Changes

- [#941](https://github.com/knocklabs/telegraph/pull/941) [`e16f8b3`](https://github.com/knocklabs/telegraph/commit/e16f8b3c0173d39496fd56de3203ab25a5c74aa5) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.23 to 8.5.24

- [#946](https://github.com/knocklabs/telegraph/pull/946) [`cb21a7f`](https://github.com/knocklabs/telegraph/commit/cb21a7ff876c1df888f91a71f6d9a0353d3e9c60) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.24 to 8.5.25

## 0.4.0

### Minor Changes

- [#922](https://github.com/knocklabs/telegraph/pull/922) [`32a08b3`](https://github.com/knocklabs/telegraph/commit/32a08b3c8e4280c9d2f93f6bb53a76b8ab5e47b3) Thanks [@kylemcd](https://github.com/kylemcd)! - Restore prop validation across all components. Extracting props from a generic component (`TgphComponentProps<typeof Stack>`) instantiated the element type parameter at its constraint, making `React.ComponentProps<React.ElementType>` resolve to `any` and leaving a `{ [x: string]: any }` index signature on every inheriting component. That disabled excess-property checking _and_ widened declared props to `any`, so `<Button fontSize={16}>` and `<Button variant="nonsense">` both compiled.

  `PolymorphicProps` now drops the element passthrough when the element type is unresolved, and every inherited prop type threads the element parameter through (`StackProps<T>` rather than the bare form). **Breaking for type consumers** that were passing props which never belonged to a component — those are now errors. Props that genuinely exist are unaffected.

  Consequences worth knowing about:
  - **A `data-*` key alone in a nested prop bag is an error.** Two separate checks apply, and which one fires depends on the shape. A fresh object literal gets excess-property checking, so `textProps={{ "data-testid": "x" }}` fails. A variable does not, but it hits weak-type detection when it shares no property with an all-optional target, so a bag holding only `data-*` keys fails as well. Anything carrying one real prop passes either check:

    ```tsx
    <Text data-testid="x" />                      // fine, JSX exempts hyphenated attributes
    textProps={{ size: "2", "data-testid": "x" }} // fails, fresh literal
    textProps={{ size: "2", ...dataAttrs }}       // fine, spread properties are exempt
    textProps={bagWithARealProp}                  // fine, not fresh
    textProps={{ ...dataAttrs }}                  // fails, no property in common
    ```

    A `data-${string}` index signature on `PolymorphicProps` removes the limitation. It was measured against `control/dashboard` twice, before and after the passthrough deduplication: it fixes 0 errors there and adds 5 `TS2590` "union type is too complex to represent" at ordinary call sites such as `{...buttonProps}` and `kbdProps={{ ...kbdProps, name }}`. A compiler limit with no call-site workaround is a worse failure than an excess-property error with three, so it stays out.

  - `tgphRef` is no longer `any`. A ref whose element type does not match the component's is now an error — e.g. a `RefObject<HTMLDivElement>` on `Combobox.Trigger`, which renders a `button`.
  - `Input`'s `stackProps` and `Modal.Content`'s inherited `StackProps` are the non-generic form, which is `div`-shaped. Both wrappers do render a `div`, so element-specific props pushed through them are now correctly rejected.
  - `Input.Slot` is validated too. It took its props from `TgphSlotProps`, which intersects `Record<string, unknown>` so the slot primitive can merge arbitrary props onto its child. `Omit` over an index signature keeps the index signature, so every key was swallowed and `<Input.Slot position="middle" />` compiled. It now declares its own props. `TgphSlot` itself is unchanged.

  Also: `style` accepts CSS custom properties (`--*`) again, `Button.Root` declares `disabled` so it survives `as="a"`, and `Toggle` declares `disabled`/`required`/`name`.

  `CSSPropertiesWithVars` is a union rather than an intersection. `React.CSSProperties` is an interface, so it gains no implicit index signature, and an intersection with the `--*` half rejected every value declared as plain `CSSProperties` — including the common `({ style }: { style?: CSSProperties }) => <Stack style={style} />` wrapper.

### Patch Changes

- [#914](https://github.com/knocklabs/telegraph/pull/914) [`167477a`](https://github.com/knocklabs/telegraph/commit/167477aabec2658b69df4b2a43a1f794f8d06137) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.22 to 8.5.23

- [#931](https://github.com/knocklabs/telegraph/pull/931) [`4de60e4`](https://github.com/knocklabs/telegraph/commit/4de60e4b49c051dc9c3399e573cf623dc397ae34) Thanks [@kylemcd](https://github.com/kylemcd)! - Update the READMEs for the prop-validation change.

  The `Modal.Content` custom-animation example passed `as={motion.div}`. `Modal.Content` always renders the animated element now, so the example animates a child instead. Copying it used to give a type error.

  `Popover.Content` drops its custom-animation example. The props table and the `skipAnimation` example already cover turning the built-in animation off.

  `Modal.Body` no longer documents `flex`, and the Tabs root no longer documents `disabled`. Neither prop existed. The catch-all index signature hid that.

  `Menu.Button` documents `as` and `nativeButton`. `SegmentedControl.Option` and `Select.Option` document `as`. `Select.Option` documents `label`.

  The `@telegraph/textarea` README documented seven props that do not exist: `autoResize`, `minRows`, `maxRows`, `showCharacterCount`, `state`, `errorMessage` and `helperText`. Roughly half its examples were built around them. It also gave `size` two values outside the scale, and the wrong default for `size` and `resize`. The README now documents the real component, and every example in it compiles.

  `@telegraph/helpers` gains a "Type checking" section covering the two cases that surprise people: a `data-*` key alone in a nested prop bag, and a `tgphRef` whose element type does not match. The README is the only prose that reaches an installed package, because no package publishes its changelog.

## 0.3.9

### Patch Changes

- [#896](https://github.com/knocklabs/telegraph/pull/896) [`4a13017`](https://github.com/knocklabs/telegraph/commit/4a13017eba10d8837cb032dbf79739b72f0b5b20) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.19 to 8.5.20

- [#904](https://github.com/knocklabs/telegraph/pull/904) [`9a9ef1e`](https://github.com/knocklabs/telegraph/commit/9a9ef1e22523d676ca00885f2a4e5f27d0a1149d) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.20 to 8.5.21

- [#909](https://github.com/knocklabs/telegraph/pull/909) [`da4ffba`](https://github.com/knocklabs/telegraph/commit/da4ffba271445e5f09ef8cbe6fd286f8e07e369b) Thanks [@kylemcd](https://github.com/kylemcd)! - Remove raw size value passthrough from Box sizing props. `width`, `height`, `minWidth`, `minHeight`, `maxWidth`, `maxHeight` and their shorthands (`w`, `h`, `minW`, `minH`, `maxW`, `maxH`) accept `@telegraph/tokens` spacing values only again — raw CSS values such as `maxH="400px"` or `w="100%"` are no longer accepted or passed through. This reverses the compatibility behavior added in [#837](https://github.com/knocklabs/telegraph/issues/837); pass a spacing token, or use `style`/`className` for genuine raw CSS.

## 0.3.8

### Patch Changes

- [#889](https://github.com/knocklabs/telegraph/pull/889) [`5b2379f`](https://github.com/knocklabs/telegraph/commit/5b2379f14795408f346f87be1b7592243d6e5251) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.17 to 8.5.18

- [#893](https://github.com/knocklabs/telegraph/pull/893) [`680b1fb`](https://github.com/knocklabs/telegraph/commit/680b1fb8cc9dc56330eb49d79805d24af59b3ac5) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.18 to 8.5.19

## 0.3.7

### Patch Changes

- [#886](https://github.com/knocklabs/telegraph/pull/886) [`920f57e`](https://github.com/knocklabs/telegraph/commit/920f57e3a6b7ecb232bd8373ae0f8b30d24e0416) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.16 to 8.5.17

## 0.3.6

### Patch Changes

- [#837](https://github.com/knocklabs/telegraph/pull/837) [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde) Thanks [@kylemcd](https://github.com/kylemcd)! - Publish JavaScript wrappers for token CSS variable map exports so ESM consumers can import them without JSON import attributes.

- [#856](https://github.com/knocklabs/telegraph/pull/856) [`2785c9b`](https://github.com/knocklabs/telegraph/commit/2785c9bace7d5669808ee8820c265756228e6c3f) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.15 to 8.5.16

- [#837](https://github.com/knocklabs/telegraph/pull/837) [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde) Thanks [@kylemcd](https://github.com/kylemcd)! - Preserve compatibility for consumer apps that pass inferred click handlers, textarea `as="textarea"`, Box `direction`, and raw size values.

- Updated dependencies [[`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde)]:
  - @telegraph/tokens@0.2.2

## 0.3.5

### Patch Changes

- [#827](https://github.com/knocklabs/telegraph/pull/827) [`f71d0e6`](https://github.com/knocklabs/telegraph/commit/f71d0e6f91310a771393b01d0f3ab99579c8d5f3) Thanks [@kylemcd](https://github.com/kylemcd)! - fix(vite-config): externalize Node built-in modules in the Rolldown bundle

  The shared Vite build config only externalized each package's declared
  dependencies, never Node built-ins. Under Vite 8 / Rolldown, runtime
  `require("node:path")` / `require("node:fs")` calls were inlined as empty-object
  stubs, so `@telegraph/style-engine`'s PostCSS plugin threw
  `TypeError: t.dirname is not a function` and broke every consumer build.

  Add `builtinModules` (bare and `node:`-prefixed) to the Rolldown `external`
  list. Republishes `@telegraph/style-engine` (0.3.5) so its `dist/cjs/postcss.js`
  emits real `require("node:path")` / `require("node:fs")` again.

- Updated dependencies [[`f9c6e1c`](https://github.com/knocklabs/telegraph/commit/f9c6e1c078a1bd3d6a8e5eb0ce2dd6713ccc781e)]:
  - @telegraph/tokens@0.2.1

## 0.3.4

### Patch Changes

- [#808](https://github.com/knocklabs/telegraph/pull/808) [`4fd635b`](https://github.com/knocklabs/telegraph/commit/4fd635b22e5b77669951d4b046b72d35fc52ace9) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.14 to 8.5.15

## 0.3.3

### Patch Changes

- [#788](https://github.com/knocklabs/telegraph/pull/788) [`173e819`](https://github.com/knocklabs/telegraph/commit/173e81966491848991318eddbe73fa171c50c793) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.10 to 8.5.11

- [#791](https://github.com/knocklabs/telegraph/pull/791) [`1481d63`](https://github.com/knocklabs/telegraph/commit/1481d63779e8fe905034973e7042d0f24d45c6a0) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump postcss from 8.5.12 to 8.5.13

## 0.3.2

### Patch Changes

- [#740](https://github.com/knocklabs/telegraph/pull/740) [`3de7713`](https://github.com/knocklabs/telegraph/commit/3de7713a8a4bba66ad07e8b3eb40acffcf79b5a4) Thanks [@kylemcd](https://github.com/kylemcd)! - Fix PostCSS plugin not discovering @telegraph/\* deps in monorepo builds

  The plugin always read from `process.cwd()/package.json` to find which packages to inject CSS for. In a Turborepo monorepo, `process.cwd()` is the repo root — which has no `@telegraph/*` deps — so nothing was injected. This caused `@telegraph/toggle` CSS to be silently missing when using `@telegraph components`.

  The fix uses `root.source?.input?.file` (the absolute path of the CSS file being processed) to walk up and find the nearest `package.json`, which is always the consumer package rather than the repo root. Also fixes `dep.path` resolution for both `workspace:` and semver deps that are hoisted to the monorepo root's `node_modules`.

## 0.3.1

### Patch Changes

- Updated dependencies [[`d3b6fee`](https://github.com/knocklabs/telegraph/commit/d3b6fee0e7cd308151efdc5921164d324ccaf045)]:
  - @telegraph/tokens@0.2.0

## 0.3.0

### Minor Changes

- [#714](https://github.com/knocklabs/telegraph/pull/714) [`627e61c`](https://github.com/knocklabs/telegraph/commit/627e61c3b17ccfc36f5fb835bb5f21a092efca95) Thanks [@kylemcd](https://github.com/kylemcd)! - feat: hover, focus, etc states as component props

## 0.2.2

### Patch Changes

- [#653](https://github.com/knocklabs/telegraph/pull/653) [`d6c6aa9`](https://github.com/knocklabs/telegraph/commit/d6c6aa9cb0e11ba96df7d7efd479c8e4652fc029) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump react and @types/react

- Updated dependencies [[`d6c6aa9`](https://github.com/knocklabs/telegraph/commit/d6c6aa9cb0e11ba96df7d7efd479c8e4652fc029)]:
  - @telegraph/tokens@0.1.3

## 0.2.1

### Patch Changes

- [#628](https://github.com/knocklabs/telegraph/pull/628) [`8ceb949`](https://github.com/knocklabs/telegraph/commit/8ceb949883d1df0bc279af1cbbdaead64a25e49e) Thanks [@kylemcd](https://github.com/kylemcd)! - fix: properly support overflow prop

## 0.2.0

### Minor Changes

- [#619](https://github.com/knocklabs/telegraph/pull/619) [`aeb1c2b`](https://github.com/knocklabs/telegraph/commit/aeb1c2bf0db098320ecc960debf7f99ce0bb35d3) Thanks [@kylemcd](https://github.com/kylemcd)! - feat: add support for negative spacing values to the style engine

## 0.1.16

### Patch Changes

- Updated dependencies [[`0474256`](https://github.com/knocklabs/telegraph/commit/047425631c37101998e39896a34812da5bd4dcbb)]:
  - @telegraph/tokens@0.1.2

## 0.1.15

### Patch Changes

- Updated dependencies [[`fd14d50`](https://github.com/knocklabs/telegraph/commit/fd14d509c3f3f76eafc07d08c73e30db79255a2e)]:
  - @telegraph/tokens@0.1.1

## 0.1.14

### Patch Changes

- Updated dependencies [[`bca0117`](https://github.com/knocklabs/telegraph/commit/bca011776c3b8b96e4f46a049578fcd7a167e052)]:
  - @telegraph/tokens@0.1.0

## 0.1.13

### Patch Changes

- [#494](https://github.com/knocklabs/telegraph/pull/494) [`e769470`](https://github.com/knocklabs/telegraph/commit/e7694701fb63ebc65d9fe77d9a89c8f0bf557b67) Thanks [@kylemcd](https://github.com/kylemcd)! - update package exports to be in the correct order

- Updated dependencies [[`e769470`](https://github.com/knocklabs/telegraph/commit/e7694701fb63ebc65d9fe77d9a89c8f0bf557b67)]:
  - @telegraph/tokens@0.0.22

## 0.1.12

### Patch Changes

- [#490](https://github.com/knocklabs/telegraph/pull/490) [`def8e98`](https://github.com/knocklabs/telegraph/commit/def8e983fe8d90d3d35f8ffe81ceb9daa46e1b30) Thanks [@kylemcd](https://github.com/kylemcd)! - deprecate and remove legacy vanilla extract style engine

- Updated dependencies []:
  - @telegraph/tokens@0.0.21

## 0.1.11

### Patch Changes

- Updated dependencies [[`9eec71e`](https://github.com/knocklabs/telegraph/commit/9eec71e19160c4d987d959a62ed02648d1639d2e)]:
  - @telegraph/tokens@0.0.21

## 0.1.10

### Patch Changes

- [`dfafb5d`](https://github.com/knocklabs/telegraph/commit/dfafb5de1da5664bbe832fa0a36518ee53fed162) Thanks [@kylemcd](https://github.com/kylemcd)! - don't throw error when not in monorepo

## 0.1.9

### Patch Changes

- [#428](https://github.com/knocklabs/telegraph/pull/428) [`c738dff`](https://github.com/knocklabs/telegraph/commit/c738dff0c3686f72cb366d4dd001fbc467dec132) Thanks [@kylemcd](https://github.com/kylemcd)! - adds style-engine post css plugin

- Updated dependencies [[`c738dff`](https://github.com/knocklabs/telegraph/commit/c738dff0c3686f72cb366d4dd001fbc467dec132)]:
  - @telegraph/tokens@0.0.20

## 0.1.8

### Patch Changes

- [#384](https://github.com/knocklabs/telegraph/pull/384) [`552fb82`](https://github.com/knocklabs/telegraph/commit/552fb82a33203c87e58715b4a52ea0c360999636) Thanks [@dependabot](https://github.com/apps/dependabot)! - upgrade typescript dep

- Updated dependencies [[`552fb82`](https://github.com/knocklabs/telegraph/commit/552fb82a33203c87e58715b4a52ea0c360999636)]:
  - @telegraph/tokens@0.0.19

## 0.1.7

### Patch Changes

- [#408](https://github.com/knocklabs/telegraph/pull/408) [`916d37c`](https://github.com/knocklabs/telegraph/commit/916d37cc78433eeb70a93e041b18f951d2d25bcd) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - chore: minor upgrades to react, fixes peer dependency issues

- [#409](https://github.com/knocklabs/telegraph/pull/409) [`734b5c5`](https://github.com/knocklabs/telegraph/commit/734b5c5ee2ac0484a09f534148a4ca1cf23fb3d0) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - chore: adds React 19 as a peer dependency

- Updated dependencies [[`916d37c`](https://github.com/knocklabs/telegraph/commit/916d37cc78433eeb70a93e041b18f951d2d25bcd), [`734b5c5`](https://github.com/knocklabs/telegraph/commit/734b5c5ee2ac0484a09f534148a4ca1cf23fb3d0)]:
  - @telegraph/tokens@0.0.18

## 0.1.4

### Patch Changes

- Updated dependencies [[`2925a69`](https://github.com/knocklabs/telegraph/commit/2925a699379f14b08fc91d2c5f84a143dfda01eb)]:
  - @telegraph/tokens@0.0.15

## 0.1.3

### Patch Changes

- [#381](https://github.com/knocklabs/telegraph/pull/381) [`648fbc6`](https://github.com/knocklabs/telegraph/commit/648fbc6182350be7734a9524d4cbee549d9372af) Thanks [@kylemcd](https://github.com/kylemcd)! - fix style-engine read-only issue + migrate radio card to style engine

## 0.1.2

### Patch Changes

- [#377](https://github.com/knocklabs/telegraph/pull/377) [`094cb1c`](https://github.com/knocklabs/telegraph/commit/094cb1cb32ab65f5c985cf5497997ec955ff3b89) Thanks [@kylemcd](https://github.com/kylemcd)! - fix read-only warning that occurs in dev mode

## 0.1.1

### Patch Changes

- [#367](https://github.com/knocklabs/telegraph/pull/367) [`a748be4`](https://github.com/knocklabs/telegraph/commit/a748be4d48b4e26908deaa120389598e185007c6) Thanks [@kylemcd](https://github.com/kylemcd)! - style engine migration

- [#368](https://github.com/knocklabs/telegraph/pull/368) [`22ac9d0`](https://github.com/knocklabs/telegraph/commit/22ac9d0ff28ef0966edd31a4016c76d8a7ae91ad) Thanks [@kylemcd](https://github.com/kylemcd)! - motion updates

- [#366](https://github.com/knocklabs/telegraph/pull/366) [`6cf176f`](https://github.com/knocklabs/telegraph/commit/6cf176fc3272d89d725951b5024dd0db4cf9a4e8) Thanks [@kylemcd](https://github.com/kylemcd)! - style engine migration

## 0.1.0

### Minor Changes

- [#351](https://github.com/knocklabs/telegraph/pull/351) [`7ef8fe2`](https://github.com/knocklabs/telegraph/commit/7ef8fe2df51b1f632163918095a5496322277cad) Thanks [@kylemcd](https://github.com/kylemcd)! - create new style-engine and implement it in layout and typography packages

## 0.0.4

### Patch Changes

- [#216](https://github.com/knocklabs/telegraph/pull/216) [`e30e06a`](https://github.com/knocklabs/telegraph/commit/e30e06a7e6bafc6b7aefcf26228e432f2e3906c9) Thanks [@kylemcd](https://github.com/kylemcd)! - button loading state

## 0.0.3

### Patch Changes

- [#174](https://github.com/knocklabs/telegraph/pull/174) [`9ab56ad`](https://github.com/knocklabs/telegraph/commit/9ab56ad877b964e1f21ff24312957cc6df519756) Thanks [@kylemcd](https://github.com/kylemcd)! - audit and fix dependencies

- [#172](https://github.com/knocklabs/telegraph/pull/172) [`96ac617`](https://github.com/knocklabs/telegraph/commit/96ac61740a39fa8f769946afdf16e02434c39770) Thanks [@kylemcd](https://github.com/kylemcd)! - button style-engine migration

- Updated dependencies []:
  - @telegraph/tokens@0.0.13

## 0.0.2

### Patch Changes

- [`df23265`](https://github.com/knocklabs/telegraph/commit/df23265ac0781c62ed70404458ff10091fe0701f) Thanks [@kylemcd](https://github.com/kylemcd)! - add correct vanilla extract deps

## 0.0.1

### Patch Changes

- [#162](https://github.com/knocklabs/telegraph/pull/162) [`5baffd9`](https://github.com/knocklabs/telegraph/commit/5baffd925a0abcd5c1cc0cbe75ec865271c30375) Thanks [@kylemcd](https://github.com/kylemcd)! - fixes issues stemming from the change to the new style engine

- [#161](https://github.com/knocklabs/telegraph/pull/161) [`1c2ac3b`](https://github.com/knocklabs/telegraph/commit/1c2ac3bed11f2811423587b5189db286359df062) Thanks [@kylemcd](https://github.com/kylemcd)! - style-engine build + integration into layout package

- Updated dependencies []:
  - @telegraph/tokens@0.0.13
