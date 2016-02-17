**Nuwa使用说明：**
Nuwa原文地址[Nuwa](https://github.com/jasonross/Nuwa)
Nuwa起名于古代中国的传说故事，作者借女娲补天的故事来表达热修补的寓意。故起名Nuwa。

热修复主流的工具包括AndFix，HotFix，Nuwa，还有DroidFix四种，四种修复的原理是一样的，这里主要介绍Nuwa的使用。

### 使用步骤
1、使用as开发的同学，添加下面的内容到build.gradle中
    compile 'cn.jiajixin.nuwa:nuwa:1.0.0'
2、在自己的application中重写父类的attachBaseContext方法，并添加
    Nuwa.init(this);
    Nuwa.loadPatch(this,Environment.getExternalStorageDirectory().getAbsolutePath().concat("/patch.jar"));
[notice]：第二个参数是patch文件的地址，一般将patch文件放在sd卡的根目录下，这个可以自己约定。

到此给app添加热修复的工作已经完成，是不是很简单？

