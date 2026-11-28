# findrive_design_system

Design system do **FINDRIVE**: tokens, tema e componentes Flutter. É um
pacote independente, sem regra de negócio: dinheiro e datas chegam já
formatados como `String`. Por isso dá para reaproveitar em qualquer app
Flutter.

Identidade visual: Amarelo 99 (`#FFC700`) como cor de ação, com a base
minimalista e de alto contraste da Uber (preto `#121212`, superfícies
`#1E1E1E`, bordas `#2C2C2C`).

Os mesmos tokens (cores, espaçamentos e bordas) e componentes estão no
Figma como variáveis e componentes: [FINDRIVE — UI/UX](https://www.figma.com/design/bsB96Qm9utthAQBjzQJXAl).

## Como usar em outro projeto

No `pubspec.yaml` do app:

```yaml
dependencies:
  findrive_design_system:
    git:
      url: https://github.com/jeovannafonseca25-hue/findrive-design-system.git
      ref: v1.0.0   # tag, branch ou commit
```

```dart
import 'package:findrive_design_system/findrive_design_system.dart';

MaterialApp(
  theme: AppTheme.light(),
  darkTheme: AppTheme.dark(),
  home: const AppScaffold(title: 'Meu app', body: SizedBox()),
);
```

Para desenvolver o pacote junto com um app, troque temporariamente por
`path: ../findrive-design-system`.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `lib/src/tokens/` | `AppColors`, `AppSpacing`, `AppRadius`, `AppTypography`, `AppDurations` |
| `lib/src/theme/` | `AppTheme.light()`, `AppTheme.dark()`, `AppSemanticColors` |
| `lib/src/components/` | Átomos (`AppButton`, `AppTextField`, `PasswordField`, `MoneyText`, `Gap`…) e cards do domínio do motorista (`GoalProgressCard`, `NetRateCard`, `MaintenanceVaultCard`, `SmartShiftTile`, `OverlayWidgetCard`…) |
| `example/` | Galeria com todos os tokens e componentes |
| `test/` | Testes de widget de cada componente e do tema |

## Comandos

```sh
flutter pub get
flutter analyze
flutter test                 # testes de widget
cd example && flutter run    # galeria de componentes
```

## Versionamento

Segue [SemVer](https://semver.org/lang/pt-BR/). Cada versão estável recebe
uma tag `vX.Y.Z`; os apps devem apontar `ref` para uma tag, nunca para
`main`, para não quebrar com mudanças novas.
