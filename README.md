# 旧厂区机房音频配线的流类型与渐变切换

tick 是合成样本时钟，rate 为每 tick 样本个数。delay 的数量以所在端口样本为单位。switchAt 要求同一逻辑 tick，不代表必须立即切换；audible 最后已播 tick 只读。 输入为依序提供的样本，不含媒体文件。允许的目标方法应查实际工件，运行报告注明聚合方法。

资料目录 inputs 包含 sound.patch、audio.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
