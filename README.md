<p align="center">
  <img src="./assets/banner.svg" alt="Gustavo Rafael — Analista de Migração & Dados" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=700&lines=Migrando+sistemas+legados+com+dados+no+centro;Pipelines+ELT+com+Python%2C+BigQuery+e+dbt;Modelagem+dimensional+e+qualidade+de+dados;Treinando+a+rotina+real+de+Engenharia+de+Dados" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gustavorafael09"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/Gusouzd/portfolio"><img src="https://img.shields.io/badge/Portf%C3%B3lio-38bdf8?style=for-the-badge&logo=astro&logoColor=0b1220" /></a>
  <img src="https://img.shields.io/badge/São_Paulo,_SP-0f172a?style=for-the-badge&logo=googlemaps&logoColor=38bdf8" />
  <img src="https://img.shields.io/badge/Aberto_a_oportunidades_em_Dados-0f172a?style=for-the-badge&logo=databricks&logoColor=a78bfa" />
</p>

---

## 👋 Em 30 segundos

> Construo "esteiras" automáticas de dados: elas buscam informação em várias fontes, organizam, conferem a qualidade e entregam tudo pronto para análise. Hoje atuo com **migração de sistemas e dados** e estou me preparando para minha primeira posição como **Engenheiro de Dados**.

<table>
<tr>
<td align="center" width="25%"><b>3</b><br/><sub>projetos de dados<br/>ponta a ponta</sub></td>
<td align="center" width="25%"><b>49</b><br/><sub>testes automatizados<br/>nos projetos</sub></td>
<td align="center" width="25%"><b>100 mil+</b><br/><sub>pedidos analisados<br/>(Olist)</sub></td>
<td align="center" width="25%"><b>N1 → N2 → Dados</b><br/><sub>trajetória na<br/>Omnismart</sub></td>
</tr>
</table>

```python
class Gustavo:
    cargo      = "Analista de Migração & Dados @ Omnismart"
    formacao   = ["Ciência da Computação — Anhembi Morumbi",
                  "Pós em Big Data & Inteligência Analítica — PUCPR (cursando)"]
    trajetoria = ["Suporte N1", "Suporte N2", "Migração & Dados", "Engenharia de Dados 🎯"]
    foco       = ["Pipelines ELT", "Modelagem dimensional", "Qualidade de dados", "Dashboards"]
```

---

## 🚀 Projetos em destaque

<table>
<tr>
<td width="50%" valign="top">

### 🧑‍💻 [rotina-engenharia-dados](https://github.com/Gusouzd/rotina-engenharia-dados) &nbsp;![status](https://img.shields.io/badge/status-em_andamento-22c55e?style=flat-square)

**Simulação de um emprego de Engenheiro de Dados Júnior.** Configurei o **Claude Code como meu gestor**: ele abre tickets com contexto, prazo e critérios de aceite, revisa meu código em rodadas e registra tudo (1:1s, ADRs, incidentes).

```
Ticket DE-00X ─▶ Entrega ─▶ Code review ─▶ Aprovação
 (contexto+prazo) (código+testes)  do gestor    ou ajustes
```

✅ DE-001: feriados via BrasilAPI → PostgreSQL<br>
✅ Carga **idempotente** (`ON CONFLICT`) + retry + validação<br>
✅ **42 registros**, **4 testes** pytest, **2 rodadas** de review

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/-SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

</td>
<td width="50%" valign="top">

### 🔄 controle-de-migrações &nbsp;![interno](https://img.shields.io/badge/uso-interno-64748b?style=flat-square)

Sistema interno que **acompanha cada migração de PABX** passo a passo, com painéis que mostram onde estão os gargalos e quem precisa de apoio.

```
Etapas da migração ─▶ PostgreSQL ─▶ Streamlit
                              └──▶ Power BI
```

