# 使用库

首先确认项目中加入了jeceter仓库
build.gradle

    repositories {
        jcenter()
    }
xl player最低支持 minSdkVersion 16，但是我们推荐使用minSdkVersion 21。
然后在dependencies段加入以下代码
### minSdkVersion 21

    dependencies {
        // ... 请加入您需要的其他库
        compile 'com.xl.media.library:xl-player-java:0.0.5'         // xl player java接口库
        compile 'com.xl.media.library:xl-player-arm64v8a-21:0.0.5'  // xl player native库 请按照需求加入对应abi
        compile 'com.xl.media.library:xl-player-armv7a-21:0.0.5'    
        compile 'com.xl.media.library:xl-player-armeabi-21:0.0.5'
    }

### minSdkVersion 16

    dependencies {
        // ... 请加入您需要的其他库
        compile 'com.xl.media.library:xl-player-java:0.0.5'         // xl player java接口库
        compile 'com.xl.media.library:xl-player-arm64v8a:0.0.5'  // xl player native库 请按照需求加入对应abi
        compile 'com.xl.media.library:xl-player-armv7a:0.0.5'    
        compile 'com.xl.media.library:xl-player-armeabi:0.0.5'
    }

# 使用源码