# github-actions

Reusable GitHub composite actions for Linux / Ubuntu CI and release workflows.

## Actions

### 1. `apt-install`

Root-aware, non-interactive `apt-get` installer (`--no-install-recommends` by default) with optional Linux graphics/dev presets and command-existence short-circuiting.

```yaml
- uses: schwasam/github-actions/apt-install@v1
  with:
    preset: raylib-x11 # 'none' (default), 'raylib-x11', or 'wgpu-vulkan'
    packages: ca-certificates curl clang
```

Skip `apt-get update` completely when required CLI tools are already preinstalled on the runner image:

```yaml
- uses: schwasam/github-actions/apt-install@v1
  with:
    packages: zip
    skip-if-commands-exist: zip
```

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `packages` | No | `""` | Space- or newline-separated APT packages to install. |
| `preset` | No | `"none"` | Optional package bundle: `none`, `raylib-x11`, or `wgpu-vulkan`. |
| `skip-if-commands-exist` | No | `""` | Commands to check on `PATH`; skips `apt-get` if all exist (when `preset` is `none`). |
| `no-install-recommends` | No | `"true"` | Pass `--no-install-recommends` to `apt-get install`. |

---

### 2. `setup-odin`

Downloads, caches (`~/odin`), and configures the Odin compiler toolchain on Linux (`amd64` / `arm64`), exporting `$HOME/odin` to `PATH` and `ODIN_ROOT`.

```yaml
- uses: schwasam/github-actions/setup-odin@v1
  with:
    version: dev-2026-09
```

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `version` | Yes | — | Odin release tag (e.g. `dev-2026-09`). |
| `cache` | No | `"true"` | Cache `~/odin` via `actions/cache@v6`. |

**Outputs**: `odin-root`, `cache-hit`.

---

### 3. `publish-release`

Idempotent GitHub Release publisher supporting:
- **Versioned tag releases** (`push` on `v*` tags or GitHub UI `release: published`): creates the release with `--generate-notes` or clobber-uploads assets to an existing release.
- **Rolling alpha releases** (`rolling-alpha: 'true'` on branch pushes): publishes `alpha-<short_sha>`, updates rolling `alpha-latest`, and prunes historical `alpha-*` releases + tags beyond `keep-alphas`.

Does not require `actions/checkout` in the release job.

```yaml
- uses: schwasam/github-actions/publish-release@v1
  with:
    rolling-alpha: "true"
    keep-alphas: "100"
    files: |
      dist/app-linux.zip
      dist/app-macos.zip
      dist/app-windows.exe
```

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `files` | Yes | — | Newline-separated file paths or globs to upload. |
| `token` | No | `${{ github.token }}` | GitHub token with `contents: write` permission. |
| `tag` | No | `""` | Explicit tag override (defaults to current tag/release ref). |
| `rolling-alpha` | No | `"false"` | Publish `alpha-<sha>` + `alpha-latest` on branch pushes. |
| `keep-alphas` | No | `"100"` | Number of `alpha-<sha>` releases to retain. |

---

### 4. `build-appimage`

Packages a compiled Linux binary, icon (`.png` / `.svg`), and generated `.desktop` + `AppRun` launcher into a single-file `.AppImage` (`APPIMAGE_EXTRACT_AND_RUN=1`).

```yaml
- uses: schwasam/github-actions/build-appimage@v1
  with:
    binary: build/myapp
    app-name: myapp
    comment: My Linux application
    icon: assets/myapp.png
    categories: Development;Utility;
    output: artifacts/myapp-linux-amd64.AppImage
```

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `binary` | Yes | — | Path to compiled Linux executable. |
| `app-name` | Yes | — | Application `Name` in `.desktop`. |
| `icon` | Yes | — | Path to `.png` or `.svg` icon file. |
| `output` | Yes | — | Destination path for `.AppImage`. |
| `comment` | No | `""` | Optional `Comment` in `.desktop`. |
| `categories` | No | `"Utility;"` | Freedesktop `Categories` list. |
| `terminal` | No | `"false"` | `Terminal` setting in `.desktop`. |
| `appstream-id` | No | `""` | Reverse-DNS AppStream ID (e.g. `io.github.user.MyApp`). When set, generates `usr/share/metainfo/<id>.appdata.xml` (metadata license `CC0-1.0`) and names the `.desktop` file `<id>.desktop`. Without it, `appimagetool` warns that AppStream metadata is missing. |
| `appstream-license` | No | `""` | SPDX license of the application. Required with `appstream-id`. |
| `appstream-summary` | No | `comment` | One-line AppStream summary. `appstream-summary` or `comment` is required with `appstream-id`. |
| `appstream-homepage` | No | repository URL | Homepage URL in the AppStream metadata. `appimagetool` validates metainfo with `appstreamcli` when it is installed, and that rejects metainfo without a homepage. |

**Outputs**: `appimage-path`.
