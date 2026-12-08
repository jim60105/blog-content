+++
title = "用 Cloudflare R2 與 Pages Functions 打造唯讀檔案分享頁（Simple R2 Share）"
description = "從 2020 年開始，我把戀活外掛放在自家 NAS 的 Nextcloud 上分享。上個月 PHP 爆出重大漏洞，我決定把 Nextcloud 關掉，把檔案搬到 Cloudflare R2，再用我自己寫的 Simple R2 Share 產生分享頁。這套工具的程式碼已經開源。這篇文章記錄我搬家的理由和架構上的取捨，後半段是部署與設定步驟。"
date = 2026-11-15T08:37:31Z
updated = 2026-12-07T22:27:30Z
draft = false

[taxonomies]
tags = [ "Cloudflare", "S3" ]
licenses = [ "GFDL 1.3" ]

[extra]
card = "preview.png"
withAI = "本篇文章和 Claude Fable 5.2、Claude Opus 5.5 協作撰寫"

  [extra.comments]
  id = "auhg5o5v33oy002o"
+++

從 2020 年開始，我把戀活外掛放在自家 NAS 的 Nextcloud 上分享。上個月 PHP 爆出重大漏洞，我決定把 Nextcloud 關掉，把檔案搬到 Cloudflare R2，再用我自己寫的 [Simple R2 Share][repo] 產生分享頁。這套工具的程式碼已經開源。這篇文章記錄我搬家的理由和架構上的取捨，後半段是部署與設定步驟。

> Simple R2 Share  
> 一套公開 Cloudflare R2 儲存貯體專用的唯讀資料夾分享頁面  
> <https://github.com/jim60105/simple-r2-share>

<!-- more -->

## 為什麼關掉 Nextcloud

我大約從 2019、2020 年開始在這個部落格分享 Koikatu 戀活外掛。每個外掛由一組檔案組成，所以我需要一個固定的頁面，把每個外掛的檔案列出來。當年我選擇在 NAS 上用 container 執行 Nextcloud，它已經內建網頁介面、分享連結和權限管理。我當時還寫了一篇[建置筆記](@/Container/nextcloud/index.md)。

上個月的 PHP2Shell 漏洞引起很大的關注。10 月 20 日，PHP 官方預告隔天會發布重大安全更新。Nextcloud 在 10 月 21 日開了一個[追蹤用的 issue][nc65754]，指出所有執行 PHP 的伺服器都受影響，攻擊者可以藉此入侵主機並存取全部資料。國內的[資安公告][nics]把 PHP2Shell 相關的兩個漏洞列為高風險，CERT-EU 的[公告][certeu]更建議在修補程式釋出之前先把伺服器停掉。

這台 Nextcloud 我用了很多年，當時它已經落後最新版好幾個大版本。我在建置筆記裡寫過它的升級方式。Nextcloud 的大版本只能一版接一版升級，每升一版都要執行一次升級程序並檢查結果。這台機器只負責分享外掛檔案，為了這件事一版一版升級，對我來說太麻煩了。

做了這麼多年的 infra 和整合工程師，我想講的一件事是， **最容易維護的伺服器就是沒有伺服器。** 無論是工作還是個人專案，我都建議盡量把伺服器的維護工作交給可靠的大公司。我選的是 Cloudflare。它的免費方案能代管靜態站點，也能執行動態函式，Cloudflare Pages 和 Workers 就是提供這些功能的服務。我個人很愛用 Cloudflare 的免費服務，它的規則寫得很明白，用起來也很放心。依照 Workers 的[文件][wlimits]，免費方案每天的請求上限是 10 萬次，本站的流量離這個數字還很遠。

於是我決定把分享外掛這件事整個搬上 Cloudflare，讓 Nextcloud 伺服器退役。

## 我的需求

這套工具要提供兩個頁面。使用者在發布頁下載檔案，我在管理頁設定要分享哪些資料夾。

- **發布頁**是給使用者看的頁面，我對它有三項需求。
  - 我每次分享的檔案通常是幾個一組，裡面可能有壓縮檔、設定檔和說明文件。發布頁要像免空網站的下載頁一樣，把同一組的每個檔案都列出來。
  - 使用者可以只下載其中一個檔案，也可以讓發布頁把整組檔案打包成一個 ZIP 檔再下載。
  - 發布頁要在檔案列表下方顯示說明文字。我會在同一個資料夾放一份 `README.md`，發布頁再把它渲染成 HTML 顯示出來。
