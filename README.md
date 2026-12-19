# Klavye sesinden harf tahmin eden iki küçük model

"Klavyeniz Sizi Ele Veriyor" videosunda eğitilen iki modelin ağırlıkları. Video: (yayınlanınca eklenecek) · Kanal: Kadir Aktaş

Modelleri iki yapay zekâ ajanı aynı görevle, kendi araçlarında eğitti: Claude Fable 5.2 (Claude Code) ve GPT Astra 6.3 (Codex). Veri: aynı MacBook Air'in kendi mikrofonuyla kaydedilmiş 1.756 tuş basışı (1.095 eğitim, 661 sınav).

## Dosyalar
- `fable-modeli/model.pt`: Fable 5.2'nin eğittiği model (PyTorch). `olcum.json`: modelin kendi ölçümü.
- `gpt-modeli/model-tur1.npz`, `model-tur2.npz`: Astra 6.3'ün eğittiği model, 1. ve 2. eğitim turu (NumPy).

## Sonuçlar (videodan)
- Kendi ölçümleri: Fable modeli %96, GPT modeli %80.
- Başka gün, yeni kayıtta (131 tuş): %48 ve %56.
- 2. eğitim turu, 44 tuşluk temiz test: ilk tahmin %82 / %66, ilk 3 tahmin %89 / %77 (şans %2,3).
- Yalnız klavye sesiyle 62 kelimeden 6 / 2; harf adayları dil modeline verilince Opus 4.8 40, GPT 48 kelimeyi ilk tahminde buldu.

## Sınırlar
Modeller yalnız bu tek klavye ve odaya göre eğitildi; başka klavye, mikrofon ya da ortamda çalışması beklenmez. Eğitim ve tahmin kodu paylaşılmadı; amaç sonucu göstermek, tarif vermek değil.

## Lisans
CC BY 4.0
