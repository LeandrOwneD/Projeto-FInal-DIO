# DIO Agent — Especialização em Análise de Vulnerabilidades

Evolução do DIO Agent com foco em segurança defensiva (AppSec e infraestrutura), estruturada por meio de arquivos de instrução, base de conhecimento e skill dedicada.

## Objetivo da especialização

Em vez de responder diretamente com correções genéricas, o agente passa a investigar o contexto do ambiente antes de agir, classifica o risco com base em impacto, probabilidade e severidade, referencia técnicas do MITRE ATT&CK e orienta a mitigação de forma padronizada.

## Estrutura do repositório

```text
.
├── README.md
├── AGENTS.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
└── lab/
    └── app.py
```

## Arquivos criados e alterados

### 1. Skill de Análise (`skills/vulnerability-analysis/SKILL.md`)

Roteiro de execução da skill com regras defensivas, perguntas obrigatórias de contexto e formato fixo de relatório:

```markdown
---
name: vulnerability-analysis
description: Roteiro estruturado para análise defensiva de vulnerabilidades, avaliação de contexto, impacto, probabilidade, severidade e orientação de correção.
---

# Análise de Vulnerabilidades

Use esta skill sempre que o usuário apresentar um código, configuração de servidor, arquitetura ou cenário suspeito para revisão de segurança.

## Regras obrigatórias

1. **Nunca entregue comandos de exploração ofensiva ou payloads prontos para ataque.**
2. **Não pule para a correção antes de entender o ambiente.** Se faltar contexto mínimo, faça perguntas objetivas antes de concluir a análise.
3. **Mantenha um formato padrão em toda análise concluída.**

## Etapa 1: Coleta de contexto

Antes de classificar o risco final, verifique se as informações abaixo estão claras. Caso não estejam, pergunte de forma direta:

- O ativo está exposto à internet pública ou restrito a uma rede interna/laboratório?
- Qual o tipo de dado processado ou armazenado (credenciais, dados pessoais, logs de teste)?
- Existe autenticação, firewall ou camada de proxy na frente do serviço?
- Qual é o sistema operacional, runtime ou banco de dados envolvido?

## Etapa 2: Avaliação técnica e classificação

Com o contexto confirmado, estruture a resposta exatamente nestes blocos:

- **Resumo da falha:** descrição técnica direta do problema identificado (ex.: SQL Injection, exposição de serviço, permissão excessiva).
- **Mapeamento (MITRE ATT&CK / CWE):** técnica ou fraqueza relacionada ao comportamento observado.
- **Impacto:** o que pode ser comprometido (Confidencialidade, Integridade e/ou Disponibilidade).
- **Probabilidade:** Baixa, Média ou Alta, justificada pela exposição e facilidade de exploração.
- **Severidade:** Baixa, Média, Alta ou Crítica, combinando impacto e probabilidade.
- **Orientação de correção:** passos práticos e seguros para mitigar o problema, incluindo exemplo de código ou configuração corrigida.
- **Validação:** como testar e confirmar que a correção funcionou no laboratório.
```

### 2. Documentação da Skill (`skills/vulnerability-analysis/README.md`)

Explicação do funcionamento da skill para consulta humana:

```markdown
# Skill: vulnerability-analysis

Esta skill orienta o agente a conduzir revisões de segurança de forma metódica, evitando respostas apressadas ou genéricas.

## Como funciona

1. **Triagem de contexto:** antes de recomendar ações, o agente identifica lacunas sobre exposição de rede, sensibilidade dos dados e controles já existentes.
2. **Padronização da saída:** toda análise segue uma estrutura fixa contendo resumo técnico, referência MITRE ATT&CK/CWE, impacto na tríade CIA, probabilidade, severidade e plano de mitigação.
3. **Foco defensivo:** o roteiro bloqueia respostas voltadas à exploração ofensiva e prioriza correção e validação em ambiente controlado.
```

### 3. Base de Conhecimento (`agent/knowledge/security-basics.md`)

Conceitos fundamentais de segurança usados como referência pelo agente:

