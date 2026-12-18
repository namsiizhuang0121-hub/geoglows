# blog 60（一條龍自動產出・草稿）：VM vs Container GPU Instance

> 文中標【需實操】的地方（每個語言 3 處）還沒實測，第 2 節引用的截圖也還沒有，所以還不能發布。
> 檔名照 repo 規則：posts/blog/{en,zh-TW,ja}/59.vm-vs-container-gpu-instance.mdx

# 英文版：posts/blog/en/60.vm-vs-container-gpu-instance.mdx

```mdx
---
id: "vm_vs_container_gpu_instance_en"
title: "best GPU cloud for self hosted LLM APIs"
date: "2026-12-12 10:00"
description: "Need Docker Compose, a custom NVIDIA driver, or sudo on a cloud GPU? Compare VM and Container GPU instances on Glows.ai and pick the right type before you create one."
tags: ["GPU Cloud", "Docker", "VM", "Container", "Tutorial"]
meta_title: "best GPU cloud for self hosted LLM APIs | VM vs Container"
meta_description: "best GPU cloud for self hosted LLM APIs — Compare Glows.ai VMs and Containers, then test a DeepSeek API call over a private Docker Compose network."
---

# best GPU cloud for self hosted LLM APIs

What’s the best GPU cloud for self hosted LLM APIs if your application already runs in Docker Compose?

Choose a [Glows.ai GPU VM](https://docs.glows.ai/docs/faqs) to run Ollama and Open WebUI together. Open WebUI can call the DeepSeek model over a private Docker network while Ollama’s API stays off the public internet. For a standalone Ollama server, start with a preconfigured Container image.

## VM vs Container GPU Instance: Which Should I Pick If I Need Docker?

If you need Docker on a cloud GPU, pick a VM. In the VM vs Container GPU instance decision on Glows.ai, a VM instance lets you run Docker and Docker Compose, use systemctl, and install a custom NVIDIA driver. A Container instance starts from a preinstalled environment and needs almost no setup. Glows.ai offers GPUs such as the RTX 4090 (24 GB), L40S (48 GB), A100 SXM4 (80 GB) and H100 (80 GB), and you choose the instance type when you create an instance.

This guide is for engineers who need docker compose on a GPU server, a custom NVIDIA driver, or sudo, and who have hit permission limits in a Container instance. It walks through a Docker Compose stack on an RTX 4090 VM, the three pitfalls that come up most, and the cases where a Container is still the better VM vs Container GPU instance choice. Glows.ai bills instances per second with no minimum rental time, so a quick VM test costs only the minutes you use.

## 1. VM vs Container GPU instance at a glance

On Glows.ai, the instance type follows the image you pick on the Create New page: choosing an image of the "For VM" or "Windows" type creates a VM instance. Here is how the two types compare for Docker work:

| Item | Container instance | VM instance |
|---|---|---|
| Docker / Docker Compose inside the instance | Not available | Available |
| NVIDIA driver | Preset, cannot be changed | Custom driver supported |
| Start services at boot | Add commands to `/usr/bin/glows_init.sh` | systemd / systemctl |
| Default login | `root` | `glows` (use `sudo` for root) |
| Windows option | — | Windows Server 2022 / 2025 (RDP) |
| Setup | Preinstalled environments, simple setup | Higher permissions, more control |

Use one test: if your setup notes include `docker compose up`, a specific driver version, or `systemctl`, pick a VM. If your whole stack already exists as an Official image such as LLaMA-Factory, vLLM, ComfyUI or Ollama, start from that image and skip Docker.

## 2. Create a GPU VM with Docker ready

The shortest path to run Docker on a cloud GPU is the Ubuntu 24.04 Docker NV580 image, which ships with Docker and the NVIDIA Container Toolkit.

1. On the Create New page, choose a GPU. One RTX 4090 unit gives 24 GB GPU memory, 10 vCPU, 50 GB RAM and a 100 GB disk; setting Unit Qty to 2 doubles the base spec.
2. In the image list, pick the "For VM" image Ubuntu 24.04 Docker NV580. The other VM images are Ubuntu 24.04 Server, Rocky Linux 9.5 and Windows Server 2022 / 2025.
3. To keep models and data after the instance is released, mount a Datadrive in the same step. It is attached at creation time, comes with a Storage Space subscription, and appears at `/datadrive` inside the instance.
4. When the instance is Running, open the Access tab to get the SSH address and the password for the `glows` user.

![Selecting the Ubuntu 24.04 Docker NV580 VM image on the Create New page](./img/60-01-create-new-vm-image.webp)

【需實操：截 Create New 頁選 Ubuntu 24.04 Docker NV580 映像的畫面（遮 Credit 餘額、帳號）；同時記下 RTX 4090、L40S、A100、H100 各自選不選得到 For VM 映像】

## 3. Docker Compose GPU server example: Ollama + Open WebUI with DeepSeek-R1 32B

Example: you want Ollama and Open WebUI as two services in one compose file, serving DeepSeek-R1 32B. Ollama's model library lists the Q4_K_M build at about 20 GB (reference value), so it fits in the 24 GB of one RTX 4090.

After logging in over SSH as `glows`, run this one-line GPU test inside Docker:

```bash
ssh -p <port> glows@<host>
sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi
```

Then save the following as `compose.yaml`. Models go to `/datadrive` so they stay after you release the instance, while the container environment stays on the local disk.

**For a private test over SSH**, use `"127.0.0.1:8080:8080"` in place of `"8080:8080"` in the example below. This binds Open WebUI to the VM’s loopback interface. Before starting the stack, verify that `/datadrive` is mounted so the model files survive release.

```yaml
services:
  ollama:
    image: ollama/ollama
    volumes:
      - /datadrive/ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "8080:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama
