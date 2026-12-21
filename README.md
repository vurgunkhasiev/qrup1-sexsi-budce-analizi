# Şəxsi büdcə analizi · Qrup 1

Qarabağ Universiteti · Biznes və İqtisadiyyat fakültəsi
Rəqəmsal Texnologiyalar və Proqramlaşdırma · Payız 2026 · Müəllim: Dr Huseyn Mammadov

**Repo:** https://github.com/vurgunkhasiev/qrup1-sexsi-budce-analizi

**Sual:** Xərclərim hansı kateqoriyalara gedir, limiti harada aşıram və həftə sonu gündəlik xərc nə qədər artır? Gündəlik xərci "həftə sonudur?" əlamətindən proqnozlaşdırmaq olarmı?

## Komanda

| Üzv | Hissə | GitHub |
|---|---|---|
| Vurğun Xasiyev (lider) | Giriş, 5. Model, 6. Excel hesabatı və yekun | [@vurgunkhasiev](https://github.com/vurgunkhasiev) |
| Polad Hacıyev | 1. İdxal və yoxlama, 2. Təmizləmə | [@haciyevpolad373](https://github.com/haciyevpolad373) |
| Nurgün Həsənli | 3. Təhlil (kateqoriya, ay, həftə içi / həftə sonu) | [@nurgunhsn](https://github.com/nurgunhsn) |
| Elmir Osmanlı | 3c. limit_yoxla funksiyası | [@elmirosmanli2009-hash](https://github.com/elmirosmanli2009-hash) |
| Hidayət Mahmudov | 4. Qrafiklər (Qrafik 1–6) | [@Hidayet790](https://github.com/Hidayet790) |

## Fayllar

| Fayl | Nədir |
|---|---|
| `qrup1_xercler.csv` | Orijinal verilən (dəyişdirilmir) |
| `qrup1_budce_analizi.ipynb` | Notebook: kod, izah və nəticələr |
| `Qrup1_Hesabat.pdf` | Hesabat (21 səhifə): qısa xülasə, kod, nəticələr və kod izahları |
| `outputs/qrup1_xercler_temiz.csv` | Təmizlənmiş verilən |
| `outputs/qrup1_hesabat.xlsx` | Excel hesabatı (3 vərəq): Təmiz məlumat, Kateqoriya xülasəsi, Aylıq xərc |
| `outputs/q1_kateqoriya.png` … `q6_model.png` | 6 qrafik |
| `requirements.txt` | Lazım olan kitabxanalar |

## İşlətmə qaydası

**Google Colab (tövsiyə olunur)**
1. `qrup1_budce_analizi.ipynb` faylını Colab-da açın (File → Upload notebook).
2. Sol paneldə Files → Upload ilə `qrup1_xercler.csv` faylını yükləyin.
3. Runtime → Run all. Nəticələr `outputs/` qovluğuna yazılır.

**Öz kompüterinizdə (Windows, PythonData qovluğu)**
```powershell
Set-Location "$HOME\PythonData"
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install notebook
.\.venv\Scripts\python.exe -m notebook qrup1_budce_analizi.ipynb
```
`qrup1_xercler.csv` notebook ilə eyni qovluqda olmalıdır. Notebook-u açmaq üçün `notebook` paketi lazımdır (bir dəfə quraşdırılır). Ən asan yol Colab-dır.

## Əsas nəticələr

- 3 ayda ümumi xərc 8 793.80 AZN. Ən böyük kateqoriya Qida (26.4%), ikinci Əyləncə (23.1%).
- Aylıq orta üzrə limit aşılan kateqoriyalar: Əyləncə, Geyim, Sağlamlıq.
- Həftə sonu orta gündəlik xərc 146.43 AZN, həftə içi 76.72 AZN (+90.9%).
- Model (ilk 70 gün təlim, son 21 gün test): MAE 57.78 AZN, baza MAE 73.05 AZN, R² = 0.225.

## AI istifadəsi

Notebook kodunun, izah mətnlərinin və hesabatın ilkin variantı AI köməkçisi (Claude, dekabr 2026) ilə hazırlanıb. Slaydlarda olmayan bir neçə əmri də AI təklif edib. Məqsəd vaxta qənaət etmək və kodun ilkin variantını hazırlamaq idi. Rəqəmlər notebook-un çıxışındandır. Hər üzv öz bölməsini yoxladıqdan sonra hesabatın 8-ci fəslindəki cədvəldə qeyd edir. Ətraflı: hesabat, Fəsil 8.
