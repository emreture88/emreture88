# Emre Türe

Bursa'da yaşayan bir yazılım geliştiriciyim. 2011'de lisedeyken Elvin Tekstil'de stajyer olarak başladım, o günden beri kod yazıyorum. Son yıllarda işimin büyük kısmı .NET ile kurumsal sistemler kurmak ve bu sistemleri yapay zeka ile daha akıllı hale getirmek.

Şu an Harput Holding'de kıdemli yazılım geliştirme uzmanıyım.

## Şu sıralar üzerinde çalıştıklarım

- **Görev yapan asistanlar.** Kullanıcı ne istediğini prompt olarak yazıyor, asistan işi programın içinde kendisi yürütüyor. Hem Harput Holding'de hem freelance işlerde bunlardan birkaç tane geliştirdim.
- **Kişiye göre öğrenen asistan.** Qdrant'ta her kullanıcının veriyi nasıl girdiğini tutuyorum. Biri hep aynı uzun yoldan gidiyorsa "bunu şöyle girersen daha pratik" diye öneriyor, bir hata ya da sorun çıkacak gibiyse önceden haber veriyor.
- **Veritabanından öğrenme.** Şemayı ve tablolar arası ilişkileri modele öğretip SQL bilmeyen birinin doğal dille rapor alabilmesini sağlamak. [DBSchemaSense](https://github.com/emreture88/DBSchemaSense) bunun açık kaynak, küçük bir hali.
- Modeller tarafında bulutta OpenAI, verinin şirket dışına çıkmaması gereken yerlerde Ollama ile yerel modeller kullanıyorum.

## Daha önce

- **End Solution (otomotiv, takım lideri):** Üretim hattındaki makinelerden ve robotlardan veri okuma. Punto kaynak robotlarından günde 15 milyon civarı kayıt gelen bir sistem kurdum. Kafka, Elasticsearch, .NET 5. Nordson macunlama robotlarının verisi de buna dahildi.
- **Harput Holding Ar-Ge:** Holding genelinde kullanılan bir framework, mikroservise geçiş, iplik fabrikası yazılımı (üretim, sevkiyat, pazarlama), Modbus ile enerji izleme.
- **Ayen Software:** N11, Hepsiburada, GittiGidiyor, Sahibinden, Cimri, PrestaShop ve UPS Kargo entegrasyonları.
- **Sağlık:** Doktor kontrolünde zatürre tahmini ve B12 eksikliği tespiti gibi makine öğrenmesi çalışmaları.

## Açık kaynak projelerim

İş yerinde yaptığım işlerin fikirlerini, şirket kodu ve verisi kullanmadan, sıfırdan ve örnek veriyle yazdığım projeler. Hepsinde Türkçe, öğretici kod açıklamaları ve Docker ile kurulum var.

| Proje | Ne yapıyor | Teknoloji |
|---|---|---|
| [SmartEntry.NET](https://github.com/emreture88/SmartEntry.NET) | Kullanıcının veri giriş alışkanlığını öğrenir, daha pratik yolu önerir, hatalı olabilecek girişte önceden uyarır | .NET, Qdrant, Ollama, OpenAI |
| [PromptTasks](https://github.com/emreture88/PromptTasks) | Doğal dille yazılan isteği araç çağırma ile uygulamanın içinde yürüten asistan; veri değiştiren işlerde onay ister | ASP.NET Core, OpenAI, Ollama, EF Core |
| [DBSchemaSense](https://github.com/emreture88/DBSchemaSense) | Doğal dilden SQL; yabancı anahtarları izleyerek join'li sorgular, salt-okunur çalıştırma | Python, Qdrant, Ollama, OpenAI, MySQL |
| [FactoryStream](https://github.com/emreture88/FactoryStream) | Fabrika robotlarından gelen telemetriyi uçtan uca işleyen veri hattı | .NET, Kafka, Elasticsearch, Kibana, RabbitMQ |
| [sahaoku](https://github.com/emreture88/sahaoku) | Modbus TCP'den cihaz okuma ve milyonlarca satırlık ölçüm dosyasını sabit bellekle özetleme | Rust, Tokio |
| [OrderFlow](https://github.com/emreture88/OrderFlow) | Sipariş, stok ve sevkiyat servisleriyle mikroservis örneği; olaylarla haberleşme, outbox, önbellek ve izleme | .NET 8, YARP, RabbitMQ, MassTransit, Redis, PostgreSQL |
| [EnterpriseStarter](https://github.com/emreture88/EnterpriseStarter) | Ekiplerin aynı standartta proje açması için `dotnet new` şablonu: katmanlı yapı, ortak altyapı, testler | .NET 8, EF Core, Dapper, xUnit |
| [EnergyWatch](https://github.com/emreture88/EnergyWatch) | Enerji sayaçlarını Modbus TCP ile okuyup kaydeden, canlı panoda gösteren ve tüketim raporu çıkaran sistem | .NET 8, Modbus, PostgreSQL, SignalR |
| [RustInterop.NET](https://github.com/emreture88/RustInterop.NET) | Rust'ta yazılmış bir kütüphaneyi .NET'ten güvenli çağırma; bellek sahipliği ve gerçek benchmark | Rust, .NET 8, FFI |
| [Eksi operatörü olmadan çıkarma](https://github.com/emreture88/SubtractionWithoutUsingTheMinusOperator) | Sadece bit işlemleriyle çıkarma; yarım çıkarıcı ve ikiye tümleyen anlatımı | C# |

## Kullandıklarım

| | |
|---|---|
| Backend | C#, .NET, ASP.NET Web API, EF Core, Dapper, ServiceStack |
| Yapay zeka | Python, OpenAI, Ollama, Qdrant, Keras |
| Veri ve mesajlaşma | Kafka, RabbitMQ, Redis, Elasticsearch, Kibana |
| Veritabanı | SQL Server, PostgreSQL, MongoDB, MySQL |
| Diğer | DevExpress, DevExtreme, Modbus |

Rust'ı ilk çıktığı zamandan beri hobi olarak kullanıyorum, birkaç küçük freelance iş de yaptım.

## CV

- [Tarayıcıda görüntüle: emreture88.github.io](https://emreture88.github.io)
- [PDF olarak](cv/Emre-Ture-CV.pdf)
- [HTML olarak](cv/Emre-Ture-CV.html) (indirip tarayıcıda açabilirsiniz)

## İletişim

- E-posta: emreture1996@gmail.com
- Telefon: +90 543 476 66 94
- Web: [emreture.com](https://www.emreture.com)
- LinkedIn: [linkedin.com/in/emreture5098b0b7](https://www.linkedin.com/in/emreture5098b0b7/)
