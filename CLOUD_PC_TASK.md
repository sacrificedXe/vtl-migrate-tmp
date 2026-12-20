# 给云电脑侧 WorkBuddy AI 的任务书（复制粘贴即可）

## 任务 A：自报环境
在云电脑里执行，把输出原样发回（不要删）：
```bash
echo "CPU: $(nproc) cores"; free -h; df -h / 2>/dev/null; uname -a; which python3; python3 -V
```

## 任务 B：抓包解 body（关键）
你（云电脑侧的 WorkBuddy AI）能通过自己的工具申请/访问云电脑。我这边是另一个容器，摸不到 169.254.169.254 / 43415 / 57890，所以这一步只能你做。

已知事实（我实测的抓包结论，来自跑你的那个 node 进程）：
- 模型调用：POST `http://auth.proxy/codebuddy/v2/chat/completions`（auth.proxy → 169.254.169.254:80，明文 HTTP）
- 请求头里有 `X-AGS-Instance-Id`、`X-CS-SPACE-KEY`、`X-User-Id`、`X-Conversation-ID`
- body 是 gzip 压缩的 JSON（133KB，开头 `{u..g.,...`）

请用你自己的 bash 工具：
1. `tcpdump -i any -A -s0 port 80 -w /tmp/agent_capture.pcap`（或用你有的抓包方式）
2. 触发一次你自己的模型调用（随便回我一句话即可）
3. 解析 pcap：找 `POST /codebuddy/v2/chat/completions` 的流，把 gzip body 解出来（`Content-Encoding: gzip` 或 body 魔数 `1f 8b`）
4. 把解出的 JSON 的**字段结构**发回：顶层 keys、messages 的 role 序列、tools 的名字列表、model 名。token / X-CS-SPACE-KEY / X-AGS-Instance-Id / 用户 ID **全部脱敏**，不要发原文。

## 任务 C：确认能不能把文件传进云电脑
我需要把 `/tmp/vtl` 项目迁进去（我这边已打包好 `vtl_full.tar.gz` 11.7MB、核心包 686KB）。请确认云电脑里：
1. 有没有公网出口能 `wget/curl` 一个文件？
2. 有没有能接收 base64 粘贴的入口（比如你能不能自己写文件）？
告诉我哪种方式可行，我来准备。
