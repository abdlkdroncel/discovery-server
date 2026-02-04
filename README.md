# Discovery Server

Spring Cloud Netflix Eureka tabanlı servis keşif (service discovery) sunucusu. Mikroservis mimarisinde servislerin birbirini bulması ve kayıt olması için kullanılır.

## Özellikler

- **Eureka Server**: Servis kayıt ve keşif merkezi
- **Java 17** ile geliştirilmiştir
- **Spring Boot** ve **Spring Cloud** kullanır

## Gereksinimler

- Java 17+
- Maven 3.6+

## Kurulum ve Çalıştırma

### Maven ile derleme

```bash
./mvnw clean install
```

### Uygulamayı başlatma

```bash
./mvnw spring-boot:run
```

Veya derlenmiş JAR ile:

```bash
java -jar target/discovery-server-0.0.1-SNAPSHOT.jar
```

## Erişim

Discovery Server ayağa kalktığında:

- **Eureka Dashboard**: [http://localhost:8761](http://localhost:8761)

Bu sayfadan kayıtlı servisleri görüntüleyebilirsiniz.

## Yapılandırma

`src/main/resources/application.properties`:

| Özellik | Değer | Açıklama |
|--------|--------|----------|
| `server.port` | 8761 | Eureka sunucu portu |
| `eureka.client.register-with-eureka` | false | Sunucunun kendine kayıt olmaması |
| `eureka.client.fetch-registry` | false | Sunucunun registry çekmemesi |

## Diğer servislerin kayıt olması

Bir Spring Boot mikroservisinin bu discovery server’a kayıt olması için:

1. `pom.xml` içine Eureka Client ekleyin:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

2. `application.properties` veya `application.yml` içinde:

```properties
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
spring.application.name=your-service-name
```

## Proje yapısı

```
discovery-server/
├── src/
│   ├── main/
│   │   ├── java/com/kadir/discoveryserver/
│   │   │   └── DiscoveryServerApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

## Lisans

Bu proje `microservices` üst projesinin bir modülüdür.