- **管理頁**只有我自己使用，我需要它做兩件事。
  - 我要在管理頁上決定哪些資料夾要發布。儲存桶（bucket）裡放了很多東西，我只想替打算發布的資料夾建立分享頁。如果程式替儲存桶裡的每個資料夾都自動產生分享頁，我就沒辦法控制分享頁上會出現哪些內容。整個儲存桶本來就開放公開讀取，所以管理頁在這裡做的事，就只是把我想發布的資料夾給記錄下來而已。
  - 我也要從管理頁取得分享連結。分享頁的網址是把資料夾路徑混淆後再編碼成 Base58 得到，人類沒辦法看著路徑直接寫出網址。所以當我要把連結貼到部落格或其他地方時，需要由管理頁替我算出網址，再讓我做複製。

## 架構與請求流程

照這些需求來看，所有資料都能用靜態檔案保存。要分享的檔案本身就是靜態檔案，哪些路徑要產生分享頁，也可以記在一個檔案裡。這個工具唯一要保存的設定就是這份規則檔，我把它和要分享的檔案放在同一個儲存桶。

剩下的工作是在有人開啟網址時，即時組合出分享頁面。函式會讀取規則檔、列出資料夾內容，再把 README 轉成 HTML，一起組成頁面回傳。這種工作很適合用 Cloudflare Pages 加上 Pages Functions，再搭配 R2 來做。

因此整套系統只由 R2 裡的檔案和按需執行的函式組成，資料庫和常駐伺服器都省下來了。我把新檔案上傳到儲存桶，或修改規則檔來調整分享範圍，下一次請求就會看到變更，因為函式每次都依照儲存桶當下的內容產生頁面。

<pre class="mermaid">
flowchart TD
    A["GET /s/{token}/"] --> B["解碼 token，取得資料夾路徑"]
    B --> C{"讀取規則檔，<br>路徑是否允許分享"}
    C -- 否 --> D["404"]
    C -- 是 --> E["R2 list() 列出資料夾，<br>依規則過濾後組成檔案樹"]
    E --> F["渲染 README.md"]
    F --> G["回傳 HTML"]
</pre>

## 為什麼用 R2

Cloudflare R2 是 S3 相容的物件儲存服務。R2 的儲存桶可以開啟一個公開的 HTTPS 網域，讓每個物件都有自己的唯讀網址。依照[公開儲存桶][public]的文件，開啟這項功能後，任何人都能匿名讀取物件，寫入則仍然需要權限。這很符合我的檔案分享需求。

計價方面，{% <cg> %}R2 的對外傳輸免費{% </cg> %}。每月的免費額度包含 10 GB-month 的 Standard 儲存空間、100 萬次 Class A 操作與 1,000 萬次 Class B 操作，完整數字見 [R2 定價][r2pricing]。要注意的是，列出資料夾用的 `list()` 屬於 Class A 操作。每開一次分享頁就會列一次資料夾，資料夾很大時還會拆成多次呼叫，所以免費的 100 萬次 Class A 大約等於每月 100 萬次頁面瀏覽。我的流量遠低於這個數字，這套系統可以完全在免費額度內運作。

## 短網址與公開儲存桶的限制

分享頁的網址長得像 `/s/<token>/`。token 是資料夾路徑經過混淆、再編碼成 Base58 得到的字串。伺服器把 token 解碼回路徑，就知道要列出哪個資料夾。這樣伺服器可以直接從網址算出路徑，我也省下一張 token 與路徑的對照表。

網址看起來像亂數，但這只是簡單的混淆，{% <cr> %}任何人都能把它解回原始路徑{% </cr> %}。我做混淆是為了網址的觀感。如果把資料夾路徑直接寫在網址上，使用者很容易推測出儲存桶裡還有哪些內容，也可能以為我有意公開整個目錄結構。每個檔案的下載連結仍然看得出它位於哪個資料夾，混淆只讓分享頁的網址看起來比較乾淨。

