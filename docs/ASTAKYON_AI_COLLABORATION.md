# Astakyon ortak AI çalışma protokolü — v1.0
Durum: İnceleme taslağı; ana dala birleştirilmeden yürürlüğe girmez.
ChatGPT ve Claude her oturumda mevcut AGENTS.md, CLAUDE.md, README, mimari ve sürüm belgelerini okuyup en güncel main durumunu doğrular. Mevcut kuralları silme veya üzerine yazma. Çelişki varsa kullanıcıya bildir.
- Görev için ayrı chatgpt/ veya claude/ dalı aç; main'e doğrudan yazma, force push, geçmiş silme veya izinsiz merge yapma.
- GitHub Issue/PR ile görev kapsamını, AI adını (öz beyan), başlangıç SHA'sını, değişen dosyaları, test komutlarını ve gerçek sonuçlarını, açık riskleri, geri dönüş yöntemini ve sonraki adımı kaydet.
- Aynı dosyada eş zamanlı çalışmayı önlemek için açık PR'ları kontrol et; çatışma varsa dur.
- Mevcut işlevleri, kullanıcı verilerini, şemaları, dağıtımları, sürümleri ve belgeleri koru. Riskli migrasyon, yayın veya silme için açık onay al. Yedek ve geri yükleme doğrulaması olmadan veri değişikliği yapma.
- Başarısız veya çalıştırılmamış testi başarılı gösterme. Test ve ikinci inceleme sonrası kullanıcı onayı ile birleştir.
- Sürüm ve changelog yalnız projenin mevcut sürüm politikasına göre güncellenir; sadece protokol belgesi için ürün sürümünü değiştirme.
- Public depoya sohbet dökümleri, kişisel bilgiler, müşteri verileri, token veya sır yazma. Özel notları da en aza indir.
- Ortak hafıza GitHub üzerindeki issue, PR ve devir kayıtlarıdır; AI sohbetleri kendiliğinden eşitlenmez. AI kimliği commit yazarı ile otomatik doğrulanmış sayılmaz.
## Devir kaydı şablonu
AI: ChatGPT / Claude
Görev / issue:
Dal / başlangıç SHA:
Son commit / PR:
Yapılanlar:
Testler (başarılı / başarısız / çalıştırılmadı):
Riskler ve geri dönüş:
Bekleyen işler:
