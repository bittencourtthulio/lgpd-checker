# 🛡️ LGPD Checker — Skill para Claude Code

[![LGPD](https://img.shields.io/badge/LGPD-Lei%2013.709%2F2018-blue)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709compilado.htm)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

> Skill de análise de conformidade com a **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)** para projetos de software. Detecta automaticamente falhas de privacidade no código e gera um relatório detalhado com recomendações técnicas acionáveis.

---

## 📋 O que é

O **LGPD Checker** é um skill para [Claude Code](https://claude.ai/code) que analisa qualquer projeto de software e verifica sua conformidade com a LGPD brasileira. Ele examina o código-fonte em busca de 50+ problemas distribuídos em 11 categorias da lei, classifica cada problema por severidade e gera um relatório completo com plano de ação priorizado.

### Exemplo de uso

```
você: analisa meu projeto para conformidade com a LGPD

Claude: [lê os arquivos do projeto e gera o relatório abaixo]
```

**Saída gerada:**

```markdown
# 📋 Relatório de Conformidade LGPD
Projeto: minha-api
Status: ❌ NÃO CONFORME | Score: 42/100

## 🚨 Itens Críticos

### 🔴 [001] Chave JWT hardcoded no código-fonte
- Artigo LGPD: Art. 46
- Arquivo: src/auth.js:23
- Problema: jwt.sign(payload, 'minha-chave-secreta') expõe a chave no código
- Recomendação: Use process.env.JWT_SECRET e adicione ao .env

### 🔴 [002] Dados sensíveis expostos em logs
- Artigo LGPD: Art. 46 + Art. 5, II
- Arquivo: routes/user.js:45
- Problema: console.log registra CPF e condição de saúde do usuário
...
```

---

## 🔍 Categorias Analisadas

| Categoria | Artigos | O que verifica |
|---|---|---|
| **CAT-1** Bases Legais e Consentimento | Art. 7, 8, 9 | Opt-in explícito, revogação, finalidade declarada |
| **CAT-2** Minimização de Dados | Art. 6, III | Coleta do mínimo necessário, campos sem uso |
| **CAT-3** Dados Sensíveis | Art. 5, II; Art. 11 | Saúde, biometria, religião, etnia — tratamento especial |
| **CAT-4** Segurança Técnica | Art. 46, 47 | HTTPS, bcrypt, SQL injection, credenciais no código |
| **CAT-5** Logs e Auditoria | Art. 37 | Rastreabilidade sem expor dados pessoais |
| **CAT-6** Direitos dos Titulares | Art. 18 | Acesso, correção, exclusão, portabilidade |
| **CAT-7** Retenção e Eliminação | Art. 15, 16 | Política de retenção e deleção automática |
| **CAT-8** Privacy by Design | Art. 46, §2 | Pseudonimização, dados em URLs, analytics |
| **CAT-9** Transferência Internacional | Art. 33–36 | Dados enviados a serviços fora do Brasil |
| **CAT-10** Documentação e Governança | Art. 37, 41 | DPO, Política de Privacidade, RIPD, RAT |
| **CAT-11** Notificação de Incidentes | Art. 48 | Processo de resposta e comunicação de vazamentos |

---

## ⚡ Instalação

### Opção 1 — Instalar via arquivo .skill (recomendado)

1. Baixe o arquivo [`lgpd-checker.skill`](https://github.com/thuliobittencourt/lgpd-checker/releases/latest/download/lgpd-checker.skill)
2. Abra o **Claude Code**
3. Vá em **Settings → Skills → Install from file**
4. Selecione o arquivo `lgpd-checker.skill`

### Opção 2 — Instalar manualmente

```bash
# Clone o repositório
git clone https://github.com/thuliobittencourt/lgpd-checker.git

# Copie para o diretório de skills do Claude Code
cp -r lgpd-checker ~/.claude/skills/
```

### Opção 3 — Clonar direto no diretório de skills

```bash
cd ~/.claude/skills
git clone https://github.com/thuliobittencourt/lgpd-checker.git
```

---

## 🚀 Como usar

Depois de instalado, basta abrir um projeto no Claude Code e pedir a análise em linguagem natural:

```
# Análise completa do projeto
analisa meu projeto para conformidade com a LGPD

# Com contexto adicional
verifica se meu sistema de e-commerce está em conformidade com a lei de proteção de dados

# Focado em um arquivo específico
esse arquivo models/User.js tem alguma violação da LGPD?

# Antes de um deploy
preciso de uma auditoria LGPD antes de subir para produção
```

O skill é acionado automaticamente quando você menciona LGPD, proteção de dados, privacidade, conformidade com lei brasileira de dados pessoais, entre outros contextos relacionados.

---

## 📊 Severidade dos Problemas

| Nível | Símbolo | Critério |
|---|---|---|
| **CRÍTICO** | 🔴 | Violação direta da lei, risco de multa, vazamento iminente |
| **ALTO** | 🟠 | Lacuna significativa de conformidade |
| **MÉDIO** | 🟡 | Boa prática ausente, conformidade parcial |
| **BAIXO** | 🟢 | Melhoria recomendada, impacto menor |
| **INFO** | ℹ️ | Observação sem impacto direto |

### Status de Conformidade

- ✅ **CONFORME** — Nenhum item Crítico ou Alto encontrado
- ⚠️ **PARCIALMENTE CONFORME** — Apenas itens Médio/Baixo encontrados
- ❌ **NÃO CONFORME** — Um ou mais itens Crítico ou Alto encontrados

---

## 🛠️ Stacks suportadas

O skill analisa projetos em **qualquer linguagem**, incluindo:

- **Node.js / TypeScript** (Express, NestJS, Fastify, Next.js)
- **Python** (Django, FastAPI, Flask)
- **PHP** (Laravel, Symfony, WordPress)
- **Java / Kotlin** (Spring Boot)
- **Ruby** (Rails)
- **Go, Rust, e outras**

---

## 📁 Estrutura do Skill

```
lgpd-checker/
├── SKILL.md                          # Instruções principais do skill
└── references/
    ├── lgpd-artigos.md               # Artigos relevantes da lei comentados
    ├── checklist.md                  # 50+ verificações por categoria
    └── report-template.md            # Template do relatório gerado
```

---

## 📚 Referências Legais

- [Lei nº 13.709/2018 — Texto Completo (Planalto)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709compilado.htm)
- [ANPD — Autoridade Nacional de Proteção de Dados](https://www.gov.br/anpd)
- [Guia de Boas Práticas da ANPD](https://www.gov.br/anpd/pt-br/documentos-e-publicacoes/guia-de-boas-praticas)
- [Regulamento de Fiscalização da ANPD](https://www.gov.br/anpd/pt-br/assuntos/regulamentacao)

---

## ⚠️ Aviso Legal

Este skill é uma ferramenta de auxílio técnico e **não substitui assessoria jurídica especializada**. Para garantia completa de conformidade com a LGPD, consulte um advogado especializado em proteção de dados.

---

## 📝 Licença

MIT © 2024 — Contribuições são bem-vindas!

---

<p align="center">
  Feito com ❤️ para ajudar devs brasileiros a construir software mais seguro e em conformidade com a LGPD
</p>
