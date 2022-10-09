> 原作者为Time主题作者，原文章发布[在这里](https://www.zmki.cn/5374.html)

授人以鱼不如授人以渔，首先介绍一下众多厂商储存桶产品中的图片处理是什么。

简单意思就是用户上传一张图片，通过在图片外链链接上带入相应的图片处理规则，即可实现简单图片云处理。比如改变图片尺寸、格式、清晰度、添加文字或图片水印等等。

## 相关文档: （强烈建议先阅读一下）

又拍云图片处理:[https://help.upyun.com/knowledge-base/image/](https://www.zmki.cn/go?_=e4fdf37131aHR0cHM6Ly9oZWxwLnVweXVuLmNvbS9rbm93bGVkZ2UtYmFzZS9pbWFnZS8%3D)

阿里云oss图片处理操作指南:[https://help.aliyun.com/document_detail/44686.html](https://www.zmki.cn/go?_=61d3b7ad25aHR0cHM6Ly9oZWxwLmFsaXl1bi5jb20vZG9jdW1lbnRfZGV0YWlsLzQ0Njg2Lmh0bWw%3D)

七牛云什么是样式以及样式分隔符:[https://developer.qiniu.com/kodo/kb/1327/](https://www.zmki.cn/go?_=69c5f722cfaHR0cHM6Ly9kZXZlbG9wZXIucWluaXUuY29tL2tvZG8va2IvMTMyNy93aGF0LWlzLXRoZS1zdHlsZS1hbmQtdGhlLXN0eWxlLXNlcGFyYXRvcnMjMg%3D%3D)

详细功能大家可以去自己使用的云储存后台查看，基本上大同小异。

Time相册推荐大家使用阿里云、又拍云、腾讯云cos（数据万象）以及七牛云储存。

好了废话不多说，这里就仅针对Time相册使用优化来介绍。

![image](https://user-images.githubusercontent.com/33177975/194736962-0085a945-0236-463a-a310-0828eb3c9f6e.png)

以上提供两个图片处理优化选项，第一个是优化缩略图，第二个是优化点击图片弹窗的大图

## 一、优化缩略图

为什么要优化缩略图，当网站打开后首先要加载缩略图，缩略图太大就会影响网页速度。那么如何让这个缩略图内存变小，就是我们说到的缩略图优化。

看一下我的缩略图图片处理配置，我们新建一个图片处理规则，然后给这个规则设置让图片缩小，画质降低。这些都变小了，那么图片内存占用也就变小了。（缩略图显示位置较小，不需要那么高清的图片,浪费带宽）

![image](https://user-images.githubusercontent.com/33177975/194736967-6f5309f2-d115-45e9-81b5-8996eef1b7e8.png)

设置完成后，我们根据阿里云oss后台设置 的图片处理分隔符，添加到后台即可。比如我的:

![image](https://user-images.githubusercontent.com/33177975/194736977-a7a7980d-5de9-423e-b4b7-f14047eec1bf.png)

设置完成后我们前台输出的图片链接就是

图片url - ys  如 https://photo-a.zmki.cn/2019/20191121-006a650b6fff2.jpg-ys

![image](https://user-images.githubusercontent.com/33177975/194736983-c9381c43-63e2-49e3-a9d0-9b8deeead0dc.png)

原图和经过缩略图图片处理后的二者图片大小缩小了10倍，而这对我们前台输出展示的优化作用是很大的

## 二、优化图片版权水印

这一步和上边的一样的道理，只是把图片处理规则由图片变小变成了加水印。大家会发现[时光相册](https://photo.zmki.cn/)每张图片都是带有版权水印的。但如果每张图上传前都用PS添加一张水印，那真的太繁琐了。

![image](https://user-images.githubusercontent.com/33177975/194736988-61e2e2a7-42ae-422d-a640-69ab18275bc9.png)

Time 后台设置

![image](https://user-images.githubusercontent.com/33177975/194736991-4d0ce0c3-d9ce-4d6d-913a-baa032ff0519.png)

这样即可实现我们创建完一个图片格式后给需要加水印的图片带上这个格式就可以了。

## 总结:

展开图片水印可以不加，强烈建议优化缩略图，对访问体验影响很大！以下图片为同一张图片，使用不同格式图片处理后的效果

图片缩略图:https://photo-a.zmki.cn/2019/20191121-006a650b6fff2.jpg-ys

图片加水印:https://photo-a.zmki.cn/2019/20191121-006a650b6fff2.jpg-photo