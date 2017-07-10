### 创建一个简单的播放器

注意：surface一定要在成功创建之后再传给player,一般做法是在`SurfaceHolder`的Callback:`surfaceCreated`函数里面调用`xlPlayer.setSurface`.

java code [`SimpleDemoActivity.java`](app/src/main/java/com/cls/xl/xl/SimpleDemoActivity.java)

Android Layout [`activity_simple_demo.xml`](app/src/main/res/layout/activity_whack_a_mole.xml)

### 类说明
* XLPlayer.java player主类 [code](https://github.com/xl-player-developers/xl_player/blob/master/xl-player-java/src/main/java/com/xl/media/library/base/XLPlayer.java) [文档](https://github.com/xl-player-developers/xl_player/wiki/XLPlayer)

* MODEL_TYPE.java player状态变化回调类 [code](https://github.com/xl-player-developers/xl_player/blob/master/xl-player-java/src/main/java/com/xl/media/library/base/MODEL_TYPE.java) [文档](https://github.com/xl-player-developers/xl_player/wiki/MODEL_TYPE)

* Statistics.java player状态变化回调类 [code](https://github.com/xl-player-developers/xl_player/blob/master/xl-player-java/src/main/java/com/xl/media/library/base/Statistics.java) [文档](https://github.com/xl-player-developers/xl_player/wiki/Statistics)

* OnErrorCodeListener.java 错误码回调接口 [code](https://github.com/xl-player-developers/xl_player/blob/master/xl-player-java/src/main/java/com/xl/media/library/base/OnErrorCodeListener.java) [文档](https://github.com/xl-player-developers/xl_player/wiki/OnErrorCodeListener)

* OnPlayerStatusChangeListener.java player状态变化回调类 [code](https://github.com/xl-player-developers/xl_player/blob/master/xl-player-java/src/main/java/com/xl/media/library/base/OnPlayerStatusChangeListener.java) [文档](https://github.com/xl-player-developers/xl_player/wiki/OnPlayerStatusChangeListener)
