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
Kauan Teodoro Lucio · RA 20017001319\
Luis Felipe Venancio Pimenta · RA 2025103742\
Paulo Henrique Da Silva Grilo · RA 2025104058\
Richard [PREENCHER nome completo] · RA [PREENCHER]\
Thainá Mariano [CONFERIR nome completo] · RA [PREENCHER]\
**Repositório:** <https://github.com/MarianoThaina/GestaoFrota>\
**Sistema no ar:** <https://gestaofrota.runasp.net> · Central de Ajuda: <https://gestaofrota.runasp.net/ajuda.html>\
**Vídeo de demonstração:** [PREENCHER link]\
**Data:** [PREENCHER] de novembro de 2026

</div>

# 1. Resumo executivo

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

# 2. Detalhamento dos módulos

## 2.1 Acesso e perfis (US15 a US18)

| Funcionalidade | Como funciona |
|---|---|
| Login com Google | O app abre o login do Google; o Google devolve um código para a API, que o troca por um `id_token` e o repassa ao app. A API confere esse token, cria ou atualiza o usuário e devolve um JWT próprio. O app nunca vê a senha do Google, e a sessão fica salva no `SecureStorage` do aparelho. |
| Login com e-mail e senha | O Administrador cria a conta já com o perfil e uma senha inicial. A senha é guardada só como hash (PBKDF2, `PasswordHasher` do ASP.NET Core). A resposta é a mesma para e-mail inexistente e senha errada; 5 erros seguidos bloqueiam o login por 15 minutos, e cada endereço IP tem limite de 10 tentativas por minuto. As duas formas de entrar recebem o mesmo JWT. |
| Perfis | Quatro perfis: Administrador, Gestor de Frota, Financeiro e Operador/Motorista. Uma conta nova pelo Google entra como Motorista, e só o Administrador promove. Se o Administrador já criou uma conta com aquele e-mail, o Google entra nela, com o perfil que ela tem. |
| Usuários | O Administrador cria contas, troca o perfil, define senhas e desativa. Conta desativada sai da lista (com "Mostrar inativos" para reativar) e não é apagada, porque viagens e lançamentos ficam ligados a ela. |
| Menu por perfil | Menu lateral montado conforme o perfil. O Motorista vê Viagens e Frota (consulta) e abre direto em Viagens. Botões que o perfil não pode usar nem aparecem. |
| Segurança no servidor | Todo endpoint tem `[Authorize(Roles = …)]`. O Motorista só recebe as próprias viagens, por um filtro na consulta da API. |

## 2.2 Financeiro (US01 a US05)

| Funcionalidade | Como funciona |
|---|---|
| Categorias e formas de pagamento | Cadastro com exclusão lógica: desativar não apaga o histórico que aponta para elas. Seis categorias e quatro formas vêm pré-cadastradas pela própria migration. |
| Movimentações | Entrada ou saída com valor, descrição, categoria, forma de pagamento e vencimento. Pode ficar Pendente ou Pago/Recebido, e Pago exige data de pagamento (validado no app, na API e no banco). Aceita comprovante pela câmera ou pela galeria, e o estorno mantém o registro. |
| Dívidas e financiamentos | Informados o valor da parcela, a quantidade e o 1º vencimento, a API gera as N parcelas pendentes numa única transação. Se uma falhar, nenhuma é gravada. |
| Saldo e projeção | O saldo atual soma só o que já foi pago ou recebido. A projeção soma, mês a mês, o saldo mais os pendentes pelo vencimento. Estornadas nunca entram. |

## 2.3 Frota (US06 a US10)

| Funcionalidade | Como funciona |
|---|---|
| Veículos | Placa antiga ou Mercosul, validada e guardada sem hífen, para a regra de placa única não ser burlada. Também guarda a capacidade de carga e a situação (Disponível, Em viagem, Em manutenção). |
| Manutenção | Ao registrar uma manutenção, a despesa é lançada no financeiro e o veículo passa a "Em manutenção", tudo na mesma transação. Ao concluir, o veículo volta a "Disponível". |
| Rotas | Nome, origem, destino e distância estimada, com desativação lógica. |
| Viagens | Abertura com hodômetro inicial (sugerido a partir do último registrado). O encerramento exige que o hodômetro final seja maior que o inicial, e a quilometragem rodada fica gravada. Administrador e Gestor podem cancelar uma viagem aberta por engano. **Abrir e encerrar funcionam offline:** o registro espera no celular e é reenviado quando a conexão volta. |
| Vínculo com o financeiro | Uma movimentação pode apontar para a viagem e, se for combustível, para a quantidade de litros. É isso que alimenta as estatísticas. |

