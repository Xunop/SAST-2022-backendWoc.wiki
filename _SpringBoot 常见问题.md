# SpringBoot 常见问题

## 新建 SpringBoot 项目不能正常启动

情况就跟下面这个截图差不多，跟我们正常项目不同，就像下面这个截图一样：

![image-20230124232430905](https://cos.asuka-xun.cc//blog/image-20230124232430905.png)

正常应该是像下面这样：

![image-20230124235340562](https://cos.asuka-xun.cc//blog/image-20230124235340562.png)

这种情况我也经常遇到，IDEA 有时会抽筋没加载全。没能识别出文件。有时候你可能只需要重启 IDEA 就行了，但是有时候又不行，这里我给的方法是我们自己手动设置文件让 IDEA 识别。

所以我们将一些文件手动设置一下。

右键将 java 这个文件夹设置成 Sources Root；

![image-20230125000235804](https://cos.asuka-xun.cc//blog/image-20230125000235804.png)

将 resources 这个文件夹设置成 Resources Root；

![image-20230125000402627](https://cos.asuka-xun.cc//blog/image-20230125000402627.png)

右键 pom.xml 这个文件点击 "Add as Maven Project"。

![image-20230125000547278](https://cos.asuka-xun.cc//blog/image-20230125000547278.png)

