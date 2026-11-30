# Estado atual do projeto

Retrato técnico do FrotaFin (projeto GestaoFrota) na entrega, em 30/11/2026.

Das 19 user stories, **18 estão implementadas** e a **US16 está parcial**. A matriz completa, com
endpoint, tela, teste e pull request de cada uma, está no
[relatório executivo](../entrega/relatorio-executivo.md).

- **API e site:** <https://gestaofrota.runasp.net> (MonsterASP.NET, plano gratuito, HTTPS)
- **Central de Ajuda:** <https://gestaofrota.runasp.net/ajuda.html>
- **App:** `.apk` para Android 6.0 ou mais novo

---

## Arquitetura

| Projeto | Responsabilidade |
|---|---|
| `GestaoFrota.Domain` | Entidades, enums e regras puras. Sem dependência de infraestrutura |
| `GestaoFrota.Infrastructure` | EF Core, `AppDbContext`, configurações e migrations |
| `GestaoFrota.API` | ASP.NET Core: 13 controllers REST, autenticação, autorização, PDF e o site publicado junto |
| `GestaoFrota.App` | App .NET MAUI para Android: 19 telas, MVVM, cache SQLite e fila offline de viagens |
| `GestaoFrota.Web` | Site e Central de Ajuda, em HTML, CSS e JavaScript puro |
| `GestaoFrota.Tests` | 95 testes xUnit das regras puras |

O domínio não conhece o EF Core, a API não conhece o app, e o app e o site conversam com a API
apenas por HTTP.

---

## Decisões de arquitetura que vale registrar

Ficam documentadas aqui para não serem desfeitas sem intenção.

### Chave primária `Guid` gerada no cliente

`EntidadeBase` define `Id` como `Guid` com valor gerado na criação do objeto,
em vez de um inteiro autoincremental do banco.

Isso é o que viabiliza registrar viagens **offline**. Com identificador
sequencial do servidor, dois motoristas registrando viagens sem rede gerariam o
mesmo identificador e colidiriam na sincronização. Com `Guid`, cada registro
nasce único no próprio aparelho.

### Rastreabilidade em todas as entidades

`EntidadeBase` traz `DataCriacao` e `DataAtualizacao`, atendendo a exigência da
US03 de registrar automaticamente quando um lançamento foi incluído e alterado.

### Fila offline só para viagens

Abrir e encerrar viagem funcionam sem internet. O registro fica no SQLite do
celular e é reenviado ao abrir a tela de Viagens com conexão. A API trata o
reenvio como idempotente, então nada é duplicado. O que mexe no caixa exige
conexão de propósito.

### Autorização validada no servidor

O enum `PerfilUsuario` define os quatro perfis: `Administrador`,
`GestorDeFrota`, `Financeiro` e `OperadorMotorista`. Os controllers usam
`[Authorize]` com os agrupamentos de `Security/Perfis.cs`, como pede a US18: a
permissão é conferida no servidor, e não apenas escondida na interface. São
públicos só o login e a verificação de status.

### Integridade do histórico financeiro no próprio banco

As ligações de `Movimentacao` com `Categoria`, `FormaPagamento` e `Usuario` usam
`OnDelete(DeleteBehavior.Restrict)`, e cadastros e usuários são desativados, não
apagados. Check constraints garantem valor positivo, data de pagamento em
lançamento pago e hodômetro final maior que o inicial.

### Duas formas de entrar, um só JWT

- **E-mail e senha** (`POST /api/auth/login`): conta criada pelo Administrador,
  senha guardada como hash (PBKDF2), bloqueio de 15 minutos após 5 erros e
  limite de 10 tentativas por minuto por IP.
- **Google:** no app, o Google devolve um código para a API
  (`GET /api/auth/google/retorno`), que o troca pelo `id_token` e o repassa ao
  app. O site recebe o `id_token` direto. Os dois o enviam para
  `POST /api/auth/google`.

As duas devolvem o mesmo JWT. No app, ele fica no `SecureStorage`, e a sessão
continua ativa quando o app é fechado e aberto de novo.

---

## Banco de dados

São dez tabelas: `Categorias`, `Dividas`, `FormasPagamento`, `Fretes`,
`Manutencoes`, `Movimentacoes`, `Rotas`, `Usuarios`, `Veiculos` e `Viagens`.

