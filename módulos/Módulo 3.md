# 🧩 MÓDULO 3 — BANCO DE DADOS E MODELAGEM (SQL + PENSAMENTO DE SISTEMAS)

---

## 🎯 Objetivo do Módulo 3

Ensinar você a:

- **pensar dados antes do código**
    
- modelar sistemas reais
    
- usar **SQL profissional**
    
- integrar Python + banco
    
- preparar terreno para **APIs e backend**
    

> Backend começa no **banco**, não no framework.

---

## 🧠 O QUE MUDA DO MÓDULO 2 → 3

No Módulo 2:

- você organizou código
    
- criou classes
    
- pensou entidades
    

No Módulo 3:

- você **transforma entidades em tabelas**
    
- cria **relacionamentos**
    
- aprende a **guardar e recuperar dados**
    
- pensa em **regra de negócio persistente**
    

---

# 🧠 3.1 — O QUE É UM BANCO DE DADOS (MENTALIDADE)

---

## O que estudar

- O que é persistência de dados
    
- Diferença entre:
    
    - variável
        
    - arquivo
        
    - banco de dados
        
- Quando usar banco de dados
    

---

## Por que estudar

Sem banco:

- dados somem
    
- sistema não escala
    
- backend não existe
    

---

## Onde estudar

- Introdução a bancos (artigos simples)
    
- Docs MySQL (conceitos iniciais)
    

---

## Conceito-chave

> Banco de dados é a **memória do sistema**.

---

## Critério de avanço

- Você sabe explicar **por que um sistema precisa de banco**
    

---

# 🧠 3.2 — MODELAGEM DE DADOS (ANTES DO SQL)

---

## O que estudar

- Entidades
    
- Atributos
    
- Relacionamentos
    
- Cardinalidade:
    
    - 1:1
        
    - 1:N
        
    - N:N
        

---

## Por que estudar

Código muda.  
Banco mal modelado **quebra tudo**.

---

## Onde estudar

- Material introdutório de modelagem ER
    
- Exemplos de sistemas reais
    

---

## Exemplo mental

Sistema escolar:

- aluno
    
- turma
    
- professor
    
- matrícula
    

---

## Critério de avanço

- Você consegue desenhar um modelo **antes de codar**
    

---

# 🧠 3.3 — SQL FUNDAMENTAL (LINGUAGEM DO BANCO)

---

## O que estudar

- SELECT
    
- INSERT
    
- UPDATE
    
- DELETE
    
- WHERE
    
- ORDER BY
    
- LIMIT
    

---

## Por que estudar

SQL é:

- obrigatório no mercado
    
- universal
    
- não negociável
    

---

## Onde estudar

- SQLBolt
    
- W3Schools SQL
    
- Mode SQL Tutorial
    

---

## Conceito-chave

> SQL não é decorar comando, é **formular pergunta para os dados**.

---

## Critério de avanço

- Você escreve SELECT sem copiar
    

---

# 🧠 3.4 — RELACIONAMENTOS E JOINS

---

## O que estudar

- INNER JOIN
    
- LEFT JOIN
    
- Relacionamentos 1:N
    
- Chaves estrangeiras
    

---

## Por que estudar

Sistemas reais **não vivem de uma tabela só**.

---

## Onde estudar

- SQLBolt (JOINs)
    
- Mode SQL Tutorial
    

---

## Critério de avanço

- Você entende de onde vem cada coluna do JOIN
    

---

# 🧠 3.5 — NORMALIZAÇÃO (PENSAR LIMPO)

---

## O que estudar

- Normalização (1FN, 2FN, 3FN)
    
- Evitar dados duplicados
    
- Separar responsabilidades
    

---

## Por que estudar

Banco mal normalizado:

- gera bugs
    
- gera inconsistência
    
- dá prejuízo real
    

---

## Onde estudar

- Artigos simples sobre normalização
    
- Exemplos práticos
    

---

## Critério de avanço

- Você sabe explicar **por que separar tabelas**
    

---

# 🧠 3.6 — MYSQL NA PRÁTICA

---

## O que estudar

- Criar banco
    
- Criar tabelas
    
- Tipos de dados
    
- Chaves primárias
    
- Chaves estrangeiras
    

---

## Onde estudar

- MySQL Workbench
    
- Docs MySQL (DDL)
    

---

## Conceito-chave

> Banco bem feito começa no CREATE TABLE.

---

## Critério de avanço

- Você cria tabelas sem copiar tudo
    

---

# 🧠 3.7 — PYTHON + BANCO DE DADOS

---

## O que estudar

- Conectar Python ao MySQL
    
- Executar queries
    
- Ler resultados
    
- Fechar conexão corretamente
    

---

## Onde estudar

- Curso do Luiz Otávio Miranda
    
- Docs MySQL Connector / sqlite (conceito)
    

---

## Conceito-chave

> Python não guarda dados.  
> Ele **conversa** com o banco.

---

## Critério de avanço

- Você consegue salvar e buscar dados via Python
    

---

# 🧠 3.8 — ORGANIZAÇÃO DE ACESSO A DADOS

---

## O que estudar

- Separar código de banco
    
- Funções de acesso a dados
    
- Não misturar SQL com lógica de negócio
    

---

## Estrutura exemplo

`db/  ├── connection.py  └── queries.py`

---

## Por que estudar

Backend exige código limpo e seguro.

---

## Critério de avanço

- Você sabe onde colocar o SQL
    

---

# 📦 PROJETOS DO MÓDULO 3 (OBRIGATÓRIOS)

---

## Projeto 1 — Sistema Escolar com Banco

- alunos
    
- turmas
    
- matrículas
    
- consultas SQL
    

---

## Projeto 2 — Sistema de Eventos

- eventos
    
- inscrições
    
- participantes
    
- relatórios simples
    

---

## Projeto 3 — Refatoração

- pegar projetos antigos
    
- remover arquivos
    
- migrar para banco
    

---

# 🎮 PRÁTICA COMPLEMENTAR (DIVERTIDA)

- SQL Murder Mystery
    
- Mode SQL
    
- Codingame SQL
    

---

# 📚 CURSOS E CONTEÚDOS

## Principal

- **Curso do Luiz Otávio Miranda (Udemy)** → SQL + Python
    

## Complementar (gratuito)

- SQLBolt
    
- Mode SQL Tutorial
    
- W3Schools SQL
    
- Artigos Real Python
    

❌ Não comprar curso novo agora.

---

# 🌍 INGLÊS NO MÓDULO 3

- Ler queries em inglês
    
- Termos: table, row, column, join, foreign key
    
- Ler docs MySQL em inglês com tradutor
    

---

# ✅ CHECKPOINT FINAL — MÓDULO 3

Você avança se:

- modela banco antes do código
    
- escreve SQL sem copiar
    
- entende JOINs
    
- integra Python + banco
    
- pensa dados como parte do sistema
    

---

## 🧠 REGRA FINAL DO MÓDULO 3

> **Backend começa no banco,  
> não no framework.**