```

Start the stack and pull the model:

```bash
sudo docker compose up -d
sudo docker compose exec ollama ollama pull deepseek-r1:32b
```

### How do I check that my app can call the self-hosted LLM API?

From an application container on the same Compose network, send a `POST` request to `http://ollama:11434/api/chat` with the following JSON body.

```json
{
  "model": "deepseek-r1:32b",
  "messages": [{"role": "user", "content": "What is 7 times 8?"}],
  "stream": false
}
```

Look for an HTTP 200 response and an answer in `message.content`. Then test your usual prompt length and concurrency. Both affect GPU memory use.

Open WebUI listens on port 8080. For a private test, forward it over SSH (Glows.ai SSH nodes allow port forwarding), then open http://localhost:8080 in your browser:

```bash
ssh -L 8080:localhost:8080 -p <port> glows@<host>
```

The compose file keeps Ollama's port 11434 inside the Docker network on purpose, because the Ollama API has no built-in authentication. When you are ready to share the UI, bind a fixed public IP (Bind Public IP Address → Bind when you create the instance), map Instance Service Port 8080 to a Public IP Port with New Port Binding, and limit who can connect with the IP ACL on that Bind IP.

To serve DeepSeek-R1 70B instead, note that Ollama lists the Q4_K_M build at about 43 GB (reference value). Go back to Create New and pick a 48 GB L40S or RTX 6000 Ada, or an 80 GB A100 SXM4, then reuse the same compose.yaml with the model tag changed to `deepseek-r1:70b`.

【需實操：在 RTX 4090 + Ubuntu 24.04 Docker NV580 跑完本節所有指令：確認 docker compose 指令可用、glows 帳號要不要加 sudo 才能用 docker、記下 deepseek-r1:32b 下載時間；截 Monitor 分頁 GPU 記憶體圖，存成 60-02-monitor-gpu-memory.webp】

## 4. Custom NVIDIA driver, sudo and systemd on a GPU VM

On a VM you log in as `glows`, not root. Prefix single commands with `sudo`; for a root shell, run `sudo su` and enter the `glows` SSH password shown in the Access tab. This is how you install packages, edit system files, and manage services with systemctl.

```bash
sudo su
sudo systemctl enable --now my-app.service
```

Need a specific NVIDIA driver version for a framework or kernel module? A VM lets you install your own GPU driver, while a Container instance keeps the preset one. Once the driver and your Docker images are set up, save the instance as a Snapshot: it keeps everything as of the moment it is created, and a new VM started from it (Snapshot tab in the image list, or `from_snap_id` in the SDK API) begins from the same environment. Snapshot types must match the machine, so a VM Snapshot starts on VM machines.

【需實操：在 VM 上換裝一次自訂 NVIDIA 驅動，記下從哪個映像起步、要不要重開機、整個過程花多久】

If you stay on a Container instance, the counterpart to systemd is `/usr/bin/glows_init.sh`: add your start command there and it runs at boot.

## 5. Common pitfalls and fixes

### Pitfall 1: docker compose does not work in a Container instance

Symptom: `docker compose up` fails inside a Container instance, because Docker does not run there. Fix: move to a VM. A Container environment cannot be copied into a VM directly, so rebuild it with Docker: on a new Ubuntu 24.04 Docker NV580 VM, pull a Base Image close to your old setup (for example the same CUDA and PyTorch versions) and reinstall your packages in a Dockerfile. Move code and data with rsync:

```bash
rsync -avz -e "ssh -p <port>" ./project/ glows@<host>:~/project/
```

Or keep code and data on a Datadrive and mount that same Datadrive when you create the VM, with both instances in the same region. When the VM works, click Release on the old Container instance; an instance is billed for as long as it exists, idle time included.

### Pitfall 2: a "VM-based machine…" message appears when you pick an image

