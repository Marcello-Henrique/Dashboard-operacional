# 📊 Dashboard Operacional

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Dashboard](https://img.shields.io/badge/Dashboard-BI-0B6E4F?style=for-the-badge)

Dashboard de fechamento diário de uma equipe de campo: produção de ordens de serviço (OS) por pessoa, comparação com a meta, atrasos na fila e evolução da semana — em **um único arquivo HTML que abre offline, com duplo clique**.

> ⚠️ **Versão de demonstração com dados 100% fictícios.** Nomes, equipes e números são inventados só para mostrar o funcionamento. A versão real roda com dados internos de trabalho, que não são públicos.

## 🎯 Problema

Acompanhar a produção diária de uma equipe de campo em planilhas soltas é lento e esconde o essencial: quem atingiu a meta, quem ficou abaixo, quantas ordens estão atrasadas na fila e se a semana está melhorando ou piorando. No fechamento do dia, a gestão precisa dessas respostas em segundos, não depois de montar tabela dinâmica.

## 💡 Solução

Um dashboard offline em arquivo único que consolida o fechamento do dia:

- **Cards de KPI** — OS concluídas, meta do dia, % da meta, OS atrasadas e média por pessoa
- **Gráfico de produção por pessoa vs. meta** — barras com linha de meta, cor diferente para quem ficou abaixo
- **Gráfico dos últimos 7 dias** — total diário da equipe, com o dia atual em destaque
- **Tabela de fechamento por pessoa** — produção, % da meta, atrasadas em destaque e status
- **Filtro por equipe e busca por nome** — os KPIs, o gráfico e a tabela recalculam na hora
- **Tema claro/escuro** e layout responsivo (funciona no monitor da equipe e no celular)

## ▶️ Demonstração ao vivo

**[Abrir o dashboard no navegador](https://marcello-henrique.github.io/Dashboard-operacional/)** — publicado via GitHub Pages, sem baixar nada.

## 🚀 Como abrir

Não precisa instalar nada nem de internet:

1. Baixe o repositório (botão verde **Code → Download ZIP**) ou clone com Git
2. Abra o arquivo `index.html` com duplo clique no navegador

Pronto. Tudo — estrutura, estilo, gráficos e dados de exemplo — está dentro desse arquivo.

## 🗂️ Estrutura

```
dashboard-operacional/
├── index.html          # o dashboard completo (HTML + CSS + JS embutidos)
├── dados-exemplo.csv   # os mesmos dados fictícios em CSV
└── README.md
```

O `dados-exemplo.csv` mostra a etapa anterior ao dashboard: os dados chegam estruturados (extrair → tratar/validar → visualizar). Na rotina real, essa base vem da exportação do sistema interno e passa por conferência antes de virar indicador.

## 🧠 Decisões técnicas

- **Arquivo único e offline:** a equipe usa em computador de trabalho, às vezes sem acesso liberado para instalar ferramentas. Um HTML que abre com duplo clique elimina instalação, servidor e dependência de rede.
- **Sem biblioteca de gráficos:** barras em `div`/SVG puro e JavaScript simples. Menos dependência, carregamento instantâneo e código fácil de manter.
- **Dados embutidos e separados da apresentação:** os números ficam em objetos JavaScript no topo do script (`EQUIPE`, `ULTIMOS_7_DIAS`), então trocar o dia é trocar os dados, sem mexer no layout.
- **Meta visível no gráfico:** a linha da meta e a cor diferente abaixo dela respondem "quem precisa de apoio?" num olhar, sem precisar ler número por número.
- **Atraso com destaque próprio:** produção alta com fila atrasada crescendo é um problema diferente de produção baixa — por isso atrasadas têm KPI e cor próprios, não ficam escondidas na média.

## ⚠️ Limitações honestas

- Nesta demonstração os dados são fixos no código; não há importação automática de planilha/CSV pela tela (na versão real, a atualização faz parte da rotina de fechamento).
- É um painel de leitura do dia/semana, não um sistema de gestão: não cadastra, não edita e não guarda histórico.
- A meta é única para toda a equipe (30 OS/pessoa/dia no exemplo); metas por tipo de serviço exigiriam uma camada a mais de regra.

## 📌 Status

✅ Conceito em uso real na rotina de fechamento diário (versão de portfólio, sem nenhum dado real). Melhorias futuras possíveis: importar o CSV pela tela, comparativo com a semana anterior e exportar o fechamento em imagem para compartilhar com a equipe.
