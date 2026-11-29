# Simulação de Auditoria de Controles Gerais de TI (ITGC) — TechSolutions Brasil

> **Aviso de Simulação Acadêmica:** Este projeto foi desenvolvido para fins educacionais e de portfólio com base na **TechSolutions Brasil** (empresa inteiramente fictícia) e no período hipotético de **01/01/2026 a 30/09/2026**. Os dados, colaboradores, tickets, logs, evidências e resultados são ilustrativos e não representam experiência profissional real, auditoria efetivamente executada nem permitem extrapolação estatística.

---

## 1. Objetivo e Contexto

Simulação acadêmica de avaliação de desenho e efetividade operacional de **Controles Gerais de TI (ITGC)**, demonstrando como estruturar a análise de riscos, inventário de controles, execução de testes amostrais, registro de achados e proposição de planos de ação.

---

## 2. Escopo e Metodologia

O escopo abrange cinco processos de ITGC, avaliados por meio de cinco riscos (`R-01` a `R-05`), cinco controles (`C-01` a `C-05`) e dez testes amostrais (`T-01` a `T-10`):

* **Gestão de acessos (`R-01` / `C-01`):** concessão e aprovação prévia de novos usuários (`T-01`, `T-02`).
* **Desligamento (`R-02` / `C-02`):** revogação tempestiva de acessos após desligamento (`T-03`, `T-04`).
* **Revisão periódica (`R-03` / `C-03`):** revisão trimestral de acessos e privilégios (`T-05`, `T-06`).
* **Gestão de mudanças (`R-04` / `C-04`):** registro, teste e aprovação prévia de mudanças em produção (`T-07`, `T-08`).
* **Contas privilegiadas (`R-05` / `C-05`):** uso individual e rastreabilidade de contas administrativas (`T-09`, `T-10`).

**Fluxo aplicado:** Entendimento do processo → Identificação de riscos → Definição de controles → Seleção de amostras → Inspeção de evidências → Avaliação → Documentação de achados e recomendações.

---

## 3. Resumo dos Resultados Simulados

| Indicador | Resultado |
| :--- | :---: |
| Testes executados | 10 |
| Testes aprovados | 5 |
| Testes com exceção / falha | 5 |
| Achados identificados | 5 (`F-01` a `F-05`) |
| Achados classificados como altos | 3 (`F-02`, `F-04`, `F-05`) |

---

## 4. Principais Achados e Plano de Ação Sugerido

| ID | Achado (Teste) | Classificação | Recomendação / Ação Prioritária | Responsável Sugerido | Prazo |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **F-01** | Acesso concedido sem aprovação prévia (`T-02`) | Médio | Bloquear provisionamento sem aprovação e monitorar exceções | Gestor de IAM / TI | 30 dias |
| **F-02** | Revogação tardia após desligamento (`T-04`) | Alto | Integrar comunicação RH–TI, definir SLA e gerar alertas de atraso | RH + TI | 15 dias |
| **F-03** | Revisão sem evidência de aprovação (`T-06`) | Médio | Padronizar checklist eletrônico, aprovação nominal e armazenamento | Donos dos sistemas | 30 dias |
| **F-04** | Mudança implantada antes da aprovação (`T-07`) | Alto | Exigir aprovação e evidência de teste antes do deploy | Gestão de mudanças | 30 dias |
| **F-05** | Conta administrativa compartilhada (`T-09`) | Alto | Eliminar contas compartilhadas e adotar contas individuais rastreáveis | Infraestrutura / Segurança | 15 dias |

---

## 5. Arquivos do Repositório

* `Relatorio_Executivo_Auditoria_ITGC.docx` — Relatório executivo com contexto, escopo, síntese dos testes, achados, plano de ação e limitações.
* `Matriz_e_Testes_ITGC_TechSolutions.xlsx` — Pasta de trabalho estruturada nas abas: `Leia-me`, `Matriz de Riscos`, `Controles`, `Testes`, `Achados`, `Plano de Ação` e `Resumo`.
* `README.md` — Visão geral e documentação do repositório.

---

## 6. Limitações e Declaração de Uso

Este material tem caráter exclusivamente didático e de portfólio. Nenhum teste foi executado em ambiente real, e o conteúdo não constitui opinião ou asseguração sobre qualquer organização existente nem substitui experiência profissional em auditoria.

---

## 7. Autor

**Pedro H. Sprenger do Nascimento**  
Graduando em Análise e Desenvolvimento de Sistemas — Centro Universitário de Brasília (CEUB)  
* LinkedIn: [linkedin.com/in/pedro-sprenger](https://www.linkedin.com/in/pedro-sprenger-3084232b5/)
* GitHub: [github.com/pedrosprenger](https://github.com/pedrosprenger)
