# java-port-quarkus

Bölüm 4 — Quarkus port tespiti (🔴).

Quarkus JVM, `quarkus.http.port=8081`. Dockerfile YOK (auto-gen yolu).

Beklenen (🔴): `server.port=N` regex'i `quarkus.http.port`'u yakalamayabilir → komuta 8080 varsayar → uygulama 8081'de → port uyuşmazlığı / Connection refused riski. Doğrulanacak. Endpoint: `java-port-quarkus (quarkus.http.port=8081, actual=8081)`.
