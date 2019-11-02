# 动图合成（animate）
 

## 接口简介
动图合成接口（animate）用于将多张图片合成 GIF 动图。

注：

1. 接口可支持处理的原图片格式有 jpeg 和 png。
2. 支持的最大帧数为无限制，但是越大生成越慢 ，可以出现内存不足问题。
3. 支持的最大图片尺寸为 1080*1080
 
## 示例代码
```
/// <summary>
/// 生成gif图片
/// </summary>
[Test]
public void GetGifImage_Test()
{
    foreach (var imgFilePath in imageFilePaths)
    {
        if (!File.Exists(imgFilePath))
        {
            Assert.False(false, "文件路径不存在");
        }
    }
    if (File.Exists(outputImagePath))
    {
        File.Delete(outputImagePath);
    }
    var isok = ImgAnimate.Instance().GetGifImage(imageFilePaths, outputImagePath);
    Assert.IsTrue(isok, "生成成功");

    var isExists = File.Exists(outputImagePath);
    Assert.IsTrue(isExists, "文件存在");

}
/// <summary>
/// 分解gif图片
/// </summary>
[Test]
public void SetGifImage_Test()
{
    var isExists = File.Exists(imageGifPath);
    Assert.IsTrue(isExists, "文件存在");

    var success = ImgAnimate.Instance().SetGifImage(imageGifPath, outputFilePath, out var list);


    Assert.AreEqual(list.Count, 3);
    Assert.IsTrue(success, "成功");
}
```