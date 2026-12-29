# Context window · 上下文窗口

[Iconary #289](https://github.com/pradhan-not-found/Iconary/issues/289) · [MIT](LICENSE)

Two brackets show the limits of a model’s context. The short and long segments inside represent tokens. The same four segments are cut out of the filled version. The paths use a 24 × 24 viewBox and inherit `currentColor`.

![Outline, filled and duotone context windows on light and dark backgrounds](preview.png)

[Outline](context-window.svg) · [Filled](context-window-filled.svg) · [Duotone](context-window-duotone.svg)

The [Git patch](context-window.patch) includes the three SVGs and a registry entry for Iconary at [e42c784](https://github.com/pradhan-not-found/Iconary/commit/e42c7840c6ea0e6c69e6d1173e463a347fa08966). It is a proposal, generated with AI assistance and checked by rendering the SVGs. To check it from the root of an Iconary checkout, run `git apply --check /path/to/context-window.patch`.