## 2.4 Relatórios (US10 a US14)

| Funcionalidade | Como funciona |
|---|---|
| Indicadores | Resultado do período, entradas, saídas, a receber e a pagar no mês, pendentes em atraso, maior despesa e variação de saídas. O Início mostra ainda os veículos em viagem. |
| Gráficos | Colunas de entradas × saídas por mês e rosca de despesas por categoria, desenhados com o `GraphicsView` do próprio MAUI. Tocar num ponto mostra o valor exato. |
| Filtro de período | Atalhos de 3, 6, 12 e 24 meses ou tudo (inclusive parcelas futuras), além de mês/ano, ano inteiro e intervalo livre. |
| Frota no período | Rentabilidade, custo/km e km/l por rota e por veículo. O ranking mostra as rotas mais lucrativas e os veículos com menor custo/km. |
| Exportação | O período filtrado sai em **PDF** (cabeçalho com a marca, resumo e tabela, gerado na API com QuestPDF) ou em **CSV** para planilha. Os dois saem da mesma consulta, então os números batem. |

## 2.5 Site, Central de Ajuda e identidade visual

- **Site** (`GestaoFrota.Web`, HTML e JavaScript puro, servido pela própria API): entrada com e-mail e
  senha ou Google, relatórios, movimentações e viagens para consulta, categorias, formas de pagamento
  e usuários. Permite aos avaliadores usar o sistema sem instalar o app.
- **Central de Ajuda** pública (`/ajuda.html`): o manual do usuário com busca, filtro "Sou:" por perfil,
  telas reais e problemas comuns. O app abre a ajuda já filtrada para o perfil de quem está logado.
- **Identidade visual FrotaFin**, a partir de um kit de marca feito pelo grupo no Figma: logo, ícone do
  app, tela de abertura, cores (azul-marinho `#0B2545`, verde-água `#13A89E`, menta `#E6F4F1`) e a
  fonte Inter, aplicados no app, no site, na ajuda, no manual e no PDF.

# 3. Matriz de rastreabilidade

Cada user story ligada ao endpoint da API, à tela do app, ao teste automatizado e ao pull request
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

# 4. Arquitetura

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

**Decisões que mais pesaram**

- **Regras de cálculo no domínio, sem banco:** podem ser testadas isoladamente e reaproveitadas pela
  API.
- **Gráficos sem biblioteca externa:** desenhados com o `GraphicsView` do MAUI, sem dependências novas.
- **PDF gerado na API:** evita uma biblioteca de PDF no app, e o PDF sai da mesma consulta do CSV.
- **Comprovante guardado no banco** (`varbinary(max)`): não se perde em hospedagens com disco temporário.
- **Site servido pela própria API:** uma hospedagem só, um endereço só, sem custo extra.
- **Ajuda no site, e não dentro do app:** o mesmo texto vale para o app, o site e a apresentação, e
  corrigir uma frase não exige gerar outro `.apk`.

# 5. Persistência e sincronização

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

# 7. Infraestrutura e custos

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

# 8. Cronograma: planejado × executado

> O planejado vem do roadmap de sprints quinzenais do documento do projeto, como citado no
> levantamento de 20/10/2026; o das Sprints 3 e 4 foi deduzido das demais, porque o roadmap original
> dessas duas não ficou registrado no repositório. O executado vem das datas de merge no GitHub.