📍 Rastreio de etapas por cliente<br>
📈 Métricas de qualidade e gargalos por responsável<br>
📊 Indicadores estratégicos em Power BI

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/-Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏦 [bcb-indicadores-pipeline](https://github.com/Gusouzd/bcb-indicadores-pipeline)

Pipeline **automatizado** que coleta diariamente **SELIC, IPCA e câmbio (USD)** da API SGS do Banco Central.

```
API BCB ─▶ Python ─▶ BigQuery ─▶ dbt ─▶ Star schema
            ⏰ GitHub Actions · dias úteis às 6h
```

✅ Carga **idempotente** (MERGE incremental)<br>
✅ Modelagem dimensional (fato + dimensões)<br>
✅ **19 testes** de qualidade com dbt

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![BigQuery](https://img.shields.io/badge/-BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/-dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Actions](https://img.shields.io/badge/-Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
<td width="50%" valign="top">

### 🛒 [olist-payments-analytics](https://github.com/Gusouzd/olist-payments-analytics)

ELT sobre **~100 mil pedidos** do e-commerce brasileiro, com análise de **meios de pagamento, vouchers e parcelamento**.

```
Kaggle ─▶ Python ─▶ BigQuery ─▶ dbt
          staging → intermediate → marts
```

💳 Crédito: **mais de 70%** do valor transacionado<br>
📈 Ticket médio de **R$ 163** em **3,5 parcelas**<br>
✅ **26 testes** passando e DAG documentado

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![BigQuery](https://img.shields.io/badge/-BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/-dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![pandas](https://img.shields.io/badge/-pandas-150458?style=flat-square&logo=pandas&logoColor=white)

</td>
</tr>
</table>

---

## 🛠️ Habilidades

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,postgres,mongodb,docker,aws,gcp,git,github,githubactions,linux&theme=dark" />
</p>

| | |
|---|---|
| 🧱 **Modelagem** | Modelagem dimensional (Star e Snowflake schema), arquitetura medalhão, dados não estruturados, NoSQL (MongoDB) |
| 🐍 **Linguagens** | Python (pandas, SQLAlchemy) · **SQL avançado** |
| ⚙️ **Pipelines** | dbt, Airflow e workflows, GitHub Actions, Docker |
| ☁️ **Nuvem e bancos** | BigQuery, PostgreSQL, Redshift, AWS (EC2, S3) |
| 📊 **BI** | Power BI (básico), Streamlit |
| 🤝 **Métodos** | Metodologias ágeis, code review, documentação |

<sub>🟢 Em projetos: Python, SQL, BigQuery, dbt, PostgreSQL, SQLAlchemy, Docker, Streamlit, GitHub Actions · 📚 Estudando/aprofundando: Airflow, Redshift, AWS, MongoDB, Snowflake schema</sub>

---

## 💼 O que faço hoje

<table>
<tr>
<td width="50%" valign="top">

**🔄 Migração de plataforma**
- Conduzo a migração de clientes do **PABX legado** para a nova plataforma, do levantamento de requisitos até a virada de chave
- Configuro ambientes **VoIP**: ramais, filas, URAs, troncos, DIDs, rotas, chatbots e pesquisas de satisfação
- Comparo componentes migrados com os existentes no ambiente antigo e **elimino configurações obsoletas**

</td>
<td width="50%" valign="top">

**📊 Dados aplicados à operação**
- Construí um **sistema interno de controle de migrações** com **PostgreSQL, Python e Streamlit**, com rastreio de etapas, métricas de qualidade e análise de gargalos por responsável
- Criei **dashboards em Power BI** que transformam o controle operacional em **indicadores estratégicos**

</td>
</tr>
</table>

---

## 🐍 Contribuições

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gusouzd/Gusouzd/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Gusouzd/Gusouzd/output/snake-light.svg" />
    <img alt="Animação de contribuições" src="https://raw.githubusercontent.com/Gusouzd/Gusouzd/output/snake-dark.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Gusouzd&label=Visitas+no+perfil&color=38bdf8&style=flat-square" />
</p>
