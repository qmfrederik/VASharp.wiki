features:
- jpeg encoding & decoding
- h264 decoding

packaging:
- full packaging for libva-win32

benchmarking
- jpeg -> turbojpeg

libva is usable on multiple platforms:
- On x64 Linux, for Intel, AMD and nVidia GPUs (`DrmDisplay`)
- On Windows, using libva-win32: https://devblogs.microsoft.com/directx/video-acceleration-api-va-api-now-available-on-windows/ (`Win32Display`) (though you'll need recent Mesa Gallium builds, see https://github.com/pal1000/mesa-dist-win/tree/master)
- On ARM Linux platforms, using Video 4 Linux 2 (v4l2): [https://github.com/mxsrc/libva-v4l2](https://github.com/mxsrc/libva-v4l2)

For color space conversion, consider [libyuv](https://chromium.googlesource.com/libyuv/libyuv/)

references:
- https://github.com/intel/libva-utils/
- https://github.com/gbeauchesne/hwdecode-demos
- https://lalitm.com/hw-encoding-raspi/
- https://codestation.ch/
- https://hexed.it/