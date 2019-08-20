## CheckStyle
待完善...


## FindBugs
待完善...


## Cobertura OR Jacoco
待完善...


## 附录一：Gradle 3.x版本替换2.x版本对照表
|序号|3.x版|2.x版本|备注|
|:-:|:---:|:----:|---|
|1|`implement`|~~compile~~|使用了该命令编译的依赖，它仅仅对当前的`Moudle`提供接口|
|2|`compileOnly`|~~provided~~|只在编译时有效，不会参与打包|
|3|`runtimeOnly`|~~apk~~|只在生成apk的时候参与打包，编译时不会参与，很少用|
|4|`testImplementation`|~~testCompile~~|只在单元测试代码的编译以及最终打包测试apk时有效|
|5|`debugImplementation`|~~debugCompile~~|只在**debug**模式的编译和最终的**debug apk**打包时有效|
|6|`releaseImplementation`|~~releaseCompile~~|仅仅针对**Release**模式的编译和最终的**Release apk**打包|