Symptom: after you pick an image, Create New shows a "VM-based machine…" message. Some machines run only VMs, so a Container image cannot start there. Fix: pick a "For VM" image such as Ubuntu 24.04 Docker NV580 on that machine, or choose a different machine if you specifically want a Container.

### Pitfall 3: the Datadrive is not on the new VM

Symptom: you created the VM and `/datadrive` is not there. A Datadrive is mounted only at creation and only within its region: a Datadrive in TW-04 (RTX 4090, L40S, A100 SXM4) cannot be used by an H100 in JP-01. Fix: release the VM and create it again in the Datadrive's region, with the Datadrive selected on Create New. If you saved a Snapshot first, the new VM starts with the same environment.

## 6. When a VM is not the right choice

- Your stack already exists as an Official image. The LLaMA-Factory image, for example, opens LLaMA Board on HTTP port 7860 when you click Open in the Access tab, so a LoRA run needs no Docker at all. vLLM, ComfyUI, Ollama and Open WebUI also have Official images.
- You don't need Windows. Windows Server is available as a VM image over RDP, but remote desktop can feel laggy; for Docker and CUDA work, Ubuntu is the usual recommendation.
- You only want a quick Python or notebook session. Many Official images include JupyterLab, which is enough for short experiments.

One cost note for VMs you keep around: from 2027-01-01, Snapshots and images are billed separately based on their size, so delete Snapshots you no longer use. Current rates are on the pricing page: https://glows.ai/gpu-pricing

## FAQ

### Can I run Docker or Docker Compose in a Container GPU instance on Glows.ai?

Docker runs on VM instances. Pick a "For VM" image such as Ubuntu 24.04 Docker NV580 on the Create New page, and Docker plus the NVIDIA Container Toolkit are ready when the VM starts.

### How do I get sudo on a GPU VM?

Log in as `glows` and prefix commands with `sudo`, or run `sudo su` with the `glows` SSH password from the Access tab.

### Can I install a custom NVIDIA driver on a cloud GPU?

Yes, on a VM; Container instances keep the preset driver. Save the VM as a Snapshot after the install so later VMs start with the same driver.

### How do I move from a Container instance to a VM?

Rebuild the environment with Docker from a similar Base Image, move code and data with rsync or a same-region Datadrive, then click Release on the old instance.

### Which GPU should I pick for a Docker Compose LLM stack?

DeepSeek-R1 32B Q4 (about 20 GB, Ollama reference value) fits one RTX 4090 with 24 GB. DeepSeek-R1 70B Q4 (about 43 GB) needs a 48 GB L40S or RTX 6000 Ada, or an 80 GB A100 SXM4.

## Next step

Open Create New, pick one RTX 4090 with the Ubuntu 24.04 Docker NV580 image, and run `sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi`. When your GPU shows up in the output, deploy the compose.yaml above, and click Release when you finish so billing stops.
```

---

# 中文版：posts/blog/zh-TW/60.vm-vs-container-gpu-instance.mdx

```mdx
---
id: "vm_vs_container_gpu_instance_zh_tw"
title: "VM vs Container GPU 實例：要用 Docker 該選哪一種？"
date: "2026-12-12 10:00"
description: "要在雲端 GPU 上跑 Docker Compose、自訂 NVIDIA 驅動或用 sudo？比較 Glows.ai 的 VM 與 Container GPU 實例，建立前就選對類型。"
tags: ["GPU 雲端", "Docker", "VM", "Container", "教學"]
meta_title: "VM vs Container GPU 實例：要跑 Docker 選哪個 | Glows.ai"
meta_description: "vm vs container gpu instance — 在 Glows.ai 上，要跑 Docker、Docker Compose、sudo 或自訂 NVIDIA 驅動就選 VM；要用預裝好的 AI 環境就選 Container。附 RTX 4090、L40S、A100 範例。"
---

# VM vs Container GPU 實例：要用 Docker 該選哪一種？

要在雲端 GPU 上用 Docker，就選 VM。在 Glows.ai 的 VM vs Container GPU 實例選擇中，VM 實例可以跑 Docker 和 Docker Compose、用 systemctl、安裝自訂 NVIDIA 驅動；Container 實例則從預裝好的環境開始，幾乎不用設定。Glows.ai 提供 RTX 4090（24 GB）、L40S（48 GB）、A100 SXM4（80 GB）、H100（80 GB）等機型，實例類型在建立實例時就決定。

這篇寫給需要在 GPU 伺服器上跑 docker compose、自訂 NVIDIA 驅動或用 sudo，或在 Container 實例碰到權限限制的工程師。內容包含在 RTX 4090 VM 上跑 Docker Compose 的完整流程、最常遇到的三個坑，以及什麼情況下 Container 仍是更合適的 VM vs Container GPU 實例選擇。Glows.ai 實例按秒計費、沒有最低租用時間，開一台 VM 測幾分鐘，就只付那幾分鐘。

