# 💰 Agenda Financeira

Aplicativo mobile de gestão financeira pessoal desenvolvido em **Flutter** com banco de dados local **SQLite**, permitindo controle de receitas, despesas, metas e notificações de vencimentos.

---

## 📱 Plataformas

| Plataforma | Suporte |
|---|---|
| Android | ✅ |
| iOS | 🔜 Futuro |

---

## 🗂️ Estrutura do Projeto

```
agenda-financeira/
│
├── android/                        # Configurações nativas Android
├── ios/                            # Configurações nativas iOS
├── assets/
│   ├── icons/                      # Ícones do app
│   └── images/                     # Imagens e ilustrações
│
├── lib/
│   ├── main.dart                   # Ponto de entrada do app
│   │
│   ├── core/
│   │   ├── constants/
│   │   │   ├── app_colors.dart     # Paleta de cores
│   │   │   ├── app_strings.dart    # Textos e labels
│   │   │   └── app_routes.dart     # Rotas nomeadas
│   │   │
│   │   ├── theme/
│   │   │   └── app_theme.dart      # Tema global do app
│   │   │
│   │   └── utils/
│   │       ├── currency_format.dart  # Formatação monetária
│   │       ├── date_format.dart      # Formatação de datas
│   │       └── validators.dart       # Validações de formulário
│   │
│   ├── data/
│   │   ├── database/
│   │   │   ├── app_database.dart   # Configuração SQLite (drift)
│   │   │   └── migrations/         # Migrações do banco
│   │   │
│   │   ├── models/
│   │   │   ├── transacao.dart      # Model de transação
│   │   │   ├── categoria.dart      # Model de categoria
│   │   │   ├── conta.dart          # Model de conta bancária
│   │   │   ├── meta.dart           # Model de meta financeira
│   │   │   └── notificacao.dart    # Model de notificação
│   │   │
│   │   ├── dao/
│   │   │   ├── transacao_dao.dart  # CRUD transações
│   │   │   ├── categoria_dao.dart  # CRUD categorias
│   │   │   ├── conta_dao.dart      # CRUD contas
│   │   │   └── meta_dao.dart       # CRUD metas
│   │   │
│   │   └── repositories/
│   │       ├── transacao_repository.dart
│   │       ├── categoria_repository.dart
│   │       ├── conta_repository.dart
│   │       └── meta_repository.dart
│   │
│   ├── domain/
│   │   ├── usecases/
│   │   │   ├── transacao/
│   │   │   │   ├── adicionar_transacao.dart
│   │   │   │   ├── editar_transacao.dart
│   │   │   │   ├── remover_transacao.dart
│   │   │   │   └── listar_transacoes.dart
│   │   │   ├── relatorio/
│   │   │   │   ├── gerar_relatorio_mensal.dart
│   │   │   │   └── gerar_relatorio_categoria.dart
│   │   │   └── meta/
│   │   │       ├── adicionar_meta.dart
│   │   │       └── verificar_progresso_meta.dart
│   │   │
│   │   └── entities/
│   │       ├── resumo_mensal.dart  # Totais do mês
│   │       └── balanco.dart        # Balanço geral
│   │
│   ├── presentation/
│   │   ├── providers/              # Riverpod providers
│   │   │   ├── transacao_provider.dart
│   │   │   ├── categoria_provider.dart
│   │   │   ├── conta_provider.dart
│   │   │   ├── meta_provider.dart
│   │   │   └── tema_provider.dart
│   │   │
│   │   ├── pages/
│   │   │   ├── splash/
│   │   │   │   └── splash_page.dart          # Tela inicial
│   │   │   ├── home/
│   │   │   │   ├── home_page.dart            # Dashboard principal
│   │   │   │   └── widgets/
│   │   │   │       ├── card_saldo.dart        # Card saldo atual
│   │   │   │       ├── card_resumo.dart       # Card receita/despesa
│   │   │   │       └── lista_transacoes.dart  # Lista recentes
│   │   │   ├── transacoes/
│   │   │   │   ├── transacoes_page.dart       # Listagem completa
│   │   │   │   ├── form_transacao_page.dart   # Adicionar/Editar
│   │   │   │   └── detalhe_transacao_page.dart
│   │   │   ├── categorias/
│   │   │   │   ├── categorias_page.dart
│   │   │   │   └── form_categoria_page.dart
│   │   │   ├── contas/
│   │   │   │   ├── contas_page.dart
│   │   │   │   └── form_conta_page.dart
│   │   │   ├── metas/
│   │   │   │   ├── metas_page.dart
│   │   │   │   └── form_meta_page.dart
│   │   │   ├── relatorios/
│   │   │   │   ├── relatorios_page.dart       # Gráficos e relatórios
│   │   │   │   └── widgets/
│   │   │   │       ├── grafico_pizza.dart      # Despesas por categoria
│   │   │   │       └── grafico_barras.dart     # Receita x Despesa mensal
│   │   │   └── configuracoes/
│   │   │       └── configuracoes_page.dart
│   │   │
│   │   └── widgets/
│   │       ├── app_bar_custom.dart    # AppBar padrão
│   │       ├── bottom_nav.dart        # Navegação inferior
│   │       ├── empty_state.dart       # Tela sem dados
│   │       └── loading_widget.dart    # Indicador de carregamento
│   │
│   └── services/
│       ├── notification_service.dart  # Alertas locais
│       ├── backup_service.dart        # Backup em arquivo
│       └── export_service.dart        # Exportar para CSV/PDF
│
├── test/
│   ├── unit/
│   │   ├── transacao_test.dart
│   │   └── relatorio_test.dart
│   └── widget/
│       └── home_page_test.dart
│
├── pubspec.yaml                    # Dependências do projeto
└── README.md
```

