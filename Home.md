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

## Sử dụng thư viện AVFoundation để quét mã từ camera của thiết bị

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
3. Create setupLiveCamera function

```ruby
func setupLiveCamera() {
        self.view.layoutIfNeeded()
        let captureDevice = AVCaptureDevice.default(for: AVMediaType.video)
        videoPreviewLayer = AVCaptureVideoPreviewLayer(session: captureSession)
        do {
            let input = try AVCaptureDeviceInput(device: captureDevice!)
            captureSession.addInput(input)
            let captureMetadataOutput = AVCaptureMetadataOutput()
            captureSession.addOutput(captureMetadataOutput)
            captureMetadataOutput.setMetadataObjectsDelegate(self, queue: DispatchQueue.main)
            captureMetadataOutput.metadataObjectTypes = self.metaObjectTypes()
            videoPreviewLayer.frame = CGRect(x: 0, y: 0, width: self.imagePreview.frame.size.width, height:                   self.imagePreview.frame.size.height)
            videoPreviewLayer.videoGravity = .resizeAspectFill
            self.view.layer.addSublayer(videoPreviewLayer)
            if self.captureSession.isRunning == false {
                self.captureSession.startRunning()
            }
        } catch {
            
        }
}
```
4. Implement the scannerDelegate function in Scanner

```ruby
func metadataOutput(_ output: AVCaptureMetadataOutput, didOutput metadataObjects: [AVMetadataObject], from connection: AVCaptureConnection) {
        self.stopScanQRcode()
        if let metadataObject = metadataObjects.first{
            guard let readableObject = metadataObject as? AVMetadataMachineReadableCodeObject else {
                return
            }
            guard let stringValue = readableObject.stringValue else {
                return
            }
            self.resultView.text = stringValue
        }
        
}
```

## Chia sẻ kết quả scan được

```ruby
@IBAction func shareClick(_ sender: Any) {
        let shareItem = resultView.text
        let shareContent = [ shareItem ]
        let activityViewController = UIActivityViewController(activityItems: shareContent as [Any], applicationActivities: nil)
        activityViewController.popoverPresentationController?.sourceView = self.view
        self.present(activityViewController, animated: true, completion: nil)

}
```