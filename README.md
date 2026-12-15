# G.O.A.T. #8092 Yazılım: İlk Adım

Bu repo yazılım ekibinin ilk görevi için açıldı. Herkes `ogrenciler/` klasörüne kendi dosyasını ekleyecek ve bunu bir Pull Request (PR) ile gönderecek. Sezon boyunca robot kodunda da tam olarak bu yolla çalışacağız.

## 1. GitHub hesabı aç

1. https://github.com/signup adresinden hesap aç. Kullanıcı adı olarak sonradan utanmayacağın bir ad seç, CV'nde de kullanacaksın.
2. Kullanıcı adını WhatsApp grubuna yaz.
3. Takımdan bir davet e-postası gelecek. E-postadaki **Accept invitation** butonuna bas. Daveti kabul etmeden repoya bir şey gönderemezsin.

## 2. Git'i kur ve kendini tanıt

1. Git'i kur: https://git-scm.com/downloads (kurulumda hep Next).
2. Kod editörü olarak VS Code kur: https://code.visualstudio.com
3. VS Code'da **Terminal → New Terminal** ile terminali aç ve şunları yaz:

```
git config --global user.name "Adın Soyadın"
git config --global user.email "github-hesabindaki-mailin@ornek.com"
```

## 3. Repoyu indir ve kendi dalını aç

ZIP olarak indirme, ZIP ile indirilen projeden geri gönderim yapılamaz.

```
cd Desktop
git clone https://github.com/GOAT-8092/8092-ilk-adim.git
cd 8092-ilk-adim
git switch -c kullanici-adin
```

Dal adında Türkçe karakter ve boşluk kullanma.

## 4. Kendi dosyanı ekle

`ogrenciler/ornek.md` dosyasını kopyala, adını GitHub kullanıcı adınla değiştir (örneğin `ogrenciler/ahmetyilmaz.md`) ve içini doldur. Başkasının dosyasına dokunma.

## 5. Kaydet, gönder, PR aç

```
git add .
git commit -m "Ahmet Yılmaz eklendi"
git push -u origin kullanici-adin
```

Sonra repo sayfasına git, sarı şeritteki **Compare & pull request** butonuna bas ve **Create pull request** ile gönder. Mentorlar inceleyip onaylayınca dosyan ana dala eklenir.

Düzeltme istenirse yeni PR açma. Aynı dalda düzeltip tekrar `git add .`, `git commit`, `git push` yap, PR kendiliğinden güncellenir.

## Kurallar

- `main` dalına doğrudan gönderim kapalı. Her şey PR ile gelir.
- Takıldığın yerde saatlerce uğraşma, WhatsApp grubuna yaz. Hata mesajının ekran görüntüsünü de at.
- Bu görevin bir puanı yok. Bizim baktığımız şey zamanında yapman ve takıldığında sorman.