| Sprint | Planejado | Executado | Desvio |
|---|---|---|---|
| 1–2 | Arquitetura em camadas, entidades, banco, login Google, perfis | 16/08 a 23/08: estrutura da solução, EF Core, login Google, RBAC, CRUD de categorias e formas | No prazo |
| 3–4 (até 15/10) | Núcleo financeiro: movimentações, dívidas, saldo e projeção (US01 a US05) | 31/08 a 30/09: protótipo navegável, gestão de usuários, site web, modelo do banco. **11/10:** núcleo financeiro completo (#11) | No prazo: entrou antes do início da Sprint 5 |
| 5 (a partir de 16/10) | Frota e viagens | 21/10 a 24/10: módulo de frota inteiro, com offline (#14) | Adiantado: entregou também a Sprint 6 |
| 6 (até 30/10) | Vínculo com viagem, estatísticas (US09, US10) | 24/10, junto com a Sprint 5 (#14) | Adiantado |
| 7 (até 13/11) | Filtros de data, gráficos interativos, ranking, card de veículos | Relatórios em 20/10 (#13), filtros e toque em 02/11 (#16), ranking em 24/10 (#14) | Adiantado |
| 8 (até 27/11) | Fila offline, aprovação de usuários, menu do Motorista, configuração do Google | Menu do Motorista e fila de viagens em 24/10 (#14); PDF e `.apk` em 09/11 (#18, #20); login Google real e hospedagem em 25/11 (#24 a #26); testes dos 4 perfis, auditoria Android, Central de Ajuda, login por senha e identidade visual de 26 a 27/11 (#27 a #39). Aprovação de cadastro revertida | No prazo, com a US16 parcial |

# 9. Dificuldades e lições aprendidas

| Dificuldade | O que aprendemos |
|---|---|
| Parte do código foi escrita em máquinas sem o SDK .NET, então só compilava na máquina de outro integrante. | Separamos o roteiro de teste de cada PR (`docs/projeto/PR-*.md`) e combinamos que quem mescla compila antes. Um pipeline de CI no GitHub teria evitado essa dependência. |
| Migrations escritas à mão a partir do snapshot. Na hospedagem, a API caiu (erro 500.30) porque dados iniciais declarados no modelo não tinham virado migration. | Depois de mexer no modelo, gerar a migration com a ferramenta do EF Core: se o snapshot está certo, ela sai vazia. A migration `DadosIniciaisEIndiceViagens` corrigiu o caso. |
| Script SQL inicial em PostgreSQL, com o projeto em SQL Server. | Uma fonte só para o schema: as migrations. O script foi removido para não confundir. |
| Conflitos recorrentes no mesmo arquivo de documentação quando vários PRs ficavam abertos ao mesmo tempo. | PRs menores e mesclados em ordem, e cada PR acrescenta a sua própria seção em vez de editar as dos outros. |
| A receita de frete podia ser contada duas vezes (entidade `Frete` × movimentação vinculada à viagem). | O cálculo de rentabilidade usa uma fonte só, as movimentações vinculadas. O campo `Frete.ValorFrete` ficou no modelo, mas nenhum cálculo o usa. |
| Um arquivo de configuração local chegou a ser versionado no início. | Foi removido em 14/09 e entrou no `.gitignore`. Desde então, segredo fica só em variável de ambiente, e o repositório público guarda apenas placeholders. |
| Defeitos que só apareciam em um perfil (Motorista vendo Cancelar, Gestor vendo Pagar) e no tema escuro do celular. | Testar o roteiro inteiro com cada perfil e nos dois temas. Botão de ação passa a olhar o perfil, e não só a situação do registro. |
| Um `.apk` gerado por cima de uma compilação anterior travava ao abrir. | Gerar o `.apk` de entrega sempre a partir de uma compilação limpa. |
# 10. Limitações e próximos passos

- **US16:** o estado "aguardando aprovação" não foi implementado; o controle de acesso é feito pelo
  perfil inicial Motorista, pela criação de contas pelo Administrador e pela desativação.
- **"Esqueci minha senha":** hoje a senha é redefinida pelo Administrador. O envio de e-mail de
  redefinição (por um serviço gratuito como o Brevo) fica como melhoria.
- **Credential Manager e biometria** do Android, e publicação na Play Store (formato `.aab`), ficam como
  melhorias futuras.
- **Banco local do app:** a biblioteca SQLite usada tem um alerta de segurança sem versão corrigida
  publicada até a entrega.

# Anexo: telas do aplicativo

<div class="galeria">

![Entrada com e-mail e senha ou Google](img/login.webp){width=30%}
![Menu do Administrador](img/menu-administrador.webp){width=30%}
![Início](img/inicio.webp){width=30%}
![Movimentações](img/movimentacoes-lista.webp){width=30%}
![Comprovante anexado](img/comprovante-anexado.webp){width=30%}
![Dívida em aberto](img/dividas.webp){width=30%}
![Frota](img/frota.webp){width=30%}
![Abrir viagem](img/abrir-viagem.webp){width=30%}
![Relatórios](img/relatorios.webp){width=30%}
![Gráficos](img/relatorios-graficos.webp){width=30%}
![Ranking e exportação](img/relatorios-ranking.webp){width=30%}
![Usuários](img/usuarios.webp){width=30%}

</div>