{% <alert caution={true}> %}
放進儲存桶的內容也要留意。規則檔只決定這個站點會列出和打包哪些檔案。規則以外的內容，只要有人知道或猜到路徑，還是能從公開網址直接下載，所以敏感資料請放在別的地方。
{% </alert> %}

## 畫面截圖

<figure>
{{<image url="preview.png" alt="Simple R2 Share 分享頁，上方顯示資料夾名稱、檔案數量與打包下載按鈕，中間是可展開的檔案樹，下方是渲染後的 README" />}}
<figcaption>分享頁</figcaption>
</figure>

<figure>
{{<image url="admin-page.png" alt="Simple R2 Share 管理頁，資料夾樹上每個資料夾有繼承、分享、分享含子資料夾與排除四個選項，底部是儲存列" />}}
<figcaption>管理頁</figcaption>
</figure>

管理頁把儲存桶裡的資料夾顯示成一棵樹，每個資料夾都可以設成繼承、分享、分享含子資料夾或排除。每個資料夾的按鈕會標出目前儲存的狀態，以及按下 SAVE 之後的狀態。規則檔裡若有按鈕無法表示的手寫規則，管理頁會把它們列在警告區。

除了截圖，下面也附上一個實際使用中的分享頁，可以直接點進去看。

<https://share.maki0419.com/s/Eoy4JtwU3cJoXGXK8DUtvXLhnRQB7DX2TMAbZmCJQQECo3ngm991nsrNHTnwbps/>

## 建置與部署

下面的步驟請照順序進行，每完成一節都可以先驗證，再進行下一節。部署過程全部在 Cloudflare 控制台完成，專案名稱、儲存桶和各項變數都在那裡設定，Git 儲存庫（repository）裡的檔案保持原樣即可。

### 環境需求

開始之前，請先確認下面三項都已經就緒。

- 本機已經安裝 Node.js 22.12.0 以上的版本與 npm。這個版本下限寫在 `package.json` 的 `engines` 欄位。
- 已經有一個 Cloudflare 帳號。
- 已經有一個開啟公開 HTTPS 網址的 R2 儲存桶。儲存桶的公開設定要自己先完成，Simple R2 Share 只負責產生連往那個網址的連結。

以這個規模來說，Workers Free 方案就夠用。這個方案的每次請求有 10 ms 的 CPU 時間與 128 MB 記憶體，最多可以對 R2 這類 Cloudflare 服務發出 1,000 次子請求。等待 R2 回應的時間不計入 CPU 時間，所以渲染 100 個檔案以內的資料夾，用掉的 CPU 時間遠低於上限。

資料夾很大時就要留意這 10 ms 的限制。程式設了兩道防護。單一分享資料夾列出的物件超過 10,000 個，或 `list()` 呼叫超過 100 頁時，程式會直接回傳錯誤頁。ZIP 打包下載受這項限制的影響更大。程式用 JavaScript 逐位元組計算 CRC-32，在免費方案下，{% <cr> %}一包 ZIP 大約只能打包幾 MB 的檔案{% </cr> %}，超過就會在下載途中失敗。這項功能預設關閉，開啟之前請先讀過文末的〈成本與限制〉一節。

### 建立 R2 儲存桶與公開網域

{% <alert tip={true}> %}
已經有公開儲存桶的話，可以跳過這一節。
{% </alert> %}

還沒有的話，可以先用 Wrangler 建立一個。

```sh
npx wrangler login
npx wrangler r2 bucket create <bucket-name>
```

接著替儲存桶開啟公開網址，做法有兩種。第一種是使用自訂網域。在控制台的 **R2** 選擇儲存桶並進入 **Settings**，在 **Custom Domains** 按 **Add**，再填入一個由 Cloudflare 代管 DNS 的網域，例如 `files.example.com`。第二種是使用 `r2.dev` 網址。在同一頁的 **Public Development URL** 按 **Enable**，就會得到一個 `https://pub-….r2.dev` 網址。`r2.dev` {% <cr> %}有流量限制{% </cr> %}，Cloudflare 把它定位為開發用途，要長期對外服務請使用自訂網域。

{{<image url="r2-custom-domain.webp" alt="R2 儲存桶的 Settings 頁，依序標出左側選單的 R2 Object Storage、上方的 Settings 分頁，以及 Custom Domains 區塊的 Add 按鈕" />}}

