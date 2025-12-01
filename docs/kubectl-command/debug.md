[TOC]



# 为什么要用 kube debug 



## debug 使用场景 

传统调试方式通常依赖：

- `kubectl exec`
- Pod 内的 bash / sh / curl / ping
- 容器内有调试工具

但现代生产镜像越来越趋向于：

- distroless
- scratch
- Go/Rust 二进制
- 无 bash / 无 sh
- IPv6 问题排查需要 netshoot
- OpenShift RHCOS 禁止 SSH 节点

**kubectl debug 解决了以上所有问题。**



## kubectl debug 能力 

| 能力                                                | 描述                                             |
| --------------------------------------------------- | ------------------------------------------------ |
| 🟩 **进入没有 bash/sh 的容器**                       | 给 Pod 注入 busybox/netshoot 进行调试            |
| 🟩 **调试 CrashLoopBackOff 容器**                    | 即使业务容器已退出，也能进入 Pod                 |
| 🟩 **调试节点（Node）**                              | 可查看 /etc/kubernetes、nvidia-smi、kubelet 日志 |
| 🟩 **注入带工具的“临时容器”（Ephemeral Container）** | 不修改主容器镜像                                 |
| 🟩 **与目标容器共享网络 / IPC namespace**            | 调试网络问题必备                                 |
| 🟩 **克隆一个 Pod 用于调试（copy-to）**              | 不影响生产 Pod，本地复现问题                     |



# demo

