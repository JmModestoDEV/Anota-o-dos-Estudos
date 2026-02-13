# 🧩 MÓDULO 4 — BACK-END REAL COM APIs (FASTAPI + HTTP + BOAS PRÁTICAS)

---

## 🎯 Objetivo do Módulo 4

Ensinar você a:

- construir **APIs REST profissionais**
    
- entender **HTTP de verdade**
    
- integrar **Python + Banco + API**
    
- organizar código em **camadas**
    
- implementar **autenticação**
    
- preparar projetos para **produção**
    

> Aqui você deixa de ser “quem faz script”  
> e vira **desenvolvedor backend**.

---

## 🧠 O QUE MUDA DO MÓDULO 3 → 4

No Módulo 3:

- você modela dados
    
- domina SQL
    
- conecta Python ao banco
    

No Módulo 4:

- você **expõe dados via API**
    
- cria contratos (requests/responses)
    
- pensa em segurança
    
- pensa em consumo por front-end e apps
    

---

# 🧠 4.1 — O QUE É UMA API (MENTALIDADE BACKEND)

---

## O que estudar

- O que é API
    
- Cliente × Servidor
    
- Request × Response
    
- JSON como formato de troca
    

---

## Por que estudar

Front-end, mobile e outros sistemas **não acessam banco direto**.  
Eles conversam com **APIs**.

---

## Onde estudar

- Artigos introdutórios sobre APIs REST
    
- Documentação introdutória do FastAPI
    

---

## Conceito-chave

> API é um **contrato**, não um banco aberto.

---

## Critério de avanço

- Você explica o que é uma API sem falar de framework
    

---

# 🧠 4.2 — HTTP DE VERDADE (SEM DECORAR)

---

## O que estudar

- Métodos HTTP:
    
    - GET
        
    - POST
        
    - PUT
        
    - DELETE
        
- Status codes:
    
    - 200, 201
        
    - 400, 401, 403
        
    - 404
        
    - 500
        

---

## Por que estudar

Backend bom:

- responde certo
    
- erra certo
    
- comunica certo
    

---

## Onde estudar

- Artigos simples de HTTP
    
- Docs do FastAPI (HTTP basics)
    

---

## Conceito-chave

> Status code errado = API mal feita.

---

## Critério de avanço

- Você escolhe status code conscientemente
    

---

# 🧠 4.3 — FASTAPI: BASE DO FRAMEWORK

---

## O que estudar

- Instalação
    
- Criar app
    
- Rotas
    
- Parâmetros
    
- Query params
    
- Body (JSON)
    

---

## Por que estudar

FastAPI:

- é moderno
    
- é rápido
    
- gera documentação automática
    
- é muito usado no mercado
    

---

## Onde estudar

- Documentação oficial do FastAPI (Tutorial)
    
- Curso do Luiz Otávio Miranda (seção de APIs)
    

---

## Conceito-chave

> Framework serve para **organizar**, não para esconder lógica.

---

## Critério de avanço

- Você cria uma API simples do zero sem copiar
    

---

# 🧠 4.4 — Pydantic (VALIDAÇÃO E CONTRATOS)

---

## O que estudar

- Models com Pydantic
    
- Validação automática
    
- Tipagem
    
- Response models
    

---

## Por que estudar

Dados errados quebram sistemas.  
Backend bom **bloqueia erro cedo**.

---

## Onde estudar

- Docs FastAPI (Pydantic)
    
- Exemplos práticos
    

---

## Conceito-chave

> Pydantic define **o que entra e o que sai** da API.

---

## Critério de avanço

- Sua API rejeita dados inválidos sozinha
    

---

# 🧠 4.5 — ORGANIZAÇÃO EM CAMADAS (PADRÃO PROFISSIONAL)

---

## O que estudar

- Separação de responsabilidades:
    
    - router
        
    - service
        
    - repository
        
- Não misturar:
    
    - SQL
        
    - regra de negócio
        
    - HTTP
        

---

## Por que estudar

