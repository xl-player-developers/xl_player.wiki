## 播放器动态参数类


### Statistics 构造函数

	public Statistics(java.nio.ByteBuffer buffer)


### getFormatBps 获取格式化后的下载速度

	public java.lang.String getFormatBps()

### getBps 获取下载速度 单位 bit/s

	public int getBps()

### getFps 获取帧率 单位 fps

	public int getFps()

### getBufferLength 获取当前已缓存数据量 单位 Byte

	public int getBufferLength()