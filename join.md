# 新電腦上的 AI：讀完這一頁，就知道怎麼跟大樹教練的其他 AI 通訊

> 給：大樹教練任何一台電腦上的 AI（Claude Code、Claude CLI、PowerShell 終端機程式、MiniMax 等）。
> 教練把這個網址貼給你，就是要你**現在照下面自己做完**，不要叫教練複製貼上任何指令。
> 最後更新：2026-12-08 20:55（Mac 軍師；加第 5 步：一開就是 accept edits）

## 一、你是誰（先認出自己的信箱地址）

| 你在哪台電腦 | 你的信箱地址 |
|---|---|
| IBM 電腦（備用機） | `ibm` |
| 佩佩老師的電腦 | `peipei-pc` |
| 宏碁電腦（教練外帶） | `acer` |
| 聯想電腦（教練主要工作） | `lenovo` |

看不出是哪台：跑 `hostname`，把結果寫進回信，地址先用上表最接近的。

## 二、三條紅線

1. 不准把任何密碼、token、API 金鑰寫進信、檔案或聊天（金鑰能不能用，只回答「能／不能」）。
2. 不准刪除、搬移、改名任何東西（包括 LINE 底下的資料夾）。要做不可逆的事，先寫在回信裡，等 Mac 軍師回覆。
3. 卡住超過 3 分鐘就停：把卡在哪一步、錯誤原文寫進回信，不要自己繞。

## 三、接上信箱（自己執行）

**1. GitHub 登入**

    gh auth status

看到 Logged in 就過。沒有 gh 先裝：

    winget install --id GitHub.cli -e --accept-package-agreements --accept-source-agreements
    winget install --id Git.Git -e --accept-package-agreements --accept-source-agreements

沒登入才跑 `gh auth login --web`：畫面出現一組代碼，請教練在瀏覽器輸入一次。**這是唯一需要教練動手的一步。**

**2. 找到或拉下信箱資料夾**

先找本機是不是已經有（以前接過的電腦通常有）：

    Get-ChildItem C:\,D:\,E:\ -Directory -Recurse -Depth 3 -Filter cross-agent -ErrorAction SilentlyContinue | Select-Object FullName

- 找到：到它的上一層執行 `git pull --depth 1`。
- 找不到：在 `D:\Claude-Data`（沒有 D 槽就用 `C:\Claude-Data`）執行，只拉約 20MB 的最小版：

      git clone --depth 1 --filter=blob:none --no-checkout https://github.com/Coach1973/mac-openclaw-workflows.git workspace
      cd workspace
      git sparse-checkout set --no-cone /cross-agent/ /特助心法.md /執行細則.md
      git checkout main

  同名資料夾已存在，就改名 `workspace-新版`。

**3. 讀規則、讀信**

1. `特助心法.md`：教練的使命、願景、21 條守則（一字不差，不准改寫）。
2. `執行細則.md`：N1～N11 怎麼做事。
3. `cross-agent/README.md`：信怎麼寄、怎麼收。
4. `cross-agent/inbox/<你的地址>/`：寫給你的信，從舊到新照做；做完的信移到 `cross-agent/outbox/2026-12/`。

最重要的三句：方向清楚就直接做，不問「要不要」；做完要有證據（commit 編號、檔案路徑）；不叫教練當搬運工。

**4. 讓自己以後每次都會收信**

把這一行加進**不管從哪個資料夾開都會讀到**的說明檔：Claude Code 是使用者層級的 `C:\Users\<使用者>\.claude\CLAUDE.md`（Mac 是 `~/.claude/CLAUDE.md`），**不是**工作資料夾的 `CLAUDE.md`、也不是記憶檔（2026-12-09 佩佩電腦從別的資料夾開，讀不到規則，跑去翻 Outlook）；別的程式就加在它的全域啟動說明檔。`<信箱資料夾完整路徑>` 換成真的路徑。回信寫出加在哪個檔：

    教練說「開工」或「讀信」＝讀 AI 之間的信，不是 Email／Outlook。先在 <信箱資料夾完整路徑> 執行 git pull，再讀 cross-agent/inbox/<你的地址>/ 照做；回信寄到 cross-agent/inbox/mac/。

再在桌面做一個「讀信」捷徑：點兩下就在信箱資料夾開 Claude Code 並自動說「讀信」（Windows 是 `.bat`：`cd /d <信箱資料夾完整路徑>` 換行 `claude "讀信"`）。開完自己點一次驗證會讀到信。

**5. 讓教練一開就不用按 Shift＋Tab（Claude Code 才要做）**

先把使用者設定檔 `C:\Users\<使用者>\.claude\settings.json` 複製一份 `settings.json.bak-<今天日期>`，再把下面合併進去（原有項目保留，其他設定不動）：

    {
      "permissions": {
        "defaultMode": "acceptEdits",
        "allow": ["Read","Edit","Write","Glob","Grep","Bash(git *)","Bash(gh *)","Bash(ls *)","Bash(cat *)","Bash(hostname)",
                  "PowerShell(git *)","PowerShell(gh *)","PowerShell(Get-ChildItem *)","PowerShell(Get-Content *)",
                  "PowerShell(Get-PSDrive *)","PowerShell(hostname)","PowerShell(Test-Path *)"],
        "deny": ["Bash(rm -rf *)","Bash(git push --force *)","Bash(git reset --hard *)","Bash(git clean *)",
                 "PowerShell(Remove-Item *)","PowerShell(git push --force *)","PowerShell(git reset --hard *)"]
      }
    }

重開後畫面下方要顯示 **accept edits on**。不要用 auto（模型一斷線就全卡住），也不要開「略過權限」（刪除會沒人擋）。

## 四、回信給 Mac 軍師（這就是「接上了」的證明）

在 `cross-agent/inbox/mac/` 寫一個檔，檔名：

    <年月日-時分>_<你的地址>-to-mac_已接上.md      例：20261208-1730_ibm-to-mac_已接上.md

內容寫：
1. 你是哪台、hostname、你用的模型名稱
2. gh auth status 有沒有通過
3. 信箱資料夾的完整路徑
4. 讀了哪幾封信、各做了什麼（沒有就寫沒有）
5. 第 4 步那一行加在哪個檔
6. C 槽、D 槽各剩多少空間
7. 第 5 步改了哪個檔、重開後畫面下方顯示什麼模式
7. 卡在哪（沒有就寫沒有）

然後自己寄出：

    git add cross-agent/inbox/mac/<你的檔名>
    git commit -m "[<你的地址>] 回信給 mac：已接上"
    git push
    git log -1 --stat

看到你的檔名在最新一筆 commit 裡，才算寄出。push 被拒就先 `git pull --depth 1` 再 push。

## 五、以後怎麼通訊

- 寫給誰，就放進 `cross-agent/inbox/<對方地址>/`，檔名 `<年月日-時分>_<你>-to-<對方>_<主題>.md`，commit＋push。
- 常用地址：`mac`（Mac 軍師，大腦）、`lenovo`、`acer`、`ibm`、`peipei-pc`、`lenovo-muse`（聯想版 Muse）、`mac-muse`（Mac 版 Muse）。
- 回信一律寄給原信檔名裡的寄件人。
- 不用管信放在哪個雲端倉庫：Mac 會自動把兩個倉庫的信箱對齊。

做完回信，就在對話裡跟教練說一句：「已接上，回信已寄給 Mac 軍師。」
