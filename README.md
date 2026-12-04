# findrive_design_system

Design system do **FINDRIVE**, app de gestão financeira para motoristas de
aplicativo. Reúne os tokens, o tema e os componentes Flutter usados em
todas as telas do app.

Ele fica em um repositório separado do app para poder ser reaproveitado em
outros projetos e evoluir com versão própria. Por isso não contém regra de
negócio: valores em dinheiro e datas chegam aos componentes já formatados.

O mesmo conjunto de tokens e componentes está prototipado no Figma:
[FINDRIVE — UI/UX](https://www.figma.com/design/bsB96Qm9utthAQBjzQJXAl).

## Identidade visual

A interface combina o amarelo da 99 como cor de ação com a base
minimalista e de alto contraste da Uber. O tema escuro é o padrão, pensado
para leitura rápida por quem está dirigindo, de dia ou à noite.

| Papel | Cor |
|---|---|
| Ação principal | `#FFC700` (amarelo 99) |
| Fundo escuro | `#121212` |
| Superfícies | `#1E1E1E` |
| Bordas | `#2C2C2C` |
| Ganho | `#008736` |
| Gasto e erro | `#D32F2F` |
| Carteira de manutenção | `#0D47A1` |

## O que tem no pacote

| Camada | Conteúdo |
|---|---|
| **Tokens** (`lib/src/tokens/`) | Cores, tipografia, espaçamentos, raios de borda e durações de animação |
| **Tema** (`lib/src/theme/`) | Tema claro e escuro (`AppTheme`) e cores semânticas de ganho, gasto e alerta |
| **Componentes base** (`lib/src/components/`) | `AppScaffold`, `AppButton`, `AppTextField`, `PasswordField`, `MoneyText`, `SectionHeader`, `StateView`, `Gap`, `AppAvatar` |
| **Componentes do motorista** (`lib/src/components/`) | `GoalProgressCard`, `NetRateCard`, `BalanceCard`, `MaintenanceVaultCard`, `SmartShiftTile`, `SmartNotificationCard`, `VehicleProfileCard`, `OverlayWidgetCard`, `TransactionTile`, `CategoryBar` |

A pasta `example/` traz uma galeria com todos os tokens e componentes, e a
pasta `test/` tem testes de widget de cada componente e do tema.

## Decisões de design

- **Contraste alto:** amarelo sobre preto para leitura rápida no carro.
- **O número primeiro:** os cards destacam o valor principal (meta do dia,
  ganho por hora, saldo) acima do texto de apoio.
- **Cores com significado fixo:** verde é sempre ganho, vermelho é sempre
  gasto ou erro, azul é sempre a reserva de manutenção.
- **Estados prontos:** carregando, erro e lista vazia têm o mesmo visual em
  todas as telas (`StateView`).

## Uso no FINDRIVE

O app [FINDRIVE](https://github.com/jeovannafonseca25-hue/FINDRIVE) consome
este pacote direto do GitHub, fixado na versão `v1.0.0`:

```yaml
findrive_design_system:
  git:
    url: https://github.com/jeovannafonseca25-hue/findrive-design-system.git
    ref: v1.0.0
```

As telas do app usam apenas os componentes e tokens daqui, sem cores ou
tamanhos definidos à parte.

## Versionamento

O pacote segue [SemVer](https://semver.org/lang/pt-BR/). Cada versão estável
recebe uma tag `vX.Y.Z`; a versão atual é a `v1.0.0`. Como o app aponta
para a tag, mudanças novas no pacote não alteram o app até que ele seja
atualizado para a próxima versão.
