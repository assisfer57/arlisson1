# ACL Soluções Financeiras — Landing Page

Landing page responsiva criada a partir da direção visual aprovada para a ACL Soluções Financeiras.

## Visualizar

Abra `index.html` diretamente no navegador ou rode um servidor local dentro desta pasta:

```bash
python -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Atualizar o contato

Todos os botões de contato apontam para o link oficial de WhatsApp informado pelo cliente. Para trocar o destino futuramente, altere a constante `CONTACT_URL` no início de `script.js`.

Exemplo:

```js
const CONTACT_URL = "https://api.whatsapp.com/message/SEU_CODIGO";
```

## Arquivos

- `index.html`: estrutura e conteúdo da página.
- `styles.css`: identidade visual e responsividade.
- `script.js`: menu mobile, animações, FAQ e URL de contato.
- `assets/arlisson-executivo.png`: retrato integrado à hero responsiva.
- `assets/favicon.svg`: favicon vetorial da ACL.

## Observação

O texto evita promessas de aprovação de crédito, aumento de score, prazo ou resultado garantido. Antes da publicação definitiva, confirme com o cliente o WhatsApp comercial, os serviços exatos e os dados institucionais.
