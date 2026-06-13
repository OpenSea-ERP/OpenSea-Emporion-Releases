# OpenSea Emporion

PDV de balcão para Windows, offline-first, integrado ao OpenSea ERP.

## O que é

O OpenSea Emporion é o ponto de venda (PDV) do OpenSea ERP. Ele roda direto no computador da loja e continua funcionando mesmo sem internet: as vendas são registradas no balcão e sincronizadas com o ERP assim que a conexão volta. A impressão de cupons e comprovantes é feita pelo PrintServer, e o aplicativo se mantém atualizado sozinho.

## Download

A versão estável mais recente está sempre em **[Releases](https://github.com/OpenSea-ERP/OpenSea-Emporion-Releases/releases/latest)**.

| Sistema | Arquivo |
| --- | --- |
| Windows | `OpenSea-Emporion-Setup-0.6.3.exe` |

Para instalar: baixe o instalador, execute como administrador e siga o assistente. Depois da instalação, peça ao administrador da loja o código de pareamento no painel web do OpenSea (Vendas → PDV → Terminais).

### Atualização automática

O aplicativo verifica novas versões automaticamente e instala a atualização no próximo encerramento. Você também pode disparar a verificação manualmente pelo menu da bandeja do sistema, em **Verificar atualizações…**.

## Requisitos

- Windows 10 ou superior (64 bits).
- Conta ativa no OpenSea ERP e terminal de PDV liberado pelo administrador da loja.
- PrintServer instalado e configurado para impressão de cupons e comprovantes.
- Conexão com a internet para o pareamento inicial e a sincronização das vendas (o uso no balcão segue funcionando offline).

## Suporte

<!-- TODO: definir canal de suporte -->

---

Histórico de versões em [CHANGELOG.md](./CHANGELOG.md). Software proprietário — ver [LICENSE](./LICENSE).
