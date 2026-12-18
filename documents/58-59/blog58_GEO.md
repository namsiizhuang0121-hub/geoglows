# 59 篇試產品：釋放實例後怎麼保留資料和模型（Datadrive／Snapshot）
- 還不能上線：有 4 處標【需實操】，要開機實測和截圖=

## 英文版

---
id: "persistent_storage_for_cloud_gpu_instances_en"
title: "best GPU cloud for team collaboration"
date: "2026-12-11 10:00"
description: "Use Datadrive and Snapshot on Glows.ai to keep model weights, datasets, and environments after you release a cloud GPU instance."
tags: ["Datadrive", "Snapshot", "Persistent Storage", "Cloud GPU"]
meta_title: "best GPU cloud for team collaboration | Shared Storage"
meta_description: "best GPU cloud for team collaboration — See how Glows.ai Team uses shared Snapshots and Team Datadrive to help a teammate resume work after a GPU is released."
---

# best GPU cloud for team collaboration

What’s the best GPU cloud for team collaboration if you release your GPU tonight and a teammate needs to repeat the experiment tomorrow?

On [Glows.ai Team](https://docs.glows.ai/docs/team), an admin can share a Snapshot of the software environment and keep the model weights and dataset on Team Datadrive. Your teammate can launch a compatible instance in the same region, select the shared Snapshot and mount the same files.

## Persistent Storage for Cloud GPU Instances: How to Keep Data and Models After Release

Persistent storage for cloud GPU instances on Glows.ai comes from two features. Datadrive keeps datasets and model weights after an instance is released. Snapshot saves the whole environment, so a new instance starts from the same setup. In TW-04, you can use them with GPUs such as the RTX 4090 (24 GB), L40S (48 GB), and A100 SXM4 (80 GB). You can release an instance as soon as a job ends and continue later in the same region without downloading anything again.

Releasing an instance is also how you stop its billing. A Glows.ai instance is billed per second, with no minimum rental time, for as long as it exists, and its local disk is cleared when you release it. Persistent storage for cloud GPU instances makes this a simple routine. DeepSeek-R1 70B Q4 is about 43 GB (Ollama reference size). You download it to Datadrive once and reuse it on your next L40S or A100, instead of downloading it every time you start an instance.

## What gets cleared when you release an instance

Clicking Release on the platform stops billing and clears the local disk. Calling `DELETE /instance` through the SDK API also releases the instance. The local disk is 100 GB per unit on the RTX 4090, RTX 6000 Ada, and A100 SXM4, 200 GB on the L40S, and 500 GB on a single H100. If you set Unit Qty to 2 on the Create New page, an RTX 4090 instance gets 200 GB. Before you release, run `df -h` over SSH to see how much of the local disk is in use. That tells you how much you need to move to Datadrive or download.

If you bound a Bind IP, release it too when you no longer need it. A Bind IP is billed from the moment you get it until you release it.

## Datadrive vs. Snapshot: what each one keeps

| | Datadrive | Snapshot |
|---|---|---|
| Best for | Datasets, model weights, checkpoints, outputs | Installed packages, Python environment, config files |
| What it keeps | Files you write to it, through every release | The instance as it was when the Snapshot was created |
| How to use it | Mount it on the Create New page when creating an instance | Choose it in the Snapshot category of the image list |
| Sharing | Multiple instances can share one Datadrive; teams use Team Datadrive | Admins can Share to Team |
| Region | Used within one region | Launch it in the same region |

Rule of thumb: keep the environment on the local disk and save it as a Snapshot. Keep data and models on Datadrive.

## Step 1: Subscribe to Storage Space and mount Datadrive on Create New

Datadrive requires a Storage Space subscription, and you can mount it only when you create an instance. Subscribe to Storage Space first. Then, on the Create New page, choose your GPU, set Unit Qty, mount the Datadrive, and launch.

Plan capacity from your largest files. DeepSeek-R1 32B Q4 is about 20 GB and DeepSeek-R1 70B Q4 is about 43 GB (Ollama reference values). Keeping both takes about 63 GB, before you add datasets and checkpoints.

![Mounting a Datadrive on the Create New page before launching an RTX 4090 instance](./img/59-01-create-new-datadrive.webp)

【需實操：截 Create New 頁面掛載 Datadrive 的欄位（遮掉 email、帳號名稱、Credit 餘額）；確認 Storage Space 在哪個頁面訂閱、容量怎麼選】

## Step 2: Send model downloads straight to Datadrive

When the instance is Running, connect over SSH with the details in the Access tab. Point each tool's download folder at the Datadrive mount path. New downloads then go to Datadrive instead of the local disk:

```bash
# Replace <DATADRIVE_PATH> with the Datadrive mount path on your instance
export HF_HOME=<DATADRIVE_PATH>/huggingface   # only if you use Hugging Face tools
export OLLAMA_MODELS=<DATADRIVE_PATH>/ollama
df -h <DATADRIVE_PATH>
```

Add the two `export` lines to `~/.bashrc`, then save the instance as a Snapshot (Step 3). Instances you start from that Snapshot will use Datadrive as long as you mount the same Datadrive when you create them. After you change `OLLAMA_MODELS`, restart Ollama so it uses the new folder.

【需實操：確認 Datadrive 在實例裡的掛載路徑，替換 <DATADRIVE_PATH>（用同一個 Datadrive 開新實例時，路徑是否相同）；確認 Ollama 映像裡 Ollama 怎麼啟動、`OLLAMA_MODELS` 要設在哪裡才生效（映像自己啟動的 Ollama 不一定讀 `~/.bashrc`，Container 可能沒有 systemd）】

**If Ollama runs as a service**, set `OLLAMA_MODELS` in the service environment and verify write access to the mounted folder. The service may never read your shell’s `~/.bashrc`.

## Step 3: Save your environment as a Snapshot

After you install packages and set environment variables, create a Snapshot of the instance. A Snapshot keeps the instance as it was at that moment, so create a new one after any later change you want to keep. Next time, open the Snapshot category in the image list on the Create New page (next to Official and My Images) and pick your Snapshot. The new instance starts from the same environment.

![Choosing a saved Snapshot in the image list on the Create New page](./img/59-02-snapshot-image-select.webp)

【需實操：Snapshot 建立按鈕在哪個頁面；截 Create New 映像清單的 Snapshot 分類；記錄建立一個環境 Snapshot 要多久】

Launch from the Snapshot in the same region, on a machine of the same type. A VM Snapshot needs a VM machine, and a Container Snapshot needs a Container machine.

## Shared storage between GPU instances and teammates

Multiple instances can share the same Datadrive. For example, two RTX 4090 instances in TW-04 can read the same dataset while testing different hyperparameters.

On a Team, Team Datadrive holds shared data within one region. An admin can use Share to Team on a member's Snapshot so everyone starts from the same environment. Under Permissions and Quota, Instance Quota and Snapshot Quota set each member's own limits.

### How can a teammate repeat the run after you release the GPU?

Send the region, instance type, shared Snapshot name and versioned dataset path, such as `/team_data/eval/v2`.

On Glows.ai Team, owners and admins can update files under `/team_data`. Regular members can read them and save their own checkpoints to a writable location such as a mounted personal Datadrive.

## Automate it with the SDK API and Auto Deploy

If you start and stop instances from scripts, first create an SDK Token under Platform Setting. Create instances with `from_snap_id` to boot from your Snapshot. When the instance is Running, read the connection URL from `accesses`. Call `DELETE /instance` to release it when the job finishes.

For inference, Auto Deploy can deploy from a Snapshot. It starts an instance when a request arrives and releases it after the idle time you set, from 3 to 90 minutes (default 5). You can set the maximum number of instances from 1 to 10.

## Common pitfalls and how to fix them

- **You forgot to mount Datadrive.** You can mount Datadrive only when you create an instance. Before releasing, copy the files you need back with `scp` over SSH. Then create a new instance on the Create New page with the Datadrive mounted.
- **Datadrive and GPU are in different regions.** Datadrive is used within one region. If your Datadrive is in TW-04, choose a GPU offered in TW-04 (RTX 4090, RTX 6000 Ada, L40S, or A100 SXM4). H100 runs in JP-01, so plan its data separately, for example by downloading to its 500 GB local disk.
- **Packages are missing after relaunch.** The Snapshot was created before you installed them. Create a new Snapshot after each environment change you want to keep.
- **The Snapshot doesn't match the machine type.** Use a VM Snapshot on a VM machine and a Container Snapshot on a Container machine. If you need Docker, build the environment on a VM from the start.

## When this setup is not the right fit

- **One-off runs with built-in data.** Suppose you run a quick LoRA test in LLaMA Board with a small model such as Qwen2.5-0.5B-Instruct and the built-in alpaca_en_demo dataset (1,000 rows). There is little to download, so a plain instance with nothing mounted is simpler.
- **Frequent region changes.** If you switch between an L40S in TW-04 and an H100 in JP-01 every week, your Datadrive stays in its original region. Download the data and models you need to each instance's local disk instead (500 GB on a single H100).

## Which option to choose

- **Large weights you reuse every session** (for example DeepSeek-R1 70B Q4, about 43 GB): Datadrive.
- **Long environment setup** (many pip packages, custom builds): Snapshot.
- **Both**: Snapshot for the environment, Datadrive for data and models. This fits training and inference work where you launch instances again and again.
- **A team sharing data and setups**: Team Datadrive plus Share to Team.
- **Bursty inference traffic**: Auto Deploy from a Snapshot, with the idle time set between 3 and 90 minutes.

## FAQ

### Does releasing an instance delete my Datadrive files?
No. Releasing clears the instance's local disk. Files on Datadrive remain, and you can mount them on the next instance you create in the same region.

### Can I mount a Datadrive on an instance that is already running?
No. You can mount Datadrive only when you create an instance, so mount it on the Create New page. If you forgot, copy your files out and create a new instance with the Datadrive.

### Can several GPU instances use the same Datadrive?
Yes. Multiple instances in the same region can share one Datadrive, and teams can use Team Datadrive.

### What is the difference between a Snapshot and Datadrive?
A Snapshot saves the whole environment as it is when you create it. Datadrive holds the data and models you keep writing to. When you need to keep both the environment and the data, use them together.

### How much does persistent storage cost?
Datadrive requires a Storage Space subscription. See current pricing on the [pricing page](https://glows.ai/gpu-pricing).

## Next step

Subscribe to Storage Space. On the Create New page, launch an RTX 4090 in TW-04 with an Ollama image and a Datadrive mounted. Set `OLLAMA_MODELS` to the Datadrive path, run `ollama pull deepseek-r1:32b` (about 20 GB), and release the instance. Then launch a second RTX 4090 in TW-04 with the same Datadrive mounted, either from your Step 3 Snapshot or with `OLLAMA_MODELS` set again. `ollama run deepseek-r1:32b` starts without downloading the model again.

【需實操：照這個流程跑一次：確認 TW-04 的 RTX 4090 映像清單搜得到 Ollama 映像（記下確切名稱）、Ollama 映像的 Access 分頁有 SSH、第二台怎麼讓 `OLLAMA_MODELS` 生效；確認第二台不用重新下載，並記錄載入時間】

---

## 中文版

---
id: "persistent_storage_for_cloud_gpu_instances_zh_tw"
title: "雲端 GPU 實例持久化儲存：釋放實例後，資料和模型怎麼留下來"
date: "2026-12-11 10:00"
description: "用 Glows.ai 的 Datadrive 和 Snapshot，在釋放雲端 GPU 實例後保留模型權重、資料集和環境。"
tags: ["Datadrive", "Snapshot", "持久化儲存", "雲端 GPU"]
meta_title: "雲端 GPU 實例持久化儲存 | Glows.ai"
meta_description: "雲端 GPU 實例持久化儲存 — 模型權重放 Datadrive、環境存成 Snapshot，釋放 Glows.ai 的 GPU 後不用重新下載。"
---

Glows.ai 的雲端 GPU 實例持久化儲存靠兩個功能。Datadrive 在實例釋放後保留資料集和模型權重；Snapshot 保存整個環境，讓新實例從同一套設定開始。在 TW-04，兩者可以搭配 RTX 4090（24 GB）、L40S（48 GB）、A100 SXM4（80 GB）等 GPU 使用。工作一結束就能釋放實例，之後在同一區域接著做，也不用重新下載。

釋放實例也是讓這台實例停止計費的方式。Glows.ai 的實例按秒計費、沒有最低租用時間，只要實例存在就會計費，釋放時本機硬碟會清空。雲端 GPU 實例持久化儲存讓這件事變成固定流程。DeepSeek-R1 70B Q4 約 43 GB（Ollama 參考值），下載一次放進 Datadrive，下一台 L40S 或 A100 就能直接接著用，不用每次開機都重新下載。

## 釋放實例時，哪些檔案會被清掉

在平台上按 Release，就會停止計費並清空本機硬碟；透過 SDK API 呼叫 `DELETE /instance` 也會釋放實例。本機硬碟每單位的容量是：RTX 4090、RTX 6000 Ada、A100 SXM4 為 100 GB，L40S 為 200 GB，單張 H100 為 500 GB。在 Create New 頁面把 Unit Qty 設為 2，RTX 4090 實例就有 200 GB。釋放前先透過 SSH 執行 `df -h`，看本機硬碟用了多少，就知道有多少檔案要搬到 Datadrive 或下載回來。

如果有綁定 Bind IP，不用時也一起釋放。Bind IP 從取得到釋放都會計費。

## Datadrive 和 Snapshot：各自保留什麼

| | Datadrive | Snapshot |
|---|---|---|
| 適合放 | 資料集、模型權重、checkpoint、輸出結果 | 安裝好的套件、Python 環境、設定檔 |
| 保留什麼 | 寫進去的檔案，每次釋放後都還在 | 建立 Snapshot 當下的實例內容 |
| 怎麼用 | 建立實例時在 Create New 頁面掛載 | 在映像清單的 Snapshot 分類選取 |
| 共用 | 多台實例可共用同一個 Datadrive；團隊用 Team Datadrive | 管理員可以 Share to Team |
| 區域 | 在同一區域內使用 | 在同一區域開機 |

原則：環境放本機硬碟並存成 Snapshot，資料和模型放 Datadrive。

## 第 1 步：訂閱 Storage Space，在 Create New 掛載 Datadrive

Datadrive 要先訂閱 Storage Space，而且只能在建立實例時掛載。先訂閱 Storage Space，再到 Create New 頁面選 GPU、設定 Unit Qty、掛載 Datadrive，然後開機。

容量從最大的檔案開始估。DeepSeek-R1 32B Q4 約 20 GB，DeepSeek-R1 70B Q4 約 43 GB（Ollama 參考值）。兩個都放就要約 63 GB，還沒算資料集和 checkpoint。

![開 RTX 4090 實例前，在 Create New 頁面掛載 Datadrive](./img/59-01-create-new-datadrive.webp)

【需實操：截 Create New 頁面掛載 Datadrive 的欄位（遮掉 email、帳號名稱、Credit 餘額）；確認 Storage Space 在哪個頁面訂閱、容量怎麼選】

## 第 2 步：讓模型直接下載到 Datadrive

實例變成 Running 後，用 Access 分頁的資訊以 SSH 連線。把各工具的下載資料夾指到 Datadrive 的掛載路徑，新下載的檔案就會存到 Datadrive，而不是本機硬碟：

```bash
# 把 <DATADRIVE_PATH> 換成實例裡 Datadrive 的掛載路徑
export HF_HOME=<DATADRIVE_PATH>/huggingface   # 有用 Hugging Face 工具時才需要
export OLLAMA_MODELS=<DATADRIVE_PATH>/ollama
df -h <DATADRIVE_PATH>
```

把兩行 `export` 加進 `~/.bashrc`，再把實例存成 Snapshot（第 3 步）。之後從這個 Snapshot 開的實例，只要建立時掛上同一個 Datadrive，就會使用 Datadrive。改了 `OLLAMA_MODELS` 之後，要重啟 Ollama，它才會使用新的資料夾。

【需實操：確認 Datadrive 在實例裡的掛載路徑，替換 <DATADRIVE_PATH>（用同一個 Datadrive 開新實例時，路徑是否相同）；確認 Ollama 映像裡 Ollama 怎麼啟動、`OLLAMA_MODELS` 要設在哪裡才生效（映像自己啟動的 Ollama 不一定讀 `~/.bashrc`，Container 可能沒有 systemd）】

## 第 3 步：把環境存成 Snapshot

裝好套件、設好環境變數後，替實例建立 Snapshot。Snapshot 保存的是建立當下的內容，之後改了環境還想保留，就再建一個新的。下次在 Create New 頁面打開映像清單的 Snapshot 分類（在 Official、My Images 旁邊），選你的 Snapshot，新實例就會從同一個環境開始。

![在 Create New 頁面的映像清單選取已存的 Snapshot](./img/59-02-snapshot-image-select.webp)

【需實操：Snapshot 建立按鈕在哪個頁面；截 Create New 映像清單的 Snapshot 分類；記錄建立一個環境 Snapshot 要多久】

用 Snapshot 開機時，選同一區域、同一類型的機器。VM 的 Snapshot 要開 VM 機器，Container 的 Snapshot 要開 Container 機器。

## 多台 GPU 實例和團隊成員共用儲存

多台實例可以共用同一個 Datadrive。例如兩台 TW-04 的 RTX 4090 可以讀同一份資料集，各自測試不同的超參數。

團隊可以用 Team Datadrive 在同一區域共用資料。管理員可以把成員的 Snapshot「Share to Team」，讓大家從同一個環境開始。在 Permissions and Quota 裡，Instance Quota 和 Snapshot Quota 是每位成員各自的上限。

## 用 SDK API 和 AutoDeploy 自動化

如果用腳本開關實例，先到 Platform Setting 建立 SDK Token。建立實例時帶 `from_snap_id`，就會從 Snapshot 開機。實例變成 Running 後，從 `accesses` 讀取連線網址。工作結束時呼叫 `DELETE /instance` 釋放實例。

推論服務可以用 AutoDeploy 從 Snapshot 部署。有請求時啟動實例，閒置超過設定時間就釋放；閒置時間可設 3–90 分鐘（預設 5 分鐘）。最多實例數可設 1–10 台。

## 常見的坑和解法

- **忘了掛 Datadrive。** Datadrive 只能在建立實例時掛載。釋放前先透過 SSH 用 `scp` 把需要的檔案複製回來，再到 Create New 頁面開一台掛好 Datadrive 的新實例。
- **Datadrive 和 GPU 不在同一區域。** Datadrive 在同一區域內使用。Datadrive 在 TW-04，就選 TW-04 有的 GPU（RTX 4090、RTX 6000 Ada、L40S 或 A100 SXM4）。H100 在 JP-01，資料要另外規劃，例如直接下載到它 500 GB 的本機硬碟。
- **重開後套件不見了。** Snapshot 是在安裝套件之前建立的。每次改完想保留的環境，就再建一個新的 Snapshot。
- **Snapshot 和機器類型不一致。** VM 的 Snapshot 開 VM 機器，Container 的 Snapshot 開 Container 機器。需要 Docker 的話，一開始就在 VM 上建環境。

## 什麼情況不適合這個做法

- **只跑一次、用內建資料。** 假設你在 LLaMA Board 用 Qwen2.5-0.5B-Instruct 這類小模型和內建的 alpaca_en_demo（1,000 筆）快速試一次 LoRA。要下載的東西很少，開一台什麼都不掛的實例比較簡單。
- **經常換區域。** 如果每週都在 TW-04 的 L40S 和 JP-01 的 H100 之間切換，Datadrive 會留在原本的區域。改成每次把需要的資料和模型下載到實例的本機硬碟（單張 H100 有 500 GB）。

## 怎麼選

- **每次都要用的大型權重**（例如約 43 GB 的 DeepSeek-R1 70B Q4）：Datadrive。
- **環境設定很花時間**（很多 pip 套件、自己編譯的元件）：Snapshot。
- **兩者都要**：環境用 Snapshot，資料和模型用 Datadrive。適合要反覆開機的訓練和推論。
- **團隊共用資料和環境**：Team Datadrive 加上 Share to Team。
- **推論流量時有時無**：用 AutoDeploy 從 Snapshot 部署，閒置時間設在 3–90 分鐘之間。

## 常見問題

### 釋放實例會刪掉 Datadrive 裡的檔案嗎？
不會。釋放清空的是實例的本機硬碟。Datadrive 裡的檔案還在，可以掛到你在同一區域建立的下一台實例。

### 可以把 Datadrive 掛到已經在跑的實例上嗎？
不行。Datadrive 只能在建立實例時掛載，所以要在 Create New 頁面掛上。如果忘了，先把檔案複製出來，再開一台掛好 Datadrive 的新實例。

### 多台 GPU 實例可以用同一個 Datadrive 嗎？
可以。同一區域的多台實例可以共用一個 Datadrive，團隊也可以用 Team Datadrive。

### Snapshot 和 Datadrive 差在哪？
Snapshot 保存建立當下的整個環境。Datadrive 放的是你持續寫入的資料和模型。需要同時保留環境和資料時，兩個一起用。

### 持久化儲存要多少錢？
Datadrive 要先訂閱 Storage Space。最新價格請看[定價頁](https://glows.ai/gpu-pricing)。

## 下一步

訂閱 Storage Space。到 Create New 頁面，在 TW-04 開一台 RTX 4090，選 Ollama 映像並掛載 Datadrive。把 `OLLAMA_MODELS` 設成 Datadrive 路徑，執行 `ollama pull deepseek-r1:32b`（約 20 GB），然後釋放實例。接著在 TW-04 再開一台掛同一個 Datadrive 的 RTX 4090，從第 3 步的 Snapshot 開機，或再設一次 `OLLAMA_MODELS`。這樣 `ollama run deepseek-r1:32b` 不用重新下載模型就能啟動。

【需實操：照這個流程跑一次：確認 TW-04 的 RTX 4090 映像清單搜得到 Ollama 映像（記下確切名稱）、Ollama 映像的 Access 分頁有 SSH、第二台怎麼讓 `OLLAMA_MODELS` 生效；確認第二台不用重新下載，並記錄載入時間】
