# SuperMudanças

Site de mudanças residenciais e comerciais para quem precisa planejar o transporte, pedir orçamento e acompanhar a solicitação.

🌐 **Site:** [https://supermudancas.vercel.app/web/index.html](https://supermudancas.vercel.app/web/index.html)  
📂 **Repositório:** [github.com/JorgeRamalho/SuperMudancas](https://github.com/JorgeRamalho/SuperMudancas)

## Sobre

A SuperMudanças apresenta os serviços da empresa e leva o cliente do primeiro contato até o pedido de orçamento. O visitante vê as categorias de mudança, a cobertura na Grande São Paulo e escolhe extras com um resumo na hora. O formulário valida os dados, a API grava a solicitação no PostgreSQL e devolve um protocolo para consulta. Há também um painel interno para a equipe acompanhar pedidos e mensagens.

## Funcionalidades

- Abas de serviço residencial, comercial e de embalagem, com o que está incluso em cada uma
- Galeria da operação, comparativo antes e depois e depoimentos em carrossel
- Filtro de cobertura por Capital, ABC, Litoral e Interior, com mapa
- Escolha de extras do orçamento, com resumo ao vivo e envio dessas opções ao formulário
- Pedido de orçamento com origem e destino, preenchimento pelo CEP e validação de telefone e CPF
- Protocolo da solicitação e página pública para consultar o andamento
- Formulário de contato gravado pela API
- Painel interno para listar solicitações e mensagens, com token de administrador
- Perguntas frequentes no site

## Tecnologias

- HTML, CSS e JavaScript
- React
- Vite
- Node.js e Express
- PostgreSQL
- Zod
- Docker Compose

## Como executar

Para subir o banco, a API e o site (com o formulário de orçamento já compilado):

```bash
git clone https://github.com/JorgeRamalho/SuperMudancas.git
cd SuperMudancas
docker compose up --build
```

O site abre em `http://localhost:3000`. O pedido de orçamento fica em `http://localhost:3000/cadastro/`.

Para alterar o formulário em React, deixe a API na porta 3000 e rode o cliente:

```bash
cd client
npm install
npm run dev
```

O Vite abre em `http://localhost:5173` e encaminha `/api` para `http://localhost:3000`.

Para trabalhar só na API, com o PostgreSQL em `localhost:5432`:

```bash
cd api
npm install
npm run dev
```

A API escuta em `http://localhost:3000`. As variáveis de ambiente estão em `.env.example`.

O arquivo `web/index.html` também pode ser aberto direto no navegador para ver o site institucional. Contato, consulta de protocolo, painel e o formulário de orçamento só funcionam com a API no ar.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Redireciona para o site em `web/` |
| `web/` | Site institucional em HTML, CSS e JavaScript |
| `client/` | Formulário de orçamento em React, servido em `/cadastro/` |
| `api/` | API em Express, validação e acesso ao PostgreSQL |
| `docker-compose.yml` | Sobe o PostgreSQL e a API |
| `.env.example` | Variáveis de ambiente da API |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
