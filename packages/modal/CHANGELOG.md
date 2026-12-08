# @telegraph/modal

## 0.8.3

### Patch Changes

- [#1064](https://github.com/knocklabs/telegraph/pull/1064) [`fed48d9`](https://github.com/knocklabs/telegraph/commit/fed48d9b6374cfd048ec90e2bc92b1cb8d1bce6f) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump motion from 13.5.0 to 14.12.0
- Updated dependencies [[`55a4bdd`](https://github.com/knocklabs/telegraph/commit/55a4bdd0705a6a3c2a19c8e7583420f32a9f01ac), [`dea6d7e`](https://github.com/knocklabs/telegraph/commit/dea6d7edfa32c85b48f88b94302f4f6d43f56b10)]:
  - @telegraph/style-engine@0.4.7

## 0.8.2

### Patch Changes

- [#1055](https://github.com/knocklabs/telegraph/pull/1055) [`7635d95`](https://github.com/knocklabs/telegraph/commit/7635d95e4081f882a584e9b1c8f0fcdb8b6a02ef) Thanks [@kylemcd](https://github.com/kylemcd)! - Publish from GitHub Actions through npm trusted publishing (OIDC) with signed provenance, and point each package's `repository` field at its directory in this repo.
- Updated dependencies [[`7635d95`](https://github.com/knocklabs/telegraph/commit/7635d95e4081f882a584e9b1c8f0fcdb8b6a02ef)]:
  - @telegraph/button@0.9.3
  - @telegraph/helpers@0.3.3
  - @telegraph/icon@0.6.3
  - @telegraph/layout@0.6.5
  - @telegraph/style-engine@0.4.6
  - @telegraph/typography@0.5.4

## 0.8.1

### Patch Changes

- [#1045](https://github.com/knocklabs/telegraph/pull/1045) [`ab93bb5`](https://github.com/knocklabs/telegraph/commit/ab93bb53460898fc075453e7cdee7c141689cf56) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - Dim the modal beneath a stacked modal that is rendered inside it in the React tree.

## 0.8.0

### Minor Changes

- [#1036](https://github.com/knocklabs/telegraph/pull/1036) [`c9d37b0`](https://github.com/knocklabs/telegraph/commit/c9d37b0a8959b437704b670ea954f274465e11be) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - Stacked modals dim the modal beneath them. The overlay sits between the two z-indexes, and clicking it closes the top modal. `stackingBehavior` on `Modal.Root` defaults to `"overlay"`; set it to `"none"` to skip the overlay. The first modal still draws the page backdrop.

### Patch Changes

- [#1035](https://github.com/knocklabs/telegraph/pull/1035) [`0ac4e9d`](https://github.com/knocklabs/telegraph/commit/0ac4e9dfc18ff55dd7e812af46e9efe0cb081e45) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - Release a modal's stacking layer when it unmounts while open, so modals beneath it can still close.

## 0.7.2

### Patch Changes

- [#990](https://github.com/knocklabs/telegraph/pull/990) [`84d5ee4`](https://github.com/knocklabs/telegraph/commit/84d5ee4fd3dc1e0dfeb528d6eb3da39211cdef4a) Thanks [@kylemcd](https://github.com/kylemcd)! - Type sub-components with the upstream's exported props type instead of `TgphComponentProps<typeof X<T>>`.

  `TgphComponentProps<typeof X<T>>` resolves through `React.ComponentProps` on a generic component, which defers the mapped type at an unresolved `T`. Every one of these sites now names the props type the upstream package already exports (`BoxProps`, `StackProps`, `IconProps`, `TextProps`, `ButtonRootProps`, `TagRootProps`, `MenuItemProps`, and so on).

  The resolved types are unchanged — only the expression that names them — so this is emitted-declaration churn, not an API change. `*.test-d.tsx` now pins each of those exported types to the component's own `ComponentProps`, so the two cannot drift apart again.

- Updated dependencies [[`b17c1d1`](https://github.com/knocklabs/telegraph/commit/b17c1d1664321ce7954e6b6f45ff887e7e6e67c2), [`84d5ee4`](https://github.com/knocklabs/telegraph/commit/84d5ee4fd3dc1e0dfeb528d6eb3da39211cdef4a), [`f88b8c0`](https://github.com/knocklabs/telegraph/commit/f88b8c08b36c10df0098702b9da85ff24be9d5c6)]:
  - @telegraph/style-engine@0.4.3
  - @telegraph/button@0.9.2
  - @telegraph/typography@0.5.3
  - @telegraph/layout@0.6.4

## 0.7.1

### Patch Changes

- [#906](https://github.com/knocklabs/telegraph/pull/906) [`5e9e6b4`](https://github.com/knocklabs/telegraph/commit/5e9e6b40311e69c04f17ef0f7dff1d9adf877013) Thanks [@kylemcd](https://github.com/kylemcd)! - Bump `@base-ui/react` from `^1.5.0` to `^1.6.0`. No Telegraph component API changes.

- [#976](https://github.com/knocklabs/telegraph/pull/976) [`7523f70`](https://github.com/knocklabs/telegraph/commit/7523f7018cc38641eb617e8cffc247c484ccb094) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump motion from 12.38.0 to 13.1.0

- Updated dependencies [[`5e9e6b4`](https://github.com/knocklabs/telegraph/commit/5e9e6b40311e69c04f17ef0f7dff1d9adf877013)]:
  - @telegraph/helpers@0.3.2

## 0.7.0

### Minor Changes

- [#955](https://github.com/knocklabs/telegraph/pull/955) [`259502e`](https://github.com/knocklabs/telegraph/commit/259502ec33f9ce3c14406edff3341bfd0ecaabf5) Thanks [@kylemcd](https://github.com/kylemcd)! - feat: fix polymorphic prop types dropping `className`, `children` and `style`

  Adds a standalone TypeScript 7 type-check (`yarn type:check`, `typescript@7.0.2`
  aliased as `typescript-7` so it can coexist with the TypeScript the build needs)
  plus a CI job, and fixes the prop-type defect it surfaced.

  `PolymorphicProps` declares `children`, `className` and `style` explicitly so
  they survive when the element passthrough is dropped for an unresolved element
  type. The standard-library `Omit` is `Pick<T, Exclude<keyof T, K>>`, and that
  `keyof`/`Pick` round-trip discards those declarations when the type it wraps is
  still generic. Every props type built with it therefore lost them: a component
  generic over its element could not read its own `className`. `RemappedOmit`
  removes keys in place and keeps them, so the affected props types now use it.

  No runtime change, and no component body needed editing: the affected components
  already read these props, the types just never admitted it because nothing
  type-checked them. The props each component accepts are otherwise unchanged.

  One exception, in `@telegraph/modal`: `Modal.Body`, `Modal.Header` and
  `Modal.Footer` no longer accept `color`. They render a `Stack`, which drops
  `color` on purpose because React accepts it on any element and it renders an
  attribute that paints nothing. Pass a color through `<Text>` instead.

### Patch Changes

- Updated dependencies [[`ef8d6c6`](https://github.com/knocklabs/telegraph/commit/ef8d6c60bc8ca3d7f0597bd99bd96a898285e25e), [`259502e`](https://github.com/knocklabs/telegraph/commit/259502ec33f9ce3c14406edff3341bfd0ecaabf5)]:
  - @telegraph/helpers@0.3.1
  - @telegraph/button@0.9.1
  - @telegraph/icon@0.6.2
  - @telegraph/layout@0.6.3
  - @telegraph/typography@0.5.2

## 0.6.1

### Patch Changes

- [#949](https://github.com/knocklabs/telegraph/pull/949) [`5015089`](https://github.com/knocklabs/telegraph/commit/5015089fd7a94dde8214ef383fa78d86c3aec688) Thanks [@kylemcd](https://github.com/kylemcd)! - Infer Base UI `nativeButton` semantics from polymorphic Telegraph triggers using stable component resolvers and Motion intrinsic metadata.

- Updated dependencies [[`62fed8b`](https://github.com/knocklabs/telegraph/commit/62fed8b588b7e8f7dd0836bfb0328803168a1896), [`5015089`](https://github.com/knocklabs/telegraph/commit/5015089fd7a94dde8214ef383fa78d86c3aec688)]:
  - @telegraph/style-engine@0.4.2
  - @telegraph/helpers@0.3.0
  - @telegraph/button@0.9.0
  - @telegraph/icon@0.6.1
  - @telegraph/layout@0.6.2
  - @telegraph/typography@0.5.1

## 0.6.0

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

- [#924](https://github.com/knocklabs/telegraph/pull/924) [`88ea929`](https://github.com/knocklabs/telegraph/commit/88ea9296955fd6202c01686cfe2b097306019a19) Thanks [@kylemcd](https://github.com/kylemcd)! - `as` no longer replaces the animated element on `Popover.Content`, `Tooltip`'s popup label, `Modal.Root`, and Combobox's trigger indicator and trigger tag. Each renders a `framer-motion` element and then spread the caller's rest props after it, so a caller-supplied `as` won that spread. The animation stopped running, motion props reached a plain DOM node, and for `Popover.Content` the popup could stay mounted after close, because `onAnimationComplete` never fired on a non-motion element.

  `as` is now dropped from each props type and discarded at runtime. Passing it is a type error, and a spread cannot smuggle it through.

  `Modal.Root` needed one more change to keep that promise. The cast that let the body destructure `as` sat on the parameter. That put `as` straight back into the public type, so `<Modal.Root as="div">` compiled and did nothing. The cast now sits in the body.

  `Tooltip` also drops `asChild`. It declared the prop and never read it. Tooltip always merges its props onto its child, so `asChild` had no meaning. Passing it is now a type error, and you can remove it.

  `Combobox.Primitives.TriggerIndicator` also drops `alt`. The body discards it, because `Button.Icon` rejects `alt` and `aria-hidden` together. Leaving `alt` in the type promised an accessible name that never rendered.

### Patch Changes

- [#931](https://github.com/knocklabs/telegraph/pull/931) [`4de60e4`](https://github.com/knocklabs/telegraph/commit/4de60e4b49c051dc9c3399e573cf623dc397ae34) Thanks [@kylemcd](https://github.com/kylemcd)! - Update the READMEs for the prop-validation change.

  The `Modal.Content` custom-animation example passed `as={motion.div}`. `Modal.Content` always renders the animated element now, so the example animates a child instead. Copying it used to give a type error.

  `Popover.Content` drops its custom-animation example. The props table and the `skipAnimation` example already cover turning the built-in animation off.

  `Modal.Body` no longer documents `flex`, and the Tabs root no longer documents `disabled`. Neither prop existed. The catch-all index signature hid that.

  `Menu.Button` documents `as` and `nativeButton`. `SegmentedControl.Option` and `Select.Option` document `as`. `Select.Option` documents `label`.

  The `@telegraph/textarea` README documented seven props that do not exist: `autoResize`, `minRows`, `maxRows`, `showCharacterCount`, `state`, `errorMessage` and `helperText`. Roughly half its examples were built around them. It also gave `size` two values outside the scale, and the wrong default for `size` and `resize`. The README now documents the real component, and every example in it compiles.

  `@telegraph/helpers` gains a "Type checking" section covering the two cases that surprise people: a `data-*` key alone in a nested prop bag, and a `tgphRef` whose element type does not match. The README is the only prose that reaches an installed package, because no package publishes its changelog.

- Updated dependencies [[`167477a`](https://github.com/knocklabs/telegraph/commit/167477aabec2658b69df4b2a43a1f794f8d06137), [`3498748`](https://github.com/knocklabs/telegraph/commit/3498748c83003c7dfbc9f7364fd3f2ae9a7871c5), [`32a08b3`](https://github.com/knocklabs/telegraph/commit/32a08b3c8e4280c9d2f93f6bb53a76b8ab5e47b3), [`4de60e4`](https://github.com/knocklabs/telegraph/commit/4de60e4b49c051dc9c3399e573cf623dc397ae34), [`de498f8`](https://github.com/knocklabs/telegraph/commit/de498f80da2b93ddf252d3699088658039dda859), [`3498748`](https://github.com/knocklabs/telegraph/commit/3498748c83003c7dfbc9f7364fd3f2ae9a7871c5)]:
  - @telegraph/style-engine@0.4.0
  - @telegraph/button@0.8.0
  - @telegraph/helpers@0.2.0
  - @telegraph/layout@0.6.0
  - @telegraph/typography@0.5.0
  - @telegraph/icon@0.6.0

## 0.5.0

### Minor Changes

- [#895](https://github.com/knocklabs/telegraph/pull/895) [`d6ee028`](https://github.com/knocklabs/telegraph/commit/d6ee028d4cd649a287076ab5f1b9a94e0a2b5eef) Thanks [@kylemcd](https://github.com/kylemcd)! - Tighten base-ui dismiss-handler types so stale Radix `event.detail` usage fails to compile.

  `Popover.Content`, `Menu.Content`, and `Modal.Content` hand their dismiss callbacks (`onInteractOutside`, `onPointerDownOutside`, `onFocusOutside`, `onEscapeKeyDown`) the native DOM event, but the compat shim kept Radix's prop names. The callback's `event` param was resolving to `any` at the JSX call site instead of its concrete DOM `Event`, so in a consumer whose tsconfig doesn't flag implicit `any` a stale Radix-shaped handler reading `event.detail.originalEvent` compiled and then crashed at runtime (`Cannot read properties of undefined`). Each param now resolves to its concrete `Event` type, so `.detail`/`.originalEvent` access is a compile error.

  **Breaking (`@telegraph/modal`):** `Modal.Content` is now a plain function component instead of `forwardRef` (whose `PropsWithoutRef` wrapper caused the same widening), matching `Popover`/`Menu`. A `ref` on `Modal.Content` no longer forwards — pass `tgphRef` instead. (On React 19 a stray `ref` still reaches the node as a prop; on React 18 it does not.)

### Patch Changes

- Updated dependencies [[`5b2379f`](https://github.com/knocklabs/telegraph/commit/5b2379f14795408f346f87be1b7592243d6e5251), [`680b1fb`](https://github.com/knocklabs/telegraph/commit/680b1fb8cc9dc56330eb49d79805d24af59b3ac5)]:
  - @telegraph/style-engine@0.3.8

## 0.4.2

### Patch Changes

- [#880](https://github.com/knocklabs/telegraph/pull/880) [`c5145da`](https://github.com/knocklabs/telegraph/commit/c5145daf880a13a59205992f3edf765402e8cdfa) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 1.16.0 to 1.23.0

- Updated dependencies [[`c5145da`](https://github.com/knocklabs/telegraph/commit/c5145daf880a13a59205992f3edf765402e8cdfa), [`920f57e`](https://github.com/knocklabs/telegraph/commit/920f57e3a6b7ecb232bd8373ae0f8b30d24e0416)]:
  - @telegraph/button@0.7.4
  - @telegraph/icon@0.5.4
  - @telegraph/style-engine@0.3.7

## 0.4.1

### Patch Changes

- [#864](https://github.com/knocklabs/telegraph/pull/864) [`21913ca`](https://github.com/knocklabs/telegraph/commit/21913ca6b153efeacf77351395c10192c89ddbd6) Thanks [@kylemcd](https://github.com/kylemcd)! - Fix two visual regressions from the Base UI migration:
  - **Tabs**: the root now renders a vertical `Stack` (`direction="column"`) by default so the tab list sits above the tab panel. Previously it rendered a bare `Box`, forcing consumers to pass `as={Stack} direction="column"` — which silently fell back to a horizontal `row` layout because `Box` emits `--flex-direction` while the `Stack` CSS reads `--direction`. Consumers can still override `direction` for side-by-side layouts.
  - **Modal**: the content now slides in with a GPU-composited `translateY` transform instead of animating the `top` layout property. Animating `top` forced layout + paint on the main thread every frame, so on a busy page (e.g. a large list rendering as the modal opens) the spring dropped frames and the modal snapped into place. The resting position is now static and only the transform animates. Also settle the stack-depth scale at exactly `1` for a lone modal (it previously rested at `1.02`, ~2% too large).

## 0.4.0

### Minor Changes

- [#837](https://github.com/knocklabs/telegraph/pull/837) [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde) Thanks [@kylemcd](https://github.com/kylemcd)! - Migrate Modal to Base UI Dialog primitives while preserving Telegraph stacking, dismissal callbacks, autofocus callbacks, `tgphRef`, and portal styling. `trapped={false}` continues to disable focus trapping without opting out of Telegraph's modal overlay or document scroll lock behavior.

### Patch Changes

- Updated dependencies [[`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde), [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde), [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde), [`2785c9b`](https://github.com/knocklabs/telegraph/commit/2785c9bace7d5669808ee8820c265756228e6c3f), [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde), [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde), [`b78f9b6`](https://github.com/knocklabs/telegraph/commit/b78f9b6b4e209597a56094ac565978b49b777dde)]:
  - @telegraph/helpers@0.1.0
  - @telegraph/style-engine@0.3.6
  - @telegraph/button@0.7.3
  - @telegraph/layout@0.5.2
  - @telegraph/icon@0.5.3
  - @telegraph/typography@0.4.2

## 0.3.5

### Patch Changes

- [#830](https://github.com/knocklabs/telegraph/pull/830) [`f9c6e1c`](https://github.com/knocklabs/telegraph/commit/f9c6e1c078a1bd3d6a8e5eb0ce2dd6713ccc781e) Thanks [@kylemcd](https://github.com/kylemcd)! - fix(vite-config): emit declaration files to a consistent `dist/types` root

  Pin the TypeScript declaration root to `src` in the shared dts plugin config so
  every package emits its types to `dist/types/index.d.ts`. Previously, packages
  whose tsconfig omitted `rootDir` emitted to `dist/types/src/index.d.ts`, which
  did not match the `types` entrypoint declared in their `package.json`, so
  consumers received no type definitions (`@telegraph/compose-refs`, `helpers`,
  `input`, `modal`, `nextjs`, `tokens`).

  Pinning the declaration root also repairs degraded type emission that depended
  on the inferred root: `@telegraph/tabs` previously emitted a dangling
  `TgphElement` reference (`error TS2304: Cannot find name 'TgphElement'` for
  consumers), and `@telegraph/modal`'s `Content` prop type was widened to `any`.
  Both now emit correct, fully-resolved types.

  Also corrects the stale top-level `types` field in `@telegraph/tokens`.

- Updated dependencies [[`f9c6e1c`](https://github.com/knocklabs/telegraph/commit/f9c6e1c078a1bd3d6a8e5eb0ce2dd6713ccc781e), [`f71d0e6`](https://github.com/knocklabs/telegraph/commit/f71d0e6f91310a771393b01d0f3ab99579c8d5f3)]:
  - @telegraph/helpers@0.0.16
  - @telegraph/layout@0.5.1
  - @telegraph/style-engine@0.3.5
  - @telegraph/button@0.7.2
  - @telegraph/icon@0.5.2
  - @telegraph/typography@0.4.1

## 0.3.4

### Patch Changes

- [#813](https://github.com/knocklabs/telegraph/pull/813) [`ef0aa8e`](https://github.com/knocklabs/telegraph/commit/ef0aa8e6bcf08c7108a3e3cc0261d543faaf2bb2) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 0.544.0 to 1.14.0

- Updated dependencies [[`4fd635b`](https://github.com/knocklabs/telegraph/commit/4fd635b22e5b77669951d4b046b72d35fc52ace9), [`ef0aa8e`](https://github.com/knocklabs/telegraph/commit/ef0aa8e6bcf08c7108a3e3cc0261d543faaf2bb2)]:
  - @telegraph/style-engine@0.3.4
  - @telegraph/button@0.7.1
  - @telegraph/icon@0.5.1

## 0.3.3

### Patch Changes

- Updated dependencies [[`12ed121`](https://github.com/knocklabs/telegraph/commit/12ed1211ce7d8ad9316660b4f6fea4f5528a78a5)]:
  - @telegraph/button@0.7.0

## 0.3.2

### Patch Changes

- [#764](https://github.com/knocklabs/telegraph/pull/764) [`f9dcbe7`](https://github.com/knocklabs/telegraph/commit/f9dcbe7bd8c79afd3dd25329b1f6ea6df202f85a) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump motion from 12.34.3 to 12.38.0

## 0.3.1

### Patch Changes

- Updated dependencies [[`3c100cf`](https://github.com/knocklabs/telegraph/commit/3c100cf78d2b322f674e2f170860f938ea3b69a3), [`3de7713`](https://github.com/knocklabs/telegraph/commit/3de7713a8a4bba66ad07e8b3eb40acffcf79b5a4)]:
  - @telegraph/typography@0.4.0
  - @telegraph/button@0.6.0
  - @telegraph/icon@0.5.0
  - @telegraph/style-engine@0.3.2

## 0.3.0

### Minor Changes

- [#734](https://github.com/knocklabs/telegraph/pull/734) [`d3b6fee`](https://github.com/knocklabs/telegraph/commit/d3b6fee0e7cd308151efdc5921164d324ccaf045) Thanks [@ksorathia](https://github.com/ksorathia)! - Update shadow tokens to work in light and dark modes. Adjust modal, popover, menu, and tooltip to rely on shadow to apply border

### Patch Changes

- Updated dependencies [[`1de6cf1`](https://github.com/knocklabs/telegraph/commit/1de6cf1874835db4389f5e7f14fbcc694229a5de)]:
  - @telegraph/typography@0.3.0
  - @telegraph/button@0.5.1
  - @telegraph/icon@0.4.1
  - @telegraph/layout@0.5.0
  - @telegraph/style-engine@0.3.1

## 0.2.3

### Patch Changes

- Updated dependencies [[`627e61c`](https://github.com/knocklabs/telegraph/commit/627e61c3b17ccfc36f5fb835bb5f21a092efca95)]:
  - @telegraph/style-engine@0.3.0
  - @telegraph/button@0.5.0
  - @telegraph/layout@0.5.0
  - @telegraph/icon@0.4.0
  - @telegraph/typography@0.2.1

## 0.2.2

### Patch Changes

- [#709](https://github.com/knocklabs/telegraph/pull/709) [`560071e`](https://github.com/knocklabs/telegraph/commit/560071edb330493cb5db6fe9230158555cdc7da2) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - mike-kno-11947-telegraph-fix-border-color-to-look-better-in-dark-and-light

## 0.2.1

### Patch Changes

- [#693](https://github.com/knocklabs/telegraph/pull/693) [`4ab1d02`](https://github.com/knocklabs/telegraph/commit/4ab1d02cf51db16024e7098d4c9f9b963b8fac37) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump motion from 12.23.12 to 12.34.3

## 0.2.0

### Minor Changes

- [#688](https://github.com/knocklabs/telegraph/pull/688) [`8d55540`](https://github.com/knocklabs/telegraph/commit/8d5554005bea4695560efbee9ea4333ccddfc1bf) Thanks [@kylemcd](https://github.com/kylemcd)! - fix: invalid props on components would not throw type errors

### Patch Changes

- Updated dependencies [[`8d55540`](https://github.com/knocklabs/telegraph/commit/8d5554005bea4695560efbee9ea4333ccddfc1bf)]:
  - @telegraph/typography@0.2.0
  - @telegraph/button@0.4.0
  - @telegraph/layout@0.4.0
  - @telegraph/icon@0.4.0

## 0.1.22

### Patch Changes

- [#686](https://github.com/knocklabs/telegraph/pull/686) [`e93b9a6`](https://github.com/knocklabs/telegraph/commit/e93b9a6c120dcc4b3cba129c21d43e892f56c87f) Thanks [@kylemcd](https://github.com/kylemcd)! - feat: add Modal.Heading component to standardize modal titles with default size 3 and medium weight

- [#682](https://github.com/knocklabs/telegraph/pull/682) [`5196b27`](https://github.com/knocklabs/telegraph/commit/5196b2774b2aa218da7fa721ee59fd16049d18de) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump @radix-ui/react-portal from 1.1.9 to 1.1.10

## 0.1.21

### Patch Changes

- [#666](https://github.com/knocklabs/telegraph/pull/666) [`31e1ff7`](https://github.com/knocklabs/telegraph/commit/31e1ff71309215caaafdeb7085ada84a94fd07a2) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump @radix-ui/react-focus-scope from 1.1.7 to 1.1.8

## 0.1.20

### Patch Changes

- [#653](https://github.com/knocklabs/telegraph/pull/653) [`d6c6aa9`](https://github.com/knocklabs/telegraph/commit/d6c6aa9cb0e11ba96df7d7efd479c8e4652fc029) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump react and @types/react

- Updated dependencies [[`d6c6aa9`](https://github.com/knocklabs/telegraph/commit/d6c6aa9cb0e11ba96df7d7efd479c8e4652fc029)]:
  - @telegraph/style-engine@0.2.2
  - @telegraph/helpers@0.0.15
  - @telegraph/button@0.3.6
  - @telegraph/layout@0.3.3
  - @telegraph/icon@0.3.5

## 0.1.19

### Patch Changes

- [#655](https://github.com/knocklabs/telegraph/pull/655) [`b32cee5`](https://github.com/knocklabs/telegraph/commit/b32cee572cdabc573814253d20444283aebfdbd2) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump @radix-ui/react-visually-hidden from 1.2.3 to 1.2.4

- Updated dependencies [[`a8c2402`](https://github.com/knocklabs/telegraph/commit/a8c24027d5a341ab53f4e72e0f6c0fe74d0d0372)]:
  - @telegraph/icon@0.3.4
  - @telegraph/button@0.3.5

## 0.1.18

### Patch Changes

- [#648](https://github.com/knocklabs/telegraph/pull/648) [`0dee3a4`](https://github.com/knocklabs/telegraph/commit/0dee3a4fa9bc21019ed42338416311e83519a646) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump @radix-ui/react-dialog from 1.1.14 to 1.1.15

- Updated dependencies [[`c7ffe1d`](https://github.com/knocklabs/telegraph/commit/c7ffe1d85a0320dec6a05b1fd386ba0092c48e37)]:
  - @telegraph/helpers@0.0.14
  - @telegraph/button@0.3.4
  - @telegraph/icon@0.3.3
  - @telegraph/layout@0.3.2

## 0.1.17

### Patch Changes

- Updated dependencies [[`0c44b7c`](https://github.com/knocklabs/telegraph/commit/0c44b7ce809b4d5c37ea13ef31d95197f8ad0777)]:
  - @telegraph/button@0.3.3

## 0.1.16

### Patch Changes

- Updated dependencies [[`8ceb949`](https://github.com/knocklabs/telegraph/commit/8ceb949883d1df0bc279af1cbbdaead64a25e49e)]:
  - @telegraph/style-engine@0.2.1
  - @telegraph/layout@0.3.1
  - @telegraph/button@0.3.2
  - @telegraph/icon@0.3.2

## 0.1.15

### Patch Changes

- Updated dependencies [[`aeb1c2b`](https://github.com/knocklabs/telegraph/commit/aeb1c2bf0db098320ecc960debf7f99ce0bb35d3), [`7c5f127`](https://github.com/knocklabs/telegraph/commit/7c5f127d945bfe3a171032195e214454ac4291cf), [`5901b31`](https://github.com/knocklabs/telegraph/commit/5901b317bef94ae6ff3903ed5c8129bde6a4532b)]:
  - @telegraph/style-engine@0.2.0
  - @telegraph/layout@0.3.0
  - @telegraph/button@0.3.1
  - @telegraph/icon@0.3.1

## 0.1.14

### Patch Changes

- Updated dependencies [[`8d9f23c`](https://github.com/knocklabs/telegraph/commit/8d9f23cdc43701b6a281cd4ac0c6a1d5fdfe107a)]:
  - @telegraph/button@0.3.0
  - @telegraph/icon@0.3.0

## 0.1.13

### Patch Changes

- Updated dependencies [[`0073505`](https://github.com/knocklabs/telegraph/commit/00735055f9078e61ac4b31d7bc306b57c5fc6c7b)]:
  - @telegraph/button@0.2.7

## 0.1.12

### Patch Changes

- Updated dependencies [[`17a3409`](https://github.com/knocklabs/telegraph/commit/17a34098ee1c6c83ba9dd7ff65255161f2ff094c)]:
  - @telegraph/button@0.2.6

## 0.1.11

### Patch Changes

- Updated dependencies [[`3c4a714`](https://github.com/knocklabs/telegraph/commit/3c4a7142e9e9272701f924162ca938d548fef625)]:
  - @telegraph/button@0.2.5

## 0.1.10

### Patch Changes

- Updated dependencies [[`322bf1e`](https://github.com/knocklabs/telegraph/commit/322bf1e463b0a2a5b83899843d8ea54004b89b9b)]:
  - @telegraph/layout@0.2.3
  - @telegraph/button@0.2.4
  - @telegraph/icon@0.2.7

## 0.1.9

### Patch Changes

- Updated dependencies []:
  - @telegraph/layout@0.2.2
  - @telegraph/style-engine@0.1.16
  - @telegraph/button@0.2.3
  - @telegraph/icon@0.2.6

## 0.1.8

### Patch Changes

- [#583](https://github.com/knocklabs/telegraph/pull/583) [`4834ada`](https://github.com/knocklabs/telegraph/commit/4834ada4a00cdf8a9a1e524092f644d503cd3646) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 0.542.0 to 0.544.0

- Updated dependencies [[`4834ada`](https://github.com/knocklabs/telegraph/commit/4834ada4a00cdf8a9a1e524092f644d503cd3646)]:
  - @telegraph/button@0.2.2
  - @telegraph/icon@0.2.5

## 0.1.7

### Patch Changes

- Updated dependencies [[`76a99cc`](https://github.com/knocklabs/telegraph/commit/76a99cc774ccf5609cabb6ee3d429fbc5ba1dee8)]:
  - @telegraph/button@0.2.1

## 0.1.6

### Patch Changes

- Updated dependencies [[`4817bf4`](https://github.com/knocklabs/telegraph/commit/4817bf496e77214d5a99426d4a559e99fd98e8f0)]:
  - @telegraph/button@0.2.0

## 0.1.5

### Patch Changes

- [#560](https://github.com/knocklabs/telegraph/pull/560) [`efcbf52`](https://github.com/knocklabs/telegraph/commit/efcbf52f5b3b364ba20fafc3cb66bbf0681172d7) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 0.541.0 to 0.542.0

- Updated dependencies [[`efcbf52`](https://github.com/knocklabs/telegraph/commit/efcbf52f5b3b364ba20fafc3cb66bbf0681172d7)]:
  - @telegraph/button@0.1.4
  - @telegraph/icon@0.2.4

## 0.1.4

### Patch Changes

- [#542](https://github.com/knocklabs/telegraph/pull/542) [`7d587b9`](https://github.com/knocklabs/telegraph/commit/7d587b908df373676d556bd2fc3c242c37917496) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 0.539.0 to 0.541.0

- Updated dependencies [[`7d587b9`](https://github.com/knocklabs/telegraph/commit/7d587b908df373676d556bd2fc3c242c37917496)]:
  - @telegraph/button@0.1.3
  - @telegraph/icon@0.2.3

## 0.1.3

### Patch Changes

- [#535](https://github.com/knocklabs/telegraph/pull/535) [`23ae20c`](https://github.com/knocklabs/telegraph/commit/23ae20c41f62e6f0a8c6d5c60db882a24cf8512d) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump lucide-react from 0.525.0 to 0.539.0

- Updated dependencies [[`23ae20c`](https://github.com/knocklabs/telegraph/commit/23ae20c41f62e6f0a8c6d5c60db882a24cf8512d)]:
  - @telegraph/button@0.1.2
  - @telegraph/icon@0.2.2

## 0.1.2

### Patch Changes

- [#532](https://github.com/knocklabs/telegraph/pull/532) [`c0244e3`](https://github.com/knocklabs/telegraph/commit/c0244e3f4b6232f633ba4d99bb0eb603909c87fa) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump motion from 12.23.0 to 12.23.12

## 0.1.1

### Patch Changes

- [#524](https://github.com/knocklabs/telegraph/pull/524) [`fd14d50`](https://github.com/knocklabs/telegraph/commit/fd14d509c3f3f76eafc07d08c73e30db79255a2e) Thanks [@kylemcd](https://github.com/kylemcd)! - bump packages to get tokens upgrades

- Updated dependencies [[`fd14d50`](https://github.com/knocklabs/telegraph/commit/fd14d509c3f3f76eafc07d08c73e30db79255a2e)]:
  - @telegraph/button@0.1.1
  - @telegraph/icon@0.2.1
  - @telegraph/layout@0.2.1
  - @telegraph/style-engine@0.1.15

## 0.1.0

### Minor Changes

- [#519](https://github.com/knocklabs/telegraph/pull/519) [`aa0df27`](https://github.com/knocklabs/telegraph/commit/aa0df2714578f411fd7c80ce3610713d6e77d053) Thanks [@ksorathia](https://github.com/ksorathia)! - Standardize spacing and style across primitives.

### Patch Changes

- Updated dependencies [[`aa0df27`](https://github.com/knocklabs/telegraph/commit/aa0df2714578f411fd7c80ce3610713d6e77d053)]:
  - @telegraph/button@0.1.0
  - @telegraph/icon@0.2.0

## 0.0.86

### Patch Changes

- Updated dependencies [[`bca0117`](https://github.com/knocklabs/telegraph/commit/bca011776c3b8b96e4f46a049578fcd7a167e052)]:
  - @telegraph/layout@0.2.0
  - @telegraph/button@0.0.84
  - @telegraph/style-engine@0.1.14
  - @telegraph/icon@0.1.1

## 0.0.85

### Patch Changes

- [#502](https://github.com/knocklabs/telegraph/pull/502) [`6e5d6c3`](https://github.com/knocklabs/telegraph/commit/6e5d6c313f630f2095c7ef3622520daf8e3ab1e2) Thanks [@kylemcd](https://github.com/kylemcd)! - update packages to use react-m and remove animate presence to shrink bundle

- [#501](https://github.com/knocklabs/telegraph/pull/501) [`dc12662`](https://github.com/knocklabs/telegraph/commit/dc12662f6f41697d976d0978871a567d564777e8) Thanks [@kylemcd](https://github.com/kylemcd)! - deprecate usage of `@telegraph/motion` in favor of tiny `motion` package

- [#498](https://github.com/knocklabs/telegraph/pull/498) [`99e01e3`](https://github.com/knocklabs/telegraph/commit/99e01e3dcf7508af0bfae14e9b62cccff7af3388) Thanks [@kylemcd](https://github.com/kylemcd)! - update imports for the `Lucide` object from `@telegraph/icon` to import icons directly from `lucide-react` instead.

- Updated dependencies [[`99e01e3`](https://github.com/knocklabs/telegraph/commit/99e01e3dcf7508af0bfae14e9b62cccff7af3388), [`e554068`](https://github.com/knocklabs/telegraph/commit/e554068b0f9ca5a1e8fe9d6f27dd2a30373a3cc8), [`dc12662`](https://github.com/knocklabs/telegraph/commit/dc12662f6f41697d976d0978871a567d564777e8), [`99e01e3`](https://github.com/knocklabs/telegraph/commit/99e01e3dcf7508af0bfae14e9b62cccff7af3388), [`2d3e1cd`](https://github.com/knocklabs/telegraph/commit/2d3e1cddd8a6bfac7108e350649f81bdc18f57c8)]:
  - @telegraph/icon@0.1.0
  - @telegraph/layout@0.1.21
  - @telegraph/button@0.0.83

## 0.0.84

### Patch Changes

- [#494](https://github.com/knocklabs/telegraph/pull/494) [`e769470`](https://github.com/knocklabs/telegraph/commit/e7694701fb63ebc65d9fe77d9a89c8f0bf557b67) Thanks [@kylemcd](https://github.com/kylemcd)! - update package exports to be in the correct order

- [#495](https://github.com/knocklabs/telegraph/pull/495) [`f5d6a69`](https://github.com/knocklabs/telegraph/commit/f5d6a693e078dbfa1c99a78dc7b8ec6a9c34218a) Thanks [@kylemcd](https://github.com/kylemcd)! - fix typescript build issues

- [#493](https://github.com/knocklabs/telegraph/pull/493) [`5209f6d`](https://github.com/knocklabs/telegraph/commit/5209f6d6c8ed9d71d61c76c089541b14d3369a35) Thanks [@kylemcd](https://github.com/kylemcd)! - update radix deps to latest

- Updated dependencies [[`e769470`](https://github.com/knocklabs/telegraph/commit/e7694701fb63ebc65d9fe77d9a89c8f0bf557b67)]:
  - @telegraph/style-engine@0.1.13
  - @telegraph/helpers@0.0.13
  - @telegraph/button@0.0.82
  - @telegraph/layout@0.1.20
  - @telegraph/icon@0.0.55

## 0.0.83

### Patch Changes

- Updated dependencies [[`def8e98`](https://github.com/knocklabs/telegraph/commit/def8e983fe8d90d3d35f8ffe81ceb9daa46e1b30)]:
  - @telegraph/style-engine@0.1.12
  - @telegraph/layout@0.1.19
  - @telegraph/button@0.0.81
  - @telegraph/helpers@0.0.12
  - @telegraph/icon@0.0.54

## 0.0.82

### Patch Changes

- Updated dependencies [[`45d2fe1`](https://github.com/knocklabs/telegraph/commit/45d2fe1284b97f984fb08f118e25a9d6bc58c353)]:
  - @telegraph/layout@0.1.18
  - @telegraph/button@0.0.80
  - @telegraph/icon@0.0.53

## 0.0.81

### Patch Changes

- Updated dependencies []:
  - @telegraph/layout@0.1.17
  - @telegraph/style-engine@0.1.11
  - @telegraph/button@0.0.79
  - @telegraph/icon@0.0.52

## 0.0.80

### Patch Changes

- [#461](https://github.com/knocklabs/telegraph/pull/461) [`3a95302`](https://github.com/knocklabs/telegraph/commit/3a953020babbe721cce08efb2ae67dde9554eacb) Thanks [@dependabot](https://github.com/apps/dependabot)! - bump @radix-ui/react-dialog

- [#453](https://github.com/knocklabs/telegraph/pull/453) [`fa140c7`](https://github.com/knocklabs/telegraph/commit/fa140c7af8fa30c06a9b65d365304d279055efd8) Thanks [@dependabot](https://github.com/apps/dependabot)! - updates @radix-ui/react-visually-hidden

## 0.0.79

### Patch Changes

- Updated dependencies [[`8338d18`](https://github.com/knocklabs/telegraph/commit/8338d18f02c1437fe5f7532bc6d9e3c0b43b03e1)]:
  - @telegraph/icon@0.0.51
  - @telegraph/button@0.0.78

## 0.0.78

### Patch Changes

- Updated dependencies [[`0dcbd65`](https://github.com/knocklabs/telegraph/commit/0dcbd65ba294edd97cdc4159533a8516433cd3c9)]:
  - @telegraph/button@0.0.77

## 0.0.77

### Patch Changes

- Updated dependencies [[`955c255`](https://github.com/knocklabs/telegraph/commit/955c25512468a67717de9e56a6b49f72ff53279e)]:
  - @telegraph/helpers@0.0.12
  - @telegraph/button@0.0.76
  - @telegraph/icon@0.0.50
  - @telegraph/layout@0.1.16

## 0.0.76

### Patch Changes

- Updated dependencies [[`dfafb5d`](https://github.com/knocklabs/telegraph/commit/dfafb5de1da5664bbe832fa0a36518ee53fed162)]:
  - @telegraph/style-engine@0.1.10
  - @telegraph/button@0.0.75
  - @telegraph/layout@0.1.15
  - @telegraph/icon@0.0.49

## 0.0.75

### Patch Changes

- Updated dependencies [[`c738dff`](https://github.com/knocklabs/telegraph/commit/c738dff0c3686f72cb366d4dd001fbc467dec132)]:
  - @telegraph/style-engine@0.1.9
  - @telegraph/button@0.0.74
  - @telegraph/icon@0.0.48
  - @telegraph/layout@0.1.14

## 0.0.74

### Patch Changes

- Updated dependencies [[`061bb93`](https://github.com/knocklabs/telegraph/commit/061bb9367a211650add6e2f54cbce5c85b69a137)]:
  - @telegraph/layout@0.1.13
  - @telegraph/button@0.0.73
  - @telegraph/icon@0.0.47

## 0.0.73

### Patch Changes

- [#384](https://github.com/knocklabs/telegraph/pull/384) [`552fb82`](https://github.com/knocklabs/telegraph/commit/552fb82a33203c87e58715b4a52ea0c360999636) Thanks [@dependabot](https://github.com/apps/dependabot)! - upgrade typescript dep

- Updated dependencies [[`552fb82`](https://github.com/knocklabs/telegraph/commit/552fb82a33203c87e58715b4a52ea0c360999636)]:
  - @telegraph/style-engine@0.1.8
  - @telegraph/helpers@0.0.11
  - @telegraph/button@0.0.72
  - @telegraph/layout@0.1.12
  - @telegraph/icon@0.0.46

## 0.0.72

### Patch Changes

- [#408](https://github.com/knocklabs/telegraph/pull/408) [`916d37c`](https://github.com/knocklabs/telegraph/commit/916d37cc78433eeb70a93e041b18f951d2d25bcd) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - chore: minor upgrades to react, fixes peer dependency issues

- [#409](https://github.com/knocklabs/telegraph/pull/409) [`734b5c5`](https://github.com/knocklabs/telegraph/commit/734b5c5ee2ac0484a09f534148a4ca1cf23fb3d0) Thanks [@MikeCarbone](https://github.com/MikeCarbone)! - chore: adds React 19 as a peer dependency

- Updated dependencies [[`916d37c`](https://github.com/knocklabs/telegraph/commit/916d37cc78433eeb70a93e041b18f951d2d25bcd), [`734b5c5`](https://github.com/knocklabs/telegraph/commit/734b5c5ee2ac0484a09f534148a4ca1cf23fb3d0)]:
  - @telegraph/button@0.0.71
  - @telegraph/helpers@0.0.10
  - @telegraph/icon@0.0.45
  - @telegraph/layout@0.1.11
  - @telegraph/style-engine@0.1.7

## 0.0.69

### Patch Changes

- Updated dependencies [[`4e67707`](https://github.com/knocklabs/telegraph/commit/4e677077ed644bd2861401986c3a4350d26d0c05)]:
  - @telegraph/button@0.0.68

## 0.0.68

### Patch Changes

- Updated dependencies [[`2925a69`](https://github.com/knocklabs/telegraph/commit/2925a699379f14b08fc91d2c5f84a143dfda01eb)]:
  - @telegraph/layout@0.1.8
  - @telegraph/button@0.0.67
  - @telegraph/style-engine@0.1.4
  - @telegraph/helpers@0.0.7
  - @telegraph/icon@0.0.42

## 0.0.67

### Patch Changes

- Updated dependencies [[`19d31b1`](https://github.com/knocklabs/telegraph/commit/19d31b165203c8a00186733b35d83c70bcbf32fc)]:
  - @telegraph/button@0.0.66

## 0.0.66

### Patch Changes

- Updated dependencies [[`1a6d741`](https://github.com/knocklabs/telegraph/commit/1a6d7418990003585f58c64d7a8d023e8058b021)]:
  - @telegraph/button@0.0.65

## 0.0.65

### Patch Changes

- Updated dependencies [[`47723a4`](https://github.com/knocklabs/telegraph/commit/47723a426e1734d6bfa6c69000690875d0d101cc)]:
  - @telegraph/layout@0.1.6
  - @telegraph/button@0.0.64
  - @telegraph/icon@0.0.41

## 0.0.64

### Patch Changes

- Updated dependencies [[`00be1af`](https://github.com/knocklabs/telegraph/commit/00be1af7e04c1d0aba3dc42a8cf2943b9cf2cfc7)]:
  - @telegraph/button@0.0.63

## 0.0.63

### Patch Changes

- Updated dependencies [[`ede88ff`](https://github.com/knocklabs/telegraph/commit/ede88ffd76c081ee66b0c879a4f97ea0d49a6aa9)]:
  - @telegraph/button@0.0.62

## 0.0.62

### Patch Changes

- Updated dependencies []:
  - @telegraph/button@0.0.61
  - @telegraph/icon@0.0.40

## 0.0.61

### Patch Changes

- Updated dependencies [[`67e54c0`](https://github.com/knocklabs/telegraph/commit/67e54c0aa06281579cdfb62f7ceb5792cba02b1c)]:
  - @telegraph/button@0.0.60

## 0.0.60

### Patch Changes

- Updated dependencies [[`648fbc6`](https://github.com/knocklabs/telegraph/commit/648fbc6182350be7734a9524d4cbee549d9372af)]:
  - @telegraph/style-engine@0.1.3
  - @telegraph/button@0.0.59
  - @telegraph/layout@0.1.5
  - @telegraph/icon@0.0.39

## 0.0.59

### Patch Changes

- Updated dependencies [[`094cb1c`](https://github.com/knocklabs/telegraph/commit/094cb1cb32ab65f5c985cf5497997ec955ff3b89)]:
  - @telegraph/style-engine@0.1.2
  - @telegraph/button@0.0.58
  - @telegraph/layout@0.1.4
  - @telegraph/icon@0.0.38

## 0.0.58

### Patch Changes

- [#373](https://github.com/knocklabs/telegraph/pull/373) [`8f699f0`](https://github.com/knocklabs/telegraph/commit/8f699f03c7ce28e85299512811b95eb4631921bc) Thanks [@kylemcd](https://github.com/kylemcd)! - combobox improvements

## 0.0.57

### Patch Changes

- Updated dependencies [[`a748be4`](https://github.com/knocklabs/telegraph/commit/a748be4d48b4e26908deaa120389598e185007c6), [`22ac9d0`](https://github.com/knocklabs/telegraph/commit/22ac9d0ff28ef0966edd31a4016c76d8a7ae91ad), [`8fdf776`](https://github.com/knocklabs/telegraph/commit/8fdf77633d6991014ffa55b32b1ba45ef124f917), [`6cf176f`](https://github.com/knocklabs/telegraph/commit/6cf176fc3272d89d725951b5024dd0db4cf9a4e8), [`6cf176f`](https://github.com/knocklabs/telegraph/commit/6cf176fc3272d89d725951b5024dd0db4cf9a4e8), [`bc6c1f4`](https://github.com/knocklabs/telegraph/commit/bc6c1f4223380b310487d72dc4153e499f07fefe)]:
  - @telegraph/style-engine@0.1.1
  - @telegraph/button@0.0.57
  - @telegraph/layout@0.1.3
  - @telegraph/icon@0.0.37

## 0.0.56

### Patch Changes

- Updated dependencies [[`a9ece46`](https://github.com/knocklabs/telegraph/commit/a9ece460f0b90927e3808c83d6c90eabb118aed0)]:
  - @telegraph/layout@0.1.2
  - @telegraph/button@0.0.56
  - @telegraph/icon@0.0.36

## 0.0.55

### Patch Changes

- Updated dependencies [[`6a9c100`](https://github.com/knocklabs/telegraph/commit/6a9c10012e435b297756adff6b89976453e5d890)]:
  - @telegraph/layout@0.1.1
  - @telegraph/button@0.0.55
  - @telegraph/icon@0.0.35

## 0.0.54

### Patch Changes

- Updated dependencies [[`7ef8fe2`](https://github.com/knocklabs/telegraph/commit/7ef8fe2df51b1f632163918095a5496322277cad)]:
  - @telegraph/style-engine@0.1.0
  - @telegraph/button@0.0.54
  - @telegraph/layout@0.1.0
  - @telegraph/icon@0.0.34

## 0.0.53

### Patch Changes

- [#322](https://github.com/knocklabs/telegraph/pull/322) [`edfaa7d`](https://github.com/knocklabs/telegraph/commit/edfaa7d0d5c1e2b0b2104746954af98b4196e439) Thanks [@mattmikolay](https://github.com/mattmikolay)! - Remove console.log in Modal component

## 0.0.52

### Patch Changes

- Updated dependencies [[`fe1a1fb`](https://github.com/knocklabs/telegraph/commit/fe1a1fb882e50e551d3f00a201057b040ed28559)]:
  - @telegraph/button@0.0.53

## 0.0.51

### Patch Changes

- [`952961b`](https://github.com/knocklabs/telegraph/commit/952961b06e5aab097df4b4fe79f7ae51a5a06f1a) Thanks [@kylemcd](https://github.com/kylemcd)! - respect top layer logic in dismissable layer + remove from layers if closed outside of component

## 0.0.50

### Patch Changes

- [`9d28f9c`](https://github.com/knocklabs/telegraph/commit/9d28f9ca6024e20b8bf4e537dab53aa9f9d127a3) Thanks [@kylemcd](https://github.com/kylemcd)! - Remove layer concept because of modal re-rendering issues

## 0.0.49

### Patch Changes

- [#313](https://github.com/knocklabs/telegraph/pull/313) [`0b3a8f0`](https://github.com/knocklabs/telegraph/commit/0b3a8f0a4350851709edb63edc192793a87c249a) Thanks [@kylemcd](https://github.com/kylemcd)! - fix some modal stacking issues by making modals exist in portals

## 0.0.48

### Patch Changes

- [#304](https://github.com/knocklabs/telegraph/pull/304) [`5406a48`](https://github.com/knocklabs/telegraph/commit/5406a48748577104a9cdcad5bbb46b617bb6b8cb) Thanks [@kylemcd](https://github.com/kylemcd)! - fix modal overflow issue

## 0.0.47

### Patch Changes

- [#295](https://github.com/knocklabs/telegraph/pull/295) [`17d9d04`](https://github.com/knocklabs/telegraph/commit/17d9d0468df142513e6ef49d7adfe18b25e2fb79) Thanks [@kylemcd](https://github.com/kylemcd)! - modal stacking

## 0.0.46

### Patch Changes

- Updated dependencies [[`0edd299`](https://github.com/knocklabs/telegraph/commit/0edd299e6b30da3d4f6ddbd9e310ed2bf651bb24)]:
  - @telegraph/button@0.0.52

## 0.0.45

### Patch Changes

- Updated dependencies [[`fcfcda8`](https://github.com/knocklabs/telegraph/commit/fcfcda8072122e994563889ee739bc6952175cc1)]:
  - @telegraph/button@0.0.51
  - @telegraph/icon@0.0.33

## 0.0.44

### Patch Changes

- Updated dependencies [[`4d3cc53`](https://github.com/knocklabs/telegraph/commit/4d3cc53c680d1008e0f8756f355b02e7267466a1)]:
  - @telegraph/style-engine@0.0.5
  - @telegraph/button@0.0.50
  - @telegraph/layout@0.0.30
  - @telegraph/icon@0.0.32

## 0.0.43

### Patch Changes

- Updated dependencies [[`b911382`](https://github.com/knocklabs/telegraph/commit/b91138250f415d463fe3204ba7e042c38bf437cd)]:
  - @telegraph/helpers@0.0.7
  - @telegraph/button@0.0.49
  - @telegraph/icon@0.0.31
  - @telegraph/layout@0.0.29

## 0.0.42

### Patch Changes

- Updated dependencies [[`2057be9`](https://github.com/knocklabs/telegraph/commit/2057be911a46aa77bb252e62cd86ce737b20b309)]:
  - @telegraph/icon@0.0.30
  - @telegraph/button@0.0.48

## 0.0.41

### Patch Changes

- [#232](https://github.com/knocklabs/telegraph/pull/232) [`1248714`](https://github.com/knocklabs/telegraph/commit/1248714f5af3a1315bc8ae79fa5517cb5cf8fad2) Thanks [@kylemcd](https://github.com/kylemcd)! - update modal background + style engine migration

## 0.0.40

### Patch Changes

- [#230](https://github.com/knocklabs/telegraph/pull/230) [`975c1c6`](https://github.com/knocklabs/telegraph/commit/975c1c6041924492b6945e7fee92d563fc077011) Thanks [@connorlindsey](https://github.com/connorlindsey)! - fix: update default modal max width

## 0.0.39

### Patch Changes

- Updated dependencies [[`ddd7880`](https://github.com/knocklabs/telegraph/commit/ddd7880d56f0bfd05712722febd778b6ad69c651)]:
  - @telegraph/button@0.0.47

## 0.0.38

### Patch Changes

- Updated dependencies [[`1b0bb33`](https://github.com/knocklabs/telegraph/commit/1b0bb333d6ca1664971d19d48d3b036c6711d554)]:
  - @telegraph/helpers@0.0.6
  - @telegraph/button@0.0.46
  - @telegraph/icon@0.0.29
  - @telegraph/layout@0.0.28

## 0.0.37

### Patch Changes

- Updated dependencies [[`61fa6d5`](https://github.com/knocklabs/telegraph/commit/61fa6d5b94b9b96e1a8d679f840dbafea12e9fc3)]:
  - @telegraph/button@0.0.45

## 0.0.36

### Patch Changes

- Updated dependencies [[`e30e06a`](https://github.com/knocklabs/telegraph/commit/e30e06a7e6bafc6b7aefcf26228e432f2e3906c9)]:
  - @telegraph/button@0.0.44
  - @telegraph/layout@0.0.27
  - @telegraph/icon@0.0.28

## 0.0.35

### Patch Changes

- Updated dependencies [[`4d642b2`](https://github.com/knocklabs/telegraph/commit/4d642b2e06fc6b11accc71493f3cc34208204043)]:
  - @telegraph/button@0.0.43

## 0.0.34

### Patch Changes

- Updated dependencies []:
  - @telegraph/button@0.0.42

## 0.0.33

### Patch Changes

- [`fcf5b5d`](https://github.com/knocklabs/telegraph/commit/fcf5b5d8ca887ec2a091642c838978e3c79c890f) Thanks [@kylemcd](https://github.com/kylemcd)! - add height to content and allow for stack props

## 0.0.32

### Patch Changes

- Updated dependencies [[`661854e`](https://github.com/knocklabs/telegraph/commit/661854eba8553eb7a112d1f3f5f5555a27729581)]:
  - @telegraph/helpers@0.0.5
  - @telegraph/button@0.0.41
  - @telegraph/icon@0.0.27
  - @telegraph/layout@0.0.26

## 0.0.31

### Patch Changes

- Updated dependencies [[`8e0c74d`](https://github.com/knocklabs/telegraph/commit/8e0c74d9acbf4db303096fd932bb5c7831d58e6e)]:
  - @telegraph/layout@0.0.25
  - @telegraph/button@0.0.40
  - @telegraph/icon@0.0.26

## 0.0.30

### Patch Changes

- Updated dependencies [[`f59e54f`](https://github.com/knocklabs/telegraph/commit/f59e54f3eff21ba71b2795518d5cf2921bc2c4ee)]:
  - @telegraph/layout@0.0.24
  - @telegraph/button@0.0.39
  - @telegraph/icon@0.0.25

## 0.0.29

### Patch Changes

- Updated dependencies [[`ff27b63`](https://github.com/knocklabs/telegraph/commit/ff27b639bf322ebbade79971285075fbc0193f91)]:
  - @telegraph/button@0.0.38

## 0.0.28

### Patch Changes

- Updated dependencies [[`1197f66`](https://github.com/knocklabs/telegraph/commit/1197f6683e3a278c3f5ba241fe9750d7c268819a)]:
  - @telegraph/button@0.0.37
  - @telegraph/icon@0.0.24
  - @telegraph/layout@0.0.23

## 0.0.27

### Patch Changes

- Updated dependencies [[`8861157`](https://github.com/knocklabs/telegraph/commit/8861157ed25d0f1cf35f0ecd233b8cfdbeeb80f3)]:
  - @telegraph/button@0.0.36
  - @telegraph/layout@0.0.23
  - @telegraph/icon@0.0.24

## 0.0.26

### Patch Changes

- Updated dependencies [[`c137373`](https://github.com/knocklabs/telegraph/commit/c13737376b8f0a3087aa73ce9befc0bd8b465ec5)]:
  - @telegraph/layout@0.0.22
  - @telegraph/button@0.0.35
  - @telegraph/icon@0.0.23

## 0.0.25

### Patch Changes

- Updated dependencies [[`8ffea36`](https://github.com/knocklabs/telegraph/commit/8ffea3699aaba5fdfb011f4249d9237d38a36dc6)]:
  - @telegraph/button@0.0.34

## 0.0.24

### Patch Changes

- [#174](https://github.com/knocklabs/telegraph/pull/174) [`9ab56ad`](https://github.com/knocklabs/telegraph/commit/9ab56ad877b964e1f21ff24312957cc6df519756) Thanks [@kylemcd](https://github.com/kylemcd)! - audit and fix dependencies

- [#172](https://github.com/knocklabs/telegraph/pull/172) [`96ac617`](https://github.com/knocklabs/telegraph/commit/96ac61740a39fa8f769946afdf16e02434c39770) Thanks [@kylemcd](https://github.com/kylemcd)! - button style-engine migration

- Updated dependencies [[`9ab56ad`](https://github.com/knocklabs/telegraph/commit/9ab56ad877b964e1f21ff24312957cc6df519756), [`96ac617`](https://github.com/knocklabs/telegraph/commit/96ac61740a39fa8f769946afdf16e02434c39770)]:
  - @telegraph/helpers@0.0.4
  - @telegraph/button@0.0.33
  - @telegraph/layout@0.0.21
  - @telegraph/icon@0.0.22

## 0.0.23

### Patch Changes

- Updated dependencies []:
  - @telegraph/layout@0.0.20
  - @telegraph/icon@0.0.21
  - @telegraph/button@0.0.32

## 0.0.22

### Patch Changes

- Updated dependencies [[`29d94d5`](https://github.com/knocklabs/telegraph/commit/29d94d5dba8a085363db70f8979a6687fc2fd33d)]:
  - @telegraph/layout@0.0.19
  - @telegraph/icon@0.0.20
  - @telegraph/button@0.0.31

## 0.0.21

### Patch Changes

- [#162](https://github.com/knocklabs/telegraph/pull/162) [`5baffd9`](https://github.com/knocklabs/telegraph/commit/5baffd925a0abcd5c1cc0cbe75ec865271c30375) Thanks [@kylemcd](https://github.com/kylemcd)! - fixes issues stemming from the change to the new style engine

- Updated dependencies [[`5baffd9`](https://github.com/knocklabs/telegraph/commit/5baffd925a0abcd5c1cc0cbe75ec865271c30375), [`1c2ac3b`](https://github.com/knocklabs/telegraph/commit/1c2ac3bed11f2811423587b5189db286359df062)]:
  - @telegraph/layout@0.0.18
  - @telegraph/button@0.0.30
  - @telegraph/icon@0.0.19

## 0.0.20

### Patch Changes

- Updated dependencies [[`2c2f92d`](https://github.com/knocklabs/telegraph/commit/2c2f92d5533d555b425d42bd996142845123b745)]:
  - @telegraph/layout@0.0.17
  - @telegraph/icon@0.0.18
  - @telegraph/button@0.0.29

## 0.0.19

### Patch Changes

- Updated dependencies [[`16ded5e`](https://github.com/knocklabs/telegraph/commit/16ded5eccf84742c53d010b0fe0b073dac3809a9)]:
  - @telegraph/button@0.0.28

## 0.0.18

### Patch Changes

- Updated dependencies [[`387998b`](https://github.com/knocklabs/telegraph/commit/387998b7b6acc57d93d9c296d107c46ac27774ed)]:
  - @telegraph/button@0.0.27
  - @telegraph/icon@0.0.17

## 0.0.17

### Patch Changes

- Updated dependencies [[`4de8bd8`](https://github.com/knocklabs/telegraph/commit/4de8bd8b310a82f710e0c03662461738337c10e9)]:
  - @telegraph/button@0.0.26

## 0.0.16

### Patch Changes

- [#135](https://github.com/knocklabs/telegraph/pull/135) [`7763f43`](https://github.com/knocklabs/telegraph/commit/7763f43a9db615f3dfa958a09dd1cbd6c8c4a906) Thanks [@kylemcd](https://github.com/kylemcd)! - combobox + supporting work

- Updated dependencies [[`7763f43`](https://github.com/knocklabs/telegraph/commit/7763f43a9db615f3dfa958a09dd1cbd6c8c4a906)]:
  - @telegraph/button@0.0.25
  - @telegraph/layout@0.0.16
  - @telegraph/icon@0.0.16

## 0.0.15

### Patch Changes

- Updated dependencies []:
  - @telegraph/layout@0.0.15
  - @telegraph/icon@0.0.15
  - @telegraph/button@0.0.24

## 0.0.14

### Patch Changes

- [#140](https://github.com/knocklabs/telegraph/pull/140) [`d159e89`](https://github.com/knocklabs/telegraph/commit/d159e899e898e97552f8c7efadf0f78b7ed5f5a6) Thanks [@kylemcd](https://github.com/kylemcd)! - Allow for full width modal without bleeding to the edges

## 0.0.13

### Patch Changes

- Updated dependencies [[`b7d93db`](https://github.com/knocklabs/telegraph/commit/b7d93dbb58de35c0be3b78c067d93f695955a5bf)]:
  - @telegraph/layout@0.0.14
  - @telegraph/icon@0.0.14
  - @telegraph/button@0.0.23

## 0.0.12

### Patch Changes

- [#136](https://github.com/knocklabs/telegraph/pull/136) [`89ad0f4`](https://github.com/knocklabs/telegraph/commit/89ad0f4b72a3d5e4f60dfda2a7352da1117e69cc) Thanks [@kylemcd](https://github.com/kylemcd)! - fix modal not being able to scroll

## 0.0.11

### Patch Changes

- Updated dependencies [[`8d4c7bb`](https://github.com/knocklabs/telegraph/commit/8d4c7bb5031747c185faa31c0bc0aef7bd14d01c)]:
  - @telegraph/layout@0.0.13
  - @telegraph/button@0.0.22
  - @telegraph/icon@0.0.13

## 0.0.10

### Patch Changes

- Updated dependencies [[`2c8206f`](https://github.com/knocklabs/telegraph/commit/2c8206f4f5e8850c0a64eee578fad8cf0b0d7634)]:
  - @telegraph/button@0.0.21

## 0.0.9

### Patch Changes

- [#124](https://github.com/knocklabs/telegraph/pull/124) [`def3d89`](https://github.com/knocklabs/telegraph/commit/def3d89056aa54c0d24f74e33bc04df8efc712d9) Thanks [@kylemcd](https://github.com/kylemcd)! - better ts support for as prop with custom tgphRef

- Updated dependencies [[`04e1459`](https://github.com/knocklabs/telegraph/commit/04e14597ed2148354923023b3668f63387ce63c4), [`def3d89`](https://github.com/knocklabs/telegraph/commit/def3d89056aa54c0d24f74e33bc04df8efc712d9), [`790c5e0`](https://github.com/knocklabs/telegraph/commit/790c5e0626c9b99451214f892def9807165d9572)]:
  - @telegraph/button@0.0.20
  - @telegraph/layout@0.0.12
  - @telegraph/icon@0.0.12

## 0.0.8

### Patch Changes

- Updated dependencies [[`c0647b8`](https://github.com/knocklabs/telegraph/commit/c0647b81149fbeae8d0a35629e04c2b95bd74d80), [`33a183c`](https://github.com/knocklabs/telegraph/commit/33a183cb834e3553251ab855c30ab93d512a3e38)]:
  - @telegraph/layout@0.0.11
  - @telegraph/button@0.0.19
  - @telegraph/icon@0.0.11

## 0.0.7

### Patch Changes

- Updated dependencies [[`aa7b43d`](https://github.com/knocklabs/telegraph/commit/aa7b43d6a43aadab268abb2d93c67ad2c9dd981a), [`a93cecc`](https://github.com/knocklabs/telegraph/commit/a93cecce8fd3723759c340812bbd2fd71aa57644)]:
  - @telegraph/layout@0.0.10
  - @telegraph/icon@0.0.10
  - @telegraph/button@0.0.18

## 0.0.6

### Patch Changes

- Updated dependencies [[`c4fd745`](https://github.com/knocklabs/telegraph/commit/c4fd74560d25ae6905f4d9230714786b09d365b1)]:
  - @telegraph/button@0.0.17

## 0.0.5

### Patch Changes

- [`eef3c48`](https://github.com/knocklabs/telegraph/commit/eef3c48dccd0ebcbe00227639216ceabb7424830) Thanks [@kylemcd](https://github.com/kylemcd)! - make modal fixed position instead of absolute

## 0.0.4

### Patch Changes

- [#100](https://github.com/knocklabs/telegraph/pull/100) [`3bd1027`](https://github.com/knocklabs/telegraph/commit/3bd102788a44385cd9c5804511bd1610f4f57b6a) Thanks [@kylemcd](https://github.com/kylemcd)! - update modal button sizes to match design system correctly

## 0.0.3

### Patch Changes

- [#98](https://github.com/knocklabs/telegraph/pull/98) [`1e06a4e`](https://github.com/knocklabs/telegraph/commit/1e06a4e505ec5a2d6bdebf3d6355fa9c7f8d12fa) Thanks [@kylemcd](https://github.com/kylemcd)! - updates to modal component for production use

- Updated dependencies [[`1e06a4e`](https://github.com/knocklabs/telegraph/commit/1e06a4e505ec5a2d6bdebf3d6355fa9c7f8d12fa)]:
  - @telegraph/layout@0.0.9
  - @telegraph/icon@0.0.9
  - @telegraph/button@0.0.16

## 0.0.2

### Patch Changes

- Updated dependencies [[`f824b03`](https://github.com/knocklabs/telegraph/commit/f824b036d09bae518becb14b409955e9b085a8f3)]:
  - @telegraph/layout@0.0.8

## 0.0.1

### Patch Changes

- [#86](https://github.com/knocklabs/telegraph/pull/86) [`0944c50`](https://github.com/knocklabs/telegraph/commit/0944c50e3043ab010405db468733a78c618777d0) Thanks [@kylemcd](https://github.com/kylemcd)! - Layout component improvements + early modal version

- Updated dependencies [[`0944c50`](https://github.com/knocklabs/telegraph/commit/0944c50e3043ab010405db468733a78c618777d0)]:
  - @telegraph/layout@0.0.7