---

## ⚙️ Funcionalidades

### 💳 Transações
| Função | Arquivo | Descrição |
|---|---|---|
| Adicionar | `adicionar_transacao.dart` | Registra nova receita ou despesa |
| Editar | `editar_transacao.dart` | Atualiza transação existente |
| Remover | `remover_transacao.dart` | Remove transação com confirmação |
| Listar | `listar_transacoes.dart` | Lista com filtro por período e categoria |

### 📂 Categorias
| Função | Arquivo | Descrição |
|---|---|---|
| CRUD completo | `categoria_dao.dart` | Alimentação, Transporte, Saúde, etc. |
| Ícone e cor | `categoria.dart` | Personalização visual |

### 🏦 Contas
| Função | Arquivo | Descrição |
|---|---|---|
| CRUD completo | `conta_dao.dart` | Nubank, Itaú, Carteira, etc. |
| Saldo atual | `balanco.dart` | Cálculo em tempo real via SQLite |

### 🎯 Metas Financeiras
| Função | Arquivo | Descrição |
|---|---|---|
| Criar meta | `adicionar_meta.dart` | Define valor e prazo |
| Progresso | `verificar_progresso_meta.dart` | % atingido da meta |
| Notificar | `notification_service.dart` | Alerta de prazo próximo |

### 📊 Relatórios
| Função | Arquivo | Descrição |
|---|---|---|
| Mensal | `gerar_relatorio_mensal.dart` | Receitas x Despesas do mês |
| Por categoria | `gerar_relatorio_categoria.dart` | Gasto por categoria |
| Gráfico pizza | `grafico_pizza.dart` | Distribuição de despesas |
| Gráfico barras | `grafico_barras.dart` | Evolução mensal |

### 🔔 Notificações
| Função | Arquivo | Descrição |
|---|---|---|
| Vencimento | `notification_service.dart` | Alerta de contas a pagar |
| Meta próxima | `notification_service.dart` | Alerta de prazo de meta |
| Agendamento | `notification_service.dart` | Alertas futuros agendados |

### 💾 Backup e Exportação
| Função | Arquivo | Descrição |
|---|---|---|
| Backup local | `backup_service.dart` | Cópia do SQLite em pasta interna |
| Exportar CSV | `export_service.dart` | Exporta transações em planilha |
| Exportar PDF | `export_service.dart` | Relatório em PDF |

---

