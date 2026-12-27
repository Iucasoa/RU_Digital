# RU Digital

Protótipo de interface para um aplicativo do Restaurante Universitário da UFERSA (campus Pau dos Ferros), feito em React e TypeScript e publicado na AWS Amplify.

> **Estado do projeto:** protótipo de front-end. A tela de acesso, a navegação e a chamada à API externa funcionam. Cardápio, saldo e movimentações são dados de exemplo; não há servidor próprio, login nem pagamento.

![Tela de acesso do RU Digital com o DevTools exibindo a chamada à API externa](docs/screenshots/app-interface-api.png)

## O que já funciona

- **Confirmação de refeição:** o botão ativa um ticket na tela por 30 segundos, com contagem regressiva.
- **Sugestão do dia:** um prato aleatório é buscado na API pública [TheMealDB](https://www.themealdb.com/).
- **Navegação em três abas:** Acesso, Carteira e Extrato.

## O que ainda é demonstração

- O ícone de QR Code é ilustrativo e não gera um código válido.
- O cardápio, o saldo e as movimentações estão fixos no código.
- O botão de recarga por PIX e a aba Extrato ainda não têm função.

## Próximos passos

- [ ] API própria para cardápio e reservas
- [ ] Autenticação de usuários
- [ ] QR Code real para a catraca
- [ ] Histórico de refeições

## Tecnologias

React 19 · TypeScript · Vite · Tailwind CSS 4 · Axios · AWS Amplify

## Como executar

É preciso ter o Node.js e o npm instalados.

```bash
git clone https://github.com/Iucasoa/RU_Digital.git
cd RU_Digital
npm install
npm run dev
```

Depois, abra `http://localhost:5173`.

| Comando | Função |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Verificação de tipos e build de produção |
| `npm run preview` | Pré-visualização do build |
| `npm run lint` | ESLint |

## Estrutura

```text
src/
├── App.tsx      # telas, estados e chamada à API
├── index.css    # estilos globais e Tailwind
└── main.tsx     # ponto de entrada
```

## Desenvolvimento e implantação

![Deploy da aplicação na AWS Amplify](docs/screenshots/deploy-amplify.png)
*Publicação da branch `staging` na AWS Amplify.*

![Depuração com o console do navegador aberto](docs/screenshots/app-interface-console.png)
*Testes da interface durante o desenvolvimento.*

## Autor

**João Lucas Oliveira de Andrade** · [@Iucasoa](https://github.com/Iucasoa) · Engenharia de Computação, UFERSA

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
