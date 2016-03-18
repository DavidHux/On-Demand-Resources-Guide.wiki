
On-demand resources(按需资源加载)是托管在app store里的应用程序内容，它和你下载的安装包是分开的。这个功能使应用程序有更小的安装包、更快的下载、和更丰富的程序内容。app请求一系列的On-Demand Resources，而操作系统管理下载和存储。app使用资源，之后会释放请求。下载完之后，资源会通过多重启动循环（multiple launch cycles）停留在设备上，使得访问速度更快。

这个资源可以是任何安装包支持的类型，除了可执行代码。表1.1显示了受支持的 on-demand resource类型，并说明了这些类型是否被包含在一个文件或是资产目录（asset catalog）中。

**表1.1**  on-demand resource类型

<table >
<tr>
<th>Type</th> <th>Asset catalog</th> <th>File</th>
</tr>
<tr>
<td>Data file</td> <td>√</td> <td>√</td>
</tr>
<tr>
<td>Image</td> <td>√</td> <td>√</td>
</tr>
<tr>
<td>OpenGL shader</td> <td>-</td> <td>√</td>
</tr>
<tr>
<td>SpriteKit particle</td> <td>-</td> <td>√</td>
</tr>
<tr>
<td>SpriteKit scene</td> <td>-</td> <td>√</td>
</tr>
<tr>
<td>SpriteKit texture atlas</td> <td>√</td> <td>√</td>
</tr>
<tr>
<td>Apple TV Image Stack</td> <td>√</td> <td>√</td>
</tr>
</table>


一个数据文件可以包含任何类型的数据，除了可执行的Swift、Obj-C、C、或C++代码。通过脚本语言生成的文件可以是on-demand resources。

## On-Demand Resources的好处 
app通过On-Demand Resources可以获得的一些主要好处包括： 
* **app规模更小** 用户下载的安装包更小，从而速度更快，设备可用空间更多。 
* **app资源延迟加载** app需要的某些资源要在特定的条件下才被用到。这些资源会在app要达到这些条件时被请求。例如，在多层次游戏中，用户只需要当前层次和下一层次的资源。 
* **不常用资源的远程存储** app有不被经常使用的资源。这些资源在需要的时候被请求。例如，app入门通常只在app第一次被打开的时候显示，或许再也不会被使用。app只会在第一次启动时请求这个资源，以后只有在需要的时候，或者app添加了新的特性时才会请求。 
* **内购资源的远程存储** app提供内购内容包括额外的资源。app在启动后请求购买模块的资源。例如，用户购买了一个输入法中的SuperGeeky表情包，这个app在他结束启动之后再请求资源。 
 
## 标签(tag)如何工作 
你在开发过程中可以通过分配 on-demand resources一个或多个标签来区分他们。一个tag是一个你创建的字符串标识符。你可以通过tag的名字来区分资源在你的app里如何被使用。例如，在一个游戏中，使用tag _level\-5_来标记每一个在等级5时使用到的资源。了解更多tags的信息，点[[创建和编辑tag|创建和编辑tag]] 

在运行时刻，你通过一个tags集合请求远程资源。操作系统下载有这些标签标记的资源，保存在存储空间里直到app结束对他们的使用。当操作系统需要更多的存储空间时，他会清除与一个或多个不再保留的标签有联系的存储空间。被标记的资源在他们被清除之前可能会在设备上停留一段时间。更多有关请求使用被标记资源的信息，见[[获取和下载On Demand Resources|获取和下载On Demand Resources]] 

继续游戏的例子，多级别游戏中用户只需要当前级和下一级的资源。图1.1 表示一个包含了所有级别所有资源的app安装包。 

**图1.1** 传统app包含所有资源 
![传统app](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/adventure_no_odr_2x.png) 

通过对不同级别创建不同on-demand resources的标签集，同时其他共享资源也不必包含在安装包内，可以大幅缩减安装包的大小。图1.2 说明了一个更小的app安装包，它通过使用托管在app store里的资源标签集。 

**图1.2** 使用了on-demand-resources的更小的app 
![smaller app](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/adventure_odr_2x.png) 

其他功能，你能指定在你的程序被安装时必须要加载的标签，设置资源请求的加载优先级，跟踪下载进度，对下载过不再使用的标签设置保护优先级。 

##  On-Demand Resource生命周期 

用户在第一次启动app时，只有被设置为预获取的On-Demand Resources是在设备上的。要了解如何设置资源为预获取，查看[[Prefetching Tags|Prefetching Tags]]。当用户和app交互时，app请求代表一组资源的标签，使用和这些标签相关的资源，然后提示操作系统它已经结束了对这些标签的使用。有时在这些结束之后，操作系统会清除一个或更多个标签。

> **important**  
> app请求tags，不是单独的资源

当你的app使用On-Demand Resources时，你可能会发现请求一个标签时会导致和其他标签相关的资源也被下载。这是因为操作系统用的是对下载共享资源优化过的资源包。一个标签可以导致多个资源包。资源包（asset packs）是在你的app生成时由Xcode生成的。还是那个游戏的例子，当level和level2共享某些资源时，Xcode会生成三个资源包。 

* _level1_.只有标签level1的资源  
* _level2_.只有标签level2的资源  
* _level1 + level2_.同时有标签level1和level2的资源

请求标签和相关资源的全部生命周期如图1-3所示。

**图1-3** On-Demand Resource生命周期  
![请求周期](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/ODR_flow_2x.png)  

1. app向操作系统请求标签。
   操作系统将请求的标签解释为包含相关资源的资源包。
   图1-4中，app请求和标签level1、Forest相关的资源。

**图1-4** Request tags _Level1_ and _Forest_ 
![请求level1标签](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/step2_2x.png)  

\2. 与标签相关的资源包在本地，所以调到第六阶段。
\3. 有一个或者更多资源包是托管在app store里的，因为它是第一次启动或者之前的加载已经被清除了（见下面的阶段9）。
   在图1-5中，所有的on-demand resources都托管在app store里。 

**图1-5** All on-demand resources on the App Store 
![All on-demand resources on the App Store](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/step1_2x.png) 

4. 操作系统开始将那些本地没有的相关资源包中的资源下载到设备上。 
5. 请求的相关资源下载结束。 

图1-6，与标签_level1_和_Forest_相关的资源被下载到设备上。   
**图1-6** Downloading resources for Level1 and Forest   
![Downloading resources for Level1 and Forest](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/step3_2x.png)    

6. 如果请求的资源下载成功，或者早已在本地，资源包的保留计数器会增长，然后提示app请求的tags可用。  
图1-7中，app被提示相关资源可用。   
**图1-7** Making the resources for Level1 and Forest available    
![Making the resources for Level1 and Forest available](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/step4_2x.png)     

可用之后，app使用相关资源。On-demand resources就会像一开始就被绑定下载的资源一样被使用。下图显示下载的资源怎样作为app中的实际一员。  
**图1-8** Accessing downloaded resources    
![Accessing downloaded resources](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/Art/step5_2x.png)   

7. app告诉操作系统它已经结束了对请求标签的使用。   
8. 操作系统释放在本地的标签。方式是减小和该标签相关的资源包的保留计数器的大小。   
   如果还有其他请求，转到阶段1。   
9. 操作系统擦除本地的资源包缓存。   
一个资源包可以被擦除的条件是，所有和它相关的标签都不再被请求保留。和一个标签相关的资源在它被擦除前会在设备上保留一段时间，包括跨应用程序启动。   
再次请求从阶段1开始。你可以设置标签的保护优先级来影响擦除顺序。了解更多，查看[[获取和下载On Demand Resources|获取和下载On Demand Resources]]