<div align="center">

# 💼 SCDI — Sistema de Controle de Despesas e Impostos

**Especificação de Requisitos de Software (ERS) para um sistema web que organiza as finanças e estima os impostos de freelancers e autônomos.**

![Documento](https://img.shields.io/badge/documento-ERS%20v1.0-blue?style=for-the-badge)
![Equipe](https://img.shields.io/badge/squad-Charlie-purple?style=for-the-badge)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=for-the-badge)

</div>

---

## 🎯 Sobre

O **SCDI** foi pensado para **substituir o controle manual de contabilidade** de quem trabalha por conta própria. O sistema separa receitas e despesas entre **pessoais** e **profissionais**, organiza tarefas e finanças por mês, emite relatórios de lucro e prejuízo e estima os impostos trimestrais.

Este repositório guarda a **ERS (Especificação de Requisitos de Software), versão 1.0, de 17/04/2026**, feita pela equipe Charlie na disciplina de requisitos de software.

📄 **[Abrir o documento completo (.docx)](<SCDI Documento Requisitos x (1) (2).docx>)**

## 👥 Equipe Charlie

| Papel | Nome |
| --- | --- |
| **Tech Lead** | Rodrigo Nunes |
| Squad | Márcio Antônio Silva |
| Squad | Gustavo Silva Costa |
| Squad | Ana Júlia Nascimento |

## ✅ Requisitos funcionais

| ID | Requisito | Prioridade |
| --- | --- | :---: |
| RF-01 | Cadastro e autenticação de usuário (criar conta, entrar e recuperar senha) | Alta |
| RF-02 | Registro de receitas e despesas, com valor, data, descrição e categoria | Alta |
| RF-03 | Separação entre pessoal e profissional, automática ou manual | Alta |
| RF-04 | Dashboard com saldo, despesas mensais e lucro por período | Média |
| RF-05 | Upload de comprovantes (recibos e notas fiscais) nas transações | Média |

## ⚙️ Requisitos não funcionais

| ID | Categoria | Resumo |
| --- | --- | --- |
| RNF-01 | Usabilidade | Registrar uma transação em até 3 passos e em até 10 segundos |
| RNF-02 | Desempenho | Respostas rápidas, sem travamentos perceptíveis (meta de 99,5%) |
| RNF-03 | Usabilidade | Tarefa principal sem necessidade de treinamento |
| RNF-04 | Segurança | Autenticação, validação de entrada e proteção de dados sensíveis |

## 📏 Regras de negócio

- **RN-01** Classificar transações como pessoais ou profissionais
- **RN-02** Registrar toda receita profissional
- **RN-03** Registrar despesas dedutíveis ligadas à atividade
- **RN-04** Calcular o lucro (receitas − despesas) e estimar o imposto
- **RN-05** Gerar relatórios de lucro e prejuízo automaticamente
- **RN-06** Guardar o histórico financeiro

## 🧭 Caso de uso

**UC-01 — Realizar controle de despesas e impostos**, com fluxo principal, fluxos alternativos e matriz de rastreabilidade ligando requisitos, regras e caso de uso (detalhes no documento).

## 🧱 Restrições técnicas

- Navegadores: **Chrome, Firefox e Edge** (últimas duas versões estáveis)
- Autenticação por **SSO institucional (SAML 2.0)**
- Banco de dados: **PostgreSQL 15 ou superior**

## 📚 Referências

O documento segue o padrão ISO/IEC/IEEE para ERS e usa Sommerville (2011) como base dos requisitos não funcionais.

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo [`LICENSE`](LICENSE).
