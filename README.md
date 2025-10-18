# Monolito Empresa (Spring Boot)

Projeto monolítico com Spring Boot que implementa CRUD de Departamentos e Funcionários com:

- API REST (endpoints em /api/...)
- Interface web com Thymeleaf (rotas /departamentos e /funcionarios)
- Persistência em MariaDB (produção) e H2 (testes)

## Como abrir no VS Code
1. Baixe e extraia o arquivo do projeto.
2. Abra a pasta no VS Code (`File -> Open Folder...` apontando para a pasta `monolito-empresa`).

## Executar
Com Maven instalado:
```
mvn spring-boot:run
```
Aplicação iniciará em `http://localhost:8080`

## Observações
- Atualize `src/main/resources/application.properties` com seu usuário e senha do MariaDB.
- O projeto usa Lombok; configure o plugin Lombok no seu IDE (VS Code) para evitar erros de compilação na IDE.

