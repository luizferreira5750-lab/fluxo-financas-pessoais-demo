# Fluxo

**Seu dinheiro. Seu controle. Seu futuro.**

> ℹ️ **Este repositório é apenas uma vitrine de apresentação.** Ele contém somente este texto e
> capturas de tela. **Não contém o sistema completo, o código-fonte nem arquivos da aplicação.**

O Fluxo é um aplicativo web de finanças pessoais, em português do Brasil, que responde a uma
pergunta simples: **quanto eu posso gastar até o fim do mês sem me apertar?**

Em vez de só listar gastos, o Fluxo mostra o **disponível para gastar** — o dinheiro nas contas,
já descontado o que foi separado para objetivos e as contas que ainda vencem no mês — e quanto
isso representa por dia.

> 🔗 **Demonstração no navegador:** [luizferreira5750-lab.github.io/fluxo-financas-pessoais-demo](https://luizferreira5750-lab.github.io/fluxo-financas-pessoais-demo/)
>
> A demonstração usa uma pessoa e dados **fictícios**, não exige cadastro e não grava nada no
> seu navegador.

![Tela inicial do Fluxo no computador](capturas/computador.png)

---

## Destaques

- **Clareza antes de tudo** — um número principal, o disponível para gastar, com a conta que o
  forma sempre à vista.
- **Cartão de crédito tratado do jeito certo** — compras, parcelas e faturas aparecem separadas,
  sem contar o mesmo gasto duas vezes.
- **Privacidade** — no aplicativo, os dados ficam no próprio navegador da pessoa. Não há
  cadastro, servidor de dados nem envio de informações financeiras.
- **Cópia de segurança** — exportação e restauração dos dados em arquivo, com conferência antes
  de substituir.
- **Responsivo** — pensado para computador, tablet e celular.
- **Acessível** — navegação por teclado, contraste adequado e respeito à preferência de
  movimento reduzido.

## Funcionalidades

| Módulo | O que faz |
| --- | --- |
| **Início** | Disponível para gastar até o fim do mês, valor por dia, a conta que forma esse valor, o que entrou e saiu das contas no mês, próximas contas e avisos (mês novo, mês reaberto, pouco espaço, outra aba aberta) |
| **Movimentações** | Extrato mensal com filtros e busca; registro de entradas, gastos e transferências entre contas |
| **Contas a pagar** | Contas únicas ou recorrentes, com vencidas, pendentes e pagas de cada mês |
| **Cartões e faturas** | Cartões com limite, fechamento e vencimento; compras à vista e parceladas; fatura de cada mês e pagamento |
| **Reservas e metas** | Dinheiro separado para objetivos, com meta opcional; o que está reservado sai do disponível |
| **Orçamentos** | Limite de gasto por categoria em cada mês, com aviso ao passar do limite |
| **Relatórios** | Entradas, saídas e resultado de cada mês, gastos por categoria e comparação mês a mês |
| **Contas e categorias** | Cadastro de contas (corrente, poupança, carteira e outras) com saldo inicial; categorias de receita e despesa escolhidas no primeiro acesso; recuperação de contas e categorias arquivadas |
| **Fechamento de meses** | Meses anteriores fechados automaticamente, com possibilidade de reabrir para correções |
| **Seus dados** | Nome, cópia de segurança em arquivo, restauração com conferência (a última pode ser desfeita) e informações de armazenamento |

> Todos os módulos acima estão implementados no aplicativo completo (versão 0.1.0). A
> demonstração no navegador apresenta somente a **tela inicial**, com dados fictícios; os itens
> do menu da demonstração não abrem os outros módulos.

## Limitações da versão atual

- Os dados ficam **somente no navegador** do aparelho em uso: não há login, sincronização entre
  aparelhos nem cópia automática na nuvem. A cópia de segurança é feita manualmente, em arquivo.
- **Não há integração bancária** nem importação de extratos: os lançamentos são feitos à mão.
- Pensado para **uma pessoa**; somente **reais (BRL)** e **português do Brasil**.
- Recorrência somente **mensal**, e somente em contas a pagar.
- A tela **não edita nem arquiva** contas e categorias já criadas.
- Sem notificações ou lembretes fora do aplicativo; não é instalável como aplicativo (PWA).

## Capturas de tela

### Computador

![Tela inicial completa no computador](capturas/computador-completo.png)

### Tablet

<img src="capturas/tablet.png" alt="Tela inicial no tablet" width="480">

### Celular

<img src="capturas/celular.png" alt="Tela inicial no celular" width="320">

## Tecnologia

Aplicação web moderna construída com **Next.js**, **React** e **TypeScript**, com valores
monetários calculados em centavos inteiros para evitar erros de arredondamento.

## Sobre este repositório

Este repositório é **apenas uma vitrine de apresentação** do produto. Contém somente este
README e as capturas de tela da pasta `capturas/`. **O sistema completo, o código-fonte e os
arquivos da aplicação não estão incluídos** e não são distribuídos por aqui.

As imagens e os textos deste repositório são disponibilizados somente para apresentação e
avaliação do Fluxo. Os dados exibidos são fictícios.

## Contato

Interessado no Fluxo? **[CONTATO-DO-ANUNCIO]**
