```markdown

\# 🎮 Dashboard Comercial - Nintendo Games



\## 📖 Descrição do Projeto



Este projeto consiste em um \*\*Dashboard Comercial\*\* desenvolvido em Excel para análise de vendas de jogos Nintendo. O dashboard permite visualizar e analisar dados de pedidos, vendas por e-commerce, performance de jogos e distribuição por consoles.



\---



\## 📊 Estrutura do Arquivo



O arquivo Excel contém \*\*4 planilhas\*\*:



| Planilha | Descrição |

|----------|-----------|

| \*\*SAP-EXTRACT\*\* | Base de dados principal com 111 registros de pedidos |

| \*\*Cálculos\*\* | Tabelas dinâmicas e análises intermediárias |

| \*\*Dashboard\*\* | Painel visual com gráficos e indicadores |

| \*\*Assets\*\* | Paleta de cores e recursos visuais |



\---



\## 📁 Dados Utilizados



\### Tabela Principal: `SAP\_EXTRACT`



A base de dados contém \*\*111 registros\*\* com as seguintes colunas:



| Coluna | Descrição | Exemplo |

|--------|-----------|---------|

| `Game Name` | Nome do jogo | The Legend of Zelda: Breath of the Wild |

| `Game Console` | Console do jogo | Switch, 3DS, GBA, DS |

| `Send Date` | Data de envio | 15/04/2024 |

| `Region` | Região/Idioma | English, Portuguese, Japanese |

| `Order Status` | Status do pedido | Completed, Pending, Canceled |

| `E-commerce` | Loja de venda | GameShop, PlayWorld, DigitalStore |

| `Stock Quantity` | Quantidade em estoque | 1-199 unidades |

| `Unit Price` | Preço unitário | Valores em formato local |

| `Total Price` | Preço total do pedido | Quantidade × Preço Unitário |

| `Store Manager` | Gerente responsável | Nome do gerente |

| `Batch` | Lote do produto | 047, 115, 202 |

| `Age Rating` | Classificação etária | Free, 10+, 12+, 16+, 18+ |

| `Publisher` | Publicadora | First Party, Third Party |



\### Consoles Incluídos

\- 🎮 \*\*Nintendo Switch\*\*

\- 📱 \*\*Nintendo 3DS\*\*

\- 🕹️ \*\*Nintendo DS\*\*

\- 🎯 \*\*Game Boy Advance (GBA)\*\*



\### E-commerces Analisados

\- 🛒 \*\*GameShop\*\* - 40 pedidos

\- 🌐 \*\*PlayWorld\*\* - 43 pedidos

\- 💻 \*\*DigitalStore\*\* - 28 pedidos



\---



\## 📈 Análises Disponíveis



\### 1. Status de Pedidos por E-commerce

Distribuição de pedidos (Completed, Pending, Canceled) por loja.



| E-commerce | Completed | Pending | Canceled | Total |

|------------|-----------|---------|----------|-------|

| DigitalStore | 17 | 9 | 2 | 28 |

| GameShop | 28 | 9 | 3 | 40 |

| PlayWorld | 28 | 10 | 5 | 43 |

| \*\*Total\*\* | \*\*73\*\* | \*\*28\*\* | \*\*10\*\* | \*\*111\*\* |



\### 2. Valor Total de Vendas por E-commerce

\- \*\*GameShop\*\*: R$ 172.411,87

\- \*\*PlayWorld\*\*: R$ 133.093,02

\- \*\*DigitalStore\*\*: R$ 105.791,72

\- \*\*Total Geral\*\*: R$ 411.296,61



\### 3. Top 10 Jogos por Valor de Venda

1\. New Super Mario Bros. - R$ 31.425,92

2\. Mario Kart DS - R$ 27.926,15

3\. DOOM - R$ 25.318,67

4\. The Legend of Zelda: Ocarina of Time 3D - R$ 22.642,64

5\. Pokémon Pearl - R$ 22.027,17

6\. The Legend of Zelda: Breath of the Wild - R$ 21.187,49

7\. Pokémon X - R$ 20.399,04

8\. Cuphead - R$ 20.231,55

9\. Pokémon Y - R$ 20.091,00

10\. Dark Souls: Remastered - R$ 19.233,36



\### 4. Vendas por Console

| Console | Valor Total |

|---------|-------------|

| Switch | R$ 167.902,46 |

| 3DS | R$ 107.984,11 |

| DS | R$ 100.995,98 |

| GBA | R$ 34.414,06 |



\---



\## 🎨 Visualizações do Dashboard



O dashboard inclui os seguintes gráficos:



\- 📊 \*\*Gráfico de Colunas Empilhadas\*\* - Análise comparativa

\- 📊 \*\*Gráficos de Barras Clusterizadas\*\* (3x) - Rankings e comparações



\### Paleta de Cores

\- 🔴 \*\*Vermelho Nintendo\*\*: `#E60012`

\- ⚪ \*\*Branco\*\*: `#FFFFFF`

\- ⚫ \*\*Zona Negativa\*\*: `#E8E6E9`



\---



\## 🔧 Instruções para Reprodução



\### Pré-requisitos

\- Microsoft Excel 2016 ou superior

\- Habilitar macros (se houver)



\### Passo a Passo



1\. \*\*Abrir o arquivo Excel\*\*

&#x20;  ```

&#x20;  Abra o arquivo .xlsx no Microsoft Excel

&#x20;  ```



2\. \*\*Navegar pelas planilhas\*\*

&#x20;  - `SAP-EXTRACT`: Visualize e edite os dados brutos

&#x20;  - `Cálculos`: Confira as tabelas dinâmicas

&#x20;  - `Dashboard`: Visualize os gráficos e indicadores



3\. \*\*Atualizar dados\*\*

&#x20;  - Adicione novos registros na tabela `SAP\_EXTRACT`

&#x20;  - Atualize as tabelas dinâmicas: `Dados > Atualizar Tudo`



4\. \*\*Personalizar análises\*\*

&#x20;  - Modifique os filtros nas tabelas dinâmicas

&#x20;  - Ajuste os intervalos de datas conforme necessário



\### Atualizando Tabelas Dinâmicas

```
1. Clique em qualquer célula da tabela dinâmica
2. Vá em "Analisar Tabela Dinâmica" > "Atualizar"
3. Ou use o atalho: Alt + F5
```



\---



\## 📅 Período dos Dados



\- \*\*Data inicial\*\*: Janeiro/2023

\- \*\*Data final\*\*: Dezembro/2024

\- \*\*Total de registros\*\*: 111 pedidos



\---



\## 📝 Changelog



| Versão | Data | Descrição |

|--------|------|-----------|

| 1.0 | 2024 | Versão inicial do dashboard |



\---



\## 📜 Licença



Projeto pessoal open source licenciado em MIT.



\---



\*Dashboard desenvolvido em Microsoft Excel\*

```

---

## ✅ Resumo

O README.md acima inclui:

| Seção | Conteúdo |
|-------|----------|
| **Descrição** | Visão geral do projeto |
| **Estrutura** | Explicação das 4 planilhas |
| **Dados** | Descrição detalhada das 13 colunas |
| **Análises** | 4 tipos de análises disponíveis |
| **Visualizações** | Descrição dos gráficos |
| **Instruções** | Passo a passo para reprodução |
| **Período** | Intervalo temporal dos dados |
