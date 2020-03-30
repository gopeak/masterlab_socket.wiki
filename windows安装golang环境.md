

1. 下载对应操作系统的版本并安装，如 windows-64位版本。 
    https://studygolang.com/dl/golang/go1.14.1.windows-amd64.msi
 
2. 打开此MSI文件 根据提示进行安装。默认情况下，该安装程序会将Go放置在 c:\Go 目录中。
   此安装程序自动配置了GOPATH GOROOT、GOBIN环境变量。
   ```text
   GOROOT 变量是golang安装后的根目录, c:\Go  
   GOBIN 变量是golang安装后根目录下的bin目录, GOROOT\bin
   GOPATH 变量是golang的工作目录，程序一般会放在这,%USERPROFILE%\go  
   ```
 

3. 检查安装是否成功，打开命令行程序，输入
    ```text
    go version
    ```
   出现 `go version go1.41 windows/amd64` 则安装成功
   
     
4. 执行下面命令下载 masterlab_socket 源码并编译运行,
    ```
    # 进入golang的工作目录
    mkdir %USERPROFILE%\go
    mkdir %USERPROFILE%\go\src
    cd %USERPROFILE%\go\src

    # 下载代码
    git clone git@github.com:gopeak/masterlab_socket.git 
    # 如果网速很慢，可直接下载 https://github.com/gopeak/masterlab_socket/archive/master.zip 
    
    # 执行编译
    cd masterlab_socket
    go build
   
    ```
 5. 相关命令
    ```
    启动命令： masterlab_scoket start
    后台运行： masterlab_scoket start -d
    停止后台进程：masterlab_scoket stop
    指定配置文件：masterlab_scoket start start -c /xxx/config.toml
    ```
 6. good luck ~~


