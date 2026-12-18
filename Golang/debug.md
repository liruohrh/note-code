# dlv

- 有3种方式
    - `dlv debug xxxpackage`：直接debug源码
        - 默认当前目录的main
    - `dlv exec xxx`：直接debug可执行文件
    - `dlv attach pid`：直接debug已启动程序
        - linux 上需要 root 权限
- 如：
    - `dlv attach xxxpid --headless --listen=localhost:2345 --api-version=2`
    - `dlv attach (get-process "processname without .exe").Id --continue --accept-multiclient --headless --listen=localhost:2345 --api-version=2`
- 参数
    - `--continue`：连接后不会让程序停止在main，而是继续运行
        - `--accept-multiclient` `--continue`必须要这个
    - `--headless --listen=localhost:2345`：开启api模式，允许远程监听
        - 直接执行不会在后台运行
    - 给main传递参数：`-- -config config.yaml -port 8080`

## connect

- `dlv connect localhost:2345`
    - 进入交互debug模式，exit会停止connect
        - exit后会询问关闭dlv，若是关闭问关闭进程（即运行的程序进程）
        - Goland会在关闭dlv时强制杀死进程
        - 因此如果想关闭dlv，就手动connect再exit
    - 一键关闭  `printf 'clearall\nquit\ny\nn\n' | dlv connect 10.0.0.1:12345`

&nbsp;

&nbsp;

# ide

```json
// .vscode/launch.json
[
  {
    // 远端先起：dlv attach <pid> --headless --listen=127.0.0.1:2345 --api-version=2 --accept-multiclient --continue
    // 本机再开隧道：ssh -N -L 2345:127.0.0.1:2345 devp@10.0.0.1
    // 二进制要用 go run ./cmd/build -debug 在本机编（不带 -trimpath，源码路径一致，不用 substitutePath）
    name: "Attach winprod (远程 dlv)",
    type: "go",
    request: "attach",
    mode: "remote",
    host: "10.0.0.1",
    port: 12345,
  },
]

// .zed/debug.json
// 注意：这个文件一旦存在，Zed 就不再回退读取 .vscode/launch.json。
[
  {
    // 远端先起：dlv attach <pid> --headless --listen=127.0.0.1:2345 --api-version=2 --accept-multiclient --continue
    // 本机再开隧道：ssh -N -L 2345:127.0.0.1:2345 devp@10.0.0.1
    "label": "Attach winprod (远程 dlv)",
    "adapter": "Delve",
    "request": "attach",
    "mode": "remote",
    "tcp_connection": { "host": "10.0.0.1", "port": 12345 }
  }
]

```
