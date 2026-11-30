# GestaoFrota.Web: site e Central de Ajuda do FrotaFin

Site responsivo em HTML, CSS e JavaScript puro, sem framework. Usa a mesma API, as mesmas contas e os
mesmos dados do aplicativo.

- **Site:** <https://gestaofrota.runasp.net>
- **Central de Ajuda (pública):** <https://gestaofrota.runasp.net/ajuda.html>

## Páginas

| Arquivo | O que faz |
|---|---|
| `index.html` | Login com e-mail e senha ou Google |
| `relatorios.html` | Relatórios do período |
| `movimentacoes.html` | Consulta de movimentações |
| `viagens.html` | Consulta de viagens |
| `categorias.html` | Cadastro de categorias |
| `formas-pagamento.html` | Cadastro de formas de pagamento |
| `usuarios.html` | Contas, perfis e senhas (só o Administrador) |
| `ajuda.html` | Manual com busca e filtro por perfil |
| `privacidade.html` | Política de privacidade |

O registro de movimentações e viagens é feito no aplicativo. **Frota** e **Ajustes** aparecem no menu
como itens ainda indisponíveis no site. A gestão da frota é feita no aplicativo.

## Organização do código

| Arquivo em `js/` | Responsabilidade |
|---|---|
| `config.js` | Endereço da API, Client ID do Google e nomes dos enums |
| `sessao.js` | Sessão (JWT) e permissões usadas na tela |
| `api.js` | Chamadas à API e tratamento de erros |
| `layout.js` | Menu conforme o perfil |
| `login.js` | Login com e-mail e senha ou Google |
| `demo.js` | Dados e login simulados do modo demonstração |

As outras páginas com lógica própria têm um arquivo `.js` com o mesmo nome. Os estilos ficam em
`css/`, e a fonte Inter, em `fonts/`.

## Rodar no computador

O site precisa ser aberto por um servidor HTTP, porque o login do Google não funciona com
`file://`. Na pasta `GestaoFrota.Web`, use a extensão **Live Server** do VS Code ou:

```bash
python -m http.server 5500
```

Depois, abra `http://localhost:5500`. Essa origem precisa estar autorizada no cliente do Google.

Por padrão, `CONFIG.API`, em `js/config.js`, aponta para a **API publicada**. Ou seja, o que for
alterado no site local muda os **dados reais**. Para usar a API do computador, troque o valor para
`http://localhost:5137`, sem incluir essa mudança no commit.

### Modo demonstração

Com `MODO_DEMO: true` em `js/config.js`, o site usa dados e login simulados, sem API. Serve para
trabalhar no visual. Na entrega, o valor é `false`.

## Publicação

Ao publicar a `GestaoFrota.API`, o site é copiado para a `wwwroot` (veja `GestaoFrota.API.csproj`).
Por isso, a API e o site usam a mesma hospedagem e o mesmo endereço.

## Cuidados ao alterar

- **Enums são números na API.** Por exemplo, em categorias, `1` é Receita e `2` é Despesa. Os nomes
  ficam em `config.js`.
- **`DELETE` não apaga.** Em categorias e formas de pagamento, ele só desativa o registro, para manter
  o histórico.
- **Permissões na tela não são segurança.** O site esconde o que o perfil não pode usar, mas quem
  garante a permissão é a API, com `[Authorize]`.

A lista de rotas da API está no [README principal](../README.md#endpoints-principais).