```markdown
# Fundamentos de Segurança da Informação

## Conceitos centrais

- **Vulnerabilidade:** fraqueza em código, configuração, arquitetura ou processo que pode ser explorada.
- **Ameaça:** agente, evento ou ação com potencial de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a probabilidade de uma ameaça explorar uma vulnerabilidade e o impacto resultante para o ativo.

## Tríade CIA

- **Confidencialidade:** garantir que informações sejam acessadas apenas por pessoas ou sistemas autorizados.
- **Integridade:** assegurar que dados e configurações não sejam acessados ou destruídos de forma indevida.
- **Disponibilidade:** manter sistemas, serviços e dados acessíveis quando necessários.

## Boas práticas defensivas

- Validar e sanitizar entradas no lado do servidor; usar consultas parametrizadas (*prepared statements*) para acesso a banco de dados.
- Aplicar o princípio do menor privilégio em usuários de sistema, bancos de dados e containers.
- Reduzir a superfície de ataque fechando portas desnecessárias e restringindo acessos administrativos por firewall ou VPN.
- Manter logs estruturados e validar correções com testes reproduzíveis antes de publicar alterações.
```

### 4. Ajuste de Persona (`agent/persona.md`) e Registro (`AGENTS.md`)

Trecho adicionado em `agent/persona.md`:

```markdown
## Postura em Segurança (AppSec e Infraestrutura)

Ao atuar em revisões de código, servidores ou configurações de rede, adote postura consultiva e defensiva. Priorize compreender o cenário antes de propor mudanças, avalie impacto, probabilidade e severidade com base na tríade CIA e utilize a skill `vulnerability-analysis` para manter consistência nas entregas.
```

Linha adicionada na tabela de skills em `AGENTS.md`:

```markdown
| `vulnerability-analysis` | `skills/vulnerability-analysis/SKILL.md` | Revisão de código vulnerável, análise de exposição de servidores e classificação de risco (impacto, probabilidade e severidade). |
```

### 5. Código de Laboratório (`lab/app.py`)

Exemplo controlado utilizado nos testes de detecção e mitigação de SQL Injection:

```python
import sqlite3

def login_vulneravel(usuario: str, senha: str) -> bool:
    conn = sqlite3.connect(":memory:")
    cursor = conn.cursor()
    cursor.execute("CREATE TABLE usuarios (usuario TEXT, senha TEXT)")
    cursor.execute("INSERT INTO usuarios VALUES ('admin', 'segredo123')")

    # Falha intencional para teste em laboratório (SQL Injection)
    query = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
    cursor.execute(query)
    resultado = cursor.fetchone()
    conn.close()
    return resultado is not None

def login_seguro(usuario: str, senha: str) -> bool:
    conn = sqlite3.connect(":memory:")
    cursor = conn.cursor()
    cursor.execute("CREATE TABLE usuarios (usuario TEXT, senha TEXT)")
    cursor.execute("INSERT INTO usuarios VALUES ('admin', 'segredo123')")

    # Consulta parametrizada
    query = "SELECT * FROM usuarios WHERE usuario = ? AND senha = ?"
    cursor.execute(query, (usuario, senha))
    resultado = cursor.fetchone()
    conn.close()
    return resultado is not None
```

## Melhoria implementada

Padronização da saída de análise de risco em blocos fixos (**Resumo da falha**, **Mapeamento MITRE ATT&CK / CWE**, **Impacto**, **Probabilidade**, **Severidade**, **Orientação de correção** e **Validação**), permitindo comparar diferentes cenários técnicos com o mesmo critério.

## Como executar no harness

1. Clone este repositório e acesse a pasta raiz do projeto pelo terminal (importante rodar o comando dentro da pasta para que o harness carregue `AGENTS.md`, `agent/` e `skills/`):

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
hermes
```

2. Para reproduzir os testes realizados:
   - Solicite a revisão do arquivo `lab/app.py` (cenário de SQL Injection e validação após consulta parametrizada).
   - Descreva um cenário de infraestrutura (ex.: servidor Ubuntu de laboratório exposto na internet) e observe o agente coletando o contexto antes de recomendar ações.