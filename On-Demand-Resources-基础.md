
On-demand resources(按需资源加载)是托管在app store里的应用程序内容，它和你下载的安装包是分开的。这个功能使应用程序有更小的安装包、更快的下载、和更丰富的程序内容。app请求一系列的On-Demand Resources，而操作系统管理下载和存储。app使用资源，之后会释放请求。下载完之后，资源会通过多重启动循环（multiple launch cycles）停留在设备上，使得访问速度更快。

这个资源可以是任何安装包支持的类型，除了可执行代码。表1.1显示了受支持的 on-demand resource类型，并说明了这些类型是否被包含在一个文件或是资产目录（asset catalog）中。

表1.1  on-demand resource类型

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


