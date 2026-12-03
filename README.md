# Produtos com Spring Security
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Autenticação e autorização com `SecurityConfig` (`@EnableWebSecurity`)
- Senhas criptografadas e usuários em `UsuariosModel`/`UsuariosService`
- API de produtos protegida (`ProdutosController`)

## Stack
- Java 11 · Spring Boot 2.7.4 · Spring Security · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `produtos_security` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/example/produtosSecurity/Security/SecurityConfig.java`](src/main/java/com/example/produtosSecurity/Security/SecurityConfig.java) — regras de acesso
- [`src/main/java/com/example/produtosSecurity/service/UsuariosService.java`](src/main/java/com/example/produtosSecurity/service/UsuariosService.java) — cadastro de usuários
- [`src/main/java/com/example/produtosSecurity/controller/ProdutosController.java`](src/main/java/com/example/produtosSecurity/controller/ProdutosController.java) — endpoints protegidos

## O que eu faria diferente hoje
- Usar Spring Security com JWT e senha com BCrypt, e guardar segredos em variáveis de ambiente.
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
