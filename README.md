<div align="center">

# venoyFinances

**Controle simples de entradas, despesas e saldo.**

![HTML • CSS • JS](https://img.shields.io/badge/HTML%20%E2%80%A2%20CSS%20%E2%80%A2%20JS-4169E1?style=flat-square) ![LocalStorage](https://img.shields.io/badge/LocalStorage-111827?style=flat-square) ![Versão inicial](https://img.shields.io/badge/Vers%C3%A3o%20inicial-4169E1?style=flat-square)

Uma página para anotar entradas, saídas e conferir o saldo do dia.

[Versão para celular](assets/screenshots/preview-ios.png) · [Conheça a versão 2.0](https://github.com/paulovenoy/venoyFinances2.0)

<img src="assets/screenshots/preview-pc.png" alt="Tabela de lançamentos e resumo do saldo" width="850" />

</div>

---

## Visão geral

Uma aplicação de finanças pessoais leve, com registro de transações e resumo do saldo. É executada diretamente no navegador, sem instalar dependências.

| Recurso | Experiência |
| :--- | :--- |
| **Entradas e saídas** | Registre valores positivos ou negativos. |
| **Saldo** | Acompanhe o total conforme os lançamentos. |
| **Temas** | Personalize a aparência com os dois temas disponíveis. |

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

---

<div align="center">

**VENOY STUDIO · PAULO VENOY**

[Perfil](https://github.com/paulovenoy) · [Venoy Studio](https://venoystudio.online/) · [Instagram](https://instagram.com/paulovenoy)

</div>
