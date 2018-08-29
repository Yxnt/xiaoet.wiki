#### 依赖条件
* ffmpeg [地址](https://www.ffmpeg.org/)

#### 使用方法
```
ffmpeg -protocol_whitelist "file,http,https,tcp,tls,crypto" -i m3u8文件名 合并后的文件

ffmpeg -protocol_whitelist "file,http,https,tcp,tls,crypto" -i 123.m3u8 123.mp4
```