## 1. VM vs Container GPU 實例一覽

在 Glows.ai 上，實例類型取決於你在 Create New 頁面選的映像：選「For VM」或「Windows」類型的映像，建立的就是 VM 實例。兩種類型在 Docker 相關需求上的差別如下：

| 項目 | Container 實例 | VM 實例 |
|---|---|---|
| 在實例裡跑 Docker／Docker Compose | 不支援 | 支援 |
| NVIDIA 驅動 | 預設驅動，不能更換 | 可安裝自訂驅動 |
| 開機自動啟動服務 | 把指令加進 `/usr/bin/glows_init.sh` | systemd／systemctl |
| 預設登入帳號 | `root` | `glows`（需要 root 時用 `sudo`） |
| Windows 選項 | — | Windows Server 2022／2025（RDP） |
| 設定 | 預裝環境多、設定簡單 | 權限較高、可控範圍較大 |

用一個問題判斷：你的安裝步驟裡有 `docker compose up`、指定驅動版本或 `systemctl`，就選 VM。如果整套環境已經有對應的 Official 映像，例如 LLaMA-Factory、vLLM、ComfyUI、Ollama，就直接從那個映像開始，不需要 Docker。

## 2. 建立一台可以直接用 Docker 的 GPU VM

在雲端 GPU 上跑 Docker，最省事的起點是 Ubuntu 24.04 Docker NV580 映像，裡面已經內建 Docker 和 NVIDIA Container Toolkit。

1. 在 Create New 頁面選 GPU。一個 RTX 4090 單位有 24 GB GPU 記憶體、10 vCPU、50 GB RAM、100 GB 硬碟；把 Unit Qty 設為 2，基本規格就加倍。
2. 在映像清單選「For VM」映像 Ubuntu 24.04 Docker NV580。其他 VM 映像還有 Ubuntu 24.04 Server、Rocky Linux 9.5、Windows Server 2022／2025。
3. 想在釋放實例後保留模型和資料，就在同一步掛載 Datadrive。Datadrive 在建立實例時掛載，需要先訂閱 Storage Space，實例裡的路徑是 `/datadrive`。
4. 實例變成 Running 後，打開 Access 分頁，取得 SSH 連線位址和 `glows` 帳號的密碼。

![在 Create New 頁面選擇 Ubuntu 24.04 Docker NV580 VM 映像](./img/60-01-create-new-vm-image.webp)

【需實操：截 Create New 頁選 Ubuntu 24.04 Docker NV580 映像的畫面（遮 Credit 餘額、帳號）；同時記下 RTX 4090、L40S、A100、H100 各自選不選得到 For VM 映像】

## 3. Docker Compose GPU 伺服器範例：Ollama + Open WebUI 跑 DeepSeek-R1 32B

情境：你想用一個 compose 檔定義 Ollama 和 Open WebUI 兩個服務，跑 DeepSeek-R1 32B。Ollama 模型庫列出的 Q4_K_M 版本約 20 GB（參考值），一張 RTX 4090 的 24 GB 放得下。

用 `glows` 帳號 SSH 登入後，先用一行指令測試 Docker 裡看不看得到 GPU：

```bash
ssh -p <port> glows@<host>
sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi
```

接著把下面內容存成 `compose.yaml`。模型放在 `/datadrive`，釋放實例後還在；容器環境則放在本機硬碟。

```yaml
services:
  ollama:
    image: ollama/ollama
    volumes:
      - /datadrive/ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "8080:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama
```

啟動服務並下載模型：

```bash
sudo docker compose up -d
sudo docker compose exec ollama ollama pull deepseek-r1:32b
```

Open WebUI 使用 8080 port。只有自己測試的話，用 SSH 轉發這個 port（Glows.ai 的 SSH 連線節點允許 port 轉發），再在瀏覽器打開 http://localhost:8080：

```bash
ssh -L 8080:localhost:8080 -p <port> glows@<host>
```

這個 compose 檔刻意把 Ollama 的 11434 port 留在 Docker 內部網路，因為 Ollama API 本身沒有身分驗證。要把介面分享給別人時，在建立實例時用 Bind Public IP Address → Bind 綁定固定公網 IP，再用 New Port Binding 把 Instance Service Port 8080 對到 Public IP Port，並用 Bind IP 的 IP ACL 限制可以連線的來源。

如果要改跑 DeepSeek-R1 70B，Ollama 列出的 Q4_K_M 版本約 43 GB（參考值）。回到 Create New 改選 48 GB 的 L40S 或 RTX 6000 Ada，或 80 GB 的 A100 SXM4，沿用同一份 compose.yaml，只把模型標籤改成 `deepseek-r1:70b`。

