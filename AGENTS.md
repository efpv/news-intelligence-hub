# AGENTS.md — Instruções Locais (News Intelligence Hub)

> Contexto específico do repositório **News Intelligence Hub**. Leia este documento juntamente com as regras globais do workspace em [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).

---

## 1. Governança e Comunicação Global

Este projeto segue integralmente as regras do workspace central:
- **Comunicação**: Modo **`caveman ultra`** e **Execução Silenciosa** obrigatórios conforme definido no [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).
- **Pre-flight**: Verifique `git status --short --branch` antes de qualquer alteração.
- **Convenções**:
  - Python: [`../../rules/backend-python.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/backend-python.md).
  - Persistência e Cache: [`../../rules/database-data.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/database-data.md).

---

## 2. Visão Geral da Arquitetura & Domínio

Dashboard analítico em Streamlit que consolida feeds RSS (política, finanças, tecnologia e B3) com inteligência de sentimento e sincronização de carteira:
- **Entrada Principal**: `app.py`.
- **Módulos (`src/`)**:
  - `rss_reader.py`: Coleta tolerante a falhas por feed.
  - `sentiment.py`: Análise de sentimento de manchetes com TextBlob.
  - `sheets_store.py`: Persistência centralizada em nuvem (Google Sheets API) baseada em hash SHA-256 do e-mail.
  - `portfolio.py`: Gestão de ativos da B3 do usuário.
  - `config.py`: Lista mestre de feeds (`FEEDS`).
- **Segredos & Credenciais**: Configurados em `.streamlit/secrets.toml` (nunca versionar).

---

## 3. Diretrizes de Execução & Comandos

- **Tolerância a Falhas**: Erro em um feed RSS nunca deve quebrar o carregamento dos demais.
- **Cache Local**: Armazenamento temporário em `data/cache/` e preferências em `data/user_prefs/`.

```bash
# Execução local
streamlit run app.py

# Testes
pytest
```
