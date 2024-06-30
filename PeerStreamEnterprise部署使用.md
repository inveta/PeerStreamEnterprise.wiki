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


