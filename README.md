# FrotaFin (projeto GestaoFrota)

Aplicativo Android (.NET MAUI) + API REST (ASP.NET Core) + site + SQL Server (EF Core) para gestão financeira e controle de frota.

- **Sistema no ar:** <https://gestaofrota.runasp.net>
- **Central de Ajuda:** <https://gestaofrota.runasp.net/ajuda.html>
- **Baixar o app (Android):** [FrotaFin.apk](https://github.com/MarianoThaina/GestaoFrota/releases/download/v1.0/FrotaFin.apk)
- **Vídeo tutorial:** <https://youtu.be/kmA90LkDwNY>
- **Relatório executivo e manual do usuário:** [`docs/entrega`](docs/entrega)

O sistema cobre três frentes, com login por **e-mail e senha** ou **conta Google** e permissões por perfil (RBAC):

- **Financeiro:** movimentações com comprovante, dívidas e financiamentos com geração automática de parcelas, saldo atual e projeção de caixa.
- **Frota:** veículos, rotas, viagens (com registro offline no celular) e manutenções.
- **Relatórios:** indicadores, gráficos, rentabilidade e custo/km por rota e veículo, ranking e exportação do período em PDF e CSV.

O app é distribuído como `.apk` para instalar direto no celular Android (ver [Para o professor: baixar e testar o app](#para-o-professor-baixar-e-testar-o-app)).
A hospedagem gratuita "dorme" depois de um tempo sem uso: o primeiro acesso pode levar até 20 segundos.

## Para o professor: baixar e testar o app

O aplicativo pode ser usado em um celular com **Android 6.0 ou mais novo**, sem compilar o projeto:

1. No celular, baixe o [FrotaFin.apk](https://github.com/MarianoThaina/GestaoFrota/releases/download/v1.0/FrotaFin.apk).
2. Abra o arquivo. Se o Android pedir, permita a instalação por essa fonte
   ([passo a passo com os avisos do Android](#3-permitir-a-instalação)).
3. Abra o **FrotaFin** com internet e entre com uma das contas de teste.

**Contas de teste:** os e-mails e as senhas estão na página **Acesso para avaliação** do PDF da
entrega. As senhas não ficam neste repositório, que é público. As mesmas contas funcionam no
[site](https://gestaofrota.runasp.net).

## Tecnologias

| Parte | Tecnologias |
|---|---|
| App Android | .NET 10 MAUI, MVVM com CommunityToolkit.Mvvm, navegação com Shell, SQLite (sqlite-net) |
| API | ASP.NET Core 10, JWT, Google.Apis.Auth, Swagger (Swashbuckle), QuestPDF |
| Banco de dados | SQL Server com Entity Framework Core 10 (migrations) |
| Site e Central de Ajuda | HTML, CSS e JavaScript puro, sem framework |
| Testes | xUnit |
| Hospedagem | MonsterASP.NET (plano gratuito), com HTTPS |

## Estrutura do projeto

```
GestaoFrota.Domain          entidades, enums e a CalculadoraFinanceira (regras puras)
GestaoFrota.Infrastructure  AppDbContext, configurações EF e migrations
GestaoFrota.API             controllers REST, JWT, RBAC, Swagger
GestaoFrota.App             app .NET MAUI (Android) - MVVM, SQLite offline, menu por perfil
GestaoFrota.Web             site (relatórios, movimentações, viagens, cadastros, usuários) e Central de Ajuda, servidos pela API
GestaoFrota.Tests           testes xUnit das regras puras (referencia o Domain e duas classes puras da API)
docs/                       relatório executivo, manual, auditoria Android, protótipo e documentação do projeto
```

Cada parte tem o seu próprio guia: [app](GestaoFrota.App/README.md), [site](GestaoFrota.Web/README.md) e [documentação do projeto](docs/projeto/README.md).

## Testes

```bash
dotnet test
```

São 95 testes, sobre as regras de negócio que não dependem de banco nem de tela:
parcelas e projeção de caixa (`CalculadoraFinanceira`), indicadores, fluxo mensal e
despesas por categoria (`CalculadoraRelatorios`), rentabilidade, custo/km, km/l
e ranking (`CalculadoraFrota`), placa antiga/Mercosul (`ValidadorPlaca`),
hodômetro (`RegrasViagem`), filtro de período (`PeriodoRelatorio`) e regras de
senha (`PoliticaSenha`).

O app também passou por uma auditoria com os 69 critérios de qualidade do Android,
sem nenhum reprovado: [`docs/auditoria-qualidade-android.md`](docs/auditoria-qualidade-android.md).

## Núcleo financeiro

| Requisito | Onde |
|---|---|
| Entradas/Saídas com valor, descrição, categoria, forma de pagamento e vencimento | `MovimentacoesController`, `MovimentacaoFormPage` |
| Status Pendente x Pago/Recebido; Pago exige data de pagamento | Validação na API + check constraint `CK_Movimentacao_PagoExigeDataPagamento` |
| Comprovante por câmera ou galeria | `MediaPicker` no app; `POST /api/movimentacoes/{id}/comprovante` (JPEG/PNG/WEBP/HEIC até 5 MB, tipo detectado pelo conteúdo) |
| Validações (sem valores negativos/inconsistências) | Client (`ParserMoeda`, formulário) e servidor (`[Range]`, `IValidatableObject`, check `[Valor] > 0`) |
| Dívidas: parcela, quantidade, 1º vencimento, quitação antecipada | `DividasController`, `DividaFormPage` |
| N parcelas pendentes geradas em transação com rollback | `DividasController.Criar` (`BeginTransactionAsync` + `RollbackAsync`) |
| Saldo atual (somente Pago/Recebido) | `GET /api/financeiro/saldo` |
| Projeção por mês de vencimento (saldo + pendentes) | `GET /api/financeiro/projecao` |
| Menu por perfil (Motorista sem módulos financeiros) | `AppShell.ConfigurarMenuPorPerfil` + `[Authorize(Roles=...)]` na API |

Movimentações **estornadas** nunca entram no saldo nem na projeção.

## Pré-requisitos

- .NET SDK 10 com a workload MAUI/Android (`dotnet workload install maui-android`)
- SQL Server (LocalDB, Express ou Docker)
- Android SDK; para desenvolver, um emulador (AVD) com **câmera virtual** habilitada; para a entrega, um celular Android 6.0 ou mais novo
- Projeto OAuth no Google Cloud (para o login) - ver a seção abaixo

## Configuração (sem versionar segredos)

`appsettings.json` guarda apenas *placeholders*. Informe os valores reais por **user-secrets** ou variáveis de ambiente:

```bash
cd GestaoFrota.API
dotnet user-secrets init
dotnet user-secrets set "Jwt:Key" "uma-chave-aleatoria-com-no-minimo-32-caracteres"
dotnet user-secrets set "Authentication:Google:ClientSecret" "CHAVE_SECRETA_DO_CLIENTE_WEB"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=GestaoFrota;Trusted_Connection=True;TrustServerCertificate=True;"
```

Equivalentes por variável de ambiente: `Jwt__Key`, `Authentication__Google__ClientSecret`, `ConnectionStrings__DefaultConnection`.
O Client ID do Google (`Authentication:Google:ClientId`) **não é segredo** e já está no `appsettings.json`, no `AppConfig.cs` e no `GestaoFrota.Web/js/config.js`.
**Nunca** faça commit de chaves, senhas ou connection strings reais (`appsettings.Development.json` já está no `.gitignore`).

No app, edite `GestaoFrota.App/Services/AppConfig.cs`:

- `GoogleClientId` com o mesmo Client ID usado na API;
- `SitePublico` com o endereço HTTPS da hospedagem: dele sai o `ApiPublica`, que o `.apk` de Release usa no celular;
- no Debug, `ApiBaseUrl` aponta para `http://10.0.2.2:5137/api/` (o emulador enxerga o `localhost` do PC por `10.0.2.2`), e isso não muda.

### Login por e-mail e senha

O Administrador cria a conta em *Usuários* > *+ Novo usuário*, já com o perfil e uma senha inicial (mínimo de 8 caracteres, com letras e números).

- A senha é guardada só como hash (PBKDF2, `PasswordHasher` do ASP.NET Core).
- A resposta é a mesma para e-mail inexistente e senha errada.
- 5 erros seguidos bloqueiam o login por senha da conta por 15 minutos, e cada IP tem limite de 10 tentativas por minuto. Definir uma senha nova desfaz o bloqueio da conta.
- Quem esquece a senha pede ao Administrador uma nova, em *Usuários* > *Definir senha*.

As duas formas de entrar recebem o mesmo JWT. Se já existe uma conta com o e-mail do Google, o login Google entra nela, com o perfil que ela tem.

### Login Google (SSO)

Um único cliente OAuth do tipo **Aplicativo da Web** serve o site, o app e a API (a API valida a audiência do `id_token` contra ele).

1. Google Cloud Console > Google Auth Platform > Clientes > criar cliente **Aplicativo da Web**.
2. **Origens JavaScript autorizadas** (login do site): `http://localhost`, `http://localhost:5500` e `https://gestaofrota.runasp.net`.
3. **URIs de redirecionamento autorizados** (login do app): `https://gestaofrota.runasp.net/api/auth/google/retorno`.
4. Em **Público**, publique o app para aceitar qualquer conta Google (é como está hoje; o Google mostra o aviso de "app não verificado" no primeiro login). Em modo Teste, só entram os e-mails cadastrados como usuários de teste.
5. A **chave secreta do cliente** vai só na hospedagem da API (`Authentication__Google__ClientSecret`), nunca no repositório.

Como o login do app funciona: o cliente Web do Google não aceita redirecionar para o esquema do app, então o app abre o Google com
`redirect_uri` = `AppConfig.GoogleRedirectUri` (a API publicada). O Google devolve um código para `GET /api/auth/google/retorno`, a API
troca o código pelo `id_token` (com a chave secreta) e redireciona para `com.gestaofrota.app://oauth2redirect#id_token=...`
(`AppConfig.GoogleCallbackUri`, recebido pelo `WebAuthenticationCallbackActivity`). Dali o app chama `POST /api/auth/google` como antes.
Por isso o login Google do app, mesmo no emulador, depende da API publicada em HTTPS com a chave secreta configurada.

No login Google, o e-mail já vem verificado dentro do `id_token`. Contas novas criadas por ele entram como **Motorista** (`OperadorMotorista`) e só um Administrador promove perfis.

## Banco de dados

```bash
dotnet ef database update -p GestaoFrota.Infrastructure -s GestaoFrota.API
```

Isso cria o schema e semeia as categorias padrão (Frete, Combustível, Pedágio, Manutenção, Salários, Financiamento) e as formas de pagamento (Pix, Boleto, Transferência TED, Cartão Corporativo).

São cinco migrations: `InitialCreate`, `FinanceiroCore`, `ModuloFrota`, `DadosIniciaisEIndiceViagens` e `LoginPorSenha`. Depois de mudar o modelo, gere a próxima com a ferramenta do EF Core:

```bash
dotnet ef migrations add NomeDaMudanca -p GestaoFrota.Infrastructure -s GestaoFrota.API
```

Em ambiente hospedado, sem terminal, defina `Database__MigrateOnStartup=true` para aplicar as migrations ao iniciar a API.

## Compilar e executar (passo a passo)

Instale antes os itens de [Pré-requisitos](#pré-requisitos). Os comandos partem da raiz do repositório.

**1. Baixe o projeto e instale as ferramentas:**

```bash
git clone https://github.com/MarianoThaina/GestaoFrota.git
cd GestaoFrota
dotnet workload install maui-android
dotnet tool install --global dotnet-ef
```

**2. Configure os segredos**, como em [Configuração](#configuração-sem-versionar-segredos), e volte para a raiz.
Para que a sua conta Google entre como Administrador no banco local, defina também:

```bash
dotnet user-secrets set "Seed:AdministradoresEmails:0" "seu-email@gmail.com" --project GestaoFrota.API
```

**3. Crie o banco:**

```bash
dotnet ef database update -p GestaoFrota.Infrastructure -s GestaoFrota.API
```

**4. Compile e rode os testes:**

```bash
dotnet build GestaoFrota.API
dotnet test GestaoFrota.Tests
```

**5. Inicie a API** e deixe este terminal aberto:

```bash
dotnet run --project GestaoFrota.API --launch-profile http   # http://localhost:5137 (Swagger em /swagger)
```

**6. Em outro terminal, com o emulador Android aberto, rode o app:**

```bash
cd GestaoFrota.App
dotnet build -t:Run -f net10.0-android
```

No primeiro acesso, toque em **Entrar com Google** com o e-mail do passo 2. Depois, crie as outras contas em *Usuários*.
Para abrir o site no computador, veja o [guia do site](GestaoFrota.Web/README.md).

## Instalar o app no celular (.apk)

O celular não enxerga a API rodando no seu PC: antes de gerar o `.apk`, a API
precisa estar hospedada num endereço HTTPS e esse endereço tem que estar em
`AppConfig.SitePublico` (ver *Configuração*). Hoje ele aponta para
`https://gestaofrota.runasp.net/`.

### 1. Gerar o .apk

Gere sempre a partir de uma compilação limpa: apague antes as pastas `bin` e `obj`
de `GestaoFrota.App`. Um `.apk` gerado por cima de uma compilação anterior travou ao abrir.

```bash
dotnet publish GestaoFrota.App -f net10.0-android -c Release
```

O arquivo sai em
`GestaoFrota.App/bin/Release/net10.0-android/publish/com.gestaofrota.app-Signed.apk`.

Sem configuração extra, o `.apk` é assinado com a chave de desenvolvimento do
SDK, o que basta para instalar no celular. Para assinar com uma chave própria,
veja o comentário no `GestaoFrota.App.csproj` (a chave e a senha nunca entram
no repositório).

### 2. Passar para o celular

Qualquer um destes caminhos serve:

- **Cabo USB:** copie o `.apk` para a pasta *Download* do celular.
- **Google Drive, e-mail ou WhatsApp:** envie o arquivo para você mesmo e baixe
  no celular.
- **adb (com a depuração USB ligada):** `adb install -r caminho/do/arquivo.apk`
  instala direto e pula os passos 3 e 4.

### 3. Permitir a instalação

O Android bloqueia apps de fora da Play Store até você liberar a origem:

1. Abra o `.apk` pelo app *Arquivos* (ou pelo navegador, Drive, WhatsApp).
2. Na mensagem "Por segurança, seu telefone não tem permissão para instalar
   apps desta origem", toque em **Configurações**.
3. Ative **Permitir desta fonte** e volte.

O caminho exato varia por fabricante; em geral fica em *Configurações > Apps >
Acesso especial > Instalar apps desconhecidos*.

### 4. Instalar e abrir

1. Toque em **Instalar**. Se o Play Protect avisar que o app é desconhecido,
   toque em **Mais detalhes > Instalar mesmo assim** (o app não está na Play
   Store, por isso o aviso).
2. Abra o **FrotaFin** e entre com **e-mail e senha** ou toque em **Entrar com Google**.
3. Na primeira vez em que anexar um comprovante, o app pede permissão para a
   câmera: toque em **Permitir**.

Para atualizar, primeiro envie as viagens que estiverem aguardando envio e depois
instale o `.apk` novo por cima. Os dados já enviados ficam no servidor.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| "App não instalado" | Já existe uma versão assinada com outra chave: envie as viagens que estiverem aguardando envio, desinstale a antiga e instale de novo. |
| O app demora para entrar na primeira vez | A hospedagem gratuita estava "dormindo": espere até 20 segundos. |
| "E-mail ou senha incorretos" | Confira os dois ou peça ao Administrador uma senha nova. |
| "Muitas tentativas erradas" | Login por senha bloqueado por 15 minutos: espere ou peça ao Administrador uma senha nova. |
| O login abre o Google mas não volta ao app | A API publicada não está em HTTPS, a variável `Authentication__Google__ClientSecret` falta na hospedagem, ou o redirecionamento `https://gestaofrota.runasp.net/api/auth/google/retorno` não está cadastrado no cliente do Google. |
| "Acesso bloqueado" no login do Google | O app voltou ao modo Teste no Google Auth Platform e o e-mail não está entre os usuários de teste. |
| Login feito, mas as telas não carregam | `SitePublico` errado ou a API fora do ar: abra `<endereço>/api/status` no navegador do celular. |

### Criar os perfis para a demonstração

1. **Administrador automático (seed):** na API hospedada, defina a variável de ambiente
   `Seed__AdministradoresEmails__0=seu-email@gmail.com` (ou preencha `Seed:AdministradoresEmails` no
   `appsettings.json`). Quando essa conta entra (por senha ou pelo Google), ela vira **Administrador** sozinha. No primeiro acesso, use o Google, que cria a conta. Não precisa de SQL.
2. *(Alternativa manual)* promova direto no banco, uma única vez:

   ```sql
   UPDATE Usuarios SET Perfil = 'Administrador' WHERE Email = 'seu-email@gmail.com';
   ```
   (A coluna `Perfil` guarda o nome do enum como texto: `Administrador`, `GestorDeFrota`, `Financeiro` ou `OperadorMotorista`.)
3. Em *Usuários* > *+ Novo usuário*, o Administrador cria uma conta com senha para cada perfil.
4. Daí em diante, ele troca perfis, define senhas e desativa contas na mesma tela.

### Menu de cada perfil no app

Todos os perfis têm também *Início*, *Ajuda* e *Sair*.

| Módulo | Administrador | Gestor de Frota | Financeiro | Motorista |
|---|---|---|---|---|
| Viagens | Sim | Sim | — | Só as próprias (abre direto aqui) |
| Frota | Sim | Sim | — | Consulta |
| Rotas | Sim | Sim | — | — |
| Movimentações; Dívidas e Financiamentos | Sim | Consulta | Sim | — |
| Relatórios | Sim | Sim | Sim | — |
| Categorias; Formas de Pagamento | Sim | Consulta | Sim | — |
| Usuários | Sim | — | — | — |

A API confere a permissão de novo em cada chamada. O passo a passo de cada tela está no
[manual do usuário](docs/entrega/manual-do-usuario.md) e na Central de Ajuda.

## Endpoints principais

Enums trafegam como número (Tipo: 1 Receita, 2 Despesa; Status: 1 Pendente, 2 Pago). Exemplos prontos em `GestaoFrota.API/GestaoFrota.API.http`.

### Acesso e cadastros

| Método | Rota | Perfis |
|---|---|---|
| POST | `/api/auth/login` (e-mail e senha), `/api/auth/google` (`id_token`) | público |
| GET | `/api/auth/google/retorno` (volta do login Google do app) | público |
| GET | `/api/auth/me` | qualquer usuário autenticado |
| GET | `/api/status` | público |
| GET/POST | `/api/usuarios` | Administrador |
| PUT | `/api/usuarios/{id}/senha`, `/perfil` e `/status` | Administrador |
| GET | `/api/categorias`, `/api/formaspagamento` | todos |
| POST/PUT | `/api/categorias`, `/api/formaspagamento` | Administrador, Financeiro |
| DELETE | `/api/categorias/{id}`, `/api/formaspagamento/{id}` (desativação lógica) | Administrador |

### Financeiro e relatórios

| Método | Rota | Perfis |
|---|---|---|
| GET | `/api/movimentacoes` | Administrador, Gestor, Financeiro |
| POST/PUT | `/api/movimentacoes` | Administrador, Financeiro |
| PATCH | `/api/movimentacoes/{id}/pagar` e `/estornar` | Administrador, Financeiro |
| POST/GET/DELETE | `/api/movimentacoes/{id}/comprovante` | escrita: Adm/Fin; leitura: Adm/Gestor/Fin |
| GET/POST | `/api/dividas`, `/api/dividas/{id}` | leitura: Adm/Gestor/Fin; POST: Adm/Fin |
| GET | `/api/financeiro/saldo`, `/api/financeiro/projecao?meses=12` | Administrador, Gestor, Financeiro |
| GET | `/api/relatorios/resumo` (fluxo mensal, despesas por categoria, indicadores) | Administrador, Gestor, Financeiro |
| GET | `/api/relatorios/exportar` (CSV do período; `formato=pdf` para PDF) | Administrador, Gestor, Financeiro |

Os três endpoints de relatórios aceitam o mesmo filtro de período: `meses=N` (últimos N, incluindo o atual, padrão 6, máximo 36), `tudo=true` (desde o primeiro registro), `ano=2026` (ano inteiro), `ano=2026&mes=10` (um mês) ou `de=2026-01-15&ate=2026-03-20` (livre). Prioridade: livre > mês/ano > ano > tudo > meses.

O Motorista recebe **403** em todos os endpoints de financeiro e relatórios.

### Frota (US06, US06-b, US07, US08, US09)

Enums: StatusVeiculo 1 Disponivel, 2 EmViagem, 3 EmManutencao · StatusViagem 1 EmAndamento, 2 Concluida, 3 Cancelada.

| Método | Rota | Perfis |
|---|---|---|
| GET | `/api/veiculos`, `/api/veiculos/{id}` (filtros `status`, `ativo`) | todos |
| POST/PUT | `/api/veiculos` (placa antiga ou Mercosul, normalizada e única; capacidade de carga em t) | Administrador, Gestor |
| DELETE | `/api/veiculos/{id}` (desativação lógica; recusa veículo em viagem) | Administrador |
| GET | `/api/rotas`, `/api/rotas/{id}` (filtro `ativa`) | todos |
| POST/PUT | `/api/rotas` | Administrador, Gestor |
| DELETE | `/api/rotas/{id}` (desativação lógica) | Administrador |
| GET | `/api/viagens` (filtros `status`, `veiculoId`, `motoristaId`, `rotaId`, `de`, `ate`) | todos; o **Motorista só recebe as próprias** |
| GET | `/api/viagens/motoristas` (usuários que podem dirigir) | Administrador, Gestor |
| POST | `/api/viagens` (abrir; `id` opcional gerado no aparelho, reenvio idempotente) | Administrador, Gestor, Motorista (só para si) |
| PATCH | `/api/viagens/{id}/encerrar` (hodômetro final > inicial, senão 400; grava km rodada) | Administrador, Gestor, o motorista da viagem |
| PATCH | `/api/viagens/{id}/cancelar` | Administrador, Gestor |
| GET | `/api/manutencoes`, `/api/manutencoes/{id}` (filtros `veiculoId`, `abertas`) | Administrador, Gestor, Financeiro |
| POST | `/api/manutencoes` (gera a despesa e põe o veículo em manutenção, em transação) | Administrador, Gestor |
| PATCH | `/api/manutencoes/{id}/concluir` (veículo volta a Disponível) | Administrador, Gestor |

| GET | `/api/relatorios/frota?meses=6` (US10/US13: rentabilidade, custo/km e km/l por rota e por veículo; top 3 rotas lucrativas e top 3 veículos eficientes; veículos em viagem) | Administrador, Gestor, Financeiro |

`POST /api/movimentacoes` aceita `viagemId` e `quantidadeLitros` (US09); `GET /api/movimentacoes?viagemId=` filtra por viagem.

## Decisões de projeto

- **Offline-first mantido:** categorias e formas continuam em cache SQLite; o histórico de movimentações também fica em cache para consulta offline. Lançar, pagar, estornar, cadastrar dívida e consultar saldo exigem conexão (o app avisa em vez de fingir que salvou).
- **Navegação Flyout (menu lateral):** comporta todos os módulos do Administrador sem estourar a barra inferior e permite ocultar por perfil tudo o que o Motorista não pode usar.
- **Comprovante no banco** (`varbinary(max)`): evita perder arquivos em hospedagens gratuitas com disco efêmero.
- **Regras de cálculo isoladas** em `GestaoFrota.Domain/Services/CalculadoraFinanceira.cs` e `CalculadoraRelatorios.cs`, sem dependência de banco.
- **Gráficos sem biblioteca externa:** colunas e rosca da tela de Relatórios são desenhadas com o `GraphicsView` do próprio MAUI (`GestaoFrota.App/Controls/`), o que mantém o app sem dependência nova e com o desenho legível linha a linha.
- **Relatórios agrupados por vencimento:** o período (atalhos de 3, 6, 12 e 24 meses, todo o histórico, um mês, um ano ou intervalo livre) usa a data de vencimento como competência, igual ao filtro da lista de movimentações. Pagos e pendentes entram; estornadas nunca. "A receber/a pagar no mês", "em atraso" e a variação de saídas são indicadores do momento e olham sempre o mês corrente, não o filtro. A exportação (US14) sai em CSV com `;` e BOM UTF-8, que o Excel em português abre sem configuração, com a primeira linha dizendo o período, ou em PDF (`formato=pdf`).
- **PDF gerado na API com QuestPDF (licença Community):** os dois formatos saem da mesma consulta (`CarregarLinhasExportacaoAsync`) e dos mesmos totais (`TotaisExportacao`), então nunca divergem. Gerar no servidor evita uma biblioteca de PDF por plataforma no MAUI; o app só baixa o arquivo e abre a folha de compartilhamento, como no CSV. O PDF traz cabeçalho (período, data e autor), resumo (entradas, saídas, resultado, quantidade) e a tabela das movimentações em A4 paisagem, com o cabeçalho da tabela repetido a cada página. Os gráficos ficam só na tela.
- **Toque nos gráficos:** o `GraphicsView` entrega o ponto do toque; a geometria do desenho (mesmas margens e larguras) converte X em mês e ângulo em fatia, e a instância do drawable é trocada com o índice selecionado para destacar e mostrar o valor exato. Sem biblioteca de gráfico, sem gesto customizado.
- **Viagem é a única escrita offline-first (US08):** o `Id` da viagem nasce no aparelho (Guid), então abrir e encerrar funcionam sem rede: o registro fica no SQLite com `AberturaPendente`/`EncerramentoPendente` e o `ViagemService` reenvia ao abrir a tela de Viagens com conexão. A API trata o reenvio como idempotente (mesmo `Id` devolve a viagem existente; mesmo hodômetro final devolve 200). Veículos e rotas ficam em cache para o motorista escolher sem internet. Manutenção e lançamentos continuam exigindo conexão porque mexem no caixa.
- **Quilometragem rodada gravada, não calculada:** no encerramento a API valida `final > inicial` (também protegido por check constraint), grava `QuilometragemRodadaKm` e atualiza o `KmAtual` do veículo. Assim os relatórios da US10 somam direto no banco.
- **Manutenção gera a despesa no mesmo commit (US06-b):** manutenção, movimentação de saída na categoria "Manutenção" e status do veículo entram numa transação; se algo falhar, nada é salvo. A categoria padrão é a semeada pela `InitialCreate`; o cliente pode informar outra.
- **Estatísticas contam pelo vínculo (US09 → US10):** rentabilidade de uma viagem = entradas vinculadas − saídas vinculadas; custo/km = saídas vinculadas ÷ km rodados; km/l = km rodados ÷ litros dos abastecimentos vinculados. Viagens canceladas ficam de fora; em andamento entram só no financeiro (sem km ainda). O ranking (US13) ordena rotas por rentabilidade total e veículos por menor custo/km, e omite veículo sem km no período em vez de mostrar custo zero. `Frete.ValorFrete` **não** entra na conta, para não somar a receita duas vezes: o campo continua no modelo, mas nenhum cálculo o usa.
- **Placa normalizada:** guardada em maiúscula e sem hífen (`ValidadorPlaca` no domínio), para o índice único não aceitar "ABC-1234" e "ABC1234" como placas diferentes. O app mostra "ABC-1234" para a antiga e "ABC1D23" para a Mercosul.

## Repositório

- O repositório é **público**. Recomendado proteger a branch `main` (GitHub > Settings > Branches > *Add branch protection rule*: exigir pull request e bloquear push direto).
- Revise o histórico antes de publicar: se algum segredo já foi commitado, **troque a chave** (não basta apagar o arquivo).

## Limitações conhecidas

- **US16 parcial:** o estado "aguardando aprovação" não foi implementado. O acesso é controlado pelo perfil inicial Motorista, pela criação de contas pelo Administrador e pela desativação.
- Não há "Esqueci minha senha" por e-mail: quem redefine a senha é o Administrador.
- No app, formas de pagamento podem ser criadas e listadas; para editar ou desativar, use o site.
- No site, movimentações e viagens são só para consulta; o registro é feito no app.
- Imagens maiores que 5 MB são recusadas (sem compressão automática).
- A quitação antecipada é armazenada e exibida, mas ainda não há operação que quite a dívida em um único pagamento.
- A fila offline cobre só viagens (abrir e encerrar). Categorias e formas de pagamento criadas offline ficam marcadas como pendentes, sem rotina de reenvio.
- O schema do banco é o das migrations do EF Core; o rascunho SQL da Sprint 1 foi removido (ver `GestaoFrota.Database/README.md`).
