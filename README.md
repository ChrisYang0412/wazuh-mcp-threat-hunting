## Wazuh MCP Threat Hunting（期末專題實作）
## 一、確認 Wazuh 服務狀態
````md



請先確認 Wazuh 相關服務皆已啟動：

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
````

若尚未啟動，請執行：

```bash
sudo systemctl start wazuh-manager wazuh-indexer wazuh-dashboard
```

---

## 二、取得 Wazuh API 與 Indexer 帳密

### 1. 找出安裝時產生的檔案

```bash
sudo find / -name wazuh-install-files.tar 2>/dev/null
```

### 2. 解出帳密資訊

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

請記下以下資訊：

* api_username
* api_password
* indexer_username
* indexer_password

### 3. 取得本機 IP 位址

```bash
hostname -I
```

---

## 三、MCP Server（Rust）建置

### 1. Clone 專案

```bash
git clone https://github.com/ChrisYang0412/wazuh-mcp-threat-hunting.git
cd wazuh-mcp-threat-hunting
```

### 2. 建置專案

```bash
cargo build
```

### 3. 啟動 MCP Server

```bash
cargo run
```

若出現以下訊息，代表 MCP Server 啟動成功：

```text
Starting Wazuh MCP Server...
Using stdio transport
```

---

## 四、ChatBox（MCP Host）安裝與設定

### 1. 下載 ChatBox

官方網站：[https://chatboxai.app/](https://chatboxai.app/)

Linux 使用者請下載 AppImage，並執行：

```bash
chmod +x Chatbox-*.AppImage
./Chatbox-*.AppImage
```

---

### 2. 取得免費 AI API Key（OpenRouter）

* 前往：[https://openrouter.ai/](https://openrouter.ai/)
* 建立並取得 API Key（免費）

---

### 3. 設定 ChatBox AI 模型

* Provider：OpenRouter
* 貼上 API Key
* 模型請選擇 **具備工具能力（🔧）的模型**

---

## 五、設定 Wazuh MCP

### 1. ChatBox → Settings → MCP → 新增 MCP Server

* Type：Local (stdio)
* Command：

```text
/home/你的帳號/wazuh-mcp-threat-hunting/target/debug/mcp-server-wazuh
```

### 2. 設定環境變數

```env
WAZUH_API_URL=https://127.0.0.1:55000
WAZUH_API_USERNAME=wazuh-wui
WAZUH_API_PASSWORD=你的_API_密碼
WAZUH_VERIFY_SSL=false
```

### 3. 點擊 Test，看到 Tools 清單即代表設定成功

---

## 六、實際操作與展示

完成設定後，即可在 ChatBox 中直接以自然語言進行查詢，例如：

* 列出目前所有 Wazuh agents 狀態
* 查詢目前 critical vulnerabilities
* 查詢 Wazuh cluster health
* 查看近期是否有異常事件

AI 將透過 MCP Server 呼叫 Wazuh API 並回傳結果。
<img width="1646" height="934" alt="螢幕擷取畫面 2026-01-14 211612" src="https://github.com/user-attachments/assets/9ea9f114-44dd-4b53-aa9b-0df922f0e980" />

---

## 專題成果

* 成功整合 Wazuh 與 MCP
* 透過 AI 協助資安監控與威脅獵捕
* 不依賴 Docker、不使用 Claude
* 可實際部署於 VM 與內網環境中

```
```


