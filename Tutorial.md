# Tutorial
This tutorial is here to help you jumpstart your integration.

## Input Data

You can map an already existing native RGB image source. RGB/BGR is mainly implemented because of OpenCV API where you can reference a BGR Mat. You can also reference a managed byte array with this class.

```csharp
IntPtr nativeRGBImage = ..some source;
// Will hold a reference and metadata
var rgba = new RgbImage(H264Sharp.ImageFormat.Rgb, w, h, nativeRGBImage);

// Or managed
byte[] managedImage =...
var rgba = new RgbImage(H264Sharp.ImageFormat.Rgb, w, h, managedImage, offset, count);
```

### YUV Image Input

You can reference a native source YUV I420 planar image.

```csharp
IntPtr Y = ..some source;
IntPtr U = ..some source;
IntPtr V = ..some source;
YUVImagePointer yuvp = new YUVImagePointer(Y, U, V, width, height, strideY, strideUV);

IntPtr YuvContiguous = IntPtr.Zero;
YUVImagePointer yuvp = new YUVImagePointer(YuvContiguous, width, height);
```

### YUV NV12 Image Input

In this format, U and V are interleaved. This is an extremely common native camera output format.

```csharp
IntPtr Y = ..some source;
IntPtr UV = ..some source;
YUVNV12ImagePointer yuvNv12 = new YUVNV12ImagePointer(Y, UV, width, height, strideY, strideUV);

IntPtr YuvNV12Contiguous = ..some source;
YUVNV12ImagePointer yuvNv12 = new YUVNV12ImagePointer(YuvNV12Contiguous, width, height);
```

YUV formats provide more efficient encoding because they bypass the RGB-to-YUV conversion.

---

## Output Data

For output from the decoder, you can allocate an RGB format image container.

```csharp
// Will allocate w*h*3 native bytes
var rgba = new RgbImage(H264Sharp.ImageFormat.Rgba, w, h);
var bgra = new RgbImage(H264Sharp.ImageFormat.Bgra, w, h);

// Will allocate w*h*4 native bytes
var rgb = new RgbImage(H264Sharp.ImageFormat.Rgb, w, h);
var bgr = new RgbImage(H264Sharp.ImageFormat.Bgr, w, h);
```

You can also refer to existing native memory or a managed byte array.

For YUV output where you want to own the bytes:

```csharp
// Will allocate (width * height) for Y + ((width * height) / 2) bytes for U and V
YuvImage yuvOut = new YuvImage(width, height);
```

Otherwise, you can use `YUVImagePointer` to refer to the internal memory of the decoder.

---

## Converter Configuration

Optionally, configure your converter if needed. The converter is used by both the decoder and encoder, and settings are global.

```csharp
// What's inside the native side currently
var config = Converter.GetCurrentConfig();
config.EnableSSE = 1;
config.EnableNeon = 1;
config.EnableAvx2 = 1;
config.NumThreads = 32;
config.EnableCustomThreadPool = 1;
Converter.SetConfig(config);
```

---

## Encoder and Decoder Initialization

Create your encoder, decoder, or both.

```csharp
H264Encoder encoder = new H264Encoder();
H264Decoder decoder = new H264Decoder();
```

You can change the path of the OpenH264 DLL from Cisco. The default one is stored in `Defines.CiscoDllName`, and you can assign it globally or locally.

```csharp
// For global
Defines.CiscoDllName = "/yourPath/openh264-2.4.1-win64.dll";

// For local
H264Encoder encoder = new H264Encoder("/yourPath/openh264-2.4.1-win64.dll");
H264Decoder decoder = new H264Decoder("/yourPath/openh264-2.4.1-win64.dll");
```

It is recommended to use the default decoder initialization.

```csharp
decoder.Initialize();
encoder.Initialize(width, height, bitrate: 2_500_000, fps: 30, ConfigType.CameraCaptureAdvanced);
```

---

## Encoding

Encode your source images.

```csharp
List<byte[]> encodedFrames = new List<byte[]>();

if (!encoder.Encode(source, out EncodedData[] ec))
{
    foreach (var encoded in ec)
    {
        encodedFrames.Add(encoded.GetBytes());
    }
}
```

---

## Decoding

Decode your encoded frames.

```csharp
RgbImage rgb = new RgbImage(H264Sharp.ImageFormat.Rgb, w, h);
foreach (byte[] encoded in encodedFrames)
{
    if(decoder.Decode(encoded, 0, encoded.Length, noDelay: true, out DecodingState ds, ref rgb))
    {
        // Do something with rgb
    }
}
```

