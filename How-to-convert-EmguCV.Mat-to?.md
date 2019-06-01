## To DlibDotNet.Matrix&lt;T&gt;

```
using (var mat = Cv2.ImRead("Lenna.png", ImreadModes.AnyColor))
{
    var array = new byte[mat.Width * mat.Height * mat.ElementSize];
    Marshal.Copy(mat.Data, array, 0, array.Length);

    // TODO: support BGR image
    using (var image = new Matrix<RgbPixel>(array, mat.Height, mat.Width, mat.ElementSize))
    {
        // something to do
    }
}
```

https://github.com/takuya-takeuchi/DlibDotNet/tree/master/examples/3rdparty/OpenCVSharp/MatToMatrix

## To DlibDotNet.Array2D&lt;T&gt;

````
using (var mat = Cv2.ImRead("Lenna.png", ImreadModes.AnyColor))
{
    var array = new byte[mat.Width * mat.Height * mat.ElementSize];
    Marshal.Copy(mat.Data, array, 0, array.Length);

    using (var image = Dlib.LoadImageData<RgbPixel>(array, (uint)mat.Height, (uint)mat.Width, (uint)(mat.Width * mat.ElementSize)))
    {
        // something to do
    }
}
````

https://github.com/takuya-takeuchi/DlibDotNet/tree/master/examples/3rdparty/OpenCVSharp/MatToArray2D