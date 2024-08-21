# 前言
UE实例偶发崩溃是一个很正常的事情，目前peerstream.js针对这种情况，并不会进行重新拿起UE实例。  
针对这种情况，决定放出一个事件通知web应用层进行重连处理。

# 事件ueDisConnected
监听ueDisConnected事件，就可以拿到这个异常事件。  
ps.addEventListener('ueDisConnected', e => {
    ps.ws.close()
});  

![image](https://github.com/user-attachments/assets/35fcbf5a-0dfb-45b8-b705-901d77c092dc)


如果需要重连，调用ps.ws.close() 在3秒之后 会自动进行重连，并拉起来UE实例。  

通过这种方案 可以满足UE实例异常之后 画面不中断的问题。不过还是建议解决程序稳定性的问题。  


