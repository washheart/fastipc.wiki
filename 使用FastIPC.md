1、添加对FastIPC.dll和FastIPC.lib的引用<br/>
2、将common/fastipc目录下头文件添加到项目。<br/>
3、创建服务器<br/>
<pre>
    fastipc::Server server;     // IPC服务端
    serverName = fastipc::genServerName();//指定服务名称，这里是uuid
    DWORD blockSize=1024;// 指定缓存区的大小
    server.create(serverName, blockSize);// 创建服务端
    // 设置侦听器，以便对收到的数据进行处理
    // MyReadListener是fastipc::ReadListener的实现类
    server.setListener(new MyReadListener());
    server.startRead();// 开始接收数据，此方法会阻塞当前线程
</pre>
4、创建客户端<br/>
<pre>
    fastipc::Client client;	 // IPC客户端
    // 创建服务端，serverName和blockSize要与服务端保持一致
    client.create(serverName, blockSize);   
</pre>
5、客户端发数据给服务器<br/>
<pre>
    std::string s ="这是来自客户端的消息";
    client.write(LPSTR(s.c_str()), s.size());// 发送消息到服务端
6、服务器接收并处理消息<br/>
    // 定义数据处理类
    class MyReadListener :public fastipc::ReadListener{
        void onRead(fastipc::MemBlock* readed) override{            
             if (readed->dataLen > 0){
                   // 根据readed->data和readed->dataLen读取有效数据
                   // 根据readed->msgType判断是完整数据，还是部分数据
                   // 如果是部分数据，根据readed->packId将数据重组在一起
              }
              // delete readed;// readed在分发后会由服务器销毁，外部调用者无需清理操作 
        }
    }
</pre>
7、服务器发数据给客户端<br/>
<pre>
    服务器没有发送数据给客户端的方法，如果需要，按下列步骤处理：
    1) 在客户端建立新的服务端(S2)
    2) 在服务端建立与S2对应的客户端(C2)，注意serverName和blockSize要与S2一致
    3) 使用C2与S2通信
 </pre>   