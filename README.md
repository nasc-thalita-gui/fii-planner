# FII Planner | Simulador de Investimentos em Fundos Imobiliários

![Excel](https://img.shields.io/badge/Microsoft_Excel-Online-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-success)
![Projeto](https://img.shields.io/badge/Projeto-DIO-blue)

## Sobre o projeto

O **FII Planner** é uma ferramenta de simulação de investimentos em Fundos de Investimento Imobiliário (FIIs), desenvolvida no Excel Online como parte de um desafio prático do bootcamp da Digital Innovation One (DIO).

O objetivo é permitir que o usuário simule aportes mensais, estime a evolução do patrimônio ao longo do tempo e visualize uma possível renda mensal de dividendos, além de distribuir os aportes entre seis categorias de fundos conforme o perfil de investimento selecionado.

O projeto também incorpora mecanismos de validação e monitoramento para garantir a consistência dos cálculos e da distribuição da carteira.

## Objetivos de negócio

A ferramenta foi desenvolvida para responder às seguintes perguntas:

- Quanto investir mensalmente?
- Por quantos anos investir?
- Qual a rentabilidade mensal considerada?
- Quanto patrimônio poderá ser acumulado?
- Quanto poderá ser recebido mensalmente em dividendos?

## Demonstração

### Simulador principal

![Tela principal do FII Planner](prints/simulador-principal.png)

### Perfil conservador

![Distribuição do perfil conservador](prints/perfil-conservador.png)

### Perfil arrojado

![Distribuição do perfil arrojado](prints/perfil-arrojado.png)

## Funcionalidades desenvolvidas

### 1. Parâmetros de entrada

Permite configurar:
- Salário mensal;
- Aporte mensal;
- Prazo de investimento;
- Rentabilidade mensal;
- Dividend Yield mensal;
- Perfil de investidor.

Também apresenta uma sugestão de aporte correspondente a 30% do salário informado.

### 2. Simulação patrimonial

Calcula:
- Patrimônio acumulado;
- Dividendos mensais estimados;
- Total investido;
- Rendimento acumulado.

### 3. Projeção patrimonial

Apresenta cinco cenários de investimento:

- 2 anos;
- 5 anos;
- 10 anos;
- 20 anos;
- 30 anos.

Os resultados são apresentados em uma tabela e em um gráfico de evolução patrimonial.

### 4. Distribuição por perfil de investimento

A ferramenta contempla três perfis:

| Perfil | Característica |
|---|---|
| Conservador | Distribuição com maior participação de fundos de papel |
| Moderado | Distribuição intermediária entre as categorias |
| Arrojado | Maior participação de fundos de tijolo e desenvolvimento |

A alocação é distribuída entre seis categorias:

- Tijolo;
- Papel;
- Híbridos;
- FOFs;
- Desenvolvimento;
- Infraestrutura.

A seleção do perfil é realizada por meio de uma lista suspensa com validação de dados.

### 5. Monitoramento da carteira

Foram implementados indicadores para verificar a consistência da distribuição:

- Percentual total alocado;
- Aporte total distribuído;
- Diferença entre o aporte informado e o distribuído;
- Integridade da carteira.

O status da carteira é apresentado como APROVADA ou REVISAR, conforme os critérios de validação.

## Recursos e técnicas utilizadas

| Recurso | Aplicação |
|---|---|
| VF | Cálculo do valor futuro dos investimentos |
| PROCV | Busca dos percentuais de alocação |
| Chave composta | Identificação da combinação entre perfil e tipo de fundo |
| Intervalos nomeados | Organização e reutilização de parâmetros |
| Validação de dados | Seleção controlada do perfil |
| Referências absolutas | Preservação de referências nas projeções |
| Formatação condicional | Apoio à identificação de resultados e inconsistências |
| Gráficos | Visualização da evolução patrimonial e da distribuição da carteira |

## Lógica dos cálculos

### Valor futuro — VF

A função VF é utilizada para estimar o patrimônio acumulado considerando aportes mensais, taxa de rendimento e prazo.

Estrutura conceitual:

`=VF(taxa_mensal; prazo_anos*12; -aporte_mensal; 0; 0)`

Os argumentos representam:

- Taxa mensal de rendimento;
- Quantidade de períodos em meses;
- Aporte mensal;
- Valor presente inicial;
- Tipo de pagamento.

### Dividendos mensais

Estimativa dos dividendos a partir do patrimônio projetado:

`=Patrimônio_Acumulado*Dividend_Yield_Mensal`

### Total investido

`=Aporte_Mensal*Prazo_Anos*12`

### Rendimento acumulado

`=Patrimônio_Acumulado-Total_Investido`

### PROCV e chave composta

Para localizar o percentual correspondente a cada categoria de fundo, foi criada uma chave composta pela combinação do perfil de investidor e do tipo de fundo.

Exemplo:

`Moderado|Tijolo`

Essa chave permite realizar a busca na tabela de alocação utilizando PROCV com correspondência exata.

Dessa forma, a alteração do perfil atualiza automaticamente os percentuais e os valores destinados a cada categoria.

## Intervalos nomeados

Na aba CONFIG, foram utilizados os seguintes intervalos nomeados:

| Intervalo | Finalidade |
|---|---|
| percentual_aporte | Percentual utilizado na sugestão de aporte |
| rentabilidade_padrao | Rentabilidade mensal de referência |
| dividend_yield_padrao | Dividend Yield mensal de referência |
| prazo_padrao | Prazo inicial da simulação |
| prazo_minimo | Menor prazo permitido |
| prazo_maximo | Maior prazo permitido |

Os intervalos nomeados facilitam a manutenção da ferramenta e tornam as fórmulas mais compreensíveis.

## Premissas utilizadas

Os valores iniciais são exclusivamente ilustrativos:

| Parâmetro | Valor |
|---|---:|
| Percentual de aporte sugerido | 30% |
| Rentabilidade mensal | 0,80% |
| Dividend Yield mensal | 0,60% |
| Prazo padrão | 10 anos |
| Prazo mínimo | 2 anos |
| Prazo máximo | 30 anos |

### Percentuais de alocação

| Categoria | Conservador | Moderado | Arrojado |
|---|---:|---:|---:|
| Tijolo | 20% | 30% | 35% |
| Papel | 35% | 25% | 15% |
| Híbridos | 15% | 15% | 15% |
| FOFs | 10% | 10% | 10% |
| Desenvolvimento | 5% | 10% | 15% |
| Infraestrutura | 15% | 10% | 10% |
| **Total** | **100%** | **100%** | **100%** |

Os percentuais foram definidos como premissas didáticas para demonstrar a distribuição automática da carteira. Não representam recomendações de investimento.

## Diferenciais implementados

Além dos requisitos básicos do desafio, foram incorporados:

- Dashboard com identidade visual própria;
- Gráfico de rosca dinâmico conforme o perfil selecionado;
- Monitoramento da integridade da carteira;
- Verificação do percentual total alocado;
- Conferência da distribuição integral dos aportes;
- Organização dos parâmetros em uma aba independente;
- Projeções patrimoniais em diferentes horizontes de tempo.

## Estrutura do projeto

```text
fii-planner/
│
├── FII_Planner.xlsx
├── README.md
│
└── prints/
    ├── simulador-principal.png
    ├── perfil-conservador.png
    └── perfil-arrojado.png
```

## Limitações e considerações

O simulador utiliza taxas constantes para fins didáticos. Os resultados são projeções matemáticas, não garantias de rentabilidade futura.

A ferramenta não considera, entre outros fatores, oscilações de mercado, variações nos rendimentos dos fundos, impostos, taxas de administração ou mudanças na composição dos ativos.

Os perfis e percentuais são exemplos utilizados exclusivamente para demonstrar o funcionamento da ferramenta.

## Aprendizados

O desenvolvimento deste projeto permitiu aplicar conhecimentos de Excel em uma situação de negócio, integrando cálculos financeiros, organização de dados, busca de informações, validação de resultados e visualização de indicadores.

Mais do que construir uma planilha, o desafio envolveu transformar uma necessidade de simulação financeira em uma ferramenta estruturada, automatizada e de fácil utilização.

---

**Desenvolvido como projeto prático do bootcamp DIO.**
