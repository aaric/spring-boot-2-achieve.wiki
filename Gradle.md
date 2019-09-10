## CheckStyle
1. build.gradle配置
```gradle
    apply plugin: 'checkstyle'

    task checkstyle(type: Checkstyle) {
        configFile file("${rootDir}/config/checkstyle/checkstyle.xml")
        ignoreFailures true
        showViolations true
        source = fileTree('src')
        include '**/*.java'
        exclude '**/test/**'
        exclude '**/build/**'
        classpath = files()
    }
```

2. CheckSytle配置文件列表

|序号|检查文件|状态|备注|
|:--:|-------|:--:|----|
|1|[alibaba_checks.xml](https://github.com/aaric/spring-boot-2-achieve/blob/master/docs/checkstyle/alibaba_checks.xml)|使用中|阿里巴巴基础代码风格检查|
|2|[alibaba_strict_checks.xml](https://github.com/aaric/spring-boot-2-achieve/blob/master/docs/checkstyle/alibaba_strict_checks.xml)|未使用|阿里巴巴严苛代码风格检查|
|3|[huawei_checks.xml](https://github.com/aaric/spring-boot-2-achieve/blob/master/docs/checkstyle/huawei_checks.xml)|未使用|华为严苛代码风格检查|


## FindBugs
(待完善...)


## Cobertura OR Jacoco
(待完善...)


## 附录一：自动复制jar和刷新links脚本
```bash
#!/bin/sh
# Remove Old Jars
rm -f ./*.jar


# Copy New Jars
projectDir="spring-boot-2-achieve"
deployBaseDir="spring-boot-2-achieve_jar/"
deployVersion="1.0.0-SNAPSHOT"

deployJarNames=(
  "sparrow-cmd-task"
  "sparrow-web-app"
  "sparrow-web-plat"
)

for name in ${deployJarNames[@]}
do
  cp "../""$projectDir""/""$name""/build/libs/""$name""-""$deployVersion"".jar" .
done


# Refresh Links
cd ..
deployBaseDir="smart-key_jar/"

for name in ${deployJarNames[@]}
do
  one=`echo $name | cut -d "-" -f 1`
  oneU=`echo $one | perl -pe 's/.*/\u$&/'`
  two=`echo $name | cut -d "-" -f 2`
  twoU=`echo $two | perl -pe 's/.*/\u$&/'`
  three=`echo $name | cut -d "-" -f 3`
  threeU=`echo $three | perl -pe 's/.*/\u$&/'`
  jarName="$oneU""$twoU""$threeU""Jar"

  rm -f "$jarName""2"
  ln -s "$deployBaseDir""$name""-""$deployVersion"".jar" "$jarName"
done
```


## 附录二：Android Gradle 3.x版本替换2.x版本对照表参考
|序号|3.x版|2.x版本|备注|
|:-:|:---:|:----:|---|
|1|`implement`|~~compile~~|使用了该命令编译的依赖，它仅仅对当前的`Moudle`提供接口|
|2|`compileOnly`|~~provided~~|只在编译时有效，不会参与打包|
|3|`runtimeOnly`|~~apk~~|只在生成apk的时候参与打包，编译时不会参与，很少用|
|4|`testImplementation`|~~testCompile~~|只在单元测试代码的编译以及最终打包测试apk时有效|
|5|`debugImplementation`|~~debugCompile~~|只在**debug**模式的编译和最终的**debug apk**打包时有效|
|6|`releaseImplementation`|~~releaseCompile~~|仅仅针对**Release**模式的编译和最终的**Release apk**打包|