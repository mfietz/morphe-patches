# Sensate Patches

Morphe patches for the [Sensate](https://sensate.com/) app (`com.bioself.sensatepebble`).

## Patches

| Patch | Description |
| --- | --- |
| Unlock soundscapes | Unlocks all premium soundscapes without a Sensate Plus subscription. |

## Supported app version

- Sensate `1.9.9.3` (XAPK)

## How to use these patches

Build the patch bundle locally and load it in Morphe Desktop/Manager:

```bash
gh auth refresh -s read:packages
export GITHUB_ACTOR=$(gh api user -q .login)
export GITHUB_TOKEN=$(gh auth token)
./gradlew buildAndroid
```

The bundle is written to `patches/build/libs/patches-1.0.0.mpp`. Load that file in Morphe Desktop/Manager and apply it to the Sensate XAPK.

A GitHub release (and therefore adding this repository as a patch source) is not set up yet. Add the release workflow when you want to publish the bundle.

## Development

Requirements:

- JDK 21 or newer
- GitHub Packages authentication with the `read:packages` scope

```bash
gh auth refresh -s read:packages
export GITHUB_ACTOR=$(gh api user -q .login)
export GITHUB_TOKEN=$(gh auth token)
./gradlew buildAndroid
```

The patch bundle is written to `patches/build/libs/patches.mpp`.

To test the patch locally with Morphe Desktop/CLI:

```bash
morphe patch -p patches/build/libs/patches.mpp Sensate_1.9.9.3_APKPure.xapk
```

The original XAPK is not committed to this repository. Place it in the project root before patching.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
