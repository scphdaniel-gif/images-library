---
name: gen-image
description: 使用 Google Imagen API 根據文字提示生成圖片。當使用者想要生成、創建圖片時觸發。
disable-model-invocation: true
user-invocable: true
allowed-tools: Bash, Read, Write
argument-hint: [prompt] [--count N] [--size WxH] [--name filename]
---

# Image Generation Skill

使用 Google Imagen API 生成圖片。

## 使用方式

使用者會提供圖片描述（prompt），你需要呼叫 Google Imagen API 來生成圖片。

## 參數解析

從 `$ARGUMENTS` 中解析以下參數：
- **prompt**：圖片描述文字（必填，所有非旗標參數組成）
- **--count N**：生成圖片數量（預設 1，最多 4）
- **--size WxH**：圖片尺寸，不指定則使用預設值
- **--name filename**：輸出檔名（不含副檔名），預設使用時間戳

## 執行步驟

1. **解析參數**：從使用者輸入中提取 prompt 和可選參數。

2. **呼叫 API**：使用以下 curl 指令呼叫 Google Imagen API：

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${GOOGLE_API_KEY}" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{
    "instances": [{"prompt": "PROMPT_HERE"}],
    "parameters": {"sampleCount": COUNT}
  }'
```

其中 `GOOGLE_API_KEY` 從環境變數或專案根目錄的 `.env` 檔案讀取。

3. **處理回應**：API 回應包含 base64 編碼的圖片。提取 `predictions[].bytesBase64Encoded` 欄位。

4. **儲存圖片**：將 base64 資料解碼並存為 PNG 檔案到 `output/` 目錄。

```bash
# 讀取 .env
source /Users/xiaoye/DEV/images-library/.env 2>/dev/null

# 呼叫 API 並儲存
RESPONSE=$(curl -s "https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${GOOGLE_API_KEY}" \
  -H "Content-Type: application/json" \
  -X POST \
  -d "{\"instances\": [{\"prompt\": \"${PROMPT}\"}], \"parameters\": {\"sampleCount\": ${COUNT}}}")

# 提取並儲存每張圖片
echo "$RESPONSE" | python3 -c "
import json, base64, sys
data = json.load(sys.stdin)
if 'predictions' in data:
    for i, pred in enumerate(data['predictions']):
        img_data = base64.b64decode(pred['bytesBase64Encoded'])
        filename = f'${OUTPUT_DIR}/${FILENAME}_{i}.png' if ${COUNT} > 1 else f'${OUTPUT_DIR}/${FILENAME}.png'
        with open(filename, 'wb') as f:
            f.write(img_data)
        print(f'Saved: {filename}')
else:
    print('Error:', json.dumps(data, indent=2))
    sys.exit(1)
"
```

5. **回報結果**：告知使用者圖片已儲存的路徑，並使用 Read 工具顯示生成的圖片。

## 注意事項

- API key 從 `.env` 檔案的 `GOOGLE_API_KEY` 變數讀取
- Google Cloud 專案：`projects/575147247933`
- 輸出目錄：專案根目錄下的 `output/`
- 圖片格式：PNG
- 如果 API 回傳錯誤，顯示錯誤訊息給使用者
- 回覆使用者時請使用繁體中文
