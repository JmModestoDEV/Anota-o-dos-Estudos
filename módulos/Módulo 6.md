# 🧩 MÓDULO 6 — DEPLOY, DEVOPS BÁSICO E PROJETO ÂNCORA (NÍVEL MERCADO)

---

## 🎯 Objetivo do Módulo 6

Ensinar você a:

- colocar sistemas **em produção**
    
- entender **ambientes** (dev/prod)
    
- usar **Docker** de forma prática
    
- automatizar **build/test/deploy**
    
- finalizar um **Projeto Âncora completo**
    
- ficar **pronto para aplicar para vagas**
    

> Código que não roda em produção **não conta** para o mercado.

---

## 🧠 O QUE MUDA DO MÓDULO 5 → 6

No Módulo 5:

- você integrou front + back
    
- criou sistema funcional
    

No Módulo 6:

- você **profissionaliza**
    
- automatiza
    
- publica
    
- apresenta como produto
    

---

# 🧠 6.1 — O QUE É DEPLOY (MENTALIDADE)

---

## O que estudar

- O que é deploy
    
- Diferença entre:
    
    - ambiente local
        
    - staging
        
    - produção
        
- O que muda quando “vai pro ar”
    

---

## Por que estudar

Sistema real:

- roda fora do seu PC
    
- precisa de config
    
- precisa de segurança
    

---

## Conceito-chave

> Deploy é **parte do desenvolvimento**, não etapa extra.

---

## Critério de avanço

- Você explica o que muda do local para produção
    

---

# 🧠 6.2 — VARIÁVEIS DE AMBIENTE E CONFIGURAÇÃO

---

## O que estudar

- Variáveis de ambiente
    
- `.env`
    
- Separar:
    
    - config
        
    - código
        
- Nunca subir senha no Git
    

---

## Por que estudar

Vazamento de segredo = reprovação em entrevista.

---

## Onde estudar

- Docs FastAPI (Settings)
    
- Artigos simples sobre `.env`
    

---

## Critério de avanço

- Seu projeto roda sem senha hardcoded
    

---

# 🧠 6.3 — DOCKER (BASE SÓLIDA)

---

## O que estudar

- O que é container
    
- Docker vs máquina virtual
    
- Dockerfile
    
- Imagem vs container
    

---

## Por que estudar

Docker:

- padroniza ambiente
    
- evita “na minha máquina funciona”
    
- é exigência de mercado
    

---

## Onde estudar

- Docs oficiais do Docker
    
- Tutoriais introdutórios simples
    

---

## Conceito-chave

> Docker empacota **ambiente + código**.

---

## Critério de avanço

- Você sobe sua API com Docker
    

---

# 🧠 6.4 — DOCKER NA PRÁTICA (BACK + FRONT)

---

## O que estudar

- Dockerfile para backend
    
- Dockerfile para frontend
    
- docker-compose
    
- Serviços (API, banco, front)
    

---

## Estrutura exemplo

`docker-compose.yml backend/  └── Dockerfile frontend/  └── Dockerfile`

---

## Por que estudar

Sistemas reais têm **mais de um serviço**.

---

## Critério de avanço

- Tudo sobe com `docker-compose up`
    

---

# 🧠 6.5 — CI/CD (AUTOMAÇÃO BÁSICA)

---

## O que estudar

- O que é CI/CD
    
- Pipeline simples
    
- Rodar testes automaticamente
    
- Build automático
    

---

## Onde estudar

- Docs do GitHub (Actions)
    
- Exemplos simples de pipeline
    

---

## Conceito-chave

> Se quebra no CI, não vai pra produção.

---

## Critério de avanço

- Pipeline roda testes ou build sozinho
    

---

# 🧠 6.6 — DEPLOY REAL (COLOCAR NO AR)

---

## O que estudar

- Plataformas de deploy:
    
    - Render
        
    - Railway
        
    - Fly.io
        
    - Vercel (front)
        
- Configurar env
    
- Subir Docker
    

---

## Por que estudar

Entrevista técnica SEM link no ar perde força.

---

## Critério de avanço

- Projeto acessível por URL pública
    

---

# 🧠 6.7 — MONITORAMENTO E BOAS PRÁTICAS

---

## O que estudar

- Logs em produção
    
- Mensagens claras
    
- Não expor stacktrace
    
- Tratar falhas comuns
    

---

## Por que estudar

Produção **falha**.  
Dev bom **prevê isso**.

---

## Critério de avanço

- Erros são logados e não quebram tudo
    

---

# 🧠 6.8 — PROJETO ÂNCORA (OBRIGATÓRIO)

---

## Descrição

**Sistema Completo (Escola + Eventos)**  
Fullstack + backend profissional + deploy

---

## Requisitos técnicos mínimos

- API FastAPI
    
- Banco MySQL
    
- Autenticação JWT
    
- Front-end React
    
- Docker
    
- Variáveis de ambiente
    
- Deploy real
    
- README profissional
    

---

## Funcionalidades sugeridas

- Usuários e permissões
    
- Eventos / turmas
    
- Inscrições / matrículas
    
- Relatórios simples
    
- Dashboard
    

---

## Qualidade exigida

- Código organizado
    
- Camadas claras
    
- Commits compreensíveis
    
- README explica o sistema
    

---

## Critério de sucesso

- Você apresenta o projeto em **5 minutos**
    
- Consegue explicar decisões técnicas
    
- Sistema funciona no ar
    

---

# 🧠 6.9 — PORTFÓLIO E EMPREGABILIDADE

---

## O que estudar

- GitHub como currículo
    
- README profissional
    
- Screenshots e GIFs
    
- Explicar projeto em texto
    

---

## Estrutura de README

- O que é o projeto
    
- Tecnologias usadas
    
- Como rodar
    
- Link em produção
    
- Prints
    

---

## Critério de avanço

- Qualquer recrutador entende seu projeto
    

---

# 🌍 INGLÊS NO MÓDULO 6

- Termos: deploy, build, pipeline, container
    
- Ler docs Docker em inglês
    
- Assistir vídeos curtos em inglês sobre DevOps
    

---

# ✅ CHECKPOINT FINAL — MÓDULO 6

Você concluiu o ciclo se:

- seu sistema está no ar
    
- usa Docker
    
- tem CI/CD básico
    
- protege segredos
    
- apresenta projeto com clareza
    
- sente segurança para aplicar para vagas
    

---

## 🧠 REGRA FINAL DO MÓDULO 6

> **Dev profissional entrega software rodando.**