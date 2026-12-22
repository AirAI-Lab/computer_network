# 项目2｜Docker部署ZLMediaKit

## 三层位置

```text
Windows宿主机
  └── Ubuntu WSL2
        └── Docker Engine
              └── ZLMediaKit容器
```

课程Python脚本在Ubuntu WSL2运行；ZLMediaKit容器只提供流媒体服务。

## 准备配置

```bash
cd '/mnt/d/net-course/release/student/computer_network/02_项目2_Ubuntu_WSL2与Docker部署ZLMediaKit/起点代码'
cp .env.example .env
```

`ZLM_IMAGE`固定为 `ghcr.io/airai-lab/zlmediakit:2026.06.14-5f11d3b`，`ZLM_CONTAINER`固定为`zlm_g01`。教师提供离线包时，先用`docker load`导入，再执行后续命令。

## 启动与复核

```bash
docker compose config --quiet
docker compose up -d
docker ps --filter name=zlm_g01
docker port zlm_g01
python3 deploy_check.py --ports 1935,8080
```

## 结果边界

`deploy_check.py`通过只证明部署入口可用，不证明已有媒体流在线。必须在推流后用VLC或浏览器复核画面并保存截图。
