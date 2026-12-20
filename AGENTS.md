# Aturan proyek CropBatch.ai

- Monorepo dikembangkan di laptop Windows dengan RAM 8 GB.
- Jangan jalankan PyTorch atau DINOv3 secara lokal. Gunakan Google Colab untuk eksperimen AI.
- Jangan build Docker secara lokal. Build image direncanakan melalui CI/CD ke Azure Container Apps.
- Jalankan frontend dan backend secara terpisah dari direktori masing-masing.
- Simpan dataset LookBench di luar folder repositori.
