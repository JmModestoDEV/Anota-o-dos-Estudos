# 🧩 MÓDULO 2 — PROGRAMAÇÃO ESTRUTURADA E ORIENTAÇÃO A OBJETOS

_(Pensar em sistemas, não mais em scripts)_

---

## 🎯 Objetivo do Módulo 2

Transformar você de alguém que escreve **programas soltos** em alguém que **estrutura sistemas**, com código:

- organizado
    
- reutilizável
    
- legível
    
- próximo do padrão profissional
    

> Aqui você começa a pensar como **desenvolvedor**, não estudante.

---

## 🧠 O QUE MUDA DO MÓDULO 1 → 2

No Módulo 1:

- você resolve problemas
    
- escreve programas funcionais
    
- usa lógica básica
    

No Módulo 2:

- você **organiza o código**
    
- separa responsabilidades
    
- modela o mundo real em código
    
- começa a pensar em **arquitetura**
    

---

# 🧠 2.1 — ORGANIZAÇÃO DE CÓDIGO (NÍVEL PROFISSIONAL)

---

## O que estudar

- Arquivos vs módulos
    
- Importação (`import`, `from`)
    
- Organização por responsabilidade
    
- Evitar código duplicado
    

---

## Por que estudar

Código cresce.  
Sem organização:

- vira bagunça
    
- fica impossível manter
    
- ninguém contrata
    

---

## Onde estudar

- Curso do Luiz Otávio Miranda (seção de módulos/imports)
    
- Docs oficiais do Python (Modules)
    

---

## Como praticar

- Quebrar um programa grande em arquivos menores
    
- Separar:
    
    - lógica
        
    - entrada/saída
        
    - regras
        

---

## Critério de avanço

- Você consegue explicar **por que** um código está em um arquivo e não em outro
    

---

# 🧠 2.2 — FUNÇÕES AVANÇADAS (CÓDIGO LIMPO)

---

## O que estudar

- Funções pequenas
    
- Funções que fazem **uma coisa**
    
- Parâmetros bem nomeados
    
- Retorno vs print
    
- Funções puras (conceito)
    

---

## Por que estudar

Funções ruins:

- escondem bugs
    
- confundem leitura
    
- travam evolução
    

---

## Onde estudar

- Curso do Luiz Otávio Miranda (funções)
    
- Docs Python (Functions)
    

---

## Como praticar

- Refatorar código antigo
    
- Transformar blocos repetidos em funções
    
- Remover `print` desnecessário
    

---

## Critério de avanço

- Você consegue reaproveitar funções sem copiar código
    

---

# 🧠 2.3 — INTRODUÇÃO À ORIENTAÇÃO A OBJETOS (OOP)

---

## O que estudar

- O que é classe
    
- O que é objeto
    
- Atributos
    
- Métodos
    
- `__init__`
    

---

## Por que estudar

O mundo real é feito de **coisas com estado e comportamento**.  
Sistemas grandes **não vivem só de funções**.

---

## Onde estudar

- Curso do Luiz Otávio Miranda (OOP básica)
    
- Curso em Vídeo (Python OOP)
    
- Docs oficiais (Classes)
    

---

## Exemplo mental

- Aluno → nome, idade, notas
    
- Evento → nome, data, vagas
    
- Usuário → email, senha, permissões
    

---

## Critério de avanço

- Você consegue criar uma classe sem copiar exemplo
    

---

# 🧠 2.4 — ENCAPSULAMENTO E BOAS PRÁTICAS

---

## O que estudar

- Atributos públicos vs privados (conceito)
    
- Métodos para acessar dados
    
- Evitar mexer direto em tudo
    
- Responsabilidade da classe
    

---

## Por que estudar

Código sem limites:

- quebra fácil
    
- vira bagunça
    
- não escala
    

---

## Onde estudar

- Curso do Luiz Otávio Miranda
    
- Artigos simples sobre encapsulamento
    

---

## Como praticar

- Proteger dados sensíveis
    
- Criar métodos claros para ações
    

---

## Critério de avanço

- Você sabe dizer **o que pertence ou não a uma classe**
    

---

# 🧠 2.5 — COMPOSIÇÃO vs HERANÇA (NOÇÃO CORRETA)

---

## O que estudar

- Herança (conceito)
    
- Composição (conceito)
    
- Quando NÃO usar herança
    

---

## Por que estudar

Herança mal usada:

- gera código frágil
    
- cria dependência desnecessária
    

---

## Onde estudar

- Curso do Luiz Otávio Miranda
    
- Artigos introdutórios (Real Python)
    

---

## Regra prática

> Prefira **composição**.  
> Use herança só quando fizer sentido real.

---

## Critério de avanço

- Você consegue justificar sua escolha
    

---

# 🧠 2.6 — ESTRUTURA DE PROJETOS (PRÉ-BACKEND)

---

## O que estudar

- Estrutura de pastas
    
- Separação por domínio
    
- Arquivo principal (`main.py`)
    
- Arquivos auxiliares
    

---

## Estrutura exemplo

`projeto/ ├── main.py ├── models/ │   └── usuario.py ├── services/ │   └── cadastro.py └── utils/     └── validacoes.py`

---

## Por que estudar

Backend, API e banco **exigem isso**.

---

## Critério de avanço

- Você entende onde colocar cada coisa sem chute
    

---

# 🧠 2.7 — TRATAMENTO DE ERROS (CÓDIGO ROBUSTO)

---

## O que estudar

- try / except
    
- erros comuns
    
- mensagens claras
    
- não “engolir” erro
    

---

## Por que estudar

Sistema real **falha**.  
Dev profissional **prevê isso**.

---

## Onde estudar

- Curso do Luiz Otávio Miranda
    
- Docs Python (Exceptions)
    

---

## Critério de avanço

- Seu programa não quebra por qualquer entrada errada
    

---

# 📦 PROJETOS DO MÓDULO 2 (EVOLUTIVOS)

- Sistema de Biblioteca (OOP)
    
- Sistema Escolar simples (classes + organização)
    
- Sistema de Eventos básico (pré-backend)
    
- Refatoração completa de projetos do Módulo 1
    

---

# 🎮 PRÁTICA COMPLEMENTAR (OPCIONAL)

- Codingame (OOP challenges)
    
- CheckiO
    
- Projetos próprios
    

---

# 📚 CURSOS E CONTEÚDOS

## Principal

- **Curso do Luiz Otávio Miranda (Udemy)** → **PERFEITO para este módulo**
    

## Complementar (gratuito)

- Curso em Vídeo — OOP Python
    
- Corey Schafer (YouTube, inglês)
    
- Real Python (artigos)
    

❌ Não comprar curso novo agora.

---

# 🌍 INGLÊS NO MÓDULO 2

- Ler docs de classes em inglês
    
- Ver 1 vídeo curto em inglês por semana
    
- Anotar termos de OOP (class, object, method, attribute)
    

---

# ✅ CHECKPOINT FINAL — MÓDULO 2

Você está pronto para avançar se:

- organiza projetos em arquivos
    
- usa funções corretamente
    
- cria classes sem copiar
    
- entende encapsulamento
    
- pensa em entidades do mundo real
    
- consegue refatorar código antigo
    

---

## 🧠 REGRA FINAL DO MÓDULO 2

> **Antes de banco e API,  
> você precisa saber estruturar código.**