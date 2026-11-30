# Pendências do modelo de dados

Em agosto de 2026, antes de o sistema ter dados, o time comparou as user stories
com o modelo e listou dez diferenças. Este documento mostra como cada uma ficou
na entrega, em 30/11/2026.

| # | Item | User story | Situação na entrega |
|---|---|---|---|
| 1 | Status e datas em `Movimentacao` | US03, US05, US11 | **Resolvido** |
| 2 | Quantidade de litros | US09, US10 | **Resolvido** |
| 3 | Cálculo e campos de `Divida` | US04 | **Resolvido** (a categoria fica nas parcelas) |
| 4 | Registro de manutenção | US06-b | **Resolvido** |
| 5 | Capacidade de carga | US06 | **Resolvido** |
| 6 | Quilometragem rodada gravada | US08, US10 | **Resolvido** |
| 7 | Situação do usuário com três estados | US16 | **Pendente** |
| 8 | `Frete` × `Movimentacao` | US09, US10 | **Resolvido** no cálculo |
| 9 | Categorias e formas de pagamento padrão | US01, US02 | **Resolvido** |
| 10 | Nome do campo Título em `Categoria` | US01 | **Mantido** como `Nome` |

---

## Resolvidos

**1. Status e datas da movimentação.** `Movimentacao` tem `Status` (Pendente ou
Pago), `DataVencimento` e `DataPagamento`. Um lançamento pago exige data de
pagamento, e o banco também garante isso (`CK_Movimentacao_PagoExigeDataPagamento`).
A data de vencimento é sempre gravada, porque a projeção e os relatórios agrupam
por ela. `Estornada` continua separada do status. *Migration `FinanceiroCore`.*

**2. Litros.** `QuantidadeLitros` é opcional, usado em lançamentos de
combustível, e alimenta o cálculo de km/l. *Migration `ModuloFrota`.*

**3. Dívidas.** O valor da parcela e a quantidade são informados, e o total é
calculado e gravado pela API. `Divida` ganhou `DataPrimeiroVencimento` e
`ValorQuitacaoAntecipada`. A categoria escolhida fica em cada parcela, e não na
dívida. As parcelas são geradas numa transação com rollback. O valor de quitação
é só registrado: ainda não há uma operação que quite a dívida em um único
pagamento. *Migration `FinanceiroCore`.*

**4. Manutenção.** A entidade `Manutencao` guarda o histórico e aponta para a
despesa gerada (`MovimentacaoId`). A manutenção, a despesa e a situação do
veículo são gravadas na mesma transação. *Migration `ModuloFrota`.*

**5. Capacidade de carga.** `Veiculo.CapacidadeCargaToneladas`.
*Migration `ModuloFrota`.*

**6. Quilometragem rodada.** `Viagem.QuilometragemRodadaKm` é gravada no
encerramento. O banco exige hodômetro final maior que o inicial
(`CK_Viagem_HodometroFinalMaiorQueInicial`). *Migration `ModuloFrota`.*

**8. Fonte da receita de frete.** A rentabilidade usa uma fonte só: as
movimentações vinculadas à viagem. Assim, a receita não é contada duas vezes.
`Frete.ValorFrete` continua no modelo, mas nenhum cálculo o usa.

**9. Dados iniciais.** Seis categorias (Frete, Combustível, Pedágio, Manutenção,
Salários e Financiamento) e quatro formas de pagamento (Pix, Boleto,
Transferência TED e Cartão Corporativo) são criadas pela migration
`DadosIniciaisEIndiceViagens`.

---

## Em aberto

**7. Situação do usuário.** A US16 pede três estados: aguardando aprovação,
ativo e inativo. O modelo continua com `Usuario.Ativo`, que representa dois. A
aprovação de cadastro chegou a ser incorporada e foi revertida em 03/11.

Na entrega, o acesso é controlado de três formas:

- a conta nova criada pelo Google entra como **Motorista**, o perfil mais restrito;
- o Administrador pode criar a conta já com o perfil certo;
- o Administrador pode desativar qualquer conta que não deva ter acesso.

**10. Nome do campo.** A US01 chama o campo de "Título", e no modelo ele se
chama `Nome`. É só uma diferença de nome, sem efeito no funcionamento.
