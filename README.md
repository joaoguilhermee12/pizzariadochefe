# 🍕 Pizzaria do Chefe

A Pizzaria do Chefe é um sistema de pedidos online desenvolvido em Vue 3, onde o cliente monta seu pedido do início ao fim — escolhendo sabor, tamanho, borda, bebida e forma de pagamento — e acompanha o status pela tela de pedidos em tempo real.

---

## 🔗 Links

- 📱 **Aplicação:** https://pizzariadochefev.vercel.app/
- ⚙️ **API:** https://api-pizzariadochefe.onrender.com/
- 📁 **Repositório:** https://github.com/joaoguilhermee12/pizzariadochefe

> A API está hospedada na camada gratuita do Render. Após períodos de inatividade, o servidor pode levar até 50 segundos para responder na primeira requisição. Caso o cardápio não carregue imediatamente, aguarde alguns instantes e atualize a página (F5).

---

## Design

A identidade visual foi construída em torno de uma paleta que remete à culinária italiana:

- 🔴 **Vermelho escuro (`#8b1a1a`):** Cor principal, presente na navbar, botões e cabeçalhos dos cards
- 🌙 **Cinza chumbo (`#111827`):** Fundo padrão no tema escuro
- ☀️ **Off-white (`#f9f5f0`):** Fundo no tema claro
- ✨ **Dourado (`#e8c547`):** Utilizado em preços e totais

O sistema conta com **toggle de tema claro/escuro** acessível diretamente pela navbar.

---

## Funcionalidades

- **Cardápio dinâmico** com pizzas carregadas da API, exibidas em grid responsivo
- **Configuração completa do pedido:** tamanho, meio a meio, borda recheada, bebida e pagamento
- **Meio a meio:** possibilidade de combinar dois sabores em uma pizza
- **Precificação por tamanho:** P: R$35 / M: R$42 / G: R$48 / F: R$56
- **Resumo do pedido** com total calculado em tempo real
- **Forma de pagamento** com campo de troco para pagamento em dinheiro
- **Validação de campos** com feedback visual imediato em vermelho
- **Redirecionamento automático** para a tela de pedidos após confirmação
- **Remoção instantânea** de pedidos sem recarregamento da página

---

## Tecnologias

- **Vue 3** — Options API
- **Vue Router** — navegação entre telas
- **JSON Server** — API REST mockada
- **Vercel** — hospedagem do front-end
- **Render** — hospedagem da API

---

## Estrutura do Projeto

```
src/
├── components/
│   ├── NavBarComponent.vue
│   ├── BannerComponent.vue
│   ├── MensagemComponent.vue
│   ├── PedidoComponent.vue
│   └── ListaPedidoComponent.vue
├── views/
│   ├── CardapioView.vue
│   ├── ConfiguracaoPedidoView.vue
│   └── PedidosView.vue
├── router/
│   └── index.js
├── App.vue
└── main.js
```
Desenvolvido por João Guilherme Sousa Figueiredo 