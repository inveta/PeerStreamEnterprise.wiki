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