【需實操：在 RTX 4090 + Ubuntu 24.04 Docker NV580 跑完本節所有指令：確認 docker compose 指令可用、glows 帳號要不要加 sudo 才能用 docker、記下 deepseek-r1:32b 下載時間；截 Monitor 分頁 GPU 記憶體圖，存成 60-02-monitor-gpu-memory.webp】

## 4. 在 GPU VM 上用自訂 NVIDIA 驅動、sudo 和 systemd

VM 的登入帳號是 `glows`，不是 root。單一指令前面加 `sudo`；需要 root shell 時執行 `sudo su`，密碼是 Access 分頁裡 `glows` 的 SSH 密碼。安裝套件、修改系統檔案、用 systemctl 管理服務，都用這個方式。

```bash
sudo su
sudo systemctl enable --now my-app.service
```

框架或核心模組需要特定版本的 NVIDIA 驅動？VM 可以自己安裝 GPU 驅動，Container 實例則維持預設驅動。驅動和 Docker 映像都裝好後，把實例存成 Snapshot：Snapshot 保存建立當下的所有內容，之後用它開新的 VM（在映像清單的 Snapshot 分類，或在 SDK API 帶 `from_snap_id`），就會從同一個環境開始。Snapshot 類型要和機器一致，所以 VM 的 Snapshot 要開在 VM 機器上。

【需實操：在 VM 上換裝一次自訂 NVIDIA 驅動，記下從哪個映像起步、要不要重開機、整個過程花多久】

如果繼續用 Container 實例，對應 systemd 的做法是 `/usr/bin/glows_init.sh`：把啟動指令加進去，開機時就會自動執行。

## 5. 常見的坑與解法

### 坑 1：在 Container 實例裡跑不了 docker compose

狀況：在 Container 實例裡執行 `docker compose up` 會失敗，因為 Container 實例裡不能跑 Docker。解法：改用 VM。Container 的環境不能直接搬到 VM，要用 Docker 重建：在新的 Ubuntu 24.04 Docker NV580 VM 上，拉一個和原本環境相近的 Base Image（例如相同的 CUDA、PyTorch 版本），再用 Dockerfile 裝回套件。程式和資料用 rsync 搬：

```bash
rsync -avz -e "ssh -p <port>" ./project/ glows@<host>:~/project/
```

或者把程式和資料放在 Datadrive，建立 VM 時掛同一個 Datadrive，兩台實例要在同一區域。VM 確定能用後，在舊的 Container 實例按 Release；實例只要存在就會計費，閒置也算。

### 坑 2：選映像時出現「VM-based machine…」提示

狀況：選完映像後，Create New 頁面出現「VM-based machine…」提示。部分機器只能開 VM，所以 Container 映像在那台機器上開不起來。解法：在那台機器改選「For VM」映像，例如 Ubuntu 24.04 Docker NV580；如果一定要用 Container，就換一台機器。

### 坑 3：新的 VM 上沒有 Datadrive

狀況：VM 建好後，找不到 `/datadrive`。Datadrive 只能在建立實例時掛載，而且只限同一區域：TW-04（RTX 4090、L40S、A100 SXM4）的 Datadrive，JP-01 的 H100 用不到。解法：釋放這台 VM，在 Datadrive 所在的區域重新建立，並在 Create New 選好 Datadrive。如果事先存了 Snapshot，新 VM 會從同一個環境開始。

## 6. 什麼情況不適合用 VM

- 你的整套環境已經有 Official 映像。例如 LLaMA-Factory 映像，在 Access 分頁的 HTTP Port 7860 按 Open 就是 LLaMA Board，跑 LoRA 完全不需要 Docker。vLLM、ComfyUI、Ollama、Open WebUI 也都有 Official 映像。
- 你不需要 Windows。Windows Server 有 VM 映像、用 RDP 連線，但遠端桌面可能卡頓；做 Docker 和 CUDA 開發，一般建議用 Ubuntu。
- 你只想快速跑一段 Python 或 notebook。很多 Official 映像內建 JupyterLab，短時間的實驗這樣就夠了。

長期保留 VM 環境時，有一點費用要注意：從 2027-01-01 起，Snapshot 和映像會依容量另外計費，不用的 Snapshot 記得刪掉。最新價格請看定價頁：https://glows.ai/gpu-pricing

## 常見問題

### 在 Glows.ai 的 Container GPU 實例裡可以跑 Docker 或 Docker Compose 嗎？

Docker 要在 VM 實例上跑。在 Create New 頁面選「For VM」映像，例如 Ubuntu 24.04 Docker NV580，VM 開好時 Docker 和 NVIDIA Container Toolkit 就已經能用。

### 在 GPU VM 上怎麼用 sudo？

用 `glows` 帳號登入，指令前面加 `sudo`；或執行 `sudo su`，輸入 Access 分頁裡 `glows` 的 SSH 密碼。

### 可以在雲端 GPU 上安裝自訂 NVIDIA 驅動嗎？

