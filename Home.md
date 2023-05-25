### 打洞
1. 无法保证100%能打洞成功
2. 如果无法打洞，请尝试允许本程序通过防火墙，或者关闭防火墙尝试
3. 或许调整节点设置用的TTL配置值，能给你提供一定打洞帮助
### 内存
1. .NET7 内存较高，可以设置环境变量 DOTNET_GCName=clrgc.dll（在 Windows 上）或 DOTNET_GCName=libclrgc.so（在 Linux 上），这将禁用 .NET 7 GC 区域功能，后重启程序，有希望能得到改善

