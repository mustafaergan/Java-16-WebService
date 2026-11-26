# Java Web Servis Örnekleri (SOAP ve REST)

Derste yazılmış Java web servis örnekleri: Apache Axis ile SOAP servisleri ve bunları çağıran istemciler,
Jersey (JAX-RS) ile basit REST servisleri.

> **Not:** Bu depo 2017 yılında eğitim amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen
> güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

Her klasör ayrı bir Eclipse "Dynamic Web Project"tir.

| Klasör | Ne yapar |
|---|---|
| `HesapMakinesi/` | Axis ile yayımlanan SOAP servisi: `toplama`, `cikarma`, `carpma`, `bolme` (WSDL: `WebContent/wsdl/HesapMakinesi.wsdl`) |
| `istekci/` | `HesapMakinesi` servisinin WSDL'inden üretilmiş istemci; `karsilayici.Matematik` servisi çağırıp sonucu yazdırır |
| `SunucuWS/` | Axis ile yayımlanan SOAP servisi `Gonder`; gelen metni `***metin***` biçiminde döndürür |
| `CilentWs/` | `Gonder` servisinin istemcisi; `gel.Islem` servisi çağırır |
| `JaxWebServisDeneme/` | Jersey ile REST denemeleri: `/rest/hello` altında GET (query param), POST, PUT, DELETE örnekleri ve bellekte tutulan `/rest/person` kaynağı |
| `Servis/` | `/rest/person` REST servisinin JSON (Gson, jersey-json) ile genişletilmiş hali |

## Teknolojiler

- Java 8
- SOAP: Apache Axis 1.x (jar dosyaları her projenin `WebContent/WEB-INF/lib` klasöründe)
- REST: Jersey 1.8 (`jersey-server`, `jersey-json`), Gson 2.8.9, Maven ile
- Apache Tomcat 9

## Çalıştırma

1. Klasörleri Eclipse'e (Java EE sürümü) "Existing Projects into Workspace" ile, Maven projelerini
   (`JaxWebServisDeneme`, `Servis`) "Existing Maven Projects" ile alın.
2. Eclipse'te bir Tomcat 9 sunucusu tanımlayın ve servis projelerini (`HesapMakinesi`, `SunucuWS`,
   `JaxWebServisDeneme`, `Servis`) sunucuya ekleyip başlatın.
3. SOAP istemcilerini (`istekci` içindeki `karsilayici.Matematik`, `CilentWs` içindeki `gel.Islem`)
   Java uygulaması olarak çalıştırın. İstemciler servis adresini üretilmiş `...ServiceLocator` sınıflarından alır
   (`http://localhost:8083/...`); Tomcat'iniz başka bir portta çalışıyorsa oradaki adresi düzeltin.
4. REST servislerini tarayıcı ya da Postman ile deneyin, örneğin
   `http://localhost:8080/JaxWebServisDeneme/rest/hello/query?isim=Ali`.