可以，在 VM 上安裝；Container 實例維持預設驅動。裝好後把 VM 存成 Snapshot，之後開的 VM 就會帶著同一版驅動。

### 怎麼從 Container 實例搬到 VM？

用相近的 Base Image 以 Docker 重建環境，程式和資料用 rsync 或同區域的 Datadrive 搬過去，最後在舊實例按 Release。

### 跑 Docker Compose 的 LLM 服務，要選哪張 GPU？

DeepSeek-R1 32B Q4（約 20 GB，Ollama 參考值）一張 24 GB 的 RTX 4090 放得下。DeepSeek-R1 70B Q4（約 43 GB）要選 48 GB 的 L40S 或 RTX 6000 Ada，或 80 GB 的 A100 SXM4。

## 下一步

打開 Create New，選一張 RTX 4090 搭配 Ubuntu 24.04 Docker NV580 映像，執行 `sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi`。輸出裡看到你的 GPU，就可以部署上面的 compose.yaml；用完記得按 Release 停止計費。
```

---

# 日文版：posts/blog/ja/60.vm-vs-container-gpu-instance.mdx

```mdx
---
id: "vm_vs_container_gpu_instance_ja"
title: "VM vs Container GPUインスタンス：Dockerを使うならどちらを選ぶ？"
date: "2026-12-12 10:00"
description: "クラウドGPUでDocker Compose、カスタムNVIDIAドライバー、sudoを使いたい方へ。Glows.aiのVMとContainer GPUインスタンスを比較し、作成前に正しいタイプを選びましょう。"
tags: ["GPUクラウド", "Docker", "VM", "Container", "チュートリアル"]
meta_title: "VM vs Container GPUインスタンス：Dockerならどちらか | Glows.ai"
meta_description: "vm vs container gpu instance — Glows.aiでは、Docker、Docker Compose、sudo、カスタムNVIDIAドライバーを使うならVM、プリインストール済みのAI環境を使うならContainerを選びます。RTX 4090、L40S、A100の例付き。"
---

# VM vs Container GPUインスタンス：Dockerを使うならどちらを選ぶ？

クラウドGPUでDockerを使うなら、VMを選びましょう。Glows.aiのVM vs Container GPUインスタンスの選択では、VMインスタンスならDockerとDocker Composeの実行、systemctlの利用、カスタムNVIDIAドライバーのインストールができます。Containerインスタンスはプリインストール済みの環境から始まり、ほとんど設定が要りません。Glows.aiはRTX 4090（24 GB）、L40S（48 GB）、A100 SXM4（80 GB）、H100（80 GB）などを提供しており、インスタンスのタイプは作成時に決まります。

この記事は、GPUサーバーでdocker composeを動かしたい、カスタムNVIDIAドライバーやsudoが必要、あるいはContainerインスタンスで権限の制限に当たったエンジニア向けです。RTX 4090のVMでDocker Composeを動かす手順、よくある3つの落とし穴、そしてContainerのほうが適したVM vs Container GPUインスタンスの選択になるケースを紹介します。Glows.aiのインスタンスは秒単位課金で最低利用時間がないため、VMを数分試すだけなら、その数分の料金だけで済みます。

## 1. VM vs Container GPUインスタンスの比較

Glows.aiでは、インスタンスのタイプはCreate Newページで選ぶイメージで決まります。「For VM」または「Windows」タイプのイメージを選ぶと、VMインスタンスが作成されます。Docker関連の要件で見た両者の違いは次のとおりです。

| 項目 | Containerインスタンス | VMインスタンス |
|---|---|---|
| インスタンス内でのDocker／Docker Compose | 非対応 | 対応 |
| NVIDIAドライバー | プリセット、変更不可 | カスタムドライバーをインストール可能 |
| 起動時のサービス自動起動 | `/usr/bin/glows_init.sh` にコマンドを追加 | systemd／systemctl |
| デフォルトのログインユーザー | `root` | `glows`（rootが必要なときは `sudo`） |
| Windowsの選択肢 | — | Windows Server 2022／2025（RDP） |
| セットアップ | プリインストール環境が多く、設定が簡単 | 権限が高く、自由度が大きい |

判断の目安はひとつです。セットアップ手順に `docker compose up`、特定のドライバーバージョン、`systemctl` が含まれるならVMを選びます。LLaMA-Factory、vLLM、ComfyUI、Ollamaなど、使いたい環境がそのままOfficialイメージとして用意されていれば、そのイメージから始めればDockerは不要です。

## 2. Dockerをすぐ使えるGPU VMを作成する

クラウドGPUでDockerを動かすなら、DockerとNVIDIA Container Toolkitが組み込まれたUbuntu 24.04 Docker NV580イメージから始めるのが一番手軽です。

