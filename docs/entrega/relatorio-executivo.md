---
title: "FrotaFin"
subtitle: "Gestão Financeira e Controle de Frota · Relatório Executivo"
---

<div class="capa">

**Disciplina:** Projeto Extensionista\
**Professor responsável:** Angelo Ávila Mesquita\
**Cliente:** Pedro Henrique Palmuti Freitas (professor; o sistema foi feito para a empresa dele)\
**Integrantes:**\
Elenara Caroline Xavier · RA 2025103445\
Hygor Ferreira Barbosa · RA 2025103350\
Kauan Teodoro Lucio · RA 2017001319\
Luis Felipe Venancio Pimenta · RA 2025103742\
Paulo Henrique Da Silva Grilo · RA 2025104058\
Richard Gabriel de Oliveira · RA 2023101599\
Thainá Tavares Mariano · RA 2025103432\
**Repositório:** <https://github.com/MarianoThaina/GestaoFrota>\
**Sistema no ar:** <https://gestaofrota.runasp.net> · Central de Ajuda: <https://gestaofrota.runasp.net/ajuda.html>\
**Aplicativo Android:** [baixar o FrotaFin.apk](https://github.com/MarianoThaina/GestaoFrota/releases/download/v1.0/FrotaFin.apk)\
**Vídeo tutorial:** <https://youtu.be/kmA90LkDwNY>\
**Data:** 30 de novembro de 2026

</div>

# 1. Visão geral do projeto

O **FrotaFin** (projeto GestaoFrota) é um sistema para pequenas transportadoras controlarem, num lugar
só, o dinheiro da empresa e o uso dos veículos. Foi desenvolvido como projeto extensionista para a
empresa do cliente, Pedro Henrique Palmuti Freitas. É composto por um **aplicativo Android** (.NET MAUI),
uma **API REST** (ASP.NET Core), um **banco SQL Server** (EF Core) e um **site** que roda no navegador,
sem instalar nada.

O sistema cobre três frentes:

- **Financeiro:** entradas e saídas com comprovante fotografado, dívidas e financiamentos com
  parcelas geradas automaticamente, saldo atual e projeção de caixa mês a mês.
- **Frota:** veículos com validação de placa (antiga e Mercosul), rotas, viagens com controle de
  hodômetro (que funcionam **sem internet** no celular do motorista) e manutenções que geram a
  despesa sozinhas.
- **Relatórios:** indicadores, gráficos interativos de fluxo de caixa e de despesas por categoria,
  rentabilidade e custo por quilômetro de cada rota e veículo, ranking de eficiência e exportação do
  período em PDF e CSV.

Há **duas formas de entrar**: com a **conta Google** ou com **e-mail e senha** criados pelo
Administrador. Cada um dos quatro perfis (Administrador, Gestor de Frota, Financeiro e Motorista) vê
só o que lhe cabe, e a permissão é conferida também no servidor, não só escondida na tela.

**Situação na entrega:** o sistema está **publicado e em uso** em `gestaofrota.runasp.net`, com o
`.apk` instalável no celular. Das 19 user stories, **18 estão implementadas** e a US16 está parcial
(seção 3). Os quatro perfis foram testados tela por tela, em tema claro e escuro, e o app passou por
uma auditoria com os **69 critérios de qualidade do Android**, sem nenhum critério reprovado (seção 6).
São **95 testes automatizados**, todos passando.

## 1.1 Como o professor pode acessar o aplicativo

O professor pode baixar o aplicativo e testá-lo em um celular com **Android 6.0 ou mais novo**:

1. No celular, baixe o [FrotaFin.apk](https://github.com/MarianoThaina/GestaoFrota/releases/download/v1.0/FrotaFin.apk), publicado na página de Releases do repositório.
2. Abra o arquivo e toque em **Instalar**. Se o Android pedir, ative **Permitir desta fonte**. Se o Play
   Protect avisar que o app é desconhecido, toque em **Mais detalhes > Instalar mesmo assim**. O aviso
   aparece porque o app não está na Play Store.
3. Abra o **FrotaFin** com internet, digite o e-mail e a senha de uma conta de teste e toque em
   **Entrar**. O primeiro acesso pode levar até 20 segundos.

Os e-mails e as senhas estão na página **Acesso para avaliação** do PDF da entrega. As senhas não ficam
no repositório, que é público. As mesmas contas funcionam no site <https://gestaofrota.runasp.net>.

# 2. Detalhamento das funcionalidades criadas

## 2.1 Autenticação e controle de acesso (RBAC) (US15 a US18)

| Funcionalidade | Como funciona |
|---|---|
| Login com Google | O app abre o login do Google; o Google devolve um código para a API, que o troca por um `id_token` e o repassa ao app. A API confere esse token, cria ou atualiza o usuário e devolve um JWT próprio. O app nunca vê a senha do Google, e a sessão fica salva no `SecureStorage` do aparelho. |
| Login com e-mail e senha | O Administrador cria a conta já com o perfil e uma senha inicial. A senha é guardada só como hash (PBKDF2, `PasswordHasher` do ASP.NET Core). A resposta é a mesma para e-mail inexistente e senha errada; 5 erros seguidos bloqueiam o login por 15 minutos, e cada endereço IP tem limite de 10 tentativas por minuto. As duas formas de entrar recebem o mesmo JWT. |
| Perfis | Quatro perfis: Administrador, Gestor de Frota, Financeiro e Operador/Motorista. Uma conta nova pelo Google entra como Motorista, e só o Administrador promove. Se o Administrador já criou uma conta com aquele e-mail, o Google entra nela, com o perfil que ela tem. |
| Usuários | O Administrador cria contas, troca o perfil, define senhas e desativa. Conta desativada sai da lista (com "Mostrar inativos" para reativar) e não é apagada, porque viagens e lançamentos ficam ligados a ela. |
| Menu por perfil | Menu lateral montado conforme o perfil. O Motorista vê Viagens e Frota (consulta) e abre direto em Viagens. Botões que o perfil não pode usar nem aparecem. |
| Segurança no servidor | Todo endpoint tem `[Authorize(Roles = …)]`. O Motorista só recebe as próprias viagens, por um filtro na consulta da API. |

<div class="telas">

![Entrada](img/login.webp){width=23%}
![Menu do Administrador](img/menu-administrador.webp){width=23%}
![Menu do Gestor de Frota](img/menu-gestor.webp){width=23%}
![Usuários](img/usuarios.webp){width=23%}

*Entrada, menu do Administrador, menu do Gestor de Frota e gestão de usuários.*

</div>

## 2.2 Caixa e dívidas (US01 a US05)

| Funcionalidade | Como funciona |
|---|---|
| Categorias e formas de pagamento | Cadastro com exclusão lógica: desativar não apaga o histórico que aponta para elas. Seis categorias e quatro formas vêm pré-cadastradas pela própria migration. |
| Movimentações | Entrada ou saída com valor, descrição, categoria, forma de pagamento e vencimento. Pode ficar Pendente ou Pago/Recebido, e Pago exige data de pagamento (validado no app, na API e no banco). Aceita comprovante pela câmera ou pela galeria, e o estorno mantém o registro. |
| Dívidas e financiamentos | Informados o valor da parcela, a quantidade e o 1º vencimento, a API gera as N parcelas pendentes numa única transação. Se uma falhar, nenhuma é gravada. |
| Saldo e projeção | O saldo atual soma só o que já foi pago ou recebido. A projeção soma, mês a mês, o saldo mais os pendentes pelo vencimento. Estornadas nunca entram. |

<div class="telas">

![Início](img/inicio.webp){width=23%}
![Movimentações](img/movimentacoes-lista.webp){width=23%}
![Comprovante anexado](img/comprovante-anexado.webp){width=23%}
![Dívida em aberto](img/dividas.webp){width=23%}

*Saldo e projeção, movimentações, comprovante anexado e financiamento.*

</div>

## 2.3 Frota, manutenção, viagens e hodômetro (US06 a US09)

| Funcionalidade | Como funciona |
|---|---|
| Veículos | Placa antiga ou Mercosul, validada e guardada sem hífen, para a regra de placa única não ser burlada. Também guarda a capacidade de carga e a situação (Disponível, Em viagem, Em manutenção). |
| Manutenção | Ao registrar uma manutenção, a despesa é lançada no financeiro e o veículo passa a "Em manutenção", tudo na mesma transação. Ao concluir, o veículo volta a "Disponível". |
| Rotas | Nome, origem, destino e distância estimada, com desativação lógica. |
| Viagens | Abertura com hodômetro inicial (sugerido a partir do último registrado). O encerramento exige que o hodômetro final seja maior que o inicial, e a quilometragem rodada fica gravada. Administrador e Gestor podem cancelar uma viagem aberta por engano. **Abrir e encerrar funcionam offline:** o registro espera no celular e é reenviado quando a conexão volta. |
| Vínculo com o financeiro | Uma movimentação pode apontar para a viagem e, se for combustível, para a quantidade de litros. É isso que alimenta as estatísticas. |

<div class="telas">

![Frota](img/frota.webp){width=23%}
![Rotas](img/rotas.webp){width=23%}
![Abrir viagem](img/abrir-viagem.webp){width=23%}
![Encerrar viagem](img/encerrar-viagem.webp){width=23%}

*Veículos, rotas, abertura e encerramento de viagem com o hodômetro.*

</div>

## 2.4 Estatísticas e dashboards (US10 a US14)

| Funcionalidade | Como funciona |
|---|---|
| Indicadores | Resultado do período, entradas, saídas, a receber e a pagar no mês, pendentes em atraso, maior despesa e variação de saídas. O Início mostra ainda os veículos em viagem. |
| Gráficos | Colunas de entradas × saídas por mês e rosca de despesas por categoria, desenhados com o `GraphicsView` do próprio MAUI. Tocar num ponto mostra o valor exato. |
| Filtro de período | Atalhos de 3, 6, 12 e 24 meses ou tudo (inclusive parcelas futuras), além de mês/ano, ano inteiro e intervalo livre. |
| Frota no período | Rentabilidade, custo/km e km/l por rota e por veículo. O ranking mostra as rotas mais lucrativas e os veículos com menor custo/km. |
| Exportação | O período filtrado sai em **PDF** (cabeçalho com a marca, resumo e tabela, gerado na API com QuestPDF) ou em **CSV** para planilha. Os dois saem da mesma consulta, então os números batem. |

<div class="telas">

![Relatórios](img/relatorios.webp){width=23%}
![Gráficos](img/relatorios-graficos.webp){width=23%}
![Ranking e exportação](img/relatorios-ranking.webp){width=23%}

*Resultado do período, gráficos, ranking e exportação.*

</div>

## 2.5 Site, Central de Ajuda e identidade visual

- **Site** (`GestaoFrota.Web`, HTML e JavaScript puro, servido pela própria API): entrada com e-mail e
  senha ou Google, relatórios, movimentações e viagens para consulta, categorias, formas de pagamento
  e usuários. Permite aos avaliadores usar o sistema sem instalar o app.
- **Central de Ajuda** pública (`/ajuda.html`): o manual do usuário com busca, filtro "Sou:" por perfil,
  telas reais e problemas comuns. O app abre a ajuda já filtrada para o perfil de quem está logado.
- **Identidade visual FrotaFin**, a partir de um kit de marca feito pelo Hygor no Figma: logo, ícone do
  app, tela de abertura, cores (azul-marinho `#0B2545`, verde-água `#13A89E`, menta `#E6F4F1`) e a
  fonte Inter, aplicados no app, no site, na ajuda, no manual e no PDF.

# 3. Cobertura e matriz de rastreabilidade de requisitos

**Como cada funcionalidade solicitada foi atendida:**

| Funcionalidade | Como foi atendida | User stories |
|---|---|---|
| Controle de caixa | Entradas e saídas com comprovante, saldo atual e projeção mês a mês | US01, US02, US03, US05 |
| Dívidas | Financiamentos com parcelas geradas numa única transação | US04 |
| Frotas | Veículos, manutenções e rotas | US06, US06-b, US07 |
| Viagens | Abertura e encerramento com hodômetro e vínculo com o financeiro | US08, US09 |
| Resiliência offline | Cache no celular e fila de envio para abrir e encerrar viagens (seção 5) | US08 e requisito não funcional |
| Dashboards | Indicadores, gráficos, custo por km, ranking e exportação | US10 a US14 |
| Controle de acesso | Dois tipos de login e quatro perfis, com permissão conferida no servidor. A US16 está parcial | US15 a US18 |

**Matriz completa.** Cada user story ligada ao endpoint da API, à tela do app, ao teste automatizado e ao pull request
que a entregou. Os testes cobrem as regras puras, que não dependem de banco nem de tela.

| US | Requisito | API | Tela do app | Teste automatizado | PR | Situação |
|---|---|---|---|---|---|---|
| US01 | Categorias | `CategoriasController` | `CategoriasPage` | — | commit de 23/08 | Implementada |
| US02 | Formas de pagamento | `FormasPagamentoController` | `FormasPagamentoPage` | — | commit de 23/08 | Implementada |
| US03 | Movimentações e comprovante | `MovimentacoesController` | `MovimentacoesPage`, `MovimentacaoFormPage`, `ComprovantePage` | — | #11 | Implementada |
| US04 | Dívidas e parcelamento | `DividasController` | `DividasPage`, `DividaFormPage`, `DividaDetalhePage` | `CalculadoraFinanceiraTests` | #11 | Implementada (quitação antecipada só registrada) |
| US05 | Saldo e projeção | `FinanceiroController` | `DashboardPage` | `CalculadoraFinanceiraTests` | #11 | Implementada |
| US06 | Cadastro de frota | `VeiculosController` | `FrotaPage`, `VeiculoFormPage` | `ValidadorPlacaTests` | #14 | Implementada |
| US06-b | Manutenção | `ManutencoesController` | `ManutencaoFormPage` | — | #14 | Implementada |
| US07 | Rotas | `RotasController` | `RotasPage` | — | #14 | Implementada |
| US08 | Viagens e hodômetro (offline) | `ViagensController` | `ViagensPage`, `ViagemFormPage`, `EncerrarViagemPage` | `RegrasViagemTests` | #14, #30 | Implementada |
| US09 | Vínculo financeiro com viagem | `MovimentacoesController` (`viagemId`, `quantidadeLitros`) | `MovimentacaoFormPage` | — | #14 | Implementada |
| US10 | Estatísticas de rota e veículo | `RelatoriosController` (`/frota`) | `RelatoriosPage` | `CalculadoraFrotaTests` | #14 | Implementada |
| US11 | Painel de indicadores | `RelatoriosController` (`/resumo`) | `RelatoriosPage`, `DashboardPage` | `CalculadoraRelatoriosTests` | #13, #16 | Implementada |
| US12 | Gráficos e filtro de período | `RelatoriosController` (`/resumo`) | `RelatoriosPage` | `CalculadoraRelatoriosTests`, `PeriodoRelatorioTests` | #13, #16, #31 | Implementada |
| US13 | Ranking de eficiência | `RelatoriosController` (`/frota`) | `RelatoriosPage` | `CalculadoraFrotaTests` | #14 | Implementada |
| US14 | Exportação (PDF e CSV) | `RelatoriosController` (`/exportar`) | `RelatoriosPage` | — | #13, #18 | Implementada |
| US15 | Login (Google e e-mail/senha) | `AuthController` | `LoginPage` | `PoliticaSenhaTests` | #24, #37 | Implementada |
| US16 | Perfis e aprovação de cadastro | `UsuariosController` | `UsuariosPage` | — | #4, #17 (revertido em #19), #37, #38 | Parcial: perfis, criação de contas pelo Administrador e desativação prontos; o estado "aguardando aprovação" foi revertido em 03/11 |
| US17 | Navegação por perfil | — | `AppShell` | — | #11, #14, #32 | Implementada |
| US18 | Segurança de rotas | `[Authorize]` em todos os controllers | — | — | todos | Implementada |

**Requisitos não funcionais**

| Requisito | Onde é atendido |
|---|---|
| Offline-first | Cache SQLite de categorias, formas, histórico, veículos e rotas. Fila de reenvio para viagens, com IDs gerados no aparelho e reenvio idempotente. |
| Integridade do histórico | Exclusão lógica (inclusive de usuários); `Restrict` nas chaves estrangeiras; check constraints de valor positivo, de "pago exige data" e de "hodômetro final maior que o inicial". |
| Segurança | Login delegado ao Google ou senha com hash PBKDF2, bloqueio por tentativas, JWT, RBAC no servidor, só HTTPS e nenhum segredo versionado (variáveis de ambiente). |
| Qualidade do app | Auditoria com os 69 critérios de qualidade do Android (seção 6): contraste mínimo de 4,5:1, botões de 48 dp, botão Voltar, permissões mínimas, backup desligado. |
| Testabilidade | 95 testes xUnit sobre as regras puras: cinco classes do domínio, o filtro de período e a política de senha. |

# 4. Decisões arquiteturais

## 4.1 Visão geral da solução

A solução segue uma arquitetura em camadas. O domínio não conhece o banco, a API não conhece o
app, e o app e o site só conversam com a API por HTTP.

<pre class="diagrama">
  Celular Android                        Navegador
 ┌─────────────────────────┐          ┌──────────────────────┐
 │ GestaoFrota.App (MAUI)  │          │ GestaoFrota.Web      │
 │ MVVM · SQLite offline   │          │ HTML + JS · Ajuda    │
 └───────────┬─────────────┘          └──────────┬───────────┘
             │       HTTPS + JWT (REST/JSON)     │
             └────────────────┬──────────────────┘
                 ┌────────────▼─────────────┐      ┌──────────────┐
                 │ GestaoFrota.API          │─────▶│ Google OAuth │
                 │ ASP.NET Core · RBAC      │      │ (id_token)   │
                 │ serve também o site      │      └──────────────┘
                 └────────────┬─────────────┘
          ┌───────────────────┼─────────────────────┐
 ┌────────▼─────────┐ ┌───────▼──────────────┐ ┌────▼──────────────┐
 │ Domain           │ │ Infrastructure       │ │ Tests (xUnit)     │
 │ entidades, regras│ │ EF Core, migrations  │ │ regras puras      │
 └──────────────────┘ └───────┬──────────────┘ └───────────────────┘
                      ┌───────▼──────┐
                      │  SQL Server  │
                      └──────────────┘
</pre>

| Projeto | Responsabilidade |
|---|---|
| `GestaoFrota.Domain` | Entidades, enums e as regras puras: `CalculadoraFinanceira`, `CalculadoraRelatorios`, `CalculadoraFrota`, `ValidadorPlaca` e `RegrasViagem`. |
| `GestaoFrota.Infrastructure` | `AppDbContext`, mapeamentos do EF Core e migrations. |
| `GestaoFrota.API` | 13 controllers REST, autenticação JWT e por senha, autorização por perfil, geração do PDF e o site publicado junto. |
| `GestaoFrota.App` | App .NET MAUI para Android: 19 telas, MVVM com CommunityToolkit, cache SQLite e fila offline. |
| `GestaoFrota.Web` | Site e Central de Ajuda. |
| `GestaoFrota.Tests` | 95 testes xUnit das regras puras. |

## 4.2 Arquitetura do aplicativo: MVVM

O app segue o padrão **MVVM** (Model-View-ViewModel), com a biblioteca `CommunityToolkit.Mvvm`:

| Camada | O que faz | Exemplo |
|---|---|---|
| **View** | Tela em XAML, ligada ao ViewModel por data binding | `ViagensPage` |
| **ViewModel** | Estado da tela e ações dos botões | `ViagensViewModel` |
| **Model** | Dados exibidos na tela e guardados no cache | `Viagem` |
| **Service** | Acesso à API, ao SQLite, à sessão e à conexão | `ViagemService` |

Telas, ViewModels e serviços são registrados na **injeção de dependência** (`MauiProgram.cs`). Os
serviços têm interfaces, o que separa a tela da forma como os dados são obtidos. Um
`AuthHeaderHandler` inclui o JWT nas chamadas autenticadas, sem repetir esse código em cada serviço.

A solução também aproveita a separação em camadas da **Clean Architecture**: as regras de negócio puras
ficam no `Domain`, que não depende de banco, API ou tela. Não é uma Clean Architecture completa, porque
os controllers usam o `AppDbContext` diretamente, o que mantém a solução com menos camadas.

## 4.3 Padrão de navegação: Shell com menu lateral

O app usa o **Shell** do .NET MAUI, com dois tipos de navegação:

- **Menu lateral (Flyout)** para os módulos. Ele comporta todos os módulos do Administrador sem lotar
  uma barra inferior e mostra só o que o perfil pode usar. O Motorista abre direto em Viagens.
- **Navegação em pilha** para formulários e detalhes. Eles abrem por cima do módulo, com rotas nomeadas
  (`Shell.Current.GoToAsync`). Quando é preciso, o `id` do registro vai como parâmetro.

Em um módulo, o botão Voltar leva à tela inicial do perfil antes de sair do app.

## 4.4 Decisões que mais pesaram

- **Regras de cálculo no domínio, sem banco:** podem ser testadas isoladamente e reaproveitadas pela
  API.
- **Gráficos sem biblioteca externa:** desenhados com o `GraphicsView` do MAUI, sem dependências novas.
- **PDF gerado na API:** evita uma biblioteca de PDF no app, e o PDF sai da mesma consulta do CSV.
- **Comprovante guardado no banco** (`varbinary(max)`): não se perde em hospedagens com disco temporário.
- **Site servido pela própria API:** uma hospedagem só, um endereço só, sem custo extra.
- **Ajuda no site, e não dentro do app:** o mesmo texto vale para o app, o site e a apresentação, e
  corrigir uma frase não exige gerar outro `.apk`.

# 5. Estratégia de persistência e sincronização

**Banco central.** SQL Server com o schema versionado pelas migrations do EF Core, aplicadas sozinhas
quando a API sobe (`Database:MigrateOnStartup`):

| Migration | Data | O que criou |
|---|---|---|
| `InitialCreate` | 23/08/2026 | Usuários, categorias, formas de pagamento, movimentações, dívidas, veículos, rotas, viagens e fretes |
| `FinanceiroCore` | 11/10/2026 | Status, vencimento, data de pagamento e comprovante da movimentação; valor da parcela, 1º vencimento e quitação antecipada da dívida |
| `ModuloFrota` | 21/10/2026 | Capacidade de carga, km rodada gravada, litros de combustível, tabela de manutenções |
| `DadosIniciaisEIndiceViagens` | 25/11/2026 | Categorias e formas de pagamento padrão dentro da migration; índice de viagens por veículo |
| `LoginPorSenha` | 27/11/2026 | Login por senha: hash da senha, tentativas e bloqueio; conta deixa de exigir Google |

**Banco local (celular).** SQLite com o cache do que o usuário precisa consultar sem internet:
categorias, formas de pagamento, histórico de movimentações, veículos, rotas e viagens.

**Sincronização.**

1. Todo registro tem um **identificador `Guid` gerado no próprio aparelho**. Dois motoristas sem
   rede nunca geram o mesmo ID, e não há colisão ao sincronizar.
2. A viagem aberta ou encerrada sem conexão fica no SQLite marcada como pendente.
3. Ao abrir a tela de Viagens com conexão, o app reenvia os pendentes.
4. A API trata o reenvio como **idempotente**: o mesmo ID devolve a viagem já existente, e o mesmo
   hodômetro final devolve sucesso. Uma conexão que cai no meio do envio não duplica nada.

As operações que mexem no caixa (lançar, pagar, estornar, cadastrar dívida) **exigem conexão** de
propósito. O app avisa o usuário em vez de fingir que salvou, porque um saldo calculado em cima de
dados não sincronizados levaria a decisões erradas.

# 6. Qualidade e testes

**Testes manuais por perfil.** Os quatro perfis foram percorridos tela por tela no emulador Android
(Android 16), em tema claro e escuro, seguindo um roteiro de teste com dois celulares. Os defeitos
achados foram corrigidos antes da entrega, por exemplo: campos invisíveis no tema escuro, botão
Cancelar aparecendo para o Motorista e botões de pagar e estornar aparecendo para o Gestor de Frota.

**Auditoria de qualidade do Android.** O app foi auditado com os 69 critérios de qualidade principal do
Android ([developer.android.com](https://developer.android.com/docs/quality-guidelines/core-app-quality)):

| Atende | Corrigido na auditoria | Parcial | Não se aplica | Reprovado |
|---|---|---|---|---|
| 25 | 11 | 7 | 26 | 0 |

Os 11 corrigidos incluem contraste (o cinza do texto foi de 3,95:1 para 6,05:1), botões de 34 para
48 dp, botão Voltar, só HTTPS em todas as versões do Android, permissão de mídia removida e explicação
antes de pedir a câmera. O relatório completo, critério a critério, está em
`docs/auditoria-qualidade-android.md`.

**Testes automatizados.** 95 testes xUnit, todos passando, sobre as regras puras: cálculos financeiros,
de relatórios e de frota, validação de placa, regras de viagem, filtro de período e política de senha.

# 7. Infraestrutura e custos reais

A API, o site e o banco estão hospedados no **MonsterASP.NET**, plano gratuito, no endereço
`https://gestaofrota.runasp.net`. O plano não pede cartão e inclui banco SQL Server e certificado HTTPS
(Let's Encrypt). Limites do plano gratuito, segundo o site do MonsterASP.NET (consultado em
27/11/2026): 1 site, 5 GB de espaço, 256 MB de memória dedicada, 1 banco de dados com 1 GB, tráfego
limitado, só subdomínio gratuito (sem domínio próprio) e servidores na Europa. O FrotaFin cabe nesses
limites com folga para o uso acadêmico.

| Componente | Escolha | Custo |
|---|---|---|
| Repositório e versionamento | GitHub (repositório público) | R$ 0 |
| Login | Google Identity (OAuth 2.0), cliente Web único para site, app e API, e login próprio por e-mail e senha | R$ 0 |
| API e site | MonsterASP.NET, plano gratuito, `gestaofrota.runasp.net` com HTTPS | R$ 0 |
| Banco de dados | SQL Server do MonsterASP.NET (plano gratuito); migrations aplicadas na subida da API | R$ 0 |
| Distribuição do app | `.apk` instalado direto no celular, sem Play Store | R$ 0 (a Play Store cobraria taxa única de cadastro) |
| Identidade visual | Kit de marca no Figma; fonte Inter (licença livre OFL) | R$ 0 |
| Ferramentas | .NET SDK, Visual Studio/VS Code, Android SDK | R$ 0 |
| **Total mensal** | | **R$ 0** |

**Segredos fora do código.** A chave do JWT, a chave secreta do cliente Google e a connection string
ficam só nas variáveis de ambiente da hospedagem (`Jwt__Key`, `Authentication__Google__ClientSecret`,
`ConnectionStrings__DefaultConnection`). O repositório guarda apenas valores públicos, como o Client ID.

**Limites conhecidos:**

- O Google mostra o aviso de "app não verificado" no primeiro login, porque o app não passou pela
  verificação do Google (fora do escopo da entrega).
- A hospedagem gratuita "dorme" depois de um tempo sem uso; o primeiro acesso pode levar até 20
  segundos, e o app mostra "Verificando sessão…" enquanto isso.
- O certificado do SQL Server do MonsterASP não é de autoridade pública: a connection string precisa de
  `TrustServerCertificate=True`.

Fontes: [MonsterASP.NET](https://www.monsterasp.net) ·
[MonsterASP.NET – conexão segura ao MSSQL](https://help.monsterasp.net/books/databases/page/secure-connection-ssltls-to-mssql).

# 8. Cronograma e gestão do projeto

## 8.1 Planejado × executado

> O planejado vem do roadmap do documento do projeto. Ele traz uma data por sprint, sem dizer se é o
> início ou o fim. Por isso, "atrasado" e "adiantado" só aparecem quando valem nas duas leituras; nos
> outros casos, a tabela diz que o desvio depende da leitura. O executado vem das datas de commit e de
> merge no GitHub.

| Sprint (data no roadmap) | Planejado | Executado | Desvio |
|---|---|---|---|
| 1 (21/08) | Arquitetura, protótipo, repositório, banco e login Google (US15) | 16 a 23/08: estrutura da solução, EF Core e código inicial do login Google. 31/08: protótipo enviado (#1). 25/11: login Google funcionando de ponta a ponta | Login Google atrasado |
| 2 (04/09) | Entidades, categorias e formas de pagamento (US01, US02), perfis e restrição de rotas (US16 a US18) | 23/08: entidades, categorias, formas de pagamento e base do controle de acesso. 12/09: gestão de usuários (#4). 24/10: menu do Motorista (#14) | Menu do Motorista atrasado; US16 parcial |
| 3 (18/09) | Movimentações (US03) | 11/10: movimentações (#11) | Atrasado |
| 4 (02/10) | Saldo (US05) e dívidas (US04) | 11/10: saldo, projeção e dívidas (#11) | No prazo se a data for o início; atrasado se for o fim |
| 5 (16/10) | Frota, rotas e viagens (US06 a US08) | 24/10: módulo de frota, com viagens offline (#14) | No prazo se a data for o início; atrasado se for o fim |
| 6 (30/10) | Vínculo financeiro com viagens e estatísticas (US09, US10) | 24/10, junto com a Sprint 5 (#14) | Adiantado |
| 7 (13/11) | Dashboards, filtros e exportação em CSV/PDF (US11 a US14) | 20/10: relatórios e CSV (#13). 24/10: ranking (#14). 02/11: filtros e toque nos gráficos (#16). 09/11: PDF (#18) | Adiantado |
| 8 (27/11) | Só correções, testes de usabilidade, revisão visual e preparação para a banca | 24 a 27/11: configuração do login Google, hospedagem, correções, testes dos 4 perfis e auditoria Android, além de consultas no site, Central de Ajuda, login por senha e identidade visual (#24 a #39) | Escopo maior que o planejado |

## 8.2 Escopo: o que mudou (Scope Creep)

No roadmap, a Sprint 8 era só para correções, testes, revisão visual e preparação para a banca. Mesmo
assim, três itens fora do plano entraram em 26 e 27/11, por iniciativa do grupo:

- **Login por e-mail e senha:** entrou para termos uma conta pronta de cada perfil na gravação do vídeo e
  oferecer uma segunda forma de acesso. A US15 pedia para não forçar o uso de e-mail e senha. Por isso, o
  login Google continuou disponível, e a senha é opcional.
- **Central de Ajuda:** surgiu quando montamos o manual. Decidimos publicá-lo no site, com busca e filtro
  por perfil, para facilitar o uso.
- **Identidade visual:** foi aplicada no final para dar ao projeto uma marca própria e padronizar o app, o
  site e os documentos.

**Pedidos do cliente.** A US14 aceitava CSV ou PDF. O cliente, Pedro Henrique, pediu o PDF, assim como os
outros itens de entrega. O sistema exporta nos dois formatos.

**O que ficou de fora.** "Esqueci minha senha" ficou para depois, e o Administrador redefine as senhas. O
site cobre parte das funções, e a operação completa ficou no app.

**Aprovação de cadastro (US16).** Prevista para a Sprint 2, foi incorporada e revertida em 03/11 (#17 e
#19). Um erro tinha passado despercebido: a alteração não funcionou como deveria, mas nenhuma mensagem de
erro aparecia. Com isso, o status "Aguardando Aprovação" não foi entregue. Quem entra pela primeira vez com
o Google, sem conta já criada, recebe o perfil Motorista, o mais restrito. O Administrador pode mudar o
perfil ou desativar a conta, mas isso não substitui a aprovação.

## 8.3 O que aprendemos sobre estimativas

**Demorou mais.** As movimentações financeiras (US03) passaram do prazo. O login Google, previsto para a
Sprint 1, teve o código inicial em agosto, mas só funcionou de ponta a ponta em 25/11. Faltavam a
configuração no Google e a hospedagem com HTTPS, e foi preciso mudar o retorno do login para passar pela
API. A publicação também exigiu corrigir uma migration que derrubava a API (erro 500.30).

**Ficou pronto antes.** As estatísticas de frota (Sprint 6) entraram em 24/10. Os gráficos e relatórios
(Sprint 7) entraram entre 20/10 e 09/11.

**O que faríamos diferente.** Publicaríamos uma versão simples e testaríamos o login no celular já nas
primeiras sprints. Também incluiríamos configuração, integração e testes nas estimativas e reservaríamos a
última sprint para correções, porque ainda adicionamos funcionalidades em 26 e 27/11.

## 8.4 Organização da equipe

O grupo fazia **reuniões semanais depois das aulas** e conversava pelo **WhatsApp**. O código ficou no
**GitHub**, com branches, pull requests e proteção da branch principal. O documento e os slides foram
compartilhados pelo **Google Docs** e pelo **Google Apresentações**, e a identidade visual foi feita no
**Figma**. A tabela mostra as responsabilidades de cada integrante.

| Integrante | Principais responsabilidades |
|---|---|
| Elenara Caroline Xavier | Cuidou da documentação e do vídeo, junto com o Paulo Henrique. |
| Hygor Ferreira Barbosa | Responsável pelo front-end, com apoio do Luis Felipe. Fez também o protótipo, o site, os módulos de relatórios e de frota e viagens, os testes, o login por senha e a identidade visual, e participou da documentação e da publicação do sistema. |
| Kauan Teodoro Lucio | Responsável pelo banco de dados, com apoio do Richard: modelo e script SQL inicial das tabelas. |
| Luis Felipe Venancio Pimenta | Apoiou o Hygor no front-end. |
| Paulo Henrique Da Silva Grilo | Implementou a gestão de usuários e o controle por perfil (#4) e cuidou da documentação e do vídeo, junto com a Elenara. |
| Richard Gabriel de Oliveira | Apoiou o Kauan no banco de dados. |
| Thainá Tavares Mariano | Criou a estrutura inicial do projeto, com a API, o primeiro login Google, as categorias e as formas de pagamento, e desenvolveu o núcleo financeiro e ajustes de configuração da entrega. |

# 9. Dificuldades e lições aprendidas

## 9.1 Desafios técnicos

| Dificuldade | O que aprendemos |
|---|---|
| Login com Google (OAuth 2.0) no app: o cliente Web do Google não aceita voltar direto para o endereço interno do aplicativo. | O retorno passou a ser feito pela API, em HTTPS. Ela troca o código pelo `id_token`, usando a chave secreta, que nunca vai para o celular, e devolve o usuário ao app. A integração com um serviço externo precisa ser testada no ambiente publicado. |
| Parte do código foi escrita em máquinas sem o SDK .NET, então só compilava na máquina de outro integrante. | Separamos o roteiro de teste de cada PR (`docs/projeto/PR-*.md`) e a orientação passou a ser compilar antes do merge. Um pipeline de CI no GitHub teria evitado essa dependência. |
| Migrations escritas à mão a partir do snapshot. Na hospedagem, a API caiu (erro 500.30) porque dados iniciais declarados no modelo não tinham virado migration. | Depois de mexer no modelo, gerar a migration com a ferramenta do EF Core: se o snapshot está certo, ela sai vazia. A migration `DadosIniciaisEIndiceViagens` corrigiu o caso. |
| Script SQL inicial em PostgreSQL, com o projeto em SQL Server. | Uma fonte só para o schema: as migrations. O script foi removido para não confundir. |
| Conflitos recorrentes no mesmo arquivo de documentação quando vários PRs ficavam abertos ao mesmo tempo. | PRs menores e mesclados em ordem, e cada PR acrescenta a sua própria seção em vez de editar as dos outros. |
| A receita de frete podia ser contada duas vezes (entidade `Frete` × movimentação vinculada à viagem). | O cálculo de rentabilidade usa uma fonte só, as movimentações vinculadas. O campo `Frete.ValorFrete` ficou no modelo, mas nenhum cálculo o usa. |
| Um arquivo de configuração local chegou a ser versionado no início. | Foi removido em 14/09 e entrou no `.gitignore`. Desde então, segredo fica só em variável de ambiente, e o repositório público guarda apenas placeholders. |
| Defeitos que só apareciam em um perfil (Motorista vendo Cancelar, Gestor vendo Pagar) e no tema escuro do celular. | Testar o roteiro inteiro com cada perfil e nos dois temas. Botão de ação passa a olhar o perfil, e não só a situação do registro. |
| Um `.apk` gerado por cima de uma compilação anterior travava ao abrir. | Gerar o `.apk` de entrega sempre a partir de uma compilação limpa. |

## 9.2 Gestão do tempo e do grupo

**Prazos.** A integração e boa parte dos testes ficaram para a última semana. Em 24/11, montamos um plano
por etapas até a entrega, testamos os quatro perfis e corrigimos os problemas encontrados.

**Divisão de tarefas.** No início, as responsabilidades individuais não estavam formalizadas, e houve
sobreposição no front-end. Para não refazer o trabalho, seguimos com a base que já estava pronta. As
responsabilidades de cada integrante estão na seção 8.4.

**Comunicação.** Conversávamos nas reuniões semanais e pelo WhatsApp. Mesmo assim, PRs abertos ao mesmo
tempo causaram conflitos, principalmente no mesmo arquivo de documentação, e parte do código foi enviada
sem ser compilada por quem escreveu. Resolvemos os conflitos, incluímos roteiros de teste em alguns PRs e,
na reta final, passamos a compilar e testar o projeto antes da entrega.

## 9.3 O que levamos para o mercado de trabalho

Aprendemos que uma funcionalidade só está pronta depois de testada no ambiente em que será usada. Também
vimos a importância de definir um responsável e critérios de aceite para cada tarefa, fazer PRs pequenos,
registrar o motivo das decisões e proteger senhas e chaves. Testar com cada perfil revelou erros que não
apareciam para o Administrador. Para o mercado, levamos a importância de comunicar mudanças cedo,
controlar o escopo e reservar tempo para integração e testes.

# 10. Limitações e próximos passos

- **US16:** o estado "aguardando aprovação" foi revertido e não está na versão entregue; o controle de acesso é feito pelo
  perfil inicial Motorista, pela criação de contas pelo Administrador e pela desativação.
- **"Esqueci minha senha":** hoje a senha é redefinida pelo Administrador. O envio de e-mail de
  redefinição (por um serviço gratuito como o Brevo) fica como melhoria.
- **Credential Manager e biometria** do Android, e publicação na Play Store (formato `.aab`), ficam como
  melhorias futuras.
- **Banco local do app:** a biblioteca SQLite usada tem um alerta de segurança sem versão corrigida
  publicada até a entrega.
