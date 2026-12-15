# XYS Public Images

An image vault for basic, public XYS image storage. Files here are served straight from GitHub to websites, profile READMEs and social posts.

**Do not use this repository for videos.** Images only (PNG, JPEG, SVG, WebP, ICO; one animated GIF exists in `projects/`).

## Layout

| Path | Contents |
| --- | --- |
| `logos_XYIAN/` | XYIAN Software logo variants. Subfolders: `wizard/`, `svg/`, `ads/`. |
| `kxd_logos/` | Kyle Dilbeck personal logos and wizard artwork. |
| `client/` | Assets for client projects (currently `client/kdh/`). |
| `products/` | Product mock-ups (mug, hoodie, t-shirt, coffee). |
| `projects/` | Images for individual projects (logos, coming-soon art, an animated post). |
| repo root | The `XYIAN_*` logo files (SVG and PNG), `Primary.png`, `Primary.ico`, `XYIAN_BANNER.png`, plus a few loose images (see below). |

## Referencing an image

Use the GitHub raw form so it works in README files and `<img>` tags. Replace spaces with `%20`:

```
https://github.com/XYIANSoftware/images/blob/main/<folder>/<file>?raw=true
```

Example: `https://github.com/XYIANSoftware/images/blob/main/logos_XYIAN/xLogo_black%20-%201.png?raw=true`

**Do not rename, move or delete files.** Other repos and sites hot-link these paths, for example [XYIAN/xyian-nextjs](https://github.com/XYIAN/xyian-nextjs) and the [XYIAN profile README](https://github.com/XYIAN/XYIAN). Add new files under new names.

## Loose files at the repo root

`IG_TEMP.png`, `IMG_9974.jpeg` and `r2yedit.jpg` sit at the root outside any folder. `r2yedit.jpg` is referenced by `xyian-nextjs` (`src/constants/TEAM_LIST.ts`) and must stay where it is. The other two have no references in the XYIAN or XYIANSoftware repositories and are under review.

## Ownership

- XYIAN and KXD logos, wordmarks and artwork are the property of their owner, Kyle Dilbeck / XYIAN Software. All rights reserved.
- Assets under `client/` belong to their respective owners.
- Photos of people belong to their subjects and photographers; do not reuse them without permission.
