# cord-v2-lfs-part4（CORD-v2，Git LFS 版，第 4／4 個）

這個 repo 放：`train-00003-of-00004-2d0cd200555ed7fd.parquet`，共 455.6 MB。

Hugging Face 資料集 [naver-clova-ix/cord-v2](https://huggingface.co/datasets/naver-clova-ix/cord-v2) 的完整複本，整份 2,307,285,347 bytes。原始的 parquet 檔都在 2 GB 以內，所以**不切分割檔**，每個檔案原樣用 [Git LFS](https://git-lfs.com/) 儲存，分散在 4 個 repo。要完整資料，4 個都要下載。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 收據照片轉結構化欄位 |
| 訓練步驟 | ⑤ SFT |
| 規模 | 1,000 張 |
| 用到的訓練框架 | NeMo AutoModel |
| 授權 | CC BY 4.0 |

授權是 2026-12-17 從資料集頁面查的。原作者的說明在 `cord-v2/README.md`（Hugging Face 上的 dataset card，原樣保留，放在 lfs-part1）。

## 來源

[naver-clova-ix/cord-v2](https://huggingface.co/datasets/naver-clova-ix/cord-v2)，revision `7f0115a4b758a71d6473b8d085751692da2fef98`，2026-12-18 下載，收錄 8 個檔案，內容沒有修改。每個檔案都核對過：Git LFS 檔案的 SHA-256、其他小檔案的 git blob SHA-1，都和 Hugging Face 公布的值相同。沒有收錄 Hugging Face 的 `.gitattributes`（Hugging Face 端的 Git LFS 設定）；這裡的 `.gitattributes` 是本 repo 自己的，讓 `*.parquet` 走 Git LFS。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [lfs-part1](https://github.com/chihyu-wang-tsmc/cord-v2-lfs-part1) | `README.md`、`dataset_infos.json`、`train-00000-of-00004-b4aaeceff1d90ecb.parquet` | 490.2 MB |
| [lfs-part2](https://github.com/chihyu-wang-tsmc/cord-v2-lfs-part2) | `train-00001-of-00004-7dbbe248962764c5.parquet`、`test-00000-of-00001-9c204eb3f4e11791.parquet` | 675.6 MB |
| [lfs-part3](https://github.com/chihyu-wang-tsmc/cord-v2-lfs-part3) | `train-00002-of-00004-688fe1305a55e5cc.parquet`、`validation-00000-of-00001-cc3c5779fe22e8ca.parquet` | 685.9 MB |
| [lfs-part4](https://github.com/chihyu-wang-tsmc/cord-v2-lfs-part4) | `train-00003-of-00004-2d0cd200555ed7fd.parquet` | 455.6 MB |

## 收錄範圍

| 檔案（`cord-v2/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 27 | lfs-part1 |
| `data/test-00000-of-00001-9c204eb3f4e11791.parquet` | 234,202,795 | lfs-part2 |
| `data/train-00000-of-00004-b4aaeceff1d90ecb.parquet` | 490,224,630 | lfs-part1 |
| `data/train-00001-of-00004-7dbbe248962764c5.parquet` | 441,418,432 | lfs-part2 |
| `data/train-00002-of-00004-688fe1305a55e5cc.parquet` | 443,802,181 | lfs-part3 |
| `data/train-00003-of-00004-2d0cd200555ed7fd.parquet` | 455,555,434 | lfs-part4 |
| `data/validation-00000-of-00001-cc3c5779fe22e8ca.parquet` | 242,080,800 | lfs-part3 |
| `dataset_infos.json` | 1,048 | lfs-part1 |

每個 repo 另外都有 `MANIFEST.tsv`（每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址）和 `SHA256SUMS`。

## 還原

需要先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來的 parquet 只會是一百多 bytes 的指標檔。

```bash
git lfs install
for i in 1 2 3 4; do git clone https://github.com/chihyu-wang-tsmc/cord-v2-lfs-part$i.git; done
mkdir -p cord-v2-full
for i in 1 2 3 4; do cp -r cord-v2-lfs-part$i/cord-v2 cord-v2-full/; done
cp cord-v2-lfs-part1/SHA256SUMS cord-v2-full/
cd cord-v2-full && sha256sum -c SHA256SUMS
```

合併後的 `cord-v2/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./cord-v2")` 讀。
