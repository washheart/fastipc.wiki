<pre>
    // 加载dll
    System.loadLibrary("FastIPC_JNI");
    。。。。。。。。。。。。

    // 创建服务端
    this.server = new FastIPCServer();
    this.serverName = FastIPCNative.genServerName();
    this.blockSize = 5;
    server.create(serverName, blockSize);
    server.setListener(new FastIPCReadListener(){
        @Override
	public void OnRead(int msgType, String packId, byte[] data) {
	   System.out.println("msgType = " + msgType 
                          + " packId = " + packId
                          +" data = " + new String(data, "utf-8"));
	}
    });
    new Thread() {
       @Override
       public void run() {
          server.startRead();
       }
    }.start();

    。。。。。。。。。。。。
    // 创建客户端
    client = new FastIPCClient();
    client.create(FastIPCNative.genServerName(this.serverName), this.blockSize);
    client.write(“客户端建好了。。。。”);// 发送数据
</pre>
Java建立的Server/Client可以和C++等进程建立的Server/Client进行交互通信