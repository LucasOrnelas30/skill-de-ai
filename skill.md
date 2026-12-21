# 🛡️ DIO Agent - Mentor de Cibersegurança

Evolução do [DIO Agent](https://github.com) transformado em um especialista em AppSec e Cibersegurança defensiva, desenvolvido como desafio de projeto da DIO.

## 🎯 A Especialização e o Porquê
O agente foi adaptado para atuar como um **mentor de segurança da informação**. Em vez de entregar códigos prontos ou comandos imediatos, ele investiga o contexto do ambiente, avalia **impacto, probabilidade e severidade**, e guia o estudante na mitigação de vulnerabilidades de forma analítica e segura.

## 📂 Arquivos Criados e Alterados
* **`skills/vulnerability-analysis/SKILL.md`**: Roteiro passo a passo que ensina o agente a coletar contexto, classificar riscos e orientar correções sem dar respostas prontas.
* **`skills/vulnerability-analysis/README.md`**: Documentação explicando o funcionamento da nova skill.
* **`agent/knowledge/security-basics.md`**: Base de conhecimento contendo conceitos de Vulnerabilidade, Ameaça, Risco, Tríade CIA e boas práticas defensivas.
* **`agent/persona.md`**: Ajuste no tom de voz para que o agente adote uma postura investigativa, cautelosa e focada em defesa.
* **`AGENTS.md`**: Inclusão da skill `vulnerability-analysis` na tabela principal de habilidades do agente.

## 🚀 Melhoria Implementada
*(Descreva aqui a melhoria que você escolheu. Exemplo: "Implementei um formato padronizado de saída em tabela para que toda análise apresente claramente Impacto, Probabilidade, Severidade e Referência MITRE ATT&CK.")*

## 💻 Como Rodar o Projeto
1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Abra o terminal **dentro da pasta raiz do projeto** (onde está o arquivo `AGENTS.md`).
3. Inicie o harness (ex: Hermes) e descreva um cenário de laboratório ou peça a análise de um código.

## 📸 Evidências e Testes
*(Cole aqui os prints dos seus testes)*
* **Análise de Código (`app.py`)**: Print mostrando o agente identificando SQL Injection, citando o MITRE ATT&CK e validando a correção com consultas parametrizadas.
* **Análise de Cenário**: Print demonstrando o agente fazendo perguntas de contexto sobre um servidor Ubuntu antes de sugerir comandos.
