# ViewRecorder

一个应用内录制 View 动图的项目。



## 介绍

View Recorder 使用方便，两行代码即可开始开始为你的 View 录制动图。

```java
ViewRecorder vr = ViewRecorder.For(view).to(targetPath).build();
vr.startRecord();
```

第三行代码完成录制

```java
vr.stopRecord();
```



## 配置

当然，你可以更改 ViewRecorder 的参数，以决定如何处理中间文件、生成动图的参数等。

```java
ViewRecorder.For(view)
        .useFrameCache(new TmpFileFrameCache())
        .useGifClient(new GifflenClient())
        .rate(15)
        .scale(0.5f)
        .to(targetPath)
        .listener(new Listener(){...});
```



使用不同的帧缓存策略，可以自定义`FrameCache`接口，并调用 builder 的 `useFrameCache()`方法设置。

```java
.useFrameCache(new TmpFileFrameCache())
```

使用不同的 Gif 合成策略，可以自定义`GifClient`接口，并调用 builder 的 `useGifClient()`方法设置

```java
.useGifClient(new GifflenClient())
```

设置每秒帧数

```java
.rate(15)
```

设置拉伸比

```java
.scale(0.5f)
```

设置目标存放路径

```java
.to(targetPath)
```

设置监听事件

```java
.listener(new Listener(){...});

 public interface Listener {
     // 每一帧的 bitmap 和 帧序号
     void onFrame(Bitmap bitmap, int currentFrame);
     // 录制完成，开始合并
     void onMergeStart();
     // 合并完成，参数为目标路径
     void onMergeFinish(String path);
     // 合并失败，参数为错误原因
     void onMergeError(String error);
 }
```



### 自定义 FrameCache



### 自定义 GifClient



## 在你的项目里引用

### Gradle

### Jar



## Contributing



## License