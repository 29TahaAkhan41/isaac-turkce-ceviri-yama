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

## Dosya özetleri (v1.2)

Bat dosyaları `TurkceYama.exe`'yi çalıştırmadan önce SHA-256 özetini kontrol eder; tutmazsa exe'yi çalıştırmaz ve Python ile devam eder. Kendiniz kontrol etmek için PowerShell'de `Get-FileHash dosya_adı` yazabilirsiniz.

- `TurkceYama.exe`: `840c20bd332ff6fe597bff0f7ffa6fa766580bacc626fa110c3bbdd5a53461df`
- `turkce-ceviri.zip`: `338711971e4bc36729db6210bec847764eb2c933803eb91960d11ecb3bc1de40`

## Notlar

- Yama aracı oyunun paket dosyasını (`afterbirthp.a`) ve `isaac-ng.exe` dosyasını değiştirir; kayıt (save) dosyalarına dokunmaz. Exe'nin yedeği `isaac-ng.exe.tr_yedek` olarak tutulur.
- Exe yaması yalnızca beklenen oyun sürümüne uygulanır ve sonuç sabit SHA-256 özetiyle doğrulanmadan exe'ye yazılmaz.
- Geri almak için oyunu kapatıp `arac/geri_al.bat` dosyasını çalıştırın.
- Oyun güncellenirse veya Steam dosyaları doğrularsa yamayı yeniden çalıştırın.
- Çevrim içi oyunda modlar kapalıdır.
