# OnomiumROM bootstrap plan

## Target
- Device: Redmi Note 8T (`willow`) / Note 8 (`ginkgo`), Snapdragon 665 trinket
- Android: 11 (minimal, fast)
- Profiles: performance / balanced(default) / battery

## Immediate next steps
1. Create GitHub repo `monoyuh/OnomiumROM` (private or public).
2. Add remote and push bootstrap.
3. Pick Android 11 base (LineageOS 18.1 / AOSP / Arrow-11) for minimal build.
4. Add willow/ginkgo device/vendor/kernel trees as submodules or manifest pins.
5. Implement profile service/init hook applying `profiles/*.conf`.
6. Strip GApps/bloat, keep core telephony/NFC/camera stable.
7. Build, boot test, verify profile switching.

## Safety notes
- Keep GPU <= 950MHz (known stable per OnomiumNEXT notes).
- Do not force display OC by default; keep 73Hz as opt-in.
- Performance profile = aggressive but hardware-safe; stability belongs to balanced.
