# 🔄 Customer Churn Prediction System

## Proje Tanımı
Bir şirketin müşterilerinin ayrılıp ayrılmayacağını (churn) 
önceden tahmin eden TensorFlow tabanlı bir sınıflandırma sistemi.

## 📊 Model Sonuçları
- **Test Accuracy:** %81.33
- **Yüksek riskli müşteri tespiti:** %91.84 olasılıkla churn tahmini

## 📁 Dosya Yapısı
```
tensorflow_churn_prediction.ipynb
```

## 🛠️ Kullanılan Teknolojiler
- **TensorFlow/Keras** → Sinir ağı kurma ve eğitme
- **NumPy** → Sentetik veri üretimi
- **Scikit-learn** → Train/Validation/Test ayırma

## 📌 Sistem Akışı
1. NumPy ile 1000 müşteri verisi üretildi
2. %70 train / %15 validation / %15 test olarak ayrıldı
3. 3 katmanlı Dense sinir ağı kuruldu
4. 50 epoch eğitim yapıldı
5. Yeni müşteri için churn tahmini yapıldı