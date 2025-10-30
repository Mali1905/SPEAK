# SPEAK - Minimal Android project (Dialogflow-ready + local dummy AI)

Bu paket GitHub Actions ile otomatik olarak **Debug APK** oluşturmanız için minimal, çalışır bir Android Studio projesi içerir.

**İçindekiler**
- app/: Android uygulama modülü
- .github/workflows/android-build.yml : GitHub Actions workflow (assembleDebug)
- settings.gradle, build.gradle : proje yapı dosyaları

**Hızlı kullanım (teknik olmayan adımlar)**
1. ZIP içeriğini çıkarın.
2. Yeni bir GitHub repository oluşturun (https://github.com).
3. Tüm dosyaları bu repoya yükleyin (upload) veya `git init` + `git push` yapın.
4. GitHub > Actions sayfasına gidin; workflow push ile tetiklenecek.
5. Workflow tamamlandığında `Actions > Latest workflow run > Artifacts` kısmından `speak-apk` artefaktını indirin (içinde debug apk bulunacak).

**Dialogflow entegrasyonu (özet)**
- Bu proje Dialogflow istemcisini (server-side) doğrudan içermez. Dialogflow genelde sunucu tarafında tutulur.
- Öneri: Android uygulaması, Dialogflow (veya sunucu) ile REST API üzerinden iletişim kursun. Dialogflow'dan gelen yanıtları kullanıcıya gösterin ve düzeltme/puanlama mantığını sunucu tarafında çalıştırın.

**Offline dummy AI**
- `MainActivity` içinde lokalde ses tanıma sonrası basit bir dummy cevap gösterilir. Bu, internet olmadığında test etmenize yarar.

**Notlar**
- Release build için keystore ve imzalama gereklidir. Debug build için ek bir ayar yapmaya gerek yok.
- Eğer GitHub Actions release build yapacaksa `assembleRelease` yerine `assembleDebug` kullanıldı çünkü release imzası yok.
