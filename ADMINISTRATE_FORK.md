# Administrate fork of sanity-plugin-media

This fork carries small fixes that upstream has not yet released. It is consumed
by the marketing-site Sanity Studio as a git dependency:

```jsonc
// studio/package.json
"sanity-plugin-media": "github:alexelash/sanity-plugin-media#administrate-customizations"
```

`sanity dev` resolves the package's `"source"` export (compiles `src/` directly),
but `sanity build` (production) resolves `dist/`. So the built `dist/` is
**committed to this branch** (it is normally gitignored) — that makes the fork
installable as a git dependency without a build step at consume time. The
`husky` `prepare` hook is removed so `npm install` from git does not fail.

After changing `src/`, rebuild and commit `dist/`:

```bash
npm install --legacy-peer-deps
npm run build
git add -f dist && git commit -m "Rebuild dist"
```

## Customizations on the `administrate-customizations` branch

Branched off the `v4.3.0` tag.

1. **Asset editor saves reliably from within a document** — `onSubmit` in
   `src/components/DialogAssetEdit/index.tsx` now uses `currentAsset` (the
   snapshot fallback) instead of `assetItem?.asset` (the redux-store copy, which
   is often empty when the editor is opened from a nested image field, causing
   Save to silently no-op). Upstream issue
   [#272](https://github.com/sanity-io/sanity-plugin-media/issues/272).
2. **Tags-panel toggle icon** — `src/components/Controls/index.tsx` uses
   `TagsIcon` from `@sanity/icons` instead of the plugin's custom `TagIcon` SVG,
   which rendered incorrectly.

## Pulling upstream updates

```bash
git remote add upstream https://github.com/sanity-io/sanity-plugin-media.git  # once
git fetch upstream --tags
git checkout administrate-customizations
git merge v4.4.0    # or rebase onto the new tag; resolve conflicts in the two files above
git push origin administrate-customizations
```

Then bump the ref in `studio/package.json` if you pin to a specific commit.
