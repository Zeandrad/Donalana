# 📁 Estrutura do Projeto

## Organização de Arquivos

```
SOLUTION/
│
├── 📄 Documentação
│   ├── README.md              → Documentação principal
│   ├── QUICK_START.md         → Guia rápido (5 minutos)
│   ├── SETUP.md               → Configuração detalhada
│   ├── FIREBASE_SETUP.md      → Setup do Firebase (passo a passo)
│   ├── INSTRUCOES.md          → Manual de uso do sistema
│   └── ESTRUTURA.md           → Este arquivo
│
├── ⚙️ Configuração
│   ├── package.json           → Dependências do projeto
│   ├── vite.config.js         → Config do Vite
│   ├── tailwind.config.js     → Config do Tailwind
│   ├── postcss.config.js      → Config do PostCSS
│   ├── .eslintrc.cjs          → Regras do ESLint
│   ├── .env.example           → Exemplo de variáveis de ambiente
│   ├── .gitignore             → Arquivos ignorados pelo Git
│   └── index.html             → HTML principal
│
├── 📂 src/
│   ├── App.jsx                → Componente principal
│   ├── main.jsx               → Ponto de entrada
│   ├── index.css              → Estilos globais (Tailwind)
│   ├── App-debug.jsx          → Versão com logs de debug
│   └── firebase-config-example.js → Exemplo de config Firebase
│
└── 📂 .vscode/
    └── settings.json          → Configurações do VS Code

```

---

## 📦 Dependências Principais

### Produção (`dependencies`)
- **react** (^18.2.0) - Biblioteca UI
- **react-dom** (^18.2.0) - DOM do React
- **firebase** (^10.7.1) - Backend (Firestore + Auth)
- **lucide-react** (^0.344.0) - Ícones

### Desenvolvimento (`devDependencies`)
- **@vitejs/plugin-react** - Plugin React para Vite
- **vite** - Build tool
- **tailwindcss** - Framework CSS
- **autoprefixer** - Prefixos CSS
- **postcss** - Processador CSS
- **@types/react** - Types para React
- **@types/react-dom** - Types para React DOM
- **eslint** - Linter (via @eslint/js)

---

## 🎯 Arquivos Principais

### `src/App.jsx`
**Arquivo mais importante** - Contém:
- Lógica principal da aplicação
- Componentes de visualização (Financeiro, RH, Logística)
- Modal genérico para adicionar registros
- Conexão com Firebase
- Gerenciamento de estado

### `package.json`
Define:
- Nome do projeto
- Versão
- Scripts (dev, build, preview)
- Dependências

### `index.html`
Arquivo HTML raiz que carrega a aplicação React.

### `src/main.jsx`
Ponto de entrada - inicializa React no DOM.

---

## 🗂️ Coleções do Firebase

O sistema usa 3 coleções no Firestore:

### 1. `financial_records`
Registros financeiros (receitas e despesas)

**Campos**:
- `type`: "RECEITA" | "DESPESA"
- `value`: número
- `description`: string
- `category`: string
- `importance`: "Alta" | "Média" | "Baixa"
- `urgency`: "Urgente" | "Não Urgente"
- `flow`: "FIXA" | "RELATIVA"
- `details`: { interestRate, taxAmount, cardBrand }
- `createdAt`: timestamp
- `userId`: string

### 2. `personnel_records`
Registros de pessoal (RH)

**Campos**:
- `employeeName`: string
- `function`: string
- `situation`: "Assinado" | "Não Assinado"
- `cpf`: string
- `phone`: string
- `benefits`: string
- `day30Value`: número
- `createdAt`: timestamp
- `userId`: string

### 3. `logistics_records`
Registros de logística

**Campos**:
- `local`: string
- `serviceType`: string
- `responsible`: string
- `day`: string
- `time`: string
- `forecast`: string
- `transport`: "Carro" | "Moto" | "Van" | "Pé"
- `forecastCost`: número
- `createdAt`: timestamp
- `userId`: string

**Estrutura no Firestore**:
```
artifacts/
  └── finance-manager-app/
      └── users/
          └── [user-id]/
              ├── financial_records/
              │   └── [doc-id]
              ├── personnel_records/
              │   └── [doc-id]
              └── logistics_records/
                  └── [doc-id]
```

---

## 🚀 Scripts Disponíveis

```bash
# Desenvolvimento (hot reload)
npm run dev

# Build de produção
npm run build

# Visualizar build de produção
npm run preview
```

---

## 🎨 Sistema de Cores

### Tags
- **Alta**: Vermelho (bg-red-500)
- **Média**: Amarelo (bg-yellow-500)
- **Baixa**: Verde (bg-green-500)
- **Urgente**: Roxo (bg-purple-600)
- **Não Urgente**: Índigo (bg-indigo-600)
- **FIXA**: Azul (bg-blue-600)
- **RELATIVA**: Turquesa (bg-teal-600)

### Temas
- **Modo Claro**: Fundo branco (#fff)
- **Modo Escuro**: Fundo cinza (#111827)
- Sistema detecta preferência do usuário

---

## 📊 Componentes Principais

### Views (Visualizações)
1. **FinancialRecordsView**: Tabela de registros financeiros
2. **PersonnelRecordsView**: Tabela de RH
3. **LogisticsRecordsView**: Tabela de logística
4. **ReportsView**: Relatórios e gráficos

### Modais
- **AddRecordModal**: Modal genérico para adicionar registros nas 3 coleções

### Componentes do App
- Header: Exibe ID do usuário
- Dashboard: Cards com totais financeiros
- Navigation: Abas de navegação
- Modal: Formulários dinâmicos

---

## 🔧 Configuração Necessária

Antes de executar, você precisa:

1. ✅ Instalar dependências: `npm install`
2. ✅ Configurar Firebase: Veja `FIREBASE_SETUP.md`
3. ✅ Criar arquivo `.env` ou editar `src/App.jsx`
4. ✅ Ativar Firestore no Firebase Console
5. ✅ Configurar regras de segurança
6. ✅ Ativar autenticação anônima

---

## 📝 Guias Disponíveis

| Arquivo | Quando Usar |
|---------|-------------|
| `QUICK_START.md` | Para começar rapidamente (5 min) |
| `SETUP.md` | Para configuração passo a passo |
| `FIREBASE_SETUP.md` | Para configurar Firebase detalhadamente |
| `INSTRUCOES.md` | Para aprender a usar o sistema |
| `README.md` | Documentação geral |

---

## ✅ Checklist de Inicialização

- [ ] Leia `QUICK_START.md`
- [ ] Configure Firebase (veja `FIREBASE_SETUP.md`)
- [ ] Instale dependências (`npm install`)
- [ ] Execute o projeto (`npm run dev`)
- [ ] Teste adicionando um registro
- [ ] Verifique no Firebase Console se os dados foram salvos
- [ ] Explore todas as funcionalidades

---

## 🎯 Próximos Passos

1. **Configurar**: Siga `QUICK_START.md`
2. **Usar**: Consulte `INSTRUCOES.md`
3. **Personalizar**: Edite `src/App.jsx` conforme necessário
4. **Deploy**: Use `npm run build` e hospede os arquivos

---

**Boa sorte com seu sistema de gestão! 🚀**

