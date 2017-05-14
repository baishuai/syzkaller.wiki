
## 问题追踪

在执行测试的时候，经常会产生大量“lost connection to test machine ”的错误，通过查看错误日志，
发现大量此类错误是由于`panic: executor failed: failed to mkdir (errno 28)`产生，
errno 28 表示磁盘空间不足，在syzkaller邮件列表里也能搜到此类问题，确实是磁盘空间不足的问题。


对于一个不熟悉qemu的初学者（像我这样），可能都搞不清楚qemu中img和kernel的关系，认真查看qemu的文档真的很有帮助。


       When using these options, you can use a given Linux or Multiboot kernel without installing it in the disk image. It can
       be useful for easier testing of various kernels.

       -kernel bzImage
           Use bzImage as kernel image. The kernel can be either a Linux kernel or in multiboot format.


`-kernel` 选项允许用户指定特定的kernel，而不需要将kernel安装到磁盘文件中，`-hda` 将对应的文件作为磁盘镜像挂在到文件系统。

所以要修改增大磁盘空间，需要对`wheezy.img`进行修改， qemu 支持的镜像文件格式有很多，镜像文件格式基本都以稀疏格式存储，文件是动态增长的，其实际大小并不反应磁盘的大小。

## 使用`qemu-img`修改磁盘容量 

使用`qemu`提供的工具 `qemu-img`可以方便的完成镜像文件磁盘容量的修改。

修改前在qemu虚拟机中查看磁盘大小 ，然后关闭虚拟机 
 `df -h /`

保险起见，将原先的镜像文件复制一份   
`cp wheezy.img wheezy_large.img `

通过工具修改磁盘空间大小     
`qemu-img resize wheezy_large.img 4G`  


重新以新的镜像文件启动虚拟机，
运行 `resize2fs` 将磁盘后面的空白区域追加到分区中:  
`resize2fs /dev/root`

最后再次查看磁盘大小，发现已经修改成功

## 最后的思考

试图通过修改磁盘容量来避免 errno 28 这类问题的产生是不切实际的，
无论磁盘有多么大，在不断执行的过程中总会累积大量的文件，还是会出现磁盘空间不足的问题，

是否直接过滤掉此类出错信息？
即使出错虚拟机崩溃，syzkaller的重启大法也能很好地处理

## 参考

https://gist.github.com/larsks/3933980  

https://serverfault.com/questions/324281/how-do-you-increase-a-kvm-guests-disk-space