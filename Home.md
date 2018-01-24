Welcome to the ResourceManager wiki!
# What's this?
这是一个支撑App 换肤的Library, 能够允许App 用最少的代码写出一个酷炫的可换肤应用。同时皮肤资源是分离式Apk的形式存在，你完全可以从网上下载一套皮肤文件然后应用到当前程序上。同时你的代码仅专注于自身业务的编写，完全不需要关心如何换肤，何时换肤，皮肤加载等逻辑。一个API即可搞定。

# How to use?
* 此Library 不能单独使用，需要配置一个专有的gradle 插件才能工作。 你所要做的只需添加两行配置：
* root build.gradle 中添加 dependencies{ classpath "cn.andrewlu.plugins:skinplugin:+" }
* module build.gradle 中 apply plugin: 'cn.andrewlu.plugins.skinplugin'
* 最后：进行首次build. 此时插件为自动依赖最新版本的ResManager lib 到你的工程。同时生成一些必要的内容。

# Adapter Your App?
本方案支持Xml布局中设定皮肤资源，同时也支持在代码中设置可换肤的属性如：setBackground(). 你要做的仅仅是调用一簇固定的API去替代原来的view.setBackground(id)即可。
<p> 更多使用方法请参考示例工程：https://github.com/andrewlu1/ResManagerSample

