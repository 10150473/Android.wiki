### 生命周期：  
![生命周期](https://raw.githubusercontent.com/wiki/10150473/Android/image/Android生命周期.png)  
### Logcat  
private static final String TAG = "MainActivity";(快捷键logt，自动生成tag)  
Log.d(TAG, "onCreate: ");  
![Locat](https://raw.githubusercontent.com/wiki/10150473/Android/image/logcat.png)    
### 项目结构：  
![Android项目结构](https://raw.githubusercontent.com/wiki/10150473/Android/image/Android项目结构.png)  
几个主要的文件：  
* app  
项目中的代码、资源等内容几乎都是放置在这个目录下的，我们后面的开发工作也基本都是在这个目录下进行的  
* * libs  
项目中使用到了第三方jar包，就需要把这些jar包都放在libs目录下，放在这个目录下的jar包都会被自动添加到构建路径里去  
* * androidTest
此处是用来编写Android Test测试用例的，可以对项目进行一些自动化测试。  
* * java 放置所有Java代码  
* * res
项目中使用到的所有图片、布局、字符串等资源都存放在这个目录下。图片放在drawable目录下，布局放在layout目录下，字符串放在values目录下;  
res/ values/strings.xml  中定义的字符串
在代码中通过R.string.app_name 可以获得该字符串的引用。
在XML中通过@string/app_name 可以获得该字符串的引用。
其中string 部分是可以替换的，如果是引用的图片资源就可以替换成drawable ，如果是引用的应用图标就可以替换成mipmap ，如果是引用的布局文件就可以替换成layout ，以此类推。  
* * AndroidManifest.xml
整个Android项目的配置文件，在程序中定义的所有四大组件都需要在这个文件里注册，另外还可以在这个文件中给应用程序添加权限声明。      
* * build.gradle
app模块的gradle构建脚本，这个文件中会指定很多项目构建相关的配置。