## 📦 Dependências (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter

  # ── Banco de Dados ───────────────────────────────────
  drift: ^2.13.0                        # ORM SQLite
  sqlite3_flutter_libs: ^0.5.15         # SQLite nativo
  path_provider: ^2.1.1                 # Caminho do banco

  # ── Gerenciamento de Estado ──────────────────────────
  flutter_riverpod: ^2.4.0              # Provider reativo

  # ── Notificações ────────────────────────────────────
  flutter_local_notifications: ^16.1.0  # Alertas locais
  timezone: ^0.9.2                      # Fuso horário

  # ── Gráficos ────────────────────────────────────────
  fl_chart: ^0.65.0                     # Gráficos pizza e barras

  # ── Formatação ──────────────────────────────────────
  intl: ^0.18.1                         # Moeda e data pt-BR

  # ── Exportação ──────────────────────────────────────
  pdf: ^3.10.7                          # Geração de PDF
  csv: ^5.1.1                           # Exportação CSV
  share_plus: ^7.2.1                    # Compartilhar arquivo

  # ── Permissões e Arquivos ───────────────────────────
  permission_handler: ^11.0.1           # Permissões Android
  open_file: ^3.3.2                     # Abrir arquivos gerados

  # ── UI ──────────────────────────────────────────────
  google_fonts: ^6.1.0                  # Tipografia
  flutter_svg: ^2.0.9                   # Ícones SVG
  gap: ^3.0.1                           # Espaçamentos

  # ── Utilitários ─────────────────────────────────────
  uuid: ^4.2.1                          # IDs únicos
  connectivity_plus: ^5.0.1             # Status de rede
  shared_preferences: ^2.2.1            # Preferências locais

dev_dependencies:
  flutter_test:
    sdk: flutter
  drift_dev: ^2.13.0
  build_runner: ^2.4.7
  flutter_lints: ^3.0.0
```

---

## 🗄️ Modelo do Banco de Dados (SQLite)

```sql
-- Categorias
CREATE TABLE categorias (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    nome        TEXT    NOT NULL,
    icone       TEXT    NOT NULL,
    cor         INTEGER NOT NULL,
    tipo        TEXT    NOT NULL CHECK (tipo IN ('receita','despesa')),
    created_at  TEXT    NOT NULL DEFAULT (datetime('now'))
);

-- Contas
CREATE TABLE contas (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    nome        TEXT    NOT NULL,
    tipo        TEXT    NOT NULL,
    saldo       REAL    NOT NULL DEFAULT 0,
    cor         INTEGER NOT NULL,
    created_at  TEXT    NOT NULL DEFAULT (datetime('now'))
);

-- Transações
CREATE TABLE transacoes (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    descricao    TEXT    NOT NULL,
    valor        REAL    NOT NULL,
    tipo         TEXT    NOT NULL CHECK (tipo IN ('receita','despesa')),
    data         TEXT    NOT NULL,
    categoria_id INTEGER NOT NULL REFERENCES categorias(id),
    conta_id     INTEGER NOT NULL REFERENCES contas(id),
    observacao   TEXT,
    created_at   TEXT    NOT NULL DEFAULT (datetime('now'))
);

-- Metas
CREATE TABLE metas (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    descricao     TEXT NOT NULL,
    valor_alvo    REAL NOT NULL,
    valor_atual   REAL NOT NULL DEFAULT 0,
    data_limite   TEXT NOT NULL,
    categoria_id  INTEGER REFERENCES categorias(id),
    created_at    TEXT NOT NULL DEFAULT (datetime('now'))
);
```

---

## 🚀 Como Executar

```bash
# 1. Clonar o repositório
git clone https://github.com/skyrim321/agenda-financeira.git
cd agenda-financeira

# 2. Instalar dependências
flutter pub get

# 3. Gerar código do banco (drift)
dart run build_runner build --delete-conflicting-outputs

# 4. Executar o app
flutter run

# 5. Build para produção
flutter build apk --release
```

---

## 🧪 Testes

```bash
# Todos os testes
flutter test

# Apenas testes unitários
flutter test test/unit/

# Apenas testes de widget
flutter test test/widget/

# Com cobertura
flutter test --coverage
```

---

## 🗺️ Roadmap

- [x] Estrutura inicial do projeto
- [ ] Configuração SQLite com Drift
- [ ] CRUD de Categorias
- [ ] CRUD de Contas
- [ ] CRUD de Transações
- [ ] Dashboard com saldo e resumo
- [ ] Relatórios com gráficos
- [ ] Metas financeiras
- [ ] Notificações locais de vencimento
- [ ] Exportação CSV e PDF
- [ ] Backup local
- [ ] Tema escuro
- [ ] Publicação Google Play

---

## 🤝 Contribuição

```
1. Fork o projeto
2. Crie sua branch: git checkout -b feature/minha-feature
3. Commit: git commit -m 'feat: adiciona minha feature'
4. Push: git push origin feature/minha-feature
5. Abra um Pull Request
```

---

## 📄 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

---

> Desenvolvido com ❤️ usando Flutter + SQLite
