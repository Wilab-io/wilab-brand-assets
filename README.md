# Wilab brand assets

Logo files served to browsers by the Wilab frontends. A deployment points at two of
these files with `CLIENT_LOGO_URL_LIGHT` and `CLIENT_LOGO_URL_DARK`, and the apps render
the client's logo in place of Wilab's.

**This repository is public**, because the frontends load these files as plain `<img>`
elements from the user's browser, with no credentials. Put nothing here that is not
already public: the directory names under `tenants/` disclose who our clients are.

## Layout

```
wilab/                      Wilab's own wordmark (the bundled fallback lives in the app;
├── logo-light.png          this copy is for decks, docs and anything outside the app)
└── logo-dark.png
tenants/
└── <tenant-slug>/          the slug the platform already uses: bettermin, tecme, dg, …
    ├── logo-light.png
    ├── logo-dark.png
    └── source/             optional: the original artwork the client sent (SVG/AI/PDF),
                            never served to browsers
```

Two fixed filenames per directory, always the same, so a URL is derivable from the slug
alone and no mapping table has to be maintained.

## URLs

```
https://raw.githubusercontent.com/Wilab-io/wilab-brand-assets/main/tenants/<slug>/logo-light.png
https://raw.githubusercontent.com/Wilab-io/wilab-brand-assets/main/tenants/<slug>/logo-dark.png
```

Configuring a deployment is then two lines with the slug swapped:

```
CLIENT_LOGO_URL_LIGHT=https://raw.githubusercontent.com/Wilab-io/wilab-brand-assets/main/tenants/bettermin/logo-light.png
CLIENT_LOGO_URL_DARK=https://raw.githubusercontent.com/Wilab-io/wilab-brand-assets/main/tenants/bettermin/logo-dark.png
```

Setting only one of the two is fine — the other colour scheme falls back to it, so a logo
that reads on both backgrounds needs one variable.

`raw.githubusercontent.com` caches for 5 minutes, so replacing a file takes that long to
propagate. To pin a file immutably, replace `main` in the URL with a commit SHA.

## Naming: the suffix names the SCHEME, not the ink

`logo-dark.png` is the file shown **in dark mode**, so its ink is *light*. `logo-light.png`
is shown in light mode and its ink is *dark*. This reads backwards at first glance and is
the mistake to expect — it matches the environment variable names, which is what settles it.

A file whose name describes its own background (`..._dark.png` meaning "for a dark
background", with that background baked in) is the wrong convention and must not be
committed: an opaque background renders as a white or black rectangle in the other scheme.

## Adding a client

1. `mkdir -p tenants/<slug>/source`
2. Save the two PNGs as `logo-light.png` and `logo-dark.png`, checking the naming rule above.
3. Verify each one against the checklist, then commit.
4. Set the two variables on that deployment. For a Kubernetes deployment, remember that
   ConfigMap env does not reload in place — restart the pod, or the app keeps the old value
   and the symptom looks like "the variable does nothing".

## Checklist per file

- **Transparent background.** An opaque one shows as a rectangle in the opposite scheme.
- **Cropped tight to the artwork.** The apps render the logo at a fixed *height* with
  automatic width, so padding baked into the file makes the logo look smaller than its
  neighbours — and two clients with different internal margins end up visibly different
  sizes at the same configured height.
- **A wide wordmark, not a square icon.** The tallest slot is 40px; a square mark renders
  40x40 and reads as an accident.
- **A few hundred pixels tall is plenty.** Rendered heights are 24-40px, so ~300px covers
  3x displays. No `@2x` variants.
- **PNG.** SVG and WebP are untested on these surfaces; keep the original in `source/`.

Check dimensions, transparency and tightness with:

```
python3 -c "
from PIL import Image; import sys
im = Image.open(sys.argv[1]).convert('RGBA'); w,h = im.size
bbox = im.getchannel('A').getbbox()
print(f'{w}x{h} aspect {w/h:.2f} content {bbox} tight={bbox==(0,0,w,h)}')
" tenants/<slug>/logo-dark.png
```

`tight=True` with a transparent background means there is no padding to trim.

## Where the rendering lives

`packages/chat-ui/src/components/BrandLogo.tsx` in `wilab-prophet-backend`, which also
documents the accepted URL forms. Both `apps/frontend/CLAUDE.md` and
`apps/chat-frontend/CLAUDE.md` describe the two variables and which surfaces they affect.