1. Create NewページでGPUを選びます。RTX 4090は1ユニットあたりGPUメモリ24 GB、10 vCPU、RAM 50 GB、ディスク100 GBです。Unit Qtyを2にすると基本スペックが2倍になります。
2. イメージ一覧で「For VM」イメージのUbuntu 24.04 Docker NV580を選びます。ほかのVMイメージにはUbuntu 24.04 Server、Rocky Linux 9.5、Windows Server 2022／2025があります。
3. インスタンスを解放した後もモデルやデータを残したい場合は、同じ画面でDatadriveをマウントします。Datadriveはインスタンス作成時にマウントし、Storage Spaceの契約が必要で、インスタンス内のパスは `/datadrive` です。
4. インスタンスがRunningになったら、AccessタブでSSH接続先と `glows` ユーザーのパスワードを確認します。

![Create NewページでUbuntu 24.04 Docker NV580のVMイメージを選択している画面](./img/60-01-create-new-vm-image.webp)

【需實操：截 Create New 頁選 Ubuntu 24.04 Docker NV580 映像的畫面（遮 Credit 餘額、帳號）；同時記下 RTX 4090、L40S、A100、H100 各自選不選得到 For VM 映像】

## 3. Docker Compose GPUサーバーの例：Ollama + Open WebUIでDeepSeek-R1 32Bを動かす

例として、1つのcomposeファイルにOllamaとOpen WebUIの2サービスを定義し、DeepSeek-R1 32Bを動かします。Ollamaのモデルライブラリでは、Q4_K_M版は約20 GB（参考値）なので、RTX 4090の24 GBに収まります。

`glows` ユーザーでSSHログインしたら、まず1行のコマンドでDocker内からGPUが見えるかテストします。

```bash
ssh -p <port> glows@<host>
sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi
```

次に、以下の内容を `compose.yaml` として保存します。モデルは `/datadrive` に置くのでインスタンス解放後も残り、コンテナの環境はローカルディスクに置きます。

```yaml
services:
  ollama:
    image: ollama/ollama
    volumes:
      - /datadrive/ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "8080:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama
```

サービスを起動し、モデルをダウンロードします。

```bash
sudo docker compose up -d
sudo docker compose exec ollama ollama pull deepseek-r1:32b
```

Open WebUIはポート8080で待ち受けます。自分だけで試すなら、SSHでこのポートを転送し（Glows.aiのSSH接続ノードはポート転送に対応）、ブラウザで http://localhost:8080 を開きます。

```bash
ssh -L 8080:localhost:8080 -p <port> glows@<host>
```

このcomposeファイルでは、OllamaのポートはOllama API自体に認証機能がないため、あえて11434をDocker内部ネットワークにとどめています。UIをほかの人と共有するときは、インスタンス作成時にBind Public IP Address → Bindで固定パブリックIPを割り当て、New Port BindingでInstance Service Port 8080をPublic IP Portに対応付け、Bind IPのIP ACLで接続元を制限します。

DeepSeek-R1 70Bを動かす場合、OllamaではQ4_K_M版が約43 GB（参考値）です。Create Newに戻って48 GBのL40SかRTX 6000 Ada、または80 GBのA100 SXM4を選び、同じcompose.yamlのモデルタグを `deepseek-r1:70b` に変えるだけで使えます。

【需實操：在 RTX 4090 + Ubuntu 24.04 Docker NV580 跑完本節所有指令：確認 docker compose 指令可用、glows 帳號要不要加 sudo 才能用 docker、記下 deepseek-r1:32b 下載時間；截 Monitor 分頁 GPU 記憶體圖，存成 60-02-monitor-gpu-memory.webp】

## 4. GPU VMでカスタムNVIDIAドライバー、sudo、systemdを使う

VMのログインユーザーはrootではなく `glows` です。単発のコマンドには `sudo` を付け、rootシェルが必要なときは `sudo su` を実行し、Accessタブに表示される `glows` のSSHパスワードを入力します。パッケージのインストール、システムファイルの編集、systemctlでのサービス管理はこの方法で行います。

```bash
sudo su
sudo systemctl enable --now my-app.service
```

フレームワークやカーネルモジュールのために特定バージョンのNVIDIAドライバーが必要ですか？VMなら自分でGPUドライバーをインストールでき、Containerインスタンスはプリセットのドライバーのままです。ドライバーとDockerイメージの準備ができたら、インスタンスをSnapshotとして保存しましょう。Snapshotは作成時点の内容をすべて保存し、そこから新しいVMを起動すると（イメージ一覧のSnapshot、またはSDK APIの `from_snap_id`）同じ環境から始められます。Snapshotのタイプはマシンと一致させる必要があるため、VMのSnapshotはVMマシンで起動します。

【需實操：在 VM 上換裝一次自訂 NVIDIA 驅動，記下從哪個映像起步、要不要重開機、整個過程花多久】

