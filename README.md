# Dataset Proyek 3 — TokenScope v3.2 Dual

Repositori ini berisi dataset untuk pemodelan pasar kripto pada 100 pasangan perdagangan USDT. Data harga dan volume OHLCV tersedia pada interval 1 jam dan 4 jam, masing-masing dalam satu file Parquet per pasangan. Repositori juga memuat data futures, indikator makro, berita, sentimen FinBERT, metrik DEX, dan hasil evaluasi model.

## Struktur dataset

Data utama berada di [`tokenscope_ml_data_v3_2_dual_100coins/v3_2_dual/`](tokenscope_ml_data_v3_2_dual_100coins/v3_2_dual/).

| Folder | Format | Isi |
| --- | --- | --- |
| `ohlcv_1h/` | Parquet | Harga pembukaan, tertinggi, terendah, penutupan, dan volume per jam untuk 100 pasangan. |
| `ohlcv_4h/` | Parquet | Data OHLCV per 4 jam untuk 100 pasangan. |
| `futures/` | Parquet | Funding rate dan premium index 4 jam. |
| `macro/` | Parquet | Indikator harian S&P 500, QQQ, DXY, VIX, dan emas. |
| `news_v3_2/` | JSON | Berita historis 2021–2026, pembaruan berita, dan kumpulan berita per sumber. |
| `cache/` | Parquet | Skor sentimen FinBERT berdasarkan `text_hash`. |
| `onchain/` | JSON | Metrik DexScreener seperti harga, likuiditas, volume, dan jumlah transaksi. |

File [`ablation_metrics.csv`](ablation_metrics.csv) merangkum evaluasi model per algoritme dan set fitur. Kolomnya mencakup jumlah sampel, accuracy, F1, dan ROC AUC.

## Membaca data dengan Python

Jalankan perintah ini dari folder repositori.

```bash
python -m pip install pandas pyarrow
```

Contoh ini membaca lima kolom OHLCV utama beserta waktu UTC untuk BTC/USDT pada interval 1 jam.

```python
from pathlib import Path

import pandas as pd

root = Path("tokenscope_ml_data_v3_2_dual_100coins") / "v3_2_dual"
prices = pd.read_parquet(
    root / "ohlcv_1h" / "btcusdt_1h_cleaned.parquet",
    columns=["timestamp_utc", "open", "high", "low", "close", "volume"],
)
metrics = pd.read_csv("ablation_metrics.csv")

print(prices.head())
print(metrics[["algorithm", "feature_set", "accuracy", "f1_score", "roc_auc"]])
```

Untuk interval 4 jam, gunakan `ohlcv_4h/btcusdt_4h_cleaned.parquet`.
