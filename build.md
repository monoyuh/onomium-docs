# Building OnomiumROM (AOSP 11, willow/ginkgo)

## Reality check
- **Full AOSP 11 build**: ~200-300GB disk, 16GB+ RAM recommended, hours on first build.
- **GitHub-hosted Actions**: not enough disk for full AOSP. Use Actions for validation/kernel; use local or self-hosted runner for ROM builds.
- **No GApps / no bloat**: keep AOSP base, do not inherit GMS makefiles, remove nonessential packages in product makefiles.

## Prereqs (Arch)
```bash
sudo pacman -S repo git-lfs python python-protobuf gnupg flex bison gperf \
  zip curl zlib gcc-multilib lib32-zlib lib32-ncurses lib32-readline \
  ncurses schedtool squashfs-tools libxslt pngcrush rsync bc
```
AOSP 11 also expects `python` as python2 in some scripts; use a clean env/container if needed.

## Sync
```bash
export AOSP_ROOT=/run/media/mono/G/aosp-onomium-11   # 916G HDD has room
./scripts/setup-aosp.sh
```
Edit `manifest/onomium-willow.xml` to point device/vendor/kernel repos at real sources.

## Build
```bash
export AOSP_ROOT=/run/media/mono/G/aosp-onomium-11
./scripts/build-local.sh willow userdebug
```

## Profiles
- Default: `balanced` (`persist.onomium.profile=balanced`)
- Switch at runtime: `setprop persist.onomium.profile performance|balanced|battery`
- Profile values live in `profiles/*.conf` and are packaged into `/product/etc/onomium/profiles/`.
