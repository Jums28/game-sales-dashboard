# 🎮 Game Sales Dashboard: Vendas Globais de Jogos

Dashboard interativo criado no **Looker Studio (Data Studio)** para analisar as vendas dos **101 jogos mais vendidos da história**, em milhões de unidades.

🔗 **[Ver o dashboard interativo no Looker Studio](https://datastudio.google.com/reporting/2f68e63b-f27e-47b4-9993-f821e482be4c)**

![Game Sales Dashboard](dashboard.png)

## 🎯 Objetivo

Responder, de forma visual e rápida, a perguntas de negócio sobre o mercado de games:

- Em quais regiões os jogos mais vendidos fazem mais sucesso?
- Quais plataformas concentram as vendas?
- Quais gêneros e publishers dominam o ranking?

## 🗂️ Dados

Base com os 101 jogos mais vendidos (1982 a 2015), com plataforma, ano, gênero, publisher e vendas por região. Para o gráfico por região, a base foi reorganizada em formato longo (uma linha por jogo e região, com as colunas `Region` e `Sales`).

## 📊 O que o dashboard mostra

| Visualização | Tipo de gráfico |
|---|---|
| Total de vendas | Scorecard (KPI) |
| Vendas por país/região (América do Norte, Europa, Japão, Outros) | Colunas |
| Vendas por plataforma (Wii, DS, X360, GB, PS3...) | Colunas |
| Vendas por gênero | Rosca (donut) |
| Vendas por publisher | Barras horizontais |

## 💡 Principais insights

- **1.469,4 milhões de unidades** vendidas no total pelos 101 jogos.
- A **América do Norte** responde por quase metade das vendas (708,8 mi), seguida pela Europa (422,9 mi) e pelo Japão (205,2 mi).
- O **Wii** é a plataforma líder (338 mi), à frente do DS (207 mi) e do Xbox 360 (190 mi).
- **Shooter** (17,5%) e **Platform** (17,1%) são os gêneros mais vendidos.
- A **Nintendo** domina com folga o ranking de publishers, bem à frente de Activision e Take-Two.

## 🛠️ Ferramentas

- Looker Studio (Data Studio)
- Base de dados de vendas de games em CSV

---

👩‍💻 Desenvolvido por **Juliana Marques**, Cientista de Dados formada pela EBAC · [LinkedIn](https://www.linkedin.com/in/juliana-marques-564890322) · [GitHub](https://github.com/Jums28)
