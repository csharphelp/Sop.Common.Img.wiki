#  图片瘦身服务


## 介绍
图片瘦身服务（imageslim）在尽可能不影响画质的情况下，将JPEG、PNG格式的图片实时压缩，大幅缩小文件体积：
1. 降低CDN分发成本
2. 加快客户端图片的加载速度，提升用户体验
## 接口规格
1. 支持 JPEG、PNG 等格式。瘦身后画质不变，分辨率不变，格式不变，文件体积大幅缩小。
2. 对图片大小/分辨率没有限制，处理异常（处理超时、处理后图片大小大于原图、处理出错等）则返回原图。
4. 支持管道处理、持久化、预处理等操作方式。
5. 建议「图片瘦身」操作放在所有其他图片处理操作之后。
## 手动调用示例
数据处理	链接（原来七牛的处理图片）
- 原图	http://7xkv1q.com1.z0.glb.clouddn.com/grape.jpg
- 瘦身后的图片	http://7xkv1q.com1.z0.glb.clouddn.com/grape.jpg?imageslim
### 瘦身前后图片对比
1. 画质基本不变
2. 格式不变
3. 分辨率不变
4. 图片文件体积大幅减少，有助于节省 CDN 流量、提升用户体验

### 示例代码


```
[Test]
public void GetThumbnails_Tests()
{
      var isok = ImgLim.Instance().GetThumbnails(imagePath, outputFilePath);
      Assert.IsTrue(isok, "成功");
}



```

### 源码方法







