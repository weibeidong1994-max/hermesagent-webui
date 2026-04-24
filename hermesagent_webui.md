我需要在一台已安装 Hermes Agent 的 Mac 上部署 WebUI 服务。请按以下步骤操作：

## 前置条件
- 这台 Mac 已安装 Hermes Agent（hermes 命令可用）
- 我已通过 AirDrop 传输了 hermes-webui-bundle.tar.gz 到桌面
## 步骤 1：解压 WebUI 包
```
cd ~/.hermes
tar xzf ~/Desktop/hermes-webui-bundle.tar.gz
```
这会将以下文件放入正确位置：

- hermes-agent/web/src/ — React 前端源码
- hermes-agent/web/package.json — 前端依赖声明
- hermes-agent/web/vite.config.ts — Vite 构建配置
- hermes-agent/hermes_cli/web_dist/ — 已构建的前端产物（可直接使用，无需 npm build）
- hermes-agent/hermes_cli/web_server.py — FastAPI 后端服务
- config.yaml — 配置模板（仅参考，不覆盖现有配置）
- .env — 环境变量模板（仅参考，不覆盖现有配置）
## 步骤 2：安装 Python 依赖
```
cd ~/.hermes/hermes-agent
source venv/bin/activate
pip install fastapi 'uvicorn[standard]' 2>&1 | tail -3
```
## 步骤 3：验证前端产物已就位
```
ls ~/.hermes/hermes-agent/hermes_cli/web_dist/index.html
```
如果输出文件路径，说明前端已就位，可直接启动。如果文件不存在，需要构建：

```
cd ~/.hermes/hermes-agent/web
npm install
npm run build
```
## 步骤 4：启动 WebUI
```
hermes web
```
默认监听 http://127.0.0.1:9119，可指定端口：

```
hermes web --port 8080
```
## 步骤 5：验证
1. 浏览器打开 http://127.0.0.1:9119
2. 应看到 Hermes Agent WebUI 界面
3. 可以查看配置、会话、定时任务等
## 注意事项
- config.yaml 和 .env 是模板文件，解压后 不要覆盖 新电脑上已有的配置
- 如果新电脑的 Hermes Agent 版本不同，web_server.py 可能需要适配
- WebUI 需要 Gateway 在运行中才能查看实时状态（ hermes gateway 启动）
- 如果端口 9119 被占用，用 --port 指定其他端口