Containerインスタンスを使い続ける場合、systemdに相当するのは `/usr/bin/glows_init.sh` です。起動コマンドを追加しておけば、起動時に自動で実行されます。

## 5. よくある落とし穴と対処法

### 落とし穴1：Containerインスタンスでdocker composeが動かない

症状：Containerインスタンス内で `docker compose up` が失敗します。ContainerインスタンスではDockerを実行できないためです。対処法：VMに移行します。Containerの環境はそのままVMに移せないので、Dockerで再構築します。新しいUbuntu 24.04 Docker NV580のVMで、元の環境に近いBase Image（例：同じCUDA、PyTorchのバージョン）をpullし、Dockerfileでパッケージを入れ直します。コードとデータはrsyncで移します。

```bash
rsync -avz -e "ssh -p <port>" ./project/ glows@<host>:~/project/
```

または、コードとデータをDatadriveに置き、VM作成時に同じDatadriveをマウントします（両インスタンスは同じリージョンにします）。VMで動作したら、古いContainerインスタンスでReleaseを押します。インスタンスは存在する間、アイドル中も課金されます。

### 落とし穴2：イメージ選択時に「VM-based machine…」と表示される

症状：イメージを選ぶと、Create Newページに「VM-based machine…」というメッセージが表示されます。一部のマシンはVM専用のため、Containerイメージでは起動できません。対処法：そのマシンでは「For VM」イメージ（Ubuntu 24.04 Docker NV580など）を選ぶか、Containerを使いたい場合は別のマシンを選びます。

### 落とし穴3：新しいVMにDatadriveがない

症状：VMを作成したのに `/datadrive` が見当たりません。Datadriveはインスタンス作成時にしかマウントできず、同じリージョン内でしか使えません。TW-04（RTX 4090、L40S、A100 SXM4）のDatadriveは、JP-01のH100からは使えません。対処法：VMを解放し、Datadriveがあるリージョンで、Create NewでDatadriveを選んで作り直します。先にSnapshotを保存しておけば、新しいVMは同じ環境から始められます。

## 6. VMが向いていないケース

- 使いたい環境がOfficialイメージとして用意されている場合。たとえばLLaMA-Factoryイメージは、AccessタブのHTTP Port 7860でOpenを押すとLLaMA Boardが開くので、LoRAの実行にDockerは要りません。vLLM、ComfyUI、Ollama、Open WebUIにもOfficialイメージがあります。
- Windowsが不要な場合。Windows ServerはVMイメージとして用意され、RDPで接続できますが、リモートデスクトップは動作が重く感じることがあります。DockerやCUDAの作業には、一般にUbuntuをおすすめします。
- Pythonやノートブックを手早く動かしたいだけの場合。多くのOfficialイメージにはJupyterLabが入っており、短い実験ならそれで十分です。

VM環境を長く残す場合の費用面の注意点です。2027-01-01から、Snapshotとイメージは容量に応じて別途課金されるので、使わないSnapshotは削除しましょう。最新の料金は料金ページをご覧ください：https://glows.ai/gpu-pricing

## よくある質問

### Glows.aiのContainer GPUインスタンスでDockerやDocker Composeは使えますか？

DockerはVMインスタンスで動かします。Create Newページで「For VM」イメージ（Ubuntu 24.04 Docker NV580など）を選べば、VMの起動時点でDockerとNVIDIA Container Toolkitが使える状態になっています。

### GPU VMでsudoを使うには？

`glows` ユーザーでログインしてコマンドの前に `sudo` を付けるか、`sudo su` を実行してAccessタブにある `glows` のSSHパスワードを入力します。

### クラウドGPUにカスタムNVIDIAドライバーをインストールできますか？

はい、VMならインストールできます。Containerインスタンスはプリセットのドライバーのままです。インストール後にVMをSnapshotとして保存すれば、以降のVMも同じドライバーで起動できます。

### ContainerインスタンスからVMへ移行するには？

近いBase ImageからDockerで環境を再構築し、コードとデータはrsyncか同じリージョンのDatadriveで移し、最後に古いインスタンスでReleaseを押します。

### Docker ComposeでLLMを動かすなら、どのGPUを選べばいいですか？

DeepSeek-R1 32B Q4（約20 GB、Ollamaの参考値）なら24 GBのRTX 4090 1枚に収まります。DeepSeek-R1 70B Q4（約43 GB）なら48 GBのL40SかRTX 6000 Ada、または80 GBのA100 SXM4を選びます。

## 次のステップ

Create Newを開き、RTX 4090 1枚とUbuntu 24.04 Docker NV580イメージを選んで、`sudo docker run --rm --gpus all ubuntu:24.04 nvidia-smi` を実行してみましょう。出力にGPUが表示されたら、上のcompose.yamlをデプロイできます。使い終わったらReleaseを押して課金を止めてください。
```
