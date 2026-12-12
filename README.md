# Experimento com Jev — Eleições brasileiras de 2022

Avaliação binária com o modelo **Jev 1.14.0** em 1.000 textos eleitorais curtos. Cada texto foi enviado separadamente em uma pergunta do tipo Choice. O piloto técnico de quatro itens ficou fora das métricas abaixo.

## Dados

O experimento usou a versão 1.0 do corpus de eleições brasileiras de 2022, com 500 referências falsas e 500 verdadeiras. Os arquivos de entrada e referência, os critérios de seleção e a documentação estão na [versão do corpus usada no experimento](https://github.com/oscarhtb/corpus-noticias-2022/tree/2b0da743afd27917419bd6a4cd9ae2f0f661031e). Os identificadores dos itens nas saídas correspondem aos do corpus.

## Resultados

| Métrica | Valor |
|---|---:|
| Itens avaliados | 1.000 |
| Acertos | 833 |
| Erros | 167 |
| Acurácia | 83,30% |
| F1 macro | 83,28% |
| ROC AUC da classe falsa | 0,919416 |

### Matriz de confusão

| Referência | Predita falsa | Predita verdadeira |
|---|---:|---:|
| Falsa | 401 | 99 |
| Verdadeira | 68 | 432 |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [resultados.json](resultados.json) | Métricas completas da rodada principal, matriz de confusão e identificação da versão do corpus pelos hashes. |
| [saidas/predicoes.csv](saidas/predicoes.csv) | Uma linha por item com referência, predição, probabilidades, confiança e contagem de tokens. |
| [saidas/jev-principal.jsonl](saidas/jev-principal.jsonl) | Os 1.000 retornos JSON do modelo, associados aos IDs do corpus. |
| [saidas/jev-piloto.jsonl](saidas/jev-piloto.jsonl) | Os quatro retornos JSON do piloto técnico. |
