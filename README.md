# common-bom

POM **centralizador de dependências e configurações de build** para projetos Java baseados em **Spring Boot**.

Este projeto atua como **parent POM** para microserviços e aplicações, padronizando:
- versões de dependências,
- versão do Java e do Maven,
- plugins de build,
- regras de validação (Enforcer),
- e boas práticas de compilação e testes.

---

## 🎯 Objetivo

Garantir **consistência, previsibilidade e manutenibilidade** em projetos Java, evitando problemas como:
- conflitos de versões,
- builds diferentes entre desenvolvedores,
- dependências desatualizadas ou incompatíveis,
- configurações duplicadas entre projetos.

---

## 🧱 O que este BOM fornece

### 🔹 Versões centralizadas
- **Java:** 21
- **Spring Boot:** 3.5.x
- **Maven:** 3.9.9

Dependências gerenciadas:
- Spring Boot (via `spring-boot-dependencies`)
- Flyway
- PostgreSQL
- Springdoc OpenAPI
- Lombok

---

### 🔹 Plugin Management
Plugins padronizados para todos os projetos que herdam este BOM:

- `maven-compiler-plugin`
- `maven-enforcer-plugin`
- `maven-surefire-plugin`
- `maven-failsafe-plugin`
- `jacoco-maven-plugin`
- `spring-boot-maven-plugin`

Todos com versões explícitas e configurações consistentes.

---

### 🔹 Regras de Enforcer
Este BOM valida automaticamente:
- Versão mínima do **Java** (Java 21)
- Versão mínima do **Maven**

O build falha se as versões não forem atendidas, garantindo padronização entre ambientes.

---

## 🧩 Como usar em um projeto

### 1️⃣ Declarar como parent no projeto

```xml
<parent>
    <groupId>br.com.vinicius.dev</groupId>
    <artifactId>common-bom</artifactId>
    <version>1.0.0</version>
</parent>
