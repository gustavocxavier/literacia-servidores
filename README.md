# literacia-servidores

Repositório do projeto **LITERÁCIA FINANCEIRA DE SERVIDORES PÚBLICOS**, com a base organizada e um notebook reproduzível de análise descritiva dos dados coletados.

## Arquivos

- `dados-tae.csv` — base organizada com 52 respondentes e 31 variáveis.
- `analise-tae.ipynb` — preparação, tabelas, visualizações e interpretação descritiva.
- `README.md` — documentação do projeto.

## Escopo

A análise é exclusivamente **descritiva**. Não são realizados testes inferenciais ou modelagem estatística.

Os itens do questionário estão organizados em quatro eixos:

1. perfil sociodemográfico e financeiro;
2. educação financeira, planejamento e conhecimento;
3. hábitos digitais e ferramentas tecnológicas;
4. segurança profissional, crédito e financiamentos.

Os itens Likert usam escala de 1 a 5 e são tratados prioritariamente como **variáveis ordinais**. Valores ausentes são preservados e analisados por casos válidos, sem imputação arbitrária.

## Dependências

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Execução

Mantenha os três arquivos na mesma pasta e execute:

```bash
jupyter notebook analise-tae.ipynb
```

## Observações metodológicas

A Q20 é tratada como uma questão de **preferência intertemporal**, não como resposta certa ou errada. O cenário não especifica taxa de desconto, inflação, risco ou oportunidade alternativa de investimento.

Também foram identificadas divergências pontuais entre as categorias efetivamente coletadas, o questionário e a matriz de amarração. A base preserva o conteúdo observado, evitando recodificações substantivas que poderiam alterar os dados originais.
