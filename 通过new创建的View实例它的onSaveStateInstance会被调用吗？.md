这里再强调一下，自定义View控件的状态被保存需要满足两个条件：

1，View有唯一的ID；

2，View的初始化时要调用setSaveEnabled(true) ；

简单看一下View状态保存和读取的调用过程：
![](http://upload-images.jianshu.io/upload_images/1685558-a3eb9f89e8995ebf.png?imageMogr2/auto-orient/strip%7CimageView2/2)

里面的SparseArray(完整的参数是：SparseArray<Parcelable> )是一个KEY-VALUE的Map，KEY当然就是View的ID了。所以细看一下源码的调用过程，你一下就理解为什么一定要给View调置一个唯一的ID了。

那好，现在回答上这个网友的问题“通过new创建的View实例它的onSaveStateInstance会被调用吗？”，答案还是一样的如果设置了ID就会。其实我们在XML文件中配置的布局和属性最终都是通过LayoutInflater中的inflate方法去加载，由它去创建各个View的实例（还是用new），并根据XML文件中的属性设置相关的值。

我们再展开一下，如果我们定义了一个自义的Layout，在同一个界面中引用了两次这个自定义的Layout（如下图的myLayout1 & myLayout2），那么它的状态会发生什么情况呢？
![](http://upload-images.jianshu.io/upload_images/1685558-972d27df77d5137f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

我们会发现两个Layout的状态被保存了，但Layout中的每个子View状态是相同的，被最后一个保存的View覆盖了。这也是为什么我们要强调View的ID要唯一的原因。

如何解决这个问题呢？留给大家去展开吧，你是面试官的话，也可以留给来面试的人，不过这里太细节了建议最好做为附加题让对方试试（答不上不扣分）。