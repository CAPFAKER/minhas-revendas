# Minhas Revendas

Aplicativo de celular para quem revende (brincos, peças íntimas e outros produtos): cadastro de clientes, vendas à vista e fiado, cobrança e parabéns pelo WhatsApp, pedidos por cor e tamanho e acerto com o fornecedor.

É um único arquivo HTML, sem servidor, sem instalação e sem etapa de build.

## Funcionalidades

| Área | O que faz |
|---|---|
| Início | Painel de notificações (aniversariantes do dia e dos próximos 14 dias, cobranças e entregas) e resumo do mês. No dia do aniversário, o app pergunta ao abrir se deseja enviar a mensagem. No dia do vencimento, pergunta o mesmo sobre a cobrança. As mensagens podem ser editadas antes do envio |
| Histórico | Aba no painel de notificações com parabéns, cobranças e agendamentos abertos no WhatsApp, com data, hora e texto |
| Clientes | Nome, WhatsApp, aniversário, tamanhos, gostos, histórico de compras, saldo em aberto e pedidos |
| Estoque | Produtos com descrição, preço, custo e quantidade por tamanho. Resumo de peças, valor de estoque (custo), valor para venda e lucro esperado. Baixa automática na venda e devolução ao excluir a venda |
| Vender | Itens do cadastro ou avulsos. Pagamento por Pix, dinheiro, cartão ou fiado (entrada, parcelas mensais e 1º vencimento) |
| Cobrar | Parcelas em aberto, atrasadas e pagas, com recebimento total ou parcial |
| Pedidos | Anota quem pediu o quê. Itens iguais aparecem somados. Etapas: para buscar, para entregar, entregue |
| Acerto | Total vendido desde o último acerto, custo a pagar ao fornecedor, lucro e peças vendidas |
| Ajustes | Nome da loja, chave Pix, textos das mensagens e backup |

## Como usar

1. Em **Estoque**, cadastre os produtos com preço de venda, custo e quantidade de cada tamanho (sem tamanho, preencha só a quantidade).
2. Cadastre as clientes com WhatsApp (com DDD) e aniversário.
3. Lance cada venda no botão **+**.
4. Anote os pedidos na aba **Pedidos**. Antes do acerto, envie a lista pelo WhatsApp.
5. Ao pegar as peças, toque em **Peguei**. Ao entregar, use **Entregar e vender**.
6. Depois de acertar com o fornecedor, toque em **Fechar este acerto**.

Para testar sem cadastrar nada, use **Ver com dados de exemplo** na tela inicial (disponível enquanto não houver clientes nem vendas). Os dados de exemplo são fictícios e podem ser apagados em **Ajustes**.

## Mensagens do WhatsApp

O app abre o WhatsApp com o texto pronto (link `wa.me`). O envio é manual. Não há disparo automático nem notificação.

Os textos de aniversário e cobrança são editáveis em **Ajustes** e aceitam:

| Variável | Vira | Onde funciona |
|---|---|---|
| `{nome}` | Primeiro nome da cliente | Aniversário e cobrança |
| `{valor}` | Valor que falta na parcela | Cobrança |
| `{data}` | Vencimento | Cobrança |
| `{parcela}` | Número e total, ex.: 2/3 | Cobrança |
| `{pix}` | Frase com a chave Pix, se cadastrada | Cobrança |

Quando há entrada, ela conta como a primeira parcela.

## Lembretes no celular

O app não envia notificação estando fechado: isso exigiria um servidor de push. Os lembretes são opcionais e começam desligados. Para usar, ligue **Ajustes > Quero lembretes no calendário**. Depois, em **Cobrar > Lembretes no calendário**, o app gera um arquivo `.ics` com as parcelas em aberto e os aniversários, com alerta às 9h. Ao adicionar ao calendário do celular, o aviso vem do próprio calendário.

- Desligar a opção só esconde o botão: eventos já adicionados continuam no calendário.
- Gere de novo depois de lançar vendas novas.
- Parcela paga não sai sozinha do calendário: apague o evento por lá.
- Importar de novo pode duplicar eventos. Usar um calendário separado facilita limpar.

## Onde ficam os dados

- Os dados ficam no navegador do aparelho (`localStorage`, chave `minhasRevendas.v1`).
- Não há login próprio nem sincronização entre aparelhos na versão hospedada fora do Claude.
- Quando aberto como artefato no Claude, o app também guarda uma cópia privada por usuário na nuvem.
- Limpar os dados do navegador ou trocar de celular apaga tudo. Faça backup em **Ajustes** (salvar ou copiar) e restaure pelo arquivo `.json`.

**Atenção:** nunca envie o arquivo de backup para o repositório. Ele contém nomes, telefones e dívidas das clientes.

## Publicação

O arquivo do app deve se chamar `index.html`.

- **GitHub Pages:** envie o `index.html` para a raiz do repositório e ative em `Settings > Pages > Deploy from a branch > main / (root)`. A disponibilidade em repositório privado depende do plano da conta.
- **Netlify:** arraste uma pasta com o `index.html` para o painel de deploy.

Depois, abra o link no celular e use **Adicionar à Tela de Início** (iPhone) ou **Instalar app** / **Adicionar à tela inicial** (Android).

O app precisa de internet para abrir quando hospedado, pois não há modo offline.

## Estrutura

```
.
├── index.html   # app completo (HTML, CSS e JavaScript)
└── README.md    # esta documentação
```

Única dependência externa: fontes Fraunces e Inter pelo Google Fonts.

## Testes feitos

Em navegador no tamanho de celular: venda fiado com entrada e 3 parcelas, recebimento parcial, pedido até a entrega, fechamento de acerto e navegação pelas telas. Ainda falta testar em iPhone e Android reais.

## Limitações e próximos passos

- Notificação push no celular (exige servidor).
- Envio automático de mensagens (exige servidor e integração com WhatsApp).
- Login e sincronização entre aparelhos.
- Devolução de peças consignadas no acerto.
- Funcionamento offline.
