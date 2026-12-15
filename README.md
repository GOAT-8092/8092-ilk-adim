# G.O.A.T. #8092 Yazılım: İlk Adım

Bu repo yazılım ekibinin ilk görevi için açıldı. Herkes `ogrenciler/` klasörüne kendi dosyasını ekleyecek ve bunu bir Pull Request (PR) ile gönderecek. Sezon boyunca robot kodunda da tam olarak bu yolla çalışacağız.

## 1. GitHub hesabı aç

1. https://github.com/signup adresinden hesap aç. Kullanıcı adı olarak sonradan utanmayacağın bir ad seç, CV'nde de kullanacaksın.
2. Kullanıcı adını WhatsApp grubuna yaz. Bu görev için davet beklemene gerek yok, takıma sonra ekleneceksin.

## 2. Repoyu kendi hesabına kopyala (fork)

Bu sayfanın sağ üstündeki **Fork** butonuna bas, sonra **Create fork** de. Artık `github.com/kullanici-adin/8092-ilk-adim` adresinde bu reponun sana ait bir kopyası var. Değişikliklerini önce oraya gönderecek, sonra buraya PR açacaksın.

## 3. Git'i kur ve kendini tanıt

1. Git'i kur: https://git-scm.com/downloads (kurulumda hep Next).
2. Kod editörü olarak VS Code kur: https://code.visualstudio.com
3. VS Code'da **Terminal → New Terminal** ile terminali aç ve şunları yaz:

```
git config --global user.name "Adın Soyadın"
git config --global user.email "github-hesabindaki-mailin@ornek.com"
```

## 4. Kendi kopyanı indir ve dal aç

ZIP olarak indirme, ZIP ile indirilen projeden geri gönderim yapılamaz. Aşağıdaki linkte `kullanici-adin` yerine kendi GitHub kullanıcı adını yaz.

```
cd Desktop
git clone https://github.com/kullanici-adin/8092-ilk-adim.git
cd 8092-ilk-adim
git switch -c kullanici-adin
```

Dal adında Türkçe karakter ve boşluk kullanma.

## 5. Kendi dosyanı ekle

`ogrenciler/ornek.md` dosyasını kopyala, adını GitHub kullanıcı adınla değiştir (örneğin `ogrenciler/ahmetyilmaz.md`) ve içini doldur. Başkasının dosyasına dokunma.

## 6. Kaydet, gönder, PR aç

```
git add .
git commit -m "Ahmet Yılmaz eklendi"
git push -u origin kullanici-adin
```

İlk gönderimde tarayıcıda GitHub giriş penceresi açılırsa onayla. Sonra kendi kopyanın sayfasına (`github.com/kullanici-adin/8092-ilk-adim`) git, sarı şeritteki **Compare & pull request** butonuna bas. Üstte `base repository: GOAT-8092/8092-ilk-adim` ve `base: main` yazdığını kontrol et, **Create pull request** ile gönder. Mentorlar inceleyip onaylayınca dosyan ana dala eklenir.

Düzeltme istenirse yeni PR açma. Aynı dalda düzeltip tekrar `git add .`, `git commit`, `git push` yap, PR kendiliğinden güncellenir.

## Kurallar

- `main` dalına doğrudan gönderim kapalı. Her şey PR ile gelir.
- Bu repo herkese açık. Dosyana telefon, adres gibi bilgiler yazma.
- Takıldığın yerde saatlerce uğraşma, WhatsApp grubuna yaz. Hata mesajının ekran görüntüsünü de at.
- Bu görevin bir puanı yok. Bizim baktığımız şey zamanında yapman ve takıldığında sorman.
