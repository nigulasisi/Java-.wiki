安装
# 1 JDK，JRE和JVM
## 1.1 JDK- java development kit

JDK是java开发工具包，基本上每个学java的人都会先在机器 上装一个JDK，那他都包含哪几部分呢？让我们看一下JDK的安装目录。在目录下面有 六个文件夹、一个src类库源码压缩包、和其他几个声明文件。其中，真正在运行java时起作用的 是以下四个文件夹：bin、include、lib、 jre。现在我们可以看出这样一个关系，JDK包含JRE，而JRE包 含JVM。

    bin:最主要的是编译器(javac.exe)
    include:java和JVM交互用的头文件
    lib:类库
    jre:java运行环境

注意：这里的bin、lib文件夹和jre里的bin、lib是 不同的，总的来说JDK是用于java程序的开发,而jre则 是只能运行class而没有编译的功能。eclipse、idea等 其他IDE有自己的编译器而不是用JDK bin目录中自带的，所以在安装时你会发现他们只要求你 选中jre路径就ok了。

 
 

## 1.2 JRE-java runtime environment
JRE是指java运行环境。光有JVM还不能成class的 执行，因为在解释class的时候JVM需要调用解释所需要的类库lib。 在JDK的安装目 录里你可以找到jre目录，里面有两个文件夹bin和lib,在 这里可以认为bin里的就是jvm，lib中则是jvm工 作所需要的类库，而jvm和 lib和起来就称为jre。所以，在你写完java程序编译成.class之后，你可以把这个.class文件 和jre一起打包发给朋友，这样你的朋友就 可以运行你写程序了。（jre里有运行.class的java.exe）

JRE 是 Sun 公司发布的一个更大的系统，它里面就有一个 JVM 。 JRE 就与具体的 CPU 结构和操作系统有关，我们从 Sun 下载 JRE 的时候就看到了不同的各种版本。同 JVM 一起组成 JRE 的还有一些 API （如 awt ， swing 等）。 JRE 是运行 Java 程序必不可少的。

JRE （ Java Runtime Environment ），是运行 Java 程序必不可少的（除非用其他一些编译环境编译成.exe可执行文件……），JRE的 地位就象一台PC机一样，我们写好的Win32应用程序需要操作系统帮 我们运行，同样的，我们编写的Java程序也必须要JRE才能运行。

JRE里面有一个 JVM ， JRE 与具体的 CPU 结构和操作系统有关，我们从 Sun 下载 JRE 的时候就看到了不同的各种版本，，同 JVM 一起组成 JRE 的还有 一些 API （如 awt ， swing 等）， JRE 是 运行 Java 程序必不可少的.

##  1.3 JVM-java virtual machine
JVM就是我们常说的java虚拟机，它是整个java实现跨平台的 最核心的部分，所有的java程序会首先被编译为.class的类文件，这种类文件可 以在虚拟机上执行，也就是说class并不直接与机器的操作系统相对应，而是经过虚拟机间接与操作系统交互，由虚拟机将程序解 释给本地系统执行。

JVM 是 Java 平台的基础，和实际的机器一样，它也有自己的指令集，并且在运行 时操作不同的内存区域。 JVM 通过抽象操作系统和 CPU 结构，提供了一种与平台无关的代码执行方法，即与特殊的实现方 法、主机硬件、主机操作系统无关。但是在一些小的方面， JVM 的实现也是互不相同的，比如垃圾回收 算法，线程调度算法（可能不同 OS 有不同的实现）。

JVM 的主要工作是解释自己的指令集（即字节码）到 CPU 的指令集或 OS 的系统调用，保护用户免被恶意程序骚扰。 JVM 对上层的 Java 源文件是不关心的，它关注的只是由源文件生成的类文件（ class file ）。类文件的 组成包括 JVM 指令集，符号表以及一些补助信息。
## 1.4 JDk安装
JDK有两个版本分别是oracle jdk和open jdk，两个版本从功能上来说几乎没有区别，这里以oracle jdk的安装为例，打开java[官网](https://www.oracle.com/java/)，点击Download java，选择合适的版本进行下载JDK Download，推荐[Java SE 8](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)的版本，相比新版本较为稳定。

注意后缀.exe和.zip。推荐后者,解压即用，无需安装。为便于我们在DOS中调用使用，需要添加环境变量。且在后续如果需要进行版本切换，只需改变环境变量即可，无需卸载现有工具包。
环境变量的配置：
1. 配置环境变量：右击“我的电脑”-->"属性"-->"高级系统设置"-->"高级"-->"环境变量" 
2. 在系统变量里新建"JAVA_HOME"变量，变量值为：（自己的jdk的安装路径）
3. 在系统变量里新建"CLASSPATH"变量，变量值为：.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar (注意最前面有一点)
4. 找到path变量（已存在不用新建）添加变量值：%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin
5.“Windows+R”-->输入“cmd”-->Enter，输入java -version(记得中间有个空格)，如果显示jdk版本信息就说明环境变量配置成功了。



补充：oracle jdk和open jdk的[区别](https://blog.csdn.net/bisal/article/details/104832084/)，后缀.exe和.zip的[区别](https://blog.csdn.net/qq_41939158/article/details/105722375)



# 2 开发工具
## 2.1  IDEA
IDEA，全称IntelliJ IDEA，是Java编程语言开发的集成环境。IDEA所提倡的是智能编码，是减少程序员的工作，IDEA的特色功能包括智能的选取、丰富的导航模式、历史记录功能、灵活的排版功能、代码检查、智能编辑等。


## 2.2 Eclipse
Eclipse是一个开放源代码的、基于Java的可扩展开发平台。Eclipse附带了一个标准的插件集，包括Java开发工具(Java Development Kit，JDK)。它由Eclipse项目、Eclipse工具项目和Eclipse技术项目三个项目组成，具体包括四个部分组成——Eclipse Platform、JDT、CDT和PDE。
## 2.3 安装
打开IDEA的[官网地址](https://www.jetbrains.com/idea/)，找到并点击[DOWNLOAD](https://www.jetbrains.com/idea/download/#section=windows)，选择自己的操作系统，有Ultimate和Community两个版本，选择Community版本下载，当个开心的白嫖怪。