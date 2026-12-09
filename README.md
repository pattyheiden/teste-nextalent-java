# Backend Java

API inicial Spring Boot 3.5.16 / Java 17. Requer JDK 17+ e Maven 3.6.3+.

```powershell
cd backend-java
$env:PORT='8080'
$env:CSHARP_API_URL='http://localhost:8082'
mvn spring-boot:run
```

Health: `GET http://localhost:8080/health`. Nesta etapa o serviço não persiste dados nem implementa os fluxos de vaga/reserva; isso será conectado ao banco definido para o backend Java.
# teste-nextalent-java
