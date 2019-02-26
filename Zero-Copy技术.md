## mmap
```c++
ssize_t read(int fd, void *buf, size_t count)
/*从fd所指的文件读取count个字节到buf,返回读取成功的字节数
发送两次I/O拷贝：
1. 将磁盘文件拷贝到文件系统缓冲区
2. 从文件系统缓冲区拷贝到用户缓存区

使用mmap系统调用将文件映射到进程的虚拟地址空间中
只会进行一次拷贝操作：将文件从磁盘拷贝到文件系统缓冲区
之后mmap会建立文件系统缓存区到进程地址空间的映射
*/
```

## sendfile

```c++
静态页面请求，如果用
read(fd, buf, len);  //读取文件 两次I/O操作
write(sockfd, buf, len);  //将文件写给客户
/*write首先将用户缓存区的数据写入内核的socket缓存区，之后内核将socket缓存区数据写入网卡驱动
将发生四次I/O操作，和四次用户态与内核态切换
使用：
sendfile(sockfd, fd, NULL, len)
将只发送三次拷贝：
1. 将磁盘内容拷贝到文件系统缓存区
2. 将文件系统缓存区数据拷贝到socket发送缓存区
3. 将socket发送缓存区数据写入网卡
所以sendfile减少了一次I/O拷贝和两次用户态内核态切换*/
```
> 参考：http://senlinzhan.github.io/2017/03/25/%E7%BD%91%E7%BB%9C%E7%BC%96%E7%A8%8B%E4%B8%AD%E7%9A%84zerocpoy%E6%8A%80%E6%9C%AF/