| Migration | O que criou |
|---|---|
| `InitialCreate` | Tabelas iniciais |
| `FinanceiroCore` | Status, datas e comprovante da movimentação; parcela, 1º vencimento e quitação da dívida |
| `ModuloFrota` | Capacidade de carga, quilometragem rodada, litros e tabela de manutenções |
| `DadosIniciaisEIndiceViagens` | Categorias e formas de pagamento padrão; índice de viagens por veículo |
| `LoginPorSenha` | Hash da senha, tentativas e bloqueio; `GoogleId` passa a ser opcional |

Na hospedagem, as migrations são aplicadas quando a API sobe
(`Database:MigrateOnStartup`).

---

## Situação por user story

| US | Descrição | Situação |
|---|---|---|
| US01 | Categorias de movimentação | Implementada. No app e no site: criar, editar e desativar. Seis categorias já vêm cadastradas |
| US02 | Formas de pagamento | Implementada. No app: criar e listar; editar e desativar ficam no site. Quatro formas já vêm cadastradas |
| US03 | Registro de movimentações | Implementada, com status, vencimento, pagamento, comprovante e estorno |
| US04 | Dívidas e parcelamentos | Implementada: as parcelas são geradas numa única transação. O valor de quitação antecipada é só registrado |
| US05 | Saldo e previsão | Implementada: saldo só com pagos e recebidos; projeção mês a mês |
| US06 | Cadastro de frota | Implementada, com placa antiga ou Mercosul validada e única |
| US06-b | Registro de manutenção | Implementada: gera a despesa e muda a situação do veículo na mesma transação |
| US07 | Rotas | Implementada |
| US08 | Viagens e hodômetro | Implementada. Abrir e encerrar funcionam offline |
| US09 | Vínculo financeiro com viagem | Implementada, com litros para combustível |
| US10 | Estatísticas de rota e veículo | Implementada: rentabilidade, custo/km e km/l |
| US11 | Painel de indicadores | Implementada |
| US12 | Gráficos de fluxo de caixa | Implementada, com toque nos gráficos e filtro de período |
| US13 | Ranking de eficiência | Implementada |
| US14 | Exportação de relatório | Implementada em PDF e CSV |
| US15 | Login | Implementada: conta Google ou e-mail e senha |
| US16 | Perfis e aprovação de cadastro | **Parcial:** perfis, criação, troca de senha e desativação de contas prontos. O estado "aguardando aprovação" foi revertido em 03/11 |
| US17 | Navegação contextual | Implementada. O Motorista abre direto em Viagens |
| US18 | Segurança de rotas | Implementada. O Motorista só recebe as próprias viagens |

---

## Qualidade

- **Testes automatizados:** 95 testes xUnit, todos passando em 27/11/2026.
- **Testes manuais:** os quatro perfis foram percorridos tela por tela no emulador Android, em tema
  claro e escuro.
- **Auditoria Android:** 69 critérios avaliados, nenhum reprovado
  ([relatório](../auditoria-qualidade-android.md)).

---

## Configuração

Os valores públicos, como o Client ID do Google e o endereço da API, já estão no
código. Os segredos (`Jwt__Key`, `Authentication__Google__ClientSecret` e
`ConnectionStrings__DefaultConnection`) ficam só nas variáveis de ambiente da
hospedagem. Para rodar localmente, veja o [README da raiz](../../README.md).

---

## Limitações e próximos passos

- Estado "aguardando aprovação" da US16.
- "Esqueci minha senha" por e-mail. Hoje, o Administrador define uma senha nova.
- Quitação antecipada de uma dívida em um único pagamento.
- Reenvio automático de categorias e formas de pagamento criadas offline.

O que mudou em relação ao modelo inicial está em
[pendencias-do-modelo.md](pendencias-do-modelo.md).

---

## Histórico

| Data | Marco |
|---|---|
| 23/08/2026 | Estrutura da solução, banco inicial, login Google, perfis, categorias e formas de pagamento |
| 11/10/2026 | Núcleo financeiro |
| 20/10/2026 | Relatórios: indicadores, gráficos e CSV |
| 24/10/2026 | Módulo de frota, viagens offline, estatísticas e ranking |
| 02/11/2026 | Filtros de período e toque nos gráficos |
| 09/11/2026 | Exportação em PDF e `.apk` de Release |
| 25/11/2026 | Hospedagem em HTTPS e login Google real |
| 26 e 27/11/2026 | Testes dos quatro perfis, auditoria Android, Central de Ajuda, login por senha e identidade FrotaFin |

Os detalhes de cada etapa estão nos arquivos `PR-*.md` desta pasta e nos pull requests do GitHub.
