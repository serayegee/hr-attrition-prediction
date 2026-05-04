# Employee Attrition Prediction (İşten Ayrılma Tahmini)

Bu proje, insan kaynakları verilerini kullanarak çalışanların işten ayrılma (attrition) olasılığını tahmin etmeyi amaçlayan bir makine öğrenmesi çalışmasıdır.

## 📌 Proje Amacı
Çalışanların işten ayrılma riskini önceden tahmin ederek:
- Şirketlerin çalışan kaybını azaltmasına yardımcı olmak
- İnsan kaynakları stratejilerini veri odaklı hale getirmek

## 📊 Kullanılan Veri Seti
IBM HR Analytics Employee Attrition veri seti kullanılmıştır.

## ⚙️ Kullanılan Teknolojiler
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Imbalanced-learn (SMOTE)

## 🔍 Proje Adımları

### 1. Veri Analizi (EDA)
- Veri seti incelendi (info, eksik veri kontrolü)
- Sabit ve anlamsız sütunlar kaldırıldı
- Korelasyon analizi yapıldı
- Histogram ve scatter plot görselleştirmeleri oluşturuldu

### 2. Feature Engineering
Yeni özellikler üretildi:
- IncomePerExperience
- PromotionGap
- ManagerYearsRatio
- SatisfactionScore
- WorkLifeFlag
- SalaryGrowthSpeed vb.

### 3. Veri Ön İşleme
- One-Hot Encoding (Nominal veriler)
- Ordinal Encoding
- StandardScaler / MinMaxScaler
- Train-Test Split (%80 - %20)

### 4. Dengesiz Veri Problemi
- SMOTE kullanılarak veri dengelendi

### 5. Feature Selection
- Korelasyon analizi
- SelectKBest (F-Score)
- Mutual Information
- Tüm yöntemlerin ortalaması alınarak en önemli feature’lar seçildi

### 6. Kullanılan Modeller
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

### 7. Model Optimizasyonu
- GridSearchCV
- RandomizedSearchCV
- Cross Validation (StratifiedKFold)

### 8. Model Değerlendirme
- Accuracy
- F1 Score
- ROC AUC
- Confusion Matrix
- ROC Curve

### 9. Model Yorumlama
- SHAP analizi ile feature importance incelendi

## 📈 Sonuçlar
Farklı modeller karşılaştırılmış ve en iyi performans gösteren model belirlenmiştir.

## 🚀 Nasıl Çalıştırılır?
1. Gerekli kütüphaneleri yükleyin:

pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap imbalanced-learn


2. Notebook'u çalıştırın:

jupyter notebook