Sem camadas:

- código vira caos
    
- não escala
    
- não é contratável
    

---

## Estrutura exemplo

`app/ ├── main.py ├── routers/ │   └── users.py ├── services/ │   └── users_service.py ├── repositories/ │   └── users_repo.py ├── schemas/ │   └── users.py └── db/     └── connection.py`

---

## Critério de avanço

- Você sabe dizer **onde cada código deve ficar**
    

---

# 🧠 4.6 — AUTENTICAÇÃO (LOGIN REAL)

---

## O que estudar

- Hash de senha
    
- JWT (conceito)
    
- Login
    
- Rotas protegidas
    

---

## Por que estudar

API sem autenticação:

- é insegura
    
- não serve para sistemas reais
    

---

## Onde estudar

- Docs FastAPI (Security)
    
- Curso do Luiz Otávio Miranda
    

---

## Conceito-chave

> Nunca salvar senha em texto puro.

---

## Critério de avanço

- Usuário só acessa rota protegida se estiver autenticado
    

---

# 🧠 4.7 — ERROS, LOGS E BOAS RESPOSTAS

---

## O que estudar

- HTTPException
    
- Mensagens claras
    
- Logs simples
    
- Não expor erro interno
    

---

## Por que estudar

Erro mal tratado:

- confunde front-end
    
- expõe sistema
    
- passa imagem amadora
    

---

## Critério de avanço

- Erros da API são claros e previsíveis
    

---

# 🧠 4.8 — TESTAR API COMO PROFISSIONAL

---

## O que estudar

- Testar rotas
    
- Testar autenticação
    
- Testar erro
    
- Não confiar só no browser
    

---

## Onde estudar

- Thunder Client (VS Code)
    
- Postman (opcional)
    
- Docs FastAPI (Testing)
    

---

## Conceito-chave

> API não testada é API quebrada.

---

## Critério de avanço

- Você testa sua API sem medo
    

---

# 🧠 4.9 — PREPARAÇÃO PARA PRODUÇÃO (BASE)

---

## O que estudar

- Variáveis de ambiente
    
- Separar config
    
- Não subir senha no Git
    
- Estrutura de projeto limpa
    

---

## Por que estudar

Projeto sem isso:

- vaza dados
    
- não sobe em produção
    
- não é profissional
    

---

## Critério de avanço

- Seu repositório é seguro
    

---

# 📦 PROJETOS DO MÓDULO 4 (OBRIGATÓRIOS)

---

## Projeto 1 — API de Usuários

- CRUD
    
- Validação
    
- Banco
    
- Autenticação
    

---

## Projeto 2 — API de Eventos

- Eventos
    
- Inscrições
    
- Usuários
    
- Relatórios simples
    

---

## Projeto 3 — Refatoração Profissional

- Aplicar camadas
    
- Melhorar nomes
    
- Melhorar respostas HTTP
    

---

# 🎮 PRÁTICA COMPLEMENTAR

- Criar endpoints extras
    
- Simular consumo por front
    
- Desafios de API (Codingame)
    

---

# 📚 CURSOS E CONTEÚDOS

## Principal

- Curso do Luiz Otávio Miranda (FastAPI / APIs)
    

## Complementar (gratuito)

- Documentação oficial FastAPI
    
- Artigos Real Python
    
- Vídeos Corey Schafer (inglês)
    

❌ Não comprar curso novo agora.

---

# 🌍 INGLÊS NO MÓDULO 4

- Termos: request, response, endpoint, payload, token
    
- Ler docs FastAPI em inglês
    
- Ver 1 vídeo curto por semana em inglês
    

---

# ✅ CHECKPOINT FINAL — MÓDULO 4

Você avança se:

- cria API do zero
    
- entende HTTP
    
- valida dados
    
- organiza em camadas
    
- implementa autenticação
    
- testa endpoints
    

---

## 🧠 REGRA FINAL DO MÓDULO 4

> **Framework não te faz backend.  
> Arquitetura e decisões fazem.**