這個公開網址之後要填進環境變數 `R2_PUBLIC_BASE_URL`，例如 `https://files.example.com`。分享頁上每個檔案的連結，都由這個網址加上物件鍵值（key）組成。程式讀取這個值時，會依照下面的規則檢查格式。

- 值沒有寫協定時，程式會自動補上 `https://`。
- 值寫成 `http://` 時，程式會拒絕這個值。
- 網址可以帶路徑前綴。
- 程式會忽略網址結尾的斜線。
- 程式不接受帶有帳號密碼、`?query` 或 `#fragment` 的網址。

要驗證設定，可以上傳一個測試檔，再透過公開網址把它下載回來。

```sh
echo hello > hello.txt
npx wrangler r2 object put <bucket-name>/hello.txt --file ./hello.txt --remote
curl https://files.example.com/hello.txt
```

### 部署 Cloudflare Pages

[GitHub 儲存庫](https://github.com/jim60105/simple-r2-share)裡和部署有關的資料夾有兩個。`public/` 是建置輸出目錄，存放靜態的主題樣式、字型與管理頁。`functions/` 是 Pages Functions 的進入點，其中 `functions/s/[[path]].ts` 負責分享頁，`functions/api/` 負責 ZIP 下載與管理 API。`functions/` 由 Pages 平台自行打包。

建置指令是 `npm run build`，它會做兩件事。首先，它從 GitHub 下載 Jim Mono TC 字型，接著用 esbuild 把管理頁的程式打包成 `public/admin/app.js`。

我用的是 Git 整合，每次推送 commit，Cloudflare 就會自動部署。步驟如下。

1. 把 [Simple R2 Share 的 GitHub 儲存庫](https://github.com/jim60105/simple-r2-share) fork 到自己的 GitHub 帳號。
2. 在控制台前往 **Workers & Pages** > **Create application** > **From Git repository** > **Continue with GitHub**。

   {{<image url="pages-create-from-git.webp" alt="Workers & Pages 頁面，依序標出左側選單的 Workers & Pages、Create application 按鈕、From Git repository 選單，以及 Continue with GitHub" />}}

3. 在這裡我使用的是 legacy Pages workflow，點上方的小字「Continue to Pages」，再選擇「Import an existing Git repository」。

   {{<image url="pages-legacy-workflow.webp" alt="選擇 GitHub 儲存庫的頁面，箭頭指向上方「Need to use the legacy Pages workflow? Continue to Pages」的連結" />}}

   {{<image url="pages-import-git-repository.webp" alt="Pages 的 Get started 頁面，箭頭指向 Import an existing Git repository 旁的 Get started 按鈕" />}}

4. Framework preset 選 *None*，**Build command** 填 `npm run build`，**Build output directory** 填 `public`。
5. 儲存並部署。

{% <alert note={true}> %}
第一次部署完成後，開啟分享頁會看到錯誤頁。這是正常現象，因為專案還沒有綁定儲存桶。完成下一節的設定並重新部署後，分享頁就能正常運作。
{% </alert> %}

想跳過 Git 整合的話，也可以在本機建置，再用 Wrangler 直接上傳。

```sh
npm ci
npm run build
npx wrangler pages project create <project-name> --production-branch master
npx wrangler pages deploy public --project-name <project-name>
```

Wrangler 會警告 `wrangler.toml` 缺少 `pages_build_output_dir` 欄位。我刻意省略這個欄位，原因在下一節說明。

### 設定 R2 綁定與環境變數

在 **Workers & Pages** 選擇剛建立的 Pages 專案，進入 **Settings** 後，有三個地方要設定。

1. **Bindings** > **Add** > **R2 bucket**，變數名稱填 `BUCKET`，再選取儲存桶。**這個名稱寫死在程式裡，必須照抄。**
2. **Variables and Secrets** > **Add**，把 `R2_PUBLIC_BASE_URL` 和需要的選填變數新增為純文字變數。
3. **Runtime** > **Compatibility date**，設成 `2026-10-23` 或更舊的最近日期。

變數一覽如下：

| 設定項目 | 必填 | 說明 |
| --- | --- | --- |
| `R2_PUBLIC_BASE_URL` | 是 | 儲存桶的公開網址。未設定或格式錯誤時，所有請求都會回傳錯誤頁 |
| `ACCESS_TEAM_DOMAIN` | 用管理頁時必填 | Zero Trust 的 team domain，格式是 `<team-name>.cloudflareaccess.com` |
| `ACCESS_AUD` | 用管理頁時必填 | 保護管理頁的 Access 應用程式的 AUD tag |
| `ENABLE_ZIP_DOWNLOAD` | 否 | 只有完全等於 `"true"` 才開啟打包下載，`"TRUE"` 和 `"1"` 都不算。預設關閉 |
| `README_IMAGE_DOMAINS` | 否 | README 允許載入外部圖片的網域，以半形逗號分隔。留空時阻擋所有外部圖片，子網域要逐一列出 |
| `SHARE_RULES_KEY` | 否 | 規則檔的物件鍵值，預設為 `.r2-share-rules` |
| `BRAND_NAME` | 否 | 左上角的品牌文字，也是頁面標題的後綴，預設為 `SIMPLE R2 SHARE` |
| `BRAND_URL` | 否 | 點擊品牌文字時前往的連結，留空就不設連結 |
| `FOOTER_HTML` | 否 | 一行不經跳脫、直接輸出在頁尾的 HTML，上限 5 KB |

設定時有幾個地方容易漏掉。**Production 與 Preview 是兩套獨立的設定。** 若開啟了預覽部署，兩邊都要填寫，預覽環境才能正常顯示頁面。**綁定與變數的異動要到下一次部署才會生效**，修改後請到 **Deployments** 重新執行最新一次部署，或推送一個新的 commit。

{% <alert warning={true}> %}
Git 儲存庫裡的 `wrangler.toml` 只供本機開發使用，請讓它維持現狀，別替它補上 `pages_build_output_dir`。

依照 [Configuration · Cloudflare Pages docs][pagescfg] 的說明，加上這個欄位後，設定檔會取代控制台，成為專案設定的來源，檔案裡的佔位數值也會被部署到線上。

[pagescfg]: https://developers.cloudflare.com/pages/functions/wrangler-configuration/
{% </alert> %}

重新部署之後，隨意開啟一個 `/s/` 底下的網址，例如 `/s/abc/`，應該會看到「Share not found」的 404 頁。這表示函式已經能讀取儲存桶，只是儲存桶裡還沒有規則檔。若看到的仍然是一般錯誤頁，請回頭檢查綁定名稱和 `R2_PUBLIC_BASE_URL`。

### 用 Cloudflare Access 保護管理頁

管理頁位於 `/admin/`。伺服器處理每一次管理 API 請求時，都會驗證 Cloudflare Access 的 token，所以管理頁必須放在 Access 應用程式後面才能運作。若 `ACCESS_TEAM_DOMAIN` 與 `ACCESS_AUD` 沒有設定，管理 API 對所有請求一律回傳 `403`。

建立 Access 應用程式的方式可以參考 [Publish a self-hosted application to the Internet · Cloudflare One docs][selfhosted]，步驟如下。

1. 在 Cloudflare 控制台前往 **Zero Trust** > **Access controls** > **Applications**，按 **Create new application**，再選 **Self-hosted and private**。
2. 按 **Add public hostname**，替站點使用的每一個主機名稱加入公開主機名稱與路徑，包括自訂網域、`<project>.pages.dev`，以及預覽部署用的 `*.<project>.pages.dev`。每個主機名稱都要加入 `admin`、`admin/*` 與 `api/admin/*` 三條路徑。

   {{<image url="access-public-hostnames.webp" alt="Access 應用程式的公開主機名稱設定，自訂網域、pages.dev 與萬用字元子網域的 pages.dev 各有 admin、admin/* 與 api/admin/* 三條路徑" />}}

3. 在 **Access policies** 選擇既有的政策，或建立一條新政策。Access 應用程式預設拒絕所有人，所以這裡需要一條 **Allow** 政策，只放行可以編輯規則的人，例如列出自己的電子郵件地址。
4. 選擇要啟用的身分識別提供者（identity provider）。若只啟用一個，可以打開 **Apply instant authentication**，讓瀏覽器略過 Access 的登入頁，直接導向那個提供者。
5. 視需要調整 **Session Duration**，也就是登入狀態的有效期限，然後按 **Create**。
6. 建立完成後回到 **Applications** 清單，按這個應用程式的 **Edit**，再從 **Additional settings** 複製 **Application Audience (AUD) Tag**。做法見 [Validate JWTs · Cloudflare One docs][audtag]。
7. 回到 Pages 專案，在 Production 與 Preview 的變數裡設定 `ACCESS_TEAM_DOMAIN` 與 `ACCESS_AUD`，然後重新部署。

{% <alert warning={true}> %}
第二步最容易出錯。如果漏掉 `<project>.pages.dev`，訪客開啟那個網域上的 `/admin/` 時就能略過 Access 登入。由於 API 仍然會回傳 `403`，即使規則檔仍然只有通過驗證的人能修改，但管理頁本身會公開給訪客。
{% </alert> %}

值得一提的是，Access 驗證通過的身分只用來判斷這個請求能否使用站點本身的 R2 綁定。管理 API 能寫入的物件也只有規則檔，所以 Access 的身分並不會轉換成 R2 權限。

驗證時，先開啟 `https://<site-domain>/admin/`，瀏覽器應該會被導向 Access 的登入頁，登入後就能看到資料夾樹。接著開一個無痕視窗連到 `https://<project>.pages.dev/api/admin/rules`，Access 應該會要求登入；沒有帶著有效 token 的請求只會得到 `403`。

### 撰寫規則檔

規則檔是儲存桶根目錄下的一個 UTF-8 純文字物件，預設名稱是 `.r2-share-rules`。平常在管理頁點按鈕就能維護規則檔。這一節說明它的語法，供手寫規則時參考。

規則檔的語法和 `.gitignore` 相似，邏輯則相反。`.gitignore` 列出要忽略的檔案，這份規則檔列出要分享的資料夾，只有被規則允許的資料夾才會分享。以 `!` 開頭的規則用來排除路徑。

```
# 只分享這個資料夾，它底下所有層級的檔案顯示在同一頁
releases/project-a/

# 分享 project-b，它的每一層子資料夾也各自有分享頁
releases/project-b/**

# 把 project-b/private 連同裡面的內容從所有頁面和 ZIP 隱藏
!releases/project-b/private/
```

套用這份規則後，`releases/project-a` 有分享頁，`releases/project-a/docs` 則會回傳 `404`，因為精確規則只替資料夾本身產生頁面，子資料夾的內容會一起顯示在同一頁。`releases/project-a2` 也會回傳 `404`，因為規則以完整的路徑片段比對，`project-a` 只符合名稱完全相同的資料夾。`releases/project-b` 和 `releases/project-b/sub` 都有分享頁，兩頁都會隱藏 `private/` 底下的檔案。

規則檔有四個地方和 `.gitignore` 的習慣不同。

- 所有規則都以儲存桶根目錄為基準。`*.tmp` 只會比對根目錄下的 `.tmp` 物件，要比對任意深度的檔案，請寫成 `**/*.tmp`。
- 同一個路徑符合多條規則時，以最後一條為準。
- 資料夾一旦被排除，它底下的內容就會一直保持排除，後面的規則也改變不了。
- 儲存桶根目錄本身永遠不能分享。

規則檔採用 fail closed 的設計，只要有任何一行無法解析，整份檔案就會被視為無效，所有分享頁都會回傳 `404`。下面這些情況都會讓整份規則檔失效。

- 某一行的行首有空白。
- 路徑裡有 `a//b` 這種連續斜線。
- 路徑包含 `.` 或 `..` 片段。
- `[...]` 沒有閉合（`[abc]`、`[a-z]` 這類寫法用來比對集合中的任一字元）。
- 規則檔超過 64 KiB。

我讓整份檔案一起失效，是為了避免誤公開資料夾。如果程式只略過錯誤的那一行，而那一行剛好是排除規則，原本要隱藏的資料夾就會被公開。

規則檔不存在時，結果和規則檔失效相同，站點會讓所有分享頁回傳 `404`。

規則檔失效時，訪客只會看到 `404` 頁，看不到失效的原因。要找出是哪一行出錯，請查看 Functions 日誌。程式會把錯誤原因和行號寫進日誌，格式是 `share rules are invalid: line N: …`。

手寫的規則檔可以用 Wrangler 上傳。

```sh
npx wrangler r2 object put <bucket-name>/.r2-share-rules --file ./r2-share-rules.txt --remote
```

{% <alert warning={true}> %}
同時使用手寫規則和管理頁時要注意，管理頁存檔時會用固定、排序過的格式重寫整份規則檔。`!**/*.tmp` 這類萬用字元規則，以及結尾沒有 `/` 的規則，管理頁的按鈕無法表示。這些規則會列在警告區，並在下次存檔時被移除。
{% </alert> %}

### 產生短網址

最方便的做法是在管理頁按下已分享資料夾旁邊的複製按鈕。如果沒有設定管理頁，或是正在本機開發，可以用 Git 儲存庫附的指令算出短網址。

```sh
npm run share-url -- releases/project-a https://share.example.com
# → https://share.example.com/s/hxR19djQFNp3SS7mNmos88qd/
```

第二個參數是站點的網址，省略時預設為 `http://localhost:8788`。

token 的算法如下。程式先把資料夾路徑編碼成 UTF-8 位元組，再和 xorshift32 產生的遮罩做 XOR，最後把結果編碼成 Base58。遮罩的種子是一個寫在程式裡的公開常數，再混入路徑的位元組長度，所以同一個路徑永遠會算出同一個 token，伺服器做一次相同的運算就能還原路徑。路徑長度上限是 1,024 個位元組，與 R2 物件鍵值的上限相同。

這個指令只負責計算網址，規則由站點在請求時檢查。規則檔分享了那個資料夾之後，算出來的網址才打得開；在那之前，這個網址和其他無效網址一樣會回傳 `404`。

### 上傳與更新檔案

R2 的資料夾只是物件鍵值裡以 `/` 分隔的前綴。把檔案上傳到 `releases/project-a/` 這個前綴底下，它就會出現在 `releases/project-a` 的分享頁上。

```sh
npx wrangler r2 object put <bucket-name>/releases/project-a/plugin.zip --file ./plugin.zip --remote
npx wrangler r2 object put <bucket-name>/releases/project-a/README.md --file ./README.md --remote
```

檔案多的時候，我會改用 rclone 這類 S3 相容工具，把整個資料夾同步上去。

分享頁的檔案樹依照鍵值的層級展開，顯示方式如下。

- 每一層先列資料夾，再列檔案。
- 名稱裡的數字依數值大小排序，所以 `v2` 會排在 `v10` 前面。
- 資料夾底下必須有可見的檔案，才會出現在樹上。

分享根目錄下的 README 會渲染在檔案列表下方，處理規則如下。

- README 的檔名可以是 `README.md` 或 `.README.md`。
- 超過 64 KiB 的 README 會被略過。
- README 裡以相對路徑引用的圖片會指向儲存桶的公開網址，所以把圖片和 README 放在同一個資料夾，圖片就能正常顯示。
- 要在 README 裡顯示外部圖片，必須先把圖片的網域加進 `README_IMAGE_DOMAINS`。

更新檔案和修改規則都會立即生效，站點不必重新部署。分享頁的回應帶有 `Cache-Control: no-store`，上傳完成後，重新整理頁面就能看到新內容。

### 本機開發

想修改程式，或先在本機試跑的話，流程如下。

```sh
npm ci
npm run build   # 下載字型到 public/fonts/，打包管理頁到 public/admin/
npm run dev     # wrangler pages dev，網址是 http://localhost:8788
```

`npm run dev` 使用的是模擬的本機 R2 儲存桶，資料存放在 `.wrangler/state/`，儲存桶名稱取自 `wrangler.toml` 的 `bucket_name`。把前面指令裡的 `--remote` 換成 `--local`，就能把測試資料寫進本機儲存桶。

```sh
npx wrangler r2 object put your-bucket-name/.r2-share-rules --file ./rules.txt --local
npx wrangler r2 object put your-bucket-name/releases/project-a/README.md --file ./README.md --local
npm run share-url -- releases/project-a
```

`wrangler.toml` 裡的綁定與 `[vars]` 是佔位數值，請保持原樣。要在本機覆寫變數時，請在同一個目錄建立 `.dev.vars`，例如寫入 `ENABLE_ZIP_DOWNLOAD="true"`。這個檔案已經列在 `.gitignore`。

本機有兩個行為和線上不同。本機儲存桶只存在於模擬環境，所以檔案連結和 README 圖片仍然指向 `R2_PUBLIC_BASE_URL`。本機也沒有 Cloudflare Access，所以管理 API 一律回傳 `403`。我刻意讓這項檢查始終開啟，在本機請改用 `npm run share-url` 取得分享連結。

修改程式後，可以執行 `npm test` 與 `npm run typecheck`。改到 `src/admin/` 時要重新執行 `npm run build`，管理頁才會更新。

### 成本與限制

先算 R2 的操作次數。開一次分享頁，函式會讀一次規則檔、列一次資料夾、讀一次 README，合計 1 次 Class A 與 2 次 Class B。`list()` 每次最多回傳 1,000 個物件，超過就要多列一頁，每多一頁多 1 次 Class A。使用者點擊檔案連結時，會直接從儲存桶的公開網址下載，每次下載算一次 Class B 讀取。以每月 100 萬次 Class A 的免費額度計算，一般大小的資料夾每月可以承受約 100 萬次頁面瀏覽，平均每天 3 萬多次。

分享頁每次瀏覽都會重新讀取規則檔、重新列出資料夾，中間沒有快取。這樣做的好處是{% <cg> %}上傳檔案或修改規則後立刻生效{% </cg> %}，代價是{% <cr> %}Class A 次數會隨瀏覽次數一比一成長{% </cr> %}。若站點的流量接近免費額度，就需要自行在前面加上快取層，目前的程式沒有內建這個選項。

Workers 這邊，Pages Functions 的請求計入 Workers Free 每日 10 萬次的請求上限。分享頁、ZIP 下載和管理 API 都會計入，靜態的樣式與字型則不計入。照上面的估算，R2 的 Class A 額度會比這個上限更早用完。

ZIP 打包下載是限制最多的功能。打包一份 ZIP 時，程式要對每個檔案各發出一次 R2 讀取請求。程式把單次打包的 R2 呼叫上限定在 900 次，超過上限的資料夾會在送出任何資料之前回傳錯誤頁。CPU 時間的限制通常會更早遇到，前面提過，免費方案下大約只能打包幾 MB。實際的上限需要部署後自己測試，可以準備 1 MB、5 MB、20 MB 這幾種大小遞增的測試資料夾，一邊下載，一邊觀察日誌。

```sh
npx wrangler pages deployment tail --project-name <project-name> --format pretty
```

超過 CPU 限制的請求會在日誌裡記錄為 `exceededCpu`，瀏覽器端則會看到下載中斷或 Cloudflare 的 1102 錯誤。如果測出來的上限不夠用，請把 `ENABLE_ZIP_DOWNLOAD` 關掉，或升級到 Workers Paid 方案。

## 搬家之後

Nextcloud 下線之後，我要維護的東西只剩下分享的檔案本身，以及透過管理頁編輯的規則檔。我不必再替那台 Nextcloud 升級，伺服器和執行環境往後的安全性更新也都交給 Cloudflare 處理。換成雲原生的架構之後，這個困擾我多年的維護負擔總算卸下了。

Simple R2 Share 以 AGPL-3.0 授權開源。有任何改進的建議，歡迎到 GitHub 開 issue，或是在下方的 Fediverse 留言板和我交流喔！

[repo]: https://github.com/jim60105/simple-r2-share
[nc65754]: https://github.com/nextcloud/server/issues/65754
[nics]: https://www.nics.nat.gov.tw/core_business/information_security_information_sharing/Vulnerability_Alert_Announcements/5c4e9af1-4275-44ef-a277-c692786b5a2c/
[certeu]: https://cert.europa.eu/publications/security-advisories/2026-018
[wlimits]: https://developers.cloudflare.com/workers/platform/limits/
[public]: https://developers.cloudflare.com/r2/buckets/public-buckets/
[r2pricing]: https://developers.cloudflare.com/r2/pricing/
[selfhosted]: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/
[audtag]: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/#get-your-aud-tag
