# 02ExtensionHelloServer

Extensión TDD de `hello-server` (DWES UD1): endpoint mínimo `GET /api/info` guiado por prueba.

## Entorno

Comando (seleccionando Java 25, ya que el sistema tiene varios JDKs instalados):

```bash
cd hello-server
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./mvnw --version
```

Salida:

```text
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: /Users/aaroongc/.m2/wrapper/dists/apache-maven-3.9.11/a2d47e15
Java version: 25.0.2, vendor: Oracle Corporation, runtime: /Users/aaroongc/Library/Java/JavaVirtualMachines/openjdk-25.0.2/Contents/Home
Default locale: es_ES, platform encoding: UTF-8
OS name: "mac os x", version: "26.2", arch: "aarch64", family: "mac"
```

## Línea base

```bash
cd hello-server
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./mvnw test
```

Resultado:

```text
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## Incremento 1 — RED (prueba primero)

Prueba añadida en `HelloControllerTest`: `GET /api/info` espera `200`, `Content-Type` compatible con JSON, `application = "hello-server"` y `purpose = "observe-server-execution"`.

```bash
cd hello-server
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./mvnw test -Dtest=HelloControllerTest#servesInfo
```

Salida RED (breve; fallo por contrato ausente, el endpoint no existe aún, no por compilación):

```text
[ERROR]   HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[INFO]
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

## Incremento 2 — GREEN (implementación mínima)

Implementación en `HelloController`:

```java
@GetMapping("/api/info")
Map<String, String> info() {
    return Map.of(
            "application", "hello-server",
            "purpose", "observe-server-execution");
}
```

```bash
cd hello-server
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./mvnw test
```

Resultado:

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## Incremento 3 — evidencia HTTP real

```bash
cd hello-server
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./mvnw spring-boot:run
# en otra terminal:
curl --include http://localhost:8080/api/info
```

Salida HTTP (textual, sanitizada):

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Wed, 09 Dec 2026 13:02:46 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

## Recorrido de la petición

1. `curl` abre una conexión TCP a `localhost:8080` y envía una petición HTTP `GET /api/info` (bytes en formato HTTP).
2. **Tomcat embebido** (el proceso servidor que levanta Spring Boot) acepta la conexión, interpreta la petición y la pasa al `DispatcherServlet` de Spring MVC.
3. El `DispatcherServlet` busca el mapeo que coincide (`GET /api/info`) y llama al método `HelloController.info()`.
4. El método devuelve un `Map<String, String>` de Java: es un objeto en memoria de la JVM, no un mensaje de red.
5. Spring elige un `HttpMessageConverter` (Jackson) que **serializa** ese mapa a JSON (bytes UTF-8 con la representación `{"application":"hello-server","purpose":"observe-server-execution"}`) y construye la respuesta HTTP con `200 OK` y `Content-Type: application/json`.
6. Tomcat envía esos bytes por la red. `curl` recibe la respuesta y muestra el texto.

El `Map` Java no viaja por la red como objeto Java porque la red solo transporta bytes. Lo que viaja es la **representación** serializada (JSON) acordada por el `Content-Type`; el cliente nunca recibe el objeto ni su memoria, solo esos bytes, que puede interpretar según el formato.
