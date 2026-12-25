# The Binding of Isaac: Repentance+ — Türkçe Çeviri

Oyunu Türkçeye çeviren modun indirme sayfası. İndirmek için sağdaki **Releases** bölümünden son sürümün `turkce-ceviri.zip` dosyasını alın.

## Kurulum (zip ile)

1. `turkce-ceviri.zip` dosyasını açın ve içindeki `turkce-ceviri` klasörünü `steamapps/common/The Binding of Isaac Rebirth/mods/` klasörüne koyun.
2. Oyun dili **English** kalsın. Repentogon gerekmez.
3. Oyunu kapatın ve `mods/turkce-ceviri/arac/TurkceYamaUygula.bat` dosyasını bir kez çalıştırın.

Klasörü koymak tek başına menü görsellerini ve başarım kartlarını Türkçe yapar. Oyun metinlerinin, eşya bilgi panelinin ve Türkçe harflerin görünmesi için 3. adımdaki yama gerekir. Eşya açıklamaları için External Item Descriptions (EID) modunu da kurabilirsiniz; EID de Türkçe eşya adlarını kullanır.

## Steam Atölyesi'nden kuranlar

Steam Atölyesi exe dosyası kabul etmediği için Atölye sürümünde `TurkceYama.exe` yoktur. İki seçenek var:

- Bilgisayarınıza Python 3 kurun (python.org; kurulumda "Add python.exe to PATH" seçeneğini işaretleyin) ve modun `arac/TurkceYamaUygula.bat` dosyasını çalıştırın.
- Ya da buradaki zip'i indirip içindeki `turkce-ceviri/arac/TurkceYama.exe` dosyasını Atölye modunun `arac` klasörüne kopyalayın (mods klasöründe adı `turkce-ceviri` ile başlayan klasör). Sonra `TurkceYamaUygula.bat` dosyasını çalıştırın; exe bulunduğunda Python gerekmez.

## Dosya özetleri (v1.3)

Bat dosyaları `TurkceYama.exe`'yi çalıştırmadan önce SHA-256 özetini kontrol eder; tutmazsa exe'yi çalıştırmaz ve Python ile devam eder. Kendiniz kontrol etmek için PowerShell'de `Get-FileHash dosya_adı` yazabilirsiniz.

- `TurkceYama.exe`: `71baf23b18110255e5290af8e7ccd66050892f3bfda381a8f1a16e3e7c95ad3e`
- `turkce-ceviri.zip`: `aafabc7fbe10cad50c82e3609d8807675e9cb9e8689486d8ef4f8b925fb42793`

## Notlar

- Yama aracı oyunun paket dosyasını (`afterbirthp.a`) ve `isaac-ng.exe` dosyasını değiştirir; kayıt (save) dosyalarına dokunmaz. Exe'nin yedeği `isaac-ng.exe.tr_yedek` olarak tutulur.
- Exe yaması yalnızca beklenen oyun sürümüne uygulanır ve sonuç sabit SHA-256 özetiyle doğrulanmadan exe'ye yazılmaz.
- Geri almak için oyunu kapatıp `arac/geri_al.bat` dosyasını çalıştırın.
- Oyun güncellenirse veya Steam dosyaları doğrularsa yamayı yeniden çalıştırın.
- Çevrim içi oyunda modlar kapalıdır.
