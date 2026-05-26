# QuickCV — Gerador de Currículo

API REST que recebe dados pessoais e profissionais em JSON e gera um currículo formatado em PDF.

## O que o sistema faz

O QuickCV é uma API onde você envia seus dados (nome, experiências, formação, habilidades) e recebe um currículo pronto em PDF. Antes de baixar, dá pra visualizar em HTML e escolher entre templates diferentes.

**Exemplo de uso:**

```
POST /curriculos            → Envia dados pessoais + experiências + formação + skills
GET  /curriculos/{id}       → Retorna os dados do currículo
GET  /curriculos/{id}/html  → Visualiza o currículo como HTML
GET  /curriculos/{id}/pdf   → Baixa o currículo em PDF
GET  /curriculos/{id}/pdf?template=moderno  → Baixa com template específico
```

## Tecnologias

- Java 17
- Spring Boot
- Spring Data JPA
- MySQL
- OpenPDF (geração de PDF)
- Bean Validation
- Swagger / SpringDoc

## Entidades

### Curriculum
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| fullName | String | @NotBlank |
| email | String | @Email |
| phone | String | Opcional |
| address | String | Opcional |
| summary | String | Resumo profissional |
| createdAt | LocalDateTime | Auto gerado |

### Experience
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| company | String | @NotBlank |
| role | String | @NotBlank |
| startDate | String | @NotBlank (ex: "Jan 2023") |
| endDate | String | Opcional ("Atual" se vazio) |
| description | String | O que fez nesse cargo |
| curriculum | Curriculum | @ManyToOne |

### Education
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| institution | String | @NotBlank |
| degree | String | @NotBlank |
| startYear | Integer | @NotNull |
| endYear | Integer | Opcional |
| curriculum | Curriculum | @ManyToOne |

### Skill
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| name | String | @NotBlank |
| curriculum | Curriculum | @ManyToOne |

## Endpoints

| Método | Rota | O que faz |
|--------|------|-----------|
| POST | `/curriculos` | Cria um currículo com todos os dados |
| GET | `/curriculos/{id}` | Retorna os dados do currículo |
| GET | `/curriculos` | Lista todos os currículos criados |
| GET | `/curriculos/{id}/html` | Pré-visualização em HTML |
| GET | `/curriculos/{id}/pdf` | Download do PDF (aceita `?template=`) |
| PUT | `/curriculos/{id}` | Atualiza dados |
| DELETE | `/curriculos/{id}` | Remove um currículo |

## Templates de PDF

Cada template implementa a interface `CurriculumTemplate`:

```java
public interface CurriculumTemplate {
    void render(Document document, Curriculum curriculum);
}
```

Templates planejados:
- **ClassicoTemplate** — layout simples e direto
- **ModernoTemplate** — com cores e seções destacadas

Pra adicionar um template novo, é só criar uma classe que implementa a interface.

## Estrutura do projeto

```
src/main/java/com/marcus/quickcv/
├── controller/
│   └── CurriculumController.java
├── model/
│   ├── Curriculum.java
│   ├── Experience.java
│   ├── Education.java
│   └── Skill.java
├── repository/
│   └── CurriculumRepository.java
├── service/
│   ├── CurriculumService.java
│   └── PdfService.java
├── template/
│   ├── CurriculumTemplate.java
│   ├── ClassicoTemplate.java
│   └── ModernoTemplate.java
├── dto/
│   └── CurriculumRequest.java
└── QuickcvApplication.java
```

## O que eu aprendo com esse projeto

- Relacionamento @OneToMany com cascade (salvar currículo + experiências + skills de uma vez)
- Geração de PDF programática com OpenPDF
- Interface como contrato (CurriculumTemplate) pra templates intercambiáveis
- Retornar tipos diferentes no mesmo controller (JSON, HTML, PDF)
- Documentação automática com Swagger/SpringDoc
- Validação aninhada (@Valid em listas de objetos)
- Content-Type e headers pra download de arquivo

## Como rodar

```bash
# Clone o repo
git clone https://github.com/marcus655/quickcv.git
cd quickcv

# Configure o banco no application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/quickcv
# spring.datasource.username=root
# spring.datasource.password=sua_senha

# Rode
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`. A documentação Swagger fica em `/swagger-ui.html`.

## Status

🔵 Planejado
