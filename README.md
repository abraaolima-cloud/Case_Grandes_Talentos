<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:6A7FC1&height=160&section=header&text=Case%20Grandes%20Talentos&fontSize=38&fontColor=ffffff&desc=Certifica%C3%A7%C3%A3o%20de%2075.781%20inscritos%3A%20Python%20%2B%20Power%20BI&descAlignY=75&descSize=16" width="100%"/>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>

</div>

> Case técnico para a vaga de **Analista de Dados**. Os dados são **fictícios**, criados para o desafio.

## 🎯 O desafio

Um programa de capacitação teve **75.781 inscritos**. Três gestores enviaram **6 planilhas** de frequência e resultado, em versões diferentes e com inconsistências. A regra era simples: **75% de presença ou mais certifica**, e **0% significa evasão**.

Era preciso entregar:

1. O **resultado da certificação**, com a documentação das decisões tomadas ao compatibilizar as planilhas.
2. As **incompatibilidades** encontradas, para alinhar com os gestores.
3. Uma **proposta de ranking** das diretorias, para premiar as 3 melhores.
4. Um **script de compatibilização** em SQL ou Python.

## 📊 Resultado

| Indicador | Valor |
|---|---:|
| Inscritos oficiais | 75.781 |
| Participantes identificados nas planilhas | 75.325 (99,40%) |
| Participantes validados, sem divergência | 74.286 |
| Certificados | 74.264 |
| **Taxa de certificação** | **99,97%** |
| Pendentes de validação | 1.495 |

## 🔄 Como resolvi

```mermaid
flowchart LR
    A[(8 planilhas<br/>2 oficiais + 6 dos gestores<br/>125.699 registros)] --> B[EDA<br/>qualidade, duplicidades,<br/>CPFs, diretorias]
    B --> C[Limpeza<br/>CPF com 12 dígitos,<br/>texto e diretorias]
    C --> D[Integração<br/>versões por gestor<br/>e conflitos]
    D --> E[Consolidação<br/>conservadora<br/>e auditável]
    E --> F[📊 Power BI<br/>certificação, pendências<br/>e ranking]
```

## 🔍 O que encontrei nos dados

| Problema | Como tratei |
|---|---|
| 5.628 CPFs de um gestor com menos de 12 caracteres | Completei com zeros à esquerda e confirmei todos na base oficial |
| Nomes de diretorias com abreviações, acentos e erros de digitação | Normalizei o texto e corrigi os casos restantes pela lista oficial de diretorias |
| Nomes com problema de codificação (ex.: `LimÃ£o`) | Corrigi a codificação, sem alterar o nome original |
| CPFs repetidos dentro da mesma planilha, com resultados diferentes | Investiguei caso a caso e marquei como conflito |
| **1.039 participantes** com frequência ou resultado diferente entre versões | Sem evidência de qual versão vale: ficaram **pendentes de validação**, fora dos indicadores |
| **456 inscritos** que não aparecem em nenhuma planilha | Em acompanhamento, sem resultado atribuído automaticamente |

**Decisão principal:** em vez de "escolher" uma versão dos dados, separei os participantes confiáveis dos que precisam de validação. Os indicadores saem só da base confiável, e tudo o que ficou pendente está listado para a conversa com os gestores.

## 🏆 Proposta de ranking

Como a taxa de certificação ficou próxima de 100% em quase todas as diretorias, ela sozinha não separa as melhores. Propus priorizar o **volume de participantes inscritos** de cada diretoria, reconhecendo a capacidade de mobilização e o alcance do programa, mostrando ao lado o total de certificados e a taxa de certificação.

## 🖼️ O painel

### Resultado da certificação
<img src="prints/gt-1.png" width="100%"/>

### Incompatibilidades e decisões
<img src="prints/gt-2.png" width="100%"/>

### Ranking das diretorias
<img src="prints/gt-3.png" width="100%"/>

## 📂 Estrutura

| Caminho | Conteúdo |
|---|---|
| [`notebook/programa-grandes-talentos.ipynb`](notebook/programa-grandes-talentos.ipynb) | Análise completa, do entendimento do negócio à exportação para o Power BI (168 células) |
| [`dados/base_original/`](dados/base_original) | Planilha fictícia recebida no case |
| [`dados/base_tratada/`](dados/base_tratada) | Bases geradas pelo notebook: participantes validados, pendências, auditoria e resumo |
| [`powerbi/painel-certificacao.pbix`](powerbi/painel-certificacao.pbix) | Painel com as 3 páginas |

## ▶️ Como rodar

1. Abra o notebook no **Google Colab** e envie a pasta `dados/base_original` para o seu Drive (o caminho fica na célula de ingestão).
2. Rode as células em ordem: elas geram os arquivos de `dados/base_tratada`.
3. Abra o `.pbix` no **Power BI Desktop**.

## 💡 O que aprendi

- Quando duas versões do mesmo dado discordam, **documentar a dúvida** vale mais do que escolher uma versão no chute.
- Rastreabilidade: cada ajuste preserva o valor original, para que qualquer número possa ser auditado.
- Um ranking precisa de um critério que realmente diferencie os participantes, não só de um indicador bonito.
