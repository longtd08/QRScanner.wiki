## Thông tin app:

- Nền tảng: IOS.
- Ngôn ngữ: swift 4.2.
- Công cụ lập trình: Xcode 10.

## Cài đặt chung:

Thêm quyền truy cập camera cuả thiết bị bằng cách thêm đoạn code sau vào file _info.plist_:

`<key>NSCameraUsageDescription</key>`

`<string>This app will use camera</string>`

`<key>NSPhotoLibraryUsageDescription</key>`

`<string>You can select photo</string>`

## Sử dụng thư viện ML Kit để quét mã từ ảnh trong thiết bị

[Sử dụng thư viện ML Kit](https://firebase.google.com/docs/ml-kit/ios/read-barcodes)

## Sử dụng thư viện AVFoundation để quét mà từ camera của thiết bị

1. import AVFoundation

```ruby
import AVFoundation
```
2. Create the metaObjectTypes function

```ruby
private func metaObjectTypes() -> [AVMetadataObject.ObjectType] {
        return [.qr,
                .aztec,
                .code128,
                .code39,
                .code39Mod43,
                .code93,
                .dataMatrix,
                .ean13,
                .ean8,
                .face,
                .interleaved2of5,
                .itf14,
                .pdf417,
                .upce
        ]
    }
```