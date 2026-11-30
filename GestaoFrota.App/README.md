# GestaoFrota.App: aplicativo Android do FrotaFin

App em .NET MAUI para Android 6.0 ou mais novo. Conversa com a `GestaoFrota.API` por HTTPS e guarda no
celular os dados necessários para consultas e viagens sem internet.

Para instalar as ferramentas, rodar o projeto ou gerar o `.apk`, siga o
[README principal](../README.md). O app não faz parte da `GestaoFrota.slnx`, então é compilado pela
própria pasta:

```bash
cd GestaoFrota.App
dotnet build -f net10.0-android            # só compila
dotnet build -t:Run -f net10.0-android     # compila e abre no emulador
```

## Arquitetura (MVVM)

| Pasta | Responsabilidade |
|---|---|
| `Views` | Telas em XAML, ligadas ao ViewModel por data binding |
| `ViewModels` | Estado e ações de cada tela, com `CommunityToolkit.Mvvm` |
| `Services` | Chamadas à API, login, sessão, conexão e banco local |
| `Models` | Dados usados nas telas e no cache |
| `Controls` | Desenho dos gráficos de colunas e de rosca, sem biblioteca externa |
| `Helpers` | Rotas de navegação, formatação, mensagens de erro e Central de Ajuda |

Serviços, ViewModels e telas são registrados na injeção de dependência, em `MauiProgram.cs`. O
`AuthHeaderHandler` inclui o JWT nas chamadas autenticadas.

## Navegação

O app usa o **Shell** do MAUI:

- **Menu lateral (Flyout):** leva aos módulos. `AppShell.ConfigurarMenuPorPerfil` mostra só o que o
  perfil pode usar, e o Motorista abre direto em Viagens.
- **Formulários e detalhes:** abrem por cima do módulo, com rotas nomeadas em `Helpers/Rotas.cs` e
  `Shell.Current.GoToAsync`. O `id` do registro vai como parâmetro da rota.
- **Botão Voltar:** em um módulo, volta à tela inicial do perfil antes de sair do app.

Esconder um item do menu é só uma ajuda visual. Quem garante a permissão é a API.

## Login e sessão

- **E-mail e senha:** usa `POST /api/auth/login`.
- **Google:** abre no navegador, volta pela API publicada e usa `POST /api/auth/google`.
- As duas formas devolvem o mesmo JWT, guardado no `SecureStorage`. Ao abrir, o app confere a sessão
  em `GET /api/auth/me`.

O fluxo completo do Google está no [README principal](../README.md#login-google-sso).

## Funcionamento sem internet

| Ação | Sem internet |
|---|---|
| Abrir e encerrar viagem | Funciona. O registro fica no SQLite e é enviado quando a tela Viagens é aberta ou atualizada com conexão |
| Consultar categorias, formas de pagamento, histórico, veículos, rotas e viagens | Usa os dados já salvos no celular |
| Lançar, pagar, estornar, cadastrar dívida ou registrar manutenção | Precisa de internet |

A viagem recebe um `Guid` no próprio celular, e a API reconhece um reenvio. Assim, ela não é
registrada duas vezes. Categorias e formas de pagamento criadas sem internet ficam marcadas como
pendentes, mas ainda não são reenviadas.

## Configuração

Fica em `Services/AppConfig.cs`:

- `SitePublico`: endereço da hospedagem, de onde sai o endereço da API usado no `.apk` de Release;
- `ApiBaseUrl`: em Debug, usa `http://10.0.2.2:5137/api/`, que é a API do computador vista pelo emulador;
- `GoogleClientId`: Client ID público, o mesmo usado pela API e pelo site.

Nenhum segredo fica no app.
