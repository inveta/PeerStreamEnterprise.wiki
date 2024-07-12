# 安装依赖环境
整个项目采用nodejs开发，所以只需要依赖node环境即可。  
## windows安装
[nodejs下载](https://nodejs.org/zh-cn)
然后直接安装即可

## linux安装
linux推荐采用fnm来安装node。fnm 是一个快速且简单的 Node.js 版本管理器，它使用的是 Rust 语言编写。  
步骤一 下载安装包  
在指定文件夹下载安装包  
curl -fsSL https://fnm.vercel.app/install -o install.sh  
步骤二 安装fnm  
bash install.sh  
步骤三 安装指定版本node 这里是20版本  
下面的命令需要修改为实际的用户路径  
source /home/pc001/.bashrc  
安装node  
fnm use --install-if-missing 20  
查看node版本  
node -v   
![1719740126516](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/61c62d53-8a38-41bb-bedd-a8b78fe0b701)

# 下载工程
通过git命令下载  
`git clone https://github.com/inveta/PeerStreamEnterprise`  
或者如下图，直接下载  
![image](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/3335726a-f172-4b59-9fcc-9ba66c1257fd)

# 工程文件说明
execue.js:负责UE工程的启动关闭等能力  
execue.json：execue.js的配置文件，主要保存连接signal的IP地址，端口以及本地IP  
signal.js：负责信令的管理以及负载均衡的调度  
signal.json：signal.js的配置文件，主要保存机器信息、UE实例路径等配置  
test.html和peer-stream.js主要为测试代码，验证功能是否正常使用  

# 配置文件说明
## execue.json
signalPort：signal信令服务的端口  
signalIp：signal信令服务的IP地址  
execueIp：execue本地运行的IP地址，需要与signal.json中配置的machine的IP地址一致  
## signal.json
PORT：监听端口  
exeUeCoolTime：启动UE实例逻辑占用显存的释放时间（UE启动中，还没有占用显存，先占用）单位为秒 默认60  
idleReleaseTime：UE实例没有使用被回收时间单位为秒 默认120  
preloadReleaseTime：预加载的实例没有使用被回收掉额时间单位为秒 默认4*60*60  
SignalIp：信令服务器的IP地址  
WebRTCFps：像素流发送的帧率  
ResX ResY：图像分辨率    
Unattended：忽视异常  
RenderOffScreen：后台渲染画面，前台不显示  
AudioMixer：混合音频  
machine：是一个数组，保存不同的机器信息主要包括IP地址，以及显卡数量  
gpucard：GPU显卡的序号，从0开始  
gpumemory：GPU的显存大小  
ueprogram：UE工程管理，是一个数组，可以管理多个工程  
name：UE工程名称  
path：UE的工程路径  
urlprefix：项目前缀，每个UE工程需要唯一，三维调用使用  
gpumemory：UE实例占用的显存大小  
preload：预加载UE实例 提高用户体验  
param：其他自定义的启动参数  
iceServers：设置turnserver服务的地址，内网无需配置，公网访问需要  

# 启动程序
启动signal服务  
node signal.js  
启动execue服务  
node execue.js  

# 测试服务
在浏览器输入IP地址+端口号就可以直接访问测试网页。默认匹配第一个ueprogram。
![image](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/98e08b49-bb2c-4846-b4c7-f0690af8a650)

另外还可以需要在dist/index.html中修改为实际的IP地址和端口，另外前缀根据urlprefix的配置进行填写 ，每个UE工程都有一个单独的前缀  
![image](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/76e3628b-9c60-4898-8b2e-dfa61f393877)

然后双击打开即可，signal的控制台出现如下界面：  
![image](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/ed2b45fa-1564-4e57-9336-cf12a6191a17)

execue表示连接上来的execue.js  
PeerStream 表示连接上来的前端网页  
UnrealEngine 表示启动的虚幻实例  

# 网页托管
可以将打包的前端文件拷贝到dist目录下面，就可以自动进行托管。  
默认访问index.html文件，为其入口文件。 
输入IP地址+端口即可访问。   
![image](https://github.com/inveta/PeerStreamEnterprise/assets/40832854/1c292317-5c24-40f8-8352-80caa4f6900a)




