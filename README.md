<div align="center">

# venoy.finance$

Uma página para anotar entradas, saídas e conferir o saldo do dia.

[Versão para celular](assets/screenshots/preview-ios.png) · [Conheça a versão 2.0](https://github.com/paulovenoy/venoyFinances2.0)

<img src="assets/screenshots/preview-pc.png" alt="Tabela de lançamentos e resumo do saldo" width="850" />

</div>

## Experimente com dois lançamentos

Abra **Nova transação**, informe a data e use a vírgula para os centavos.

| Descrição | Valor digitado | Saldo em uma conta vazia |
| :--- | ---: | ---: |
| Freela | `250,00` | R$ 250,00 |
| Almoço | `-32,50` | R$ 217,50 |

Esqueceu o sinal de menos? Remova a linha pelo ícone ao lado do lançamento e cadastre a despesa novamente.

## Rodar no computador

```sh
git clone https://github.com/paulovenoy/venoyFinances.git
cd venoyFinances
python -m http.server 8000 --bind 127.0.0.1
```

Abra [127.0.0.1:8000](http://127.0.0.1:8000). O navegador guarda a lista em `localStorage`, na chave `venoyFinances:transactions`. Use o mesmo endereço e perfil para reencontrá-la. Limpar os dados do site apaga os lançamentos.

A página usa [HTML](index.html), [CSS](style.css) e [JavaScript](script.js). As cores dos dois temas ficam no CSS e no início do script.
