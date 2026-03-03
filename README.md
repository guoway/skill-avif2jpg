# avif2jpg

把 `.avif` 圖片轉換成 `.jpg` 的 CLI 程式。

## 安裝

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 用法

```bash
python3 avif2jpg.py <folder_path>
python3 avif2jpg.py <file1.avif> <file2.avif>
python3 avif2jpg.py <folder_path> --recursive
```

## 輸出規則

- 輸入是資料夾：輸出到同層的兄弟資料夾 `<原資料夾名>_jpg`
  - 例如：`/data/photos` -> `/data/photos_jpg`
- 輸入是檔案：輸出在同一層，副檔名改為 `.jpg`
  - 例如：`/data/a.avif` -> `/data/a.jpg`

## 參數

- `--quality`：JPEG 品質（1-100，預設 92）
- `--overwrite`：覆寫既有輸出檔
- `--recursive`：遞迴掃描資料夾內的 `.avif` 檔案
