# Análise de Retenção de Clientes para Redução de Churn 📊📉

Este projeto apresenta um estudo de caso detalhado sobre o cancelamento de clientes (Churn) em uma empresa de telecomunicações. O objetivo foi transformar dados brutos em insights estratégicos para estancar perdas financeiras.

## 📋 Sobre o Projeto
Utilizando um dataset de 7.043 clientes, a análise foca em identificar padrões de comportamento que levam ao cancelamento e quantificar o impacto financeiro dessas perdas. Através de manipulação de dados e visualizações, foi possível isolar grupos de altíssimo risco e propor ações proativas.

## 🔍 Principais Insights
* **Taxa de Churn Geral:** 26,54%.
* **O "Vale da Morte":** A maior concentração de cancelamentos ocorre nos primeiros meses de contrato, evidenciando uma falha no onboarding.
* **O Grupo Crítico:** Clientes com **Fibra Ótica**, pagamento via **Boleto Eletrônico** e contrato **Mensal** apresentam uma taxa de churn alarmante de **60,37%**.
* **Impacto Financeiro:** A perda estimada apenas para o grupo crítico é de **R$ 68.368,86 por mês**, totalizando mais de R$ 800 mil ao ano.

## 🛠️ Tecnologias Utilizadas
* **Python 3.12**
* **Pandas:** Limpeza e tratamento de dados (conversão de tipos e tratamento de nulos).
* **Matplotlib & Seaborn:** Criação de gráficos de densidade (KDE) e barras para storytelling visual.

## 📈 Plano de Ação Proposto
Com base nos dados, as recomendações de negócio incluem:
1. **Campanha de Onboarding:** Suporte proativo focado no 2º mês de casa para estabilizar novos clientes.
2. **Incentivo à Automação:** Descontos para migração de Boleto para Débito Automático, reduzindo a fricção mensal de pagamento.
3. **Suporte Premium para Fibra:** Atendimento técnico prioritário para usuários de Fibra Ótica, o serviço com maior taxa de cancelamento.

## 🚀 Como Executar
1. Clone o repositório.
2. Certifique-se de ter as bibliotecas instaladas: `pip install pandas matplotlib seaborn`.
3. Execute o arquivo `script.ipynb` em um ambiente Jupyter ou VS Code.

---
**Nota:** Este é um estudo de caso baseado em dados públicos (Kaggle).
