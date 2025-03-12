# RgbImage Class

The `RgbImage` class represents an RGB or RGBA image with support for both managed and unmanaged memory. It provides methods for memory management, cropping, and aspect ratio adjustment.

## Table of Contents
- [Overview](#overview)
- [Constructors](#constructors)
- [Properties](#properties)
- [Methods](#methods)
- [Usage Examples](#usage-examples)

---

## Overview

The `RgbImage` class is designed to handle RGB/RGBA images with efficient memory allocation. It supports both managed and unmanaged memory modes, making it suitable for performance-sensitive applications.

### Features:
- Supports RGB and RGBA image formats.
- Handles both managed (`byte[]`) and unmanaged (`IntPtr`) memory.
- Provides methods for cropping and aspect ratio adjustment.
- Implements `IDisposable` for proper memory management.

---

## Constructors

| Constructor | Description |
|------------|-------------|
| `RgbImage(ImageFormat format, int width, int height)` | Allocates unmanaged memory for the image. |
| `RgbImage(ImageFormat format, int width, int height, int stride, byte[] data)` | Creates an image from an existing byte array without allocating new memory. |
| `RgbImage(ImageFormat format, int width, int height, byte[] data)` | Assumes default stride and uses an existing byte array. |
| `RgbImage(ImageFormat format, int width, int height, int stride, IntPtr imageBytes)` | References an existing unmanaged memory block. |

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Format` | `ImageFormat` | The image format (RGB or RGBA). |
| `Width` | `int` | The image width in pixels. |
| `Height` | `int` | The image height in pixels. |
| `Stride` | `int` | The number of bytes per row. |
| `IsManaged` | `bool` | Indicates if memory is managed (`true`) or unmanaged (`false`). |
| `NativeBytes` | `IntPtr` | Pointer to unmanaged image data (if applicable). |
| `ManagedBytes` | `byte[]` | Managed image data (if applicable). |
| `dataOffset` | `int` | Offset within the data buffer. |
| `dataLength` | `int` | Length of the image data in bytes. |

---

## Methods

| Method | Return Type | Description |
|--------|------------|-------------|
| `Crop(int top, int bottom, int left, int right)` | `RgbImage` | Creates a cropped shallow copy of the image. |
| `ChangeAspectRatio(int targetWidth, int targetHeight)` | `RgbImage` | Adjusts the aspect ratio of the image by cropping. |
| `GetBytes()` | `byte[]` | Returns the image data as a byte array. |
| `CopyTo(MemoryStream stream)` | `void` | Copies image data to a memory stream. |
| `Dispose()` | `void` | Releases unmanaged memory. |

---

## Usage Examples

### Creating a New Image
```csharp
RgbImage img = new RgbImage(ImageFormat.Rgb, 800, 600);
```

### Creating an Image from Managed Memory
```csharp
byte[] data = new byte[800 * 600 * 3]; // RGB format
RgbImage img = new RgbImage(ImageFormat.Rgb, 800, 600, data);
```

### Cropping an Image
```csharp
RgbImage cropped = img.Crop(10, 10, 20, 20);
```

### Adjusting Aspect Ratio
```csharp
RgbImage adjusted = img.ChangeAspectRatio(16, 9);
```

### Releasing Resources
```csharp
img.Dispose();
```

---

This documentation provides a structured overview of the `RgbImage` class and its functionalities.


