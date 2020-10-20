安装
# 1 JDK，JRE和JVM
## 1.1 JDK- java development kit
JDK ——java开发工具包，是整个Java的核心，包括了Java运行环境、Java工具（例如：编译工具 javac.exe 打包工具 jar.exe）和Java基础类库。基本上每个学java的人都会先在机器 上装一个JDK，那他都包含哪几部分呢？让我们看一下JDK的安装目录。在目录下面有 六个文件夹、一个src类库源码压缩包、和其他几个声明文件。其中，真正在运行java时起作用的 是以下四个文件夹：bin、include、lib、 jre。现在我们可以看出这样一个关系，JDK包含JRE，而JRE包 含JVM。

    bin:最主要的是编译器(javac.exe)
    include:java和JVM交互用的头文件
    lib:类库
    jre:java运行环境

注意：这里的bin、lib文件夹和jre里的bin、lib是 不同的，总的来说JDK是用于java程序的开发,而jre则 是只能运行class而没有编译的功能。eclipse、idea等 其他IDE有自己的编译器而不是用JDK bin目录中自带的，所以在安装时你会发现他们只要求你 选中jre路径就ok了。

 

## 1.2 JRE-java runtime environment
JRE是指java运行环境。用于解释执行Java的字节码文件。普通用户而只需要安装 JRE（Java Runtime Environment）来运行 Java 程序。而程序开发者必须安装JDK来编译、调试程序。主要分为两部分，jvm的标准实现和java的一些基本类库。
在JRE的安装目录：里面有两个文件夹bin和lib，在这里可以认为bin里的就是jvm，lib中则是jvm工作所需要的类库，而jvm和 lib和起来就称为jre。



##  1.3 JVM-java virtual machine
它是整个java实现跨平台的最核心的部分，，负责解释执行字节码文件，是可运行java字节码文件的虚拟计算机。所有的java程序会首先被编译为.class的类文件，以便在虚拟机上运行。
它是一个虚构出来的计算机，通过在十几的计算机上仿真模拟各种计算机功能实现的。JVM有自己完善的硬件架构，例如：处理器、堆栈、寄存器等，还具有相应的指令系统。
因为有了JVM，所以同一个Java程序在三个不同操作系统中都可以执行，这样就实现了Java程序的跨平台性，也称Java具有良好的可移植性。\
跨平台的实现过程：所有平台的上的JVM向编译器提供相同的接口，而编译器只需要面向虚拟机，生成虚拟机能识别的代码，然后由虚拟机来解释执行。
当使用Java编译器编译Java程序时，生成的是与平台无关的字节码，这些字节码只面向JVM。不同平台的JVM都是不同的，但它们都提供了相同的接口。JVM是Java程序跨平台的关键部分，只要为不同平台实现了相应的虚拟机，编译后的Java字节码就可以在该平台上运行。

### 总结

    JDK 用于开发，JRE 用于运行java程序 ；如果只是运行Java程序，可以只安装JRE，无序安装JDK。
    JDk包含JRE，JDK 和 JRE 中都包含 JVM。
    JVM 是 java 编程语言的核心并且具有平台独立性。


## 1.4 JDk安装

JDK有两个版本分别是oracle jdk和open jdk，两个版本从功能上来说几乎没有区别，这里以oracle jdk的安装为例，打开java[官网](https://www.oracle.com/java/)，点击Download java，选择合适的版本进行下载JDK Download，推荐[Java SE 8](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)的版本，相比新版本较为稳定。


以管理员的身份打开命令提示符cd到%JAVA_HOME%（用户安装路径）
然后运行命令bin\jlink.exe --module-path jmods --add-modules java.desktop --output jre

注意后缀.exe和.zip。推荐后者,解压即用，无需安装。为便于我们在DOS中调用使用，需要添加环境变量。且在后续如果需要进行版本切换，只需改变环境变量即可，无需卸载现有工具包。
环境变量的配置：
1. 配置环境变量：右击“我的电脑”-->"属性"-->"高级系统设置"-->"高级"-->"环境变量" 
2. 在系统变量里新建"JAVA_HOME"变量，变量值为：（自己的jdk的安装路径）
3. 在系统变量里新建"CLASSPATH"变量，变量值为：.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar (注意最前面有一点)
4. 找到path变量（已存在不用新建）添加变量值：%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin
5. “Windows+R”-->输入“cmd”-->Enter，输入java -version(记得中间有个空格)，如果显示jdk版本信息就说明环境变量配置成功了。



补充：oracle jdk和open jdk的[区别](https://blog.csdn.net/bisal/article/details/104832084/)，后缀.exe和.zip的[区别](https://blog.csdn.net/qq_41939158/article/details/105722375)



# 2 开发工具
## 2.1  IDEA
IDEA，全称IntelliJ IDEA，是Java编程语言开发的集成环境。IDEA所提倡的是智能编码，是减少程序员的工作，IDEA的特色功能包括智能的选取、丰富的导航模式、历史记录功能、灵活的排版功能、代码检查、智能编辑等。


## 2.2 Eclipse
Eclipse是一个开放源代码的、基于Java的可扩展开发平台。Eclipse附带了一个标准的插件集，包括Java开发工具(Java Development Kit，JDK)。它由Eclipse项目、Eclipse工具项目和Eclipse技术项目三个项目组成，具体包括四个部分组成——Eclipse Platform、JDT、CDT和PDE。
## 2.3 安装
打开IDEA的[官网地址](https://www.jetbrains.com/idea/)，找到并点击[DOWNLOAD](https://www.jetbrains.com/idea/download/#section=windows)，选择自己的操作系统，有Ultimate和Community两个版本，选择Community版本下载，当个开心的白嫖怪。