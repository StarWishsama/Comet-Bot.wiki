Comet 提供了多个自定义参数，通常使用 `-Dcomet.xxxxx=y` 作为 JVM 启动参数使用，或者添加相对应的环境变量。

环境变量名与参数名相似，仅需将 `.` 和 `-` 替换为 `_`，并将所有字母改为大写即可。

例如 `comet.no-terminal` => `COMET_NO_TERMINAL`

|  参数名   | 描述  | 类型 |
|  ----  | ----  | ---- |
| comet.workdir  | Comet 的工作目录, 可以简单认为是 Comet 文件存放目录 | 字符串 |
| comet.no-terminal  | 声明当前环境不支持标准输入, 例如 Docker | 布尔值 |
| comet.proxy | 代理设置, 仅支持 HTTP 代理 | 字符串 |
| comet.sqlite-dir | Comet SQLite 数据位置, 默认为工作目录下 | 字符串 |
