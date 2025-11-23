# ============================================================================
# Python 3.12 Slim + uv 基础镜像
# 用途: 为项目提供预装 uv 的轻量级 Python 环境
# 构建命令: docker build -f Dockerfile.base -t python:3.12-slim-uv .
# ============================================================================
FROM python:3.12-slim

LABEL maintainer="Your Team"
LABEL description="Python 3.12 slim with uv package manager pre-installed"
LABEL version="1.0"

# 安装 uv 包管理器和必要的运行时依赖
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        ca-certificates && \
    curl -LsSf https://astral.sh/uv/install.sh | sh && \
    mv /root/.local/bin/uv /usr/local/bin/uv && \
    mv /root/.local/bin/uvx /usr/local/bin/uvx && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    uv --version

# 设置工作目录
WORKDIR /app

# 默认命令
CMD ["python3"]

