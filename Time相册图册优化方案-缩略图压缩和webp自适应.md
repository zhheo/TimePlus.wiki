> 原作者为Time主题作者，原文章发布[在这里](https://www.zmki.cn/4956.html)，原文章似乎css出现了问题，不过不重要，我们现在开始吧！

随着time主题的发布，博主整理了一下目前网站图片的优化解决方案。提供参考。

这一篇详细介绍time如何极致优化图片大小，提升访问速度。包括图片压缩，缩略图优化，webp优化等。

## 效果查看

优化前后对比:
优化前图片占用 8.0M 
![image](https://user-images.githubusercontent.com/33177975/194736712-18f2a78c-436a-4815-8eb1-caf3be0aca2b.png)

优化后图片占用 1.6M   具体为 优化缩略图 和 转换webp格式
![image](https://user-images.githubusercontent.com/33177975/194736725-c2d5429e-846e-4bfb-a5d3-301f30bcb5c2.png)

## 优化方案之-图片压缩篇

图片在使用前可通过下边的工具进行压缩，一般的图片都可以压缩到50%以上。并且图片质量损失极小。

TinyPNG:[立即前往](https://tinypng.com/)
Tiomg:[立即前往](https://tiomg.org/compress-image)

## 优化方案之-webp格式加持

### 首先介绍一下webp

WebP，是一种支持有损压缩和无损压缩的图片文件格式，派生自图像编码格式 VP8。根据 Google 的测试，无损压缩后的 WebP 比 PNG 文件少了 45％ 的文件大小，即使这些 PNG 文件经过其他压缩工具压缩之后，WebP 还是可以减少 28％ 的文件大小。

荐使用又拍云 云储存 存放time图册，配合又拍云WebP 自适应方案，自动将图片转换成webp格式并分发。对当前还有一部分客户端并不支持 WebP 格式，可以通过 CDN 层去判断，对于支持的客户端，响应 WebP 格式的图片；不支持的客户端，响应原图。从而实现无缝适配。

![image](https://user-images.githubusercontent.com/33177975/194736770-f99027d3-040e-4232-9cd9-c0e3fad4234b.png)

看一下图就很好理解

使用前推荐搭配图床使用，可参考博主之前自建图床的文章:

[钻芒图床-Lsky Pro-为博客站长提供稳定图片托管](https://www.zmki.cn/2484.html)

[lsky-pro图床项目](https://github.com/wisp-x/lsky-pro)

[钻芒图床三层分发](https://www.zmki.cn/4868.html)

lsky-pro图床可以添加又拍云USS（云储存）储存策略，上边三篇文章都是讲如何搭配图床使用的，当然你也可以直接在又拍云控制台上传图片。

### 开启又拍云webp自适应

回归正题，如何开启又拍云webp自适应。在又拍云控制台-云储存-成本控制-开启webp自适应即可（如果有又拍云cdn开启方法同）

![image](https://user-images.githubusercontent.com/33177975/194736799-b854ec6b-870b-4a69-9362-2cdf21dbb5a5.png)

### 测试是否成功

如下图所示，是通过 Chrome 浏览器开发者工具抓包显示，可以通过查看响应头和请求头相关字段，得知该图片已经被 CDN 自动转化为 WebP 格式：

![image](https://user-images.githubusercontent.com/33177975/194736809-494ca679-748f-424b-889e-d4384b7044d3.png)

## 优化方案之-缩略图优化

### 方案介绍

何为缩略图，字面意思就是 缩小省略图片 意思相同 的图片。

time首页封面就是缩略图，点击图片进入图片灯箱就是图片原图。如下图演示。点击

![上边的你看见的就是缩略图，点击了就是原图，实际上是由两张图片组成。](https://user-images.githubusercontent.com/33177975/194736832-c24940f5-00a7-4340-87f3-86e91bb50aaa.png)

回到正题，由于缩略图一般显示尺寸较小，没有高清显示的需求。我们可以适当地缩小缩略图和压缩。这样又可以节省一些带宽内存

### 如何实现？

不管你用的又拍云还是阿里云，甚至WordPress都可以调整处理图片大小。

又拍云  云储存 图片处理:

原图:https://www.zmki.cn/wp-content/uploads/2019/20190920-5d84e6d37f502.png

又拍云缩略图版本:https://www.zmki.cn/wp-content/uploads/2019/20190920-5d84e6d37f502.png!upys

![阿里云oss图片处理](https://user-images.githubusercontent.com/33177975/194736850-94034404-7ad4-424c-aa65-a51df912ff08.png)

![image](https://user-images.githubusercontent.com/33177975/194736860-07db1a06-3e5e-4e93-89ba-a2ef4cbebf85.png)

方法和又拍云基本一致。

访问处理后的图片:

图片链接   分隔符   图片处理规则名称

理清思路后，我们可以修改time模板中的index.php  调整首页缩略图图片路径。我的阿里云图片处理规则名称是ys，分隔符是- 所以在函数后加入-ys

这样我们用户访问首页的缩略图显示的是经过压缩和缩小的图片，减少图片占用提示页面加载速度，用户点击图片加载的才是原图。

![image](https://user-images.githubusercontent.com/33177975/194736878-50ac1a17-04b4-4b3c-b9b4-5f42cdec1506.png)

至此，大功告成。尽情的网上冲浪吧！

相关链接:

又拍云:[如何通过 WebP 自适应方案减少图片资源大小](https://www.zmki.cn/go/?url=https://blog.upyun.com/?p=1539)

又拍云:[图片处理-快速入门](https://www.zmki.cn/go?_=9b5f5eb558aHR0cHM6Ly9oZWxwLnVweXVuLmNvbS9rbm93bGVkZ2UtYmFzZS9pbWFnZS8jZTViZmFiZTk4MDlmZTU4NWE1ZTk5N2E4)

阿里云：[快速使用 OSS 图片处理服务](https://www.zmki.cn/go?_=69579f59dfaHR0cHM6Ly9oZWxwLmFsaXl1bi5jb20vZG9jdW1lbnRfZGV0YWlsLzQ0Njg2Lmh0bWw%2Fc3BtPWEyYzRnLjExMTg2NjIzLjYuMTI0NS40OGRhMTdmMVRmSlNmZA%3D%3D)

time主题：[Time相册主题 for typecho模板](https://www.zmki.cn/4953.html)