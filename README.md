# 📊 Python Insights - Analisando Cancelamento de Clientes

Projeto de análise de dados desenvolvido em Python para identificar os principais motivos de cancelamento de clientes e sugerir ações concretas para reduzir o churn.

## 📋 Sobre o Projeto

Uma empresa com mais de 800 mil clientes percebeu que a maioria da sua base eram clientes inativos — que já haviam cancelado o serviço. O objetivo foi analisar os dados para entender **por que os clientes cancelam** e **quais ações podem reverter esse cenário**.

## 🔍 Insights Encontrados

### 1. Contrato Mensal
- 100% dos clientes com contrato mensal cancelaram o serviço
- **Ação sugerida:** criar campanha de migração para planos anuais ou trimestrais com desconto

### 2. Ligações ao Call Center
- Clientes que ligaram mais de 4 vezes têm alta probabilidade de cancelamento
- **Ação sugerida:** criar alerta interno a partir da 3ª ligação e escalar para atendente sênior

### 3. Atraso no Pagamento
- Atrasos acima de 20 dias levam ao cancelamento
- **Ação sugerida:** disparar notificações e oferecer renegociação antes de chegar nos 15 dias

## 📊 Gráficos
### 1. Duração de contratos por assinatura
<img width="914" height="443" alt="image" src="https://github.com/user-attachments/assets/db942909-ad7c-4390-a20d-f4227fc2a716" />

### 2. Taxa de cancelamento por ligação ao Call Center
<img width="915" height="431" alt="image" src="https://github.com/user-attachments/assets/c658043c-f227-4293-a404-43476f3a870c" />

### 3. Taxa de atraso no pagamento em dias
<img width="914" height="433" alt="image" src="https://github.com/user-attachments/assets/aa192961-37af-487e-a0b1-eaecfdc7071e" />

## 📉 Resultado

Após filtrar os três fatores críticos, a taxa de cancelamento caiu significativamente, de 53% para 18%, demonstrando que ações direcionadas nesses pontos têm alto impacto na retenção.

## 🛠️ Tecnologias Utilizadas

- [Python 3](https://www.python.org/)
- [Pandas](https://pandas.pydata.org/) — leitura, limpeza e análise dos dados
- [Plotly](https://plotly.com/python/) — gráficos interativos
- [Jupyter Notebook](https://jupyter.org/) — ambiente de desenvolvimento

## 📁 Estrutura do Projeto

```
📦 python-insights-cancelamento
 ┣ 📄 analise.ipynb        # Notebook com a análise completa
 ┣ 📄 cancelamentos.csv    # Base de dados dos clientes
 ┗ 📄 README.md
```

## ▶️ Como Executar

**1. Clone o repositório**
```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```

**2. Instale as dependências**
```bash
pip install pandas openpyxl nbformat ipykernel plotly
```

**3. Abra o notebook**
```bash
jupyter notebook analise.ipynb
```

## 📊 Passo a Passo da Análise

1. **Importar a base de dados** — leitura do arquivo CSV com Pandas
2. **Visualizar os dados** — entender as colunas disponíveis e remover informações irrelevantes
3. **Tratar os dados** — remover valores vazios e corrigir inconsistências
4. **Análise inicial** — verificar quantidade e porcentagem de cancelamentos
5. **Análise detalhada** — gerar gráficos para cada coluna e identificar padrões
6. **Filtrar os dados** — aplicar os critérios identificados e medir o impacto

## 👨‍💻 Autor

Feito por **Kauã Kley** — projeto desenvolvido durante estudos de análise de dados com Python.
