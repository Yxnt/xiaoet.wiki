#### 依赖条件
* ffmpeg [地址](https://www.ffmpeg.org/)

#### 使用方法
```
ffmpeg -protocol_whitelist "file,http,https,tcp,tls,crypto" -i m3u8文件名 合并后的文件

ffmpeg -protocol_whitelist "file,http,https,tcp,tls,crypto" -i 123.m3u8 123.mp4
```

**如果上面的命令执行失败那么请执行下面的方法([@Toddwunz](https://github.com/Toddwunz))**
```
ffmpeg -i "filename.m3u8" -c copy -bsf:a aac_adtstoasc "filename.mp4"
```