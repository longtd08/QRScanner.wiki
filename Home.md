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
func imagePickerControllerDidCancel(_ picker: UIImagePickerController) {
        picker.dismiss(animated: true, completion: nil)
        self.startScanQRcode()
        self.resultView.text = ""
    }
```