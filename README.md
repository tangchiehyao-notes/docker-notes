# docker-notes

## Repo 定位

這個 repository 用來整理 Docker 對 Firmware Engineer 真正有價值的觀念與使用場景。
重點不是把 Docker 指令抄一遍，而是建立 container 思維、開發環境管理、build/CI 使用方式與除錯切入點。

## Docker 對 Firmware Engineer 的價值

- 幫助建立一致的開發環境，降低「我這台可以、你那台不行」的問題。
- 適合封裝 build toolchain、測試依賴、OpenBMC 或 Embedded Linux 相關開發工具。
- 對跨專案切換、CI/CD、自動化驗證與快速復現問題都很有幫助。

## Docker 在開發環境與 CI 的應用

- 開發環境：固定 toolchain 版本、封裝依賴、快速 onboarding、隔離實驗工具。
- Build/CI：確保 pipeline 可重現、避免 host 汙染、讓 build 與 test 條件更穩定。
- Debug：可以快速重建環境、保留失敗上下文、縮小問題範圍。

## 學習順序

1. 先搞懂 container、image 與 container 生命週期。
2. 再理解 Dockerfile、volume、networking 與 compose。
3. 接著從實務角度看開發環境、build 與 CI 使用方式。
4. 最後整理 debugging 與 interview questions。

## 建議閱讀順序

1. [Container 概念](docs/01-container-concepts.md)
2. [Image 與 Container](docs/02-image-and-container.md)
3. [Dockerfile](docs/03-dockerfile.md)
4. [Volume 與 Bind Mount](docs/04-volume-and-bind-mount.md)
5. [Docker Networking](docs/05-docker-networking.md)
6. [Docker Compose](docs/06-docker-compose.md)
7. [Docker 在開發環境中的應用](docs/07-docker-for-development-environments.md)
8. [Docker 在 Build 與 CI 的應用](docs/08-docker-for-build-and-ci.md)
9. [Container 除錯](docs/09-debugging-containers.md)
10. [面試題整理](docs/10-interview-questions.md)

## 文件結構

- `docs/`：各章節骨架
- `templates/`：章節模板與面試題模板
- `progress/`：進度追蹤與複盤 checklist

## 進度追蹤 Checklist

完整版本請看 [progress/learning-checklist.md](progress/learning-checklist.md)。

- [ ] Container 概念
- [ ] Image 與 Container
- [ ] Dockerfile
- [ ] Volume 與 Bind Mount
- [ ] Docker Networking
- [ ] Docker Compose
- [ ] Docker 在開發環境中的應用
- [ ] Docker 在 Build 與 CI 的應用
- [ ] Container 除錯
- [ ] 面試題整理
- [ ] 完成第一輪閱讀
- [ ] 每章補上至少 1 個開發環境或 CI 實例
- [ ] 能說清楚 image、container、volume、network 的差異
- [ ] 每章整理至少 2 到 3 題面試題
- [ ] 完成一次整體複盤
