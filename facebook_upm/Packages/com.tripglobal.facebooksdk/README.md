# TripGlobal Facebook SDK (UPM)

Facebook Unity SDK, đóng gói lại thành package Unity Package Manager (UPM) để add vào bất kỳ project Unity nào của TripGlobal mà không cần import lại `.unitypackage` thủ công.

Package này **tự chứa (self-contained)** toàn bộ Facebook Unity SDK (Plugins + SDK/Editor native iOS source + link.xml) và script `DisableBitcode.cs`. Package **không** bao gồm External Dependency Manager (EDM4U) — xem mục Prerequisites bên dưới.

## Prerequisites

Project đích **phải tự cài EDM4U** (External Dependency Manager for Unity) trước, vì đây là dependency dùng chung cho nhiều SDK khác (Google, Firebase, ...), không nên bundle riêng theo package Facebook:

- Add qua Package Manager (git URL): `https://github.com/googlesamples/unity-jar-resolver.git?path=upm`
- Hoặc import `external-dependency-manager-*.unitypackage` từ https://github.com/googlesamples/unity-jar-resolver/releases

Sau khi có EDM4U, nó sẽ tự đọc `Plugins/Editor/Dependencies.xml` trong package này để resolve native Android AAR / iOS CocoaPods của Facebook.

## Cài đặt vào project khác

Trong project Unity đích, mở `Packages/manifest.json` và thêm:

```json
"com.tripglobal.facebooksdk": "https://github.com/namtuoc91/unity_facebook_upm.git?path=facebook_upm/Packages/com.tripglobal.facebooksdk"
```

Có thể ghim version bằng git tag, ví dụ `#v1.0.0`:

```json
"com.tripglobal.facebooksdk": "https://github.com/namtuoc91/unity_facebook_upm.git?path=facebook_upm/Packages/com.tripglobal.facebooksdk#v1.0.0"
```

Hoặc dùng Package Manager UI: **Add package from git URL...** và paste URL ở trên.

## Sau khi add package

1. Mở **Facebook > Edit Settings** trong Unity để nhập App ID / App Name như hướng dẫn chuẩn của Facebook SDK.
2. Chạy EDM4U resolve (thường tự động, hoặc **Assets > External Dependency Manager > Android Resolver > Resolve**) để kéo native Android/iOS dependencies.
3. Build Android/iOS như bình thường.

## Cấu trúc package

- `Plugins/` — Facebook SDK managed/native plugins (Android, iOS, Windows, Canvas, Editor).
- `SDK/Editor/iOS/` — native iOS source được Facebook SDK inject vào Xcode project lúc build.
- `Editor/DisableBitcode.cs` — post-build script tắt Bitcode cho target iOS (bắt buộc với các bản Facebook SDK/Xcode hiện tại).
- `link.xml` — chống IL2CPP strip các assembly Facebook.
- `Samples~/Examples` — scene/script ví dụ gốc của Facebook SDK (Mobile, Windows, CloudAndroid), import qua tab **Samples** trong Package Manager nếu cần tham khảo.

## Cập nhật version Facebook SDK

Khi cần nâng cấp Facebook Unity SDK, import bản `.unitypackage` mới vào project dev này, sau đó copy đè các file trong `Plugins/`, `SDK/`, `link.xml` vào package, bump `version` trong `package.json` và ghi lại `CHANGELOG.md`.
