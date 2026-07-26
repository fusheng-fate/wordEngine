## dockerfile

```
FROM claworc/chromium-browser:latest

RUN sed -i 's/deb.debian.org/mirrors.huaweicloud.com/g' /etc/apt/sources.list.d/debian.sources && \
    sed -i 's/security.debian.org/mirrors.huaweicloud.com/g' /etc/apt/sources.list.d/debian.sources

ENV DEBIAN_FRONTEND=noninteractive

# 安装编译工具（必需）及基础工具
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        build-essential \
        libc6-dev \
        libstdc++-12-dev \
        libatomic1 \
        curl \
        wget \
        unzip \
        git \
    && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    rm -rf /var/cache/apt/archives/*

# ---------- 离线安装 Node.js ----------
COPY node-v22.23.1-linux-x64.tar.xz /tmp/
RUN tar -xJf /tmp/node-v22.23.1-linux-x64.tar.xz -C /opt && \
    mv /opt/node-v22.23.1-linux-x64 /opt/node && \
    ln -s /opt/node/bin/node /usr/local/bin/node && \
    ln -s /opt/node/bin/npm /usr/local/bin/npm && \
    ln -s /opt/node/bin/npx /usr/local/bin/npx && \
    rm /tmp/node-v22.23.1-linux-x64.tar.xz

ENV PATH="/opt/node/bin:${PATH}"

# ---------- 离线安装 Bun（修正路径） ----------
COPY bun-linux-x64.zip /tmp/
RUN unzip /tmp/bun-linux-x64.zip -d /tmp/bun-extract && \
    mv /tmp/bun-extract/bun-linux-x64/bun /usr/local/bin/bun && \
    chmod +x /usr/local/bin/bun && \
    rm -rf /tmp/bun-linux-x64.zip /tmp/bun-extract

# ---------- 配置包管理器镜像源（华为云 npm） ----------
RUN npm config set registry https://mirrors.huaweicloud.com/repository/npm/
RUN echo "registry = \"https://mirrors.huaweicloud.com/repository/npm/\"" > /root/.bunfig.toml

# ---------- 安装 chrome-devtools-mcp（现在编译环境完备） ----------
RUN npm install -g chrome-devtools-mcp@latest && \
    npm cache clean --force && \
    rm -rf /root/.npm

WORKDIR /app
EXPOSE 3000
CMD ["/bin/bash"]

```
