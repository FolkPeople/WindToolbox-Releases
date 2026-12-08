# 随风工具箱 发行版

这里只放 Windows 发行版主程序和签名更新清单，源码不在本仓库。

## 下载

到[最新发行版](https://github.com/FolkPeople/WindToolbox-Releases/releases/latest)下载 `WindToolbox.exe`，放到任意可写目录运行即可。

已安装旧版的用户不用手动下载：主窗口右下角「检查工具箱更新」会检查、下载、校验并自动升级。

## 文件说明

- `WindToolbox.exe`：Windows 单文件主程序
- `latest.json`：签名更新清单，客户端据此判断版本、校验安装包

清单用客户端内置公钥校验签名，安装包再用 SHA-256 校验；任一不符就拒绝安装。新版启动失败会自动回滚旧版，同目录的配置、Mod、资源、日志保持不变。
