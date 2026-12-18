# Quem é insubstituível

Mostra o saldo de gols dos times da Série A com e sem cada titular habitual, de 2022 a 2026, e quanto custa cada desfalque. Também testa se algum jogador faz mais falta que a média da posição dele.

Página: https://1921riuler.github.io/quem-e-insubstituivel/

- **Método:** [base-futebol-br/analises/insubstituiveis](https://github.com/1921riuler/base-futebol-br/tree/main/analises/insubstituiveis).
- **Dados:** API-Football. Só medidas derivadas são publicadas.

## Como atualizar

1. No fut_data, colete os jogos da temporada com `python coleta/coletar_notas_partida.py <ano> 71` e as lesões com `coleta/coletar_lesoes.py`.
2. Rode `python analises/insubstituiveis/analise.py ../quem-e-insubstituivel/dados.json` na base.
3. Faça o commit do `dados.json`.
