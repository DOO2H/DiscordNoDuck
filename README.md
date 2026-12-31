# NoDiscordDuck

An arm64 iOS dynamic library (`.dylib`) that stops Discord calls from lowering (ducking) the iPhone's media volume and switching the audio session into voice-chat mode. Built for injection with TrollFools.

## What it does

Discord calls put `AVAudioSession` into a voice/video chat mode and enable ducking, which lowers music or video playing in other apps. NoDiscordDuck intercepts those audio-session changes and the low-level audio unit setup:

- **AVAudioSession swizzling:** hooks `setCategory:error:`, `setCategory:withOptions:error:`, `setCategory:mode:options:error:`, `setCategory:mode:routeSharingPolicy:options:error:` and `setMode:error:`.
  - Removes `DuckOthers` and `InterruptSpokenAudioAndMixWithOthers`.
  - Adds `MixWithOthers` and `DefaultToSpeaker`.
  - Replaces `VoiceChat` / `VideoChat` modes with `Default`.
- **AudioToolbox hooks (fishhook):** when the app asks for the `VoiceProcessingIO` output unit, it gets `RemoteIO` instead. Voice-processing properties (IDs 2100–2120) that `RemoteIO` does not implement return success so WebRTC keeps initializing normally.
- **Optional Bluetooth setting:** `FORCE_BLUETOOTH_A2DP` (default `0`) in `NoDiscordDuck.m` can force Bluetooth A2DP output instead of the muffled HFP call profile.

## Build

With GitHub Actions: push the repository and open **Actions → Build NoDiscordDuck Dylib**. The workflow downloads [fishhook](https://github.com/facebook/fishhook), compiles an arm64 dylib and uploads it as an artifact.

Locally on macOS with Xcode, or on Linux with an iOS toolchain and SDK:

```bash
curl -sLO https://raw.githubusercontent.com/facebook/fishhook/main/fishhook.h
curl -sLO https://raw.githubusercontent.com/facebook/fishhook/main/fishhook.c
clang -arch arm64 -miphoneos-version-min=14.0 -dynamiclib -fobjc-arc -O2 \
  -framework Foundation -framework AVFoundation -framework AudioToolbox \
  -install_name @rpath/NoDiscordDuck.dylib NoDiscordDuck.m fishhook.c -o NoDiscordDuck.dylib
```

A prebuilt `NoDiscordDuck.dylib` is attached to the [Releases](https://github.com/DOO2H/DiscordNoDuck/releases).

## Install and use

1. Download `NoDiscordDuck.dylib`.
2. Open **TrollFools**, select **Discord**, tap **Inject** and choose the dylib.
3. Start a Discord call while music is playing; other audio should keep its volume.

## Files

- `NoDiscordDuck.m`: all hooks and the constructor that installs them.
- `.github/workflows/main.yml`: CI build.

---

<div dir="rtl">

# NoDiscordDuck (بالعربية)

مكتبة iOS ديناميكية (`.dylib`) بمعمارية arm64 تمنع مكالمات Discord من خفض صوت الوسائط في الآيفون ومن تحويل جلسة الصوت إلى وضع المكالمة. مصممة للحقن عبر TrollFools.

## ماذا تفعل

- **اعتراض AVAudioSession:** تعترض دوال ضبط الفئة والوضع، وتزيل خيار خفض الأصوات الأخرى (`DuckOthers`)، وتضيف `MixWithOthers` و`DefaultToSpeaker`، وتستبدل وضعي `VoiceChat` و`VideoChat` بالوضع الافتراضي.
- **اعتراض AudioToolbox عبر fishhook:** عند طلب وحدة `VoiceProcessingIO` يتم إرجاع `RemoteIO` بدلاً منها، مع إرجاع نجاح لخصائص معالجة الصوت التي لا يدعمها `RemoteIO` حتى يستمر WebRTC بالعمل.
- **خيار بلوتوث اختياري:** `FORCE_BLUETOOTH_A2DP` (الافتراضي `0`) لفرض إخراج A2DP عالي الجودة.

## البناء

عبر GitHub Actions من تبويب **Actions ← Build NoDiscordDuck Dylib**، أو محلياً بالأمر الموضح في القسم الإنجليزي. الملف الجاهز مرفق في صفحة [Releases](https://github.com/DOO2H/DiscordNoDuck/releases).

## التثبيت والاستخدام

1. حمّل `NoDiscordDuck.dylib`.
2. افتح **TrollFools** واختر **Discord** ثم **Inject** واختر المكتبة.
3. ابدأ مكالمة Discord أثناء تشغيل الموسيقى، ويفترض أن يبقى صوت التطبيقات الأخرى كما هو.

</div>
