# 前言
我们提供api接口，方便业务应用更好的集成。

# 第一个api
在浏览器输入http://127.0.0.1:88/inveta  
返回如下页面，说明api接口功能可以正常使用

![image](https://github.com/user-attachments/assets/3493b26d-9bb5-4ea7-8c05-53f3448c4a1e)

# 登录接口
url地址  
`http://127.0.0.1:88/api/auth`   
 
传入参数   
`{
    "username":"admin",
    "password":"dd2f757773f1fb6c690f3c1305c739bc4e8f35fd3e9eb69c4cdeb98d716f7eec"
}`  
username：用户名  
password：为密码的sha256的值  

对应的配置文件为signal.json目录中的userpwd字段  
![image](https://github.com/user-attachments/assets/5952d633-463a-4e08-b0a7-234256dc1bd2)

登录成功返回值示例，status为0表示成功，其他为失败  
`{
    "status": 0,
    "message": "success",
    "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwiaWF0IjoxNzIwODU1NDI3LCJleHAiOjE3MjA4NTkwMjd9.aVF41Dt8UqxuvfIiI2d9oNhMWKOaqIdla69q-MoMVeTl-7KbjVIHGTr1jexSazpwv5bQMU96kMEEFgRXaKz4vGZLBjF3kPA4iF72vuRF95CvQAgf31ITLtaHmQrctk-bFI_9Hby9qTQhQydQSMOx-1kKSIhcEMccilJEtxfrDtnemjjBhBDv2YxIkAkMNSdJV64MVkSytJJrPGwnWFyfCbCw8O1ZqAWJE4dthV9he5aR9x-IhG37niWYVUFe8ThyUk-ALeFk58nDLRldUmSPS-SC-YDy3NBbq0iDNqMJ4OGXWBPTRCdiYWvH785v1aUqGLNFaFbV89GKHiCBx5uVOQ"
}`  

失败示例  
`{
    "status": -1,
    "message": "Username or password are error"
}`  

# token鉴权
除了登录以外的接口，都需要进行token鉴权，将登录成功返回的token赋值给Authorization即可  
![image](https://github.com/user-attachments/assets/d5b6e3e7-530a-4d14-b51b-76709325838b)

如果token鉴权失败，返回失败示例如下  
`{
    "status": -1,
    "message": "Failed to authenticate token"
}`

增加了一个apitoken字段，可以设置调用接口，是否需要token鉴权
![image](https://github.com/user-attachments/assets/9fb8ebf8-2b45-4991-8ae6-5851782c11fe)


# 获取系统配置
url地址  
`http://127.0.0.1:88/api/getsystemparam`  

请求示例  
![image](https://github.com/user-attachments/assets/2776ac5d-bc08-4123-951a-beeedf77adb7)


返回示例  
`{
    "status": 0,
    "message": "success",
    "PORT": 88,
    "auth": false,
    "exeUeCoolTime": 60,
    "idleReleaseTime": 20,
    "preloadReleaseTime": 120,
    "SignalIp": "127.0.0.1",
    "WebRTCFps": 30,
    "ResX": 1920,
    "ResY": 1080,
    "Unattended": true,
    "RenderOffScreen": true,
    "AudioMixer": true,
    "iceServers": [
        {
            "urls": [
                "stun:stun.l.google.com:19302"
            ],
            "username": "1",
            "credential": "1"
        }
    ]
}`

# 更新系统配置
url地址  
`http://127.0.0.1:88/api/updatesystemparam`  

上面获取到的所有参数都可以更新，如果更新哪个参数，只需要传入哪个参数即可  
比如我们要更新PORT，示例如下  
![image](https://github.com/user-attachments/assets/8fafc80a-6846-4e27-a464-c97a514037f6)

此时配置文件也会更新成99  
![image](https://github.com/user-attachments/assets/d4b8a7d7-628c-4ca2-a2e6-6b8c50901b94)

不过更新系统端口 需要重新程序 不会立即生效  

# 获取服务器配置
url地址  
`http://127.0.0.1:88/api/getmachineinfo`  

![image](https://github.com/user-attachments/assets/f982afb2-a652-48d4-b598-805dae62e26e)

返回数据格式如下  
`{
    "status": 0,
    "message": "success",
    "machine": [
        {
            "ip": "127.0.0.1",
            "gpu": [
                {
                    "gpucard": 0,
                    "gpumemory": 16
                }
            ]
        }
    ]
}`

# 更新服务器配置
url地址  
`http://127.0.0.1:88/api/updatemachineinfo` 

![image](https://github.com/user-attachments/assets/5c5f7bb3-ee2d-4e0f-a9eb-eeb138465867)

传入参数格式如下  
`{
    "machine": [
        {
            "ip": "127.0.0.1",
            "gpu": [
                {
                    "gpucard": 0,
                    "gpumemory": 16
                }
            ]
        }
    ]
}`

# 获取UE程序配置
url地址  
`http://127.0.0.1:88/api/getueprograminfo`  

![image](https://github.com/user-attachments/assets/1af975af-c421-4c95-9db9-cfd5a8572b32)

返回数据格式  
`{
    "status": 0,
    "message": "success",
    "ueprogram": [
        {
            "name": "test",
            "path": "D:\\UEProject\\ue51\\Windows\\ue51.exe",
            "urlprefix": "hedongzai",
            "gpumemory": 9,
            "preload": false,
            "param": ""
        },
        {
            "name": "test",
            "path": "D:\\UEProject\\ue51\\Windows\\ue51.exe",
            "urlprefix": "hensan",
            "gpumemory": 8,
            "preload": false,
            "param": ""
        }
    ]
}`

# 更新UE程序配置
url地址  
`http://127.0.0.1:88/api/updateueprograminfo`  

![image](https://github.com/user-attachments/assets/9787cbd2-caa5-4769-8b56-36042086eddb)

# 获取在线进程
url地址  
`http://127.0.0.1:88/api/getrunprocess`   

返回数据格式
![image](https://github.com/user-attachments/assets/3c393455-8062-4a42-94dc-1019edd7c83b)  

一共有3种类型，分别为Execue、PeerStream、UnrealEngine  
`{
    "status": 0,
    "message": [
        {
            "type": "Execue",
            "address": "::ffff:127.0.0.1",
            "PORT": 52745,
            "path": "",
            "date": "2024/07/14 17:10:43",
            "execueip": "127.0.0.1",
            "gpucardid": "",
            "runtime": "55s"
        },
        {
            "type": "PeerStream",
            "address": "::ffff:127.0.0.1",
            "PORT": 52778,
            "path": "hedongzai",
            "date": "2024/07/14 17:10:57",
            "execueip": "",
            "gpucardid": "",
            "runtime": "40s"
        },
        {
            "type": "UnrealEngine",
            "address": "::ffff:127.0.0.1",
            "PORT": 52781,
            "path": "hedongzai",
            "date": "2024/07/14 17:10:59",
            "execueip": "127.0.0.1",
            "gpucardid": "0",
            "runtime": "39s"
        }
    ]
}`  

# 杀掉在线进程
url地址  
`http://127.0.0.1:88/api/killrunprocess`  

参数，目前只支持PeerStream和UnrealEngine两种类型
{
    "type": "PeerStream",
    "address": "::ffff:127.0.0.1",
    "PORT": 58425
}

![image](https://github.com/user-attachments/assets/9c59ba0d-677a-43ee-a441-cbc39e7f5b32)

# 获取服务器使用率
url地址  
`http://127.0.0.1:11188/api/getmachinerate`  

参数为需要查询的服务器的IP地址    
`{
    "machineip":"127.0.0.1"
}`  
![image](https://github.com/user-attachments/assets/cfc4fe8d-f63c-4329-ac86-ae7869eaa4e7)


应答成功数据

`{
    "status": 0,
    "message": "success",
    "machineip": "127.0.0.1",
    "cpuusage": 0,
    "totalmemory": 137307488256,
    "usedmemory": 12717813760,
    "gpuinfo": [
        {
            "name": "NVIDIA GeForce RTX 4060 Ti",
            "totalMemory": 16380,
            "usedMemory": 911
        }
    ]
}`

服务器不在线情况  
`{
    "status": -1,
    "message": "not one line",
    "machineip": "127.0.0.1"
}`

异常情况  
`{
    "status": -1,
    "message": "Request timed out"，
    "machineip": "127.0.0.1"
}`  

# 弹出视频框
示例如下  
`http://127.0.0.1:11188/video.html?urlPrefix=ue4&token=asdffadgfg`  
通过增加urlPrefix的参数以及token参数，可以弹出视频的播放窗口

# 获取前端带宽
访问url地址
`http://127.0.0.1:11188/api/getpeerstreamstatus`  
传入参数  
`{
    "address": "::ffff:127.0.0.1",
    "PORT": 50258
}`
分别为之前kill前端的IP地址和端口  
返回值如下  
`{
    "status": 0,
    "message": "success",
    "videoencoderqp": 8,
    "netrate": "11.53"
}`  
其中videoencoderqp表示网络带宽情况，展示方式  
小于27 为绿色 表示网络情况好  
小于36 为橙色 表示网络情况一般  
其他值 为红色 表示网络很差  
netrate为占用网络带宽 单位为mbps 11表示11m的带宽  

![image](https://github.com/user-attachments/assets/dccee305-3520-4c7d-b182-86ec838feffc)

# 获取分享链接
访问url地址  
`http://127.0.0.1:11188/api/getsharelink`  

传入参数  
`{
    "username":"admin",
    "address":"127.0.0.1:11188",
    "urlPrefix":"ue4",
    "period":20
}`  
username 为登录用户名  
address 通过window.location.host获取  
urlPrefix 每个UE实例的前缀  
period 分享的链接的有效期 单位为小时  

返回值如下  
![image](https://github.com/user-attachments/assets/6ca838f4-070e-4290-8ded-5665dcde7c03)

# 最短寻路  
提供了路径查询功能，可以提供路网的已知点坐标，以及点的连线。可以查询出最短路径。  
访问url地址  
`http://127.0.0.1:11188/api/pathfinder`  

输入参数  
`
{
  "cmd": "routingOnRoadNet",
  "action": "get",
  "roadNet": {
    "points": [
      {
        "id": "A",
        "location": "X=0.0,Y=0.0,Z=0.0"
      },
      {
        "id": "B",
        "location": "X=0.0,Y=10,Z=0.0"
      },
      {
        "id": "C",
        "location": "X=-5.0,Y=5.0,Z=0.0"
      },
      {
        "id": "D",
        "location": "X=5.0,Y=5.0,Z=0.0"
      }
    ],
    "lines": [
      {
        "linkIds": "A,C"
      },
      {
        "linkIds": "C,B"
      },
      {
        "linkIds": "A,D"
      },
      {
        "linkIds": "D,B"
      }
    ]
  },
  "routingPoints": [
    {
      "rp_id": "sssss",
      "rp_location": "X=-2.0,Y=3.0,Z=0.0"
    },
    {
      "rp_id": "sssss",
      "rp_location": "X=4.0,Y=7.0,Z=0.0"
    }
  ]
}
`  

routingPoints  表示需要寻路的点的数组，每两个点会进行自动寻路。  

输出参数  
`
{
  "status": 0,
  "message": "success",
  "ResultPoints": [
    "X=-2.50,Y=2.50,Z=0.00",
    "X=0.0,Y=0.0,Z=0.0",
    "X=5.0,Y=5.0,Z=0.0",
    "X=3.50,Y=6.50,Z=0.00"
  ]
}
`
调用截图  

![image](https://github.com/user-attachments/assets/e14c016e-a4d4-4391-8add-7b0b0c38acb3)


# 坐标系转换  
提供坐标系转换的能力，当人员定位等场景，需要将不同坐标系的坐标进行转换，这里只提供2维坐标系的坐标转换的能力。  
**这里注意 这个接口只针对不同直角坐标系的转换 ** 
  
访问url地址   
`http://127.0.0.1:11188/api/coordinatecovert`   

传入参数
`{
  "CoordinateA1": {
    "x": 1,
    "y": 1
  },
  "CoordinateA2": {
    "x": 3,
    "y": 1
  },
  "CoordinateB1": {
    "x": 2,
    "y": 2
  },
  "CoordinateB2": {
    "x": 4,
    "y": 2
  },
  "CoordinateA": [
    {
      "x": 2,
      "y": 1
    },
    {
      "x": 10,
      "y": 10
    }
  ]
}`  

需要提供坐标系相同点的坐标值，这里主要是CoordinateA1和CoordinateA2 以及CoordinateB1和CoordinateB2  
然后再提供A坐标系下的需要转换的坐标的值，即可进行坐标转换了。  

应答数据  
`{
    "status": 0,
    "message": "success",
    "CoordinateB": [
        {
            "x": 3,
            "y": 2
        },
        {
            "x": 11,
            "y": 11
        }
    ]
}
`  

请求截图  
![image](https://github.com/user-attachments/assets/a073deb8-594f-4f5c-a053-5e900118d0db)


应答数据  
![image](https://github.com/user-attachments/assets/89ea78c6-d092-4371-a5fe-e4ef3e2c3b64)









