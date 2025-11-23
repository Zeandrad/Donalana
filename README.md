# Gestão Modular Flexível

Sistema de gestão integrado para finanças, recursos humanos e logística.

## 📋 Funcionalidades

- **Gestão Financeira**: Registro de receitas e despesas com categorização e tags
- **Gestão de RH**: Cadastro de funcionários com CPF, função e benefícios
- **Gestão Logística**: Controle de serviços, locais e transportes
- **Relatórios**: Visualização de dados por categoria com gráficos
- **Tempo Real**: Sincronização automática com Firebase

## 🚀 Instalação

### 1. Instalar Dependências

```bash
npm install
```

### 2. Configurar Firebase

O projeto precisa ser configurado com suas credenciais do Firebase. Você tem duas opções:

#### Opção A: Via Variáveis de Ambiente (Recomendado)

Crie um arquivo `.env` na raiz do projeto:

```env
VITE_FIREBASE_API_KEY=sua_api_key
VITE_FIREBASE_AUTH_DOMAIN=seu_projeto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=seu_projeto_id
VITE_FIREBASE_STORAGE_BUCKET=seu_projeto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=seu_sender_id
VITE_FIREBASE_APP_ID=seu_app_id
VITE_FIREBASE_MEASUREMENT_ID=seu_measurement_id
VITE_APP_ID=finance-manager-app
```

#### Opção B: Via Código

Modifique o arquivo `src/App.jsx` e adicione sua configuração diretamente nas primeiras linhas:

```javascript
const appId = 'finance-manager-app';
const firebaseConfig = {
    apiKey: "sua_api_key",
    authDomain: "seu_projeto.firebaseapp.com",
    // ... outras configurações
};
```

### 3. Executar o Projeto

```bash
npm run dev
```

O projeto estará disponível em `http://localhost:5173`

## 🔥 Configuração do Firebase

### Passos para Configurar o Firebase:

1. Acesse o [Firebase Console](https://console.firebase.google.com/)
2. Crie um novo projeto ou selecione um existente
3. Ative o **Firestore Database** nas configurações do projeto
4. Vá em **Configurações do Projeto** > **Geral** > **Seus Apps**
5. Copie as credenciais e cole no arquivo de configuração

### Regras do Firestore:

Cole estas regras no Firebase Console (Firestore Database > Regras):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/{collection=**} {
      allow read, write: if request.auth != null || resource == null;
    }
  }
}
```

Para ambiente de desenvolvimento/teste (CUIDADO: Não use em produção):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

### Autenticação:

O sistema suporta:
- **Autenticação Anônima** (padrão) - Ative no Firebase Console
- **Autenticação com Token Customizado** - Configure `initialAuthToken`

## 📁 Estrutura do Projeto

```
SOLUTION/
├── src/
│   ├── App.jsx              # Componente principal
│   ├── main.jsx             # Ponto de entrada
│   ├── index.css            # Estilos globais (Tailwind)
│   └── firebase-config-example.js  # Exemplo de config
├── index.html               # HTML principal
├── package.json             # Dependências
├── vite.config.js           # Configuração do Vite
├── tailwind.config.js       # Configuração do Tailwind
└── postcss.config.js        # Configuração do PostCSS
```

## 🎨 Tecnologias Utilizadas

- **React 18**: Biblioteca JavaScript para UI
- **Firebase**: Backend (Firestore + Auth)
- **Tailwind CSS**: Framework de estilização
- **Vite**: Build tool e dev server
- **Lucide React**: Ícones
- **React Hooks**: useState, useEffect, useMemo, useCallback

## 📝 Como Usar

### Adicionar Registro Financeiro

1. Clique em "Financeiro (Tabela)"
2. Clique em "Novo Registro (Financeiro)"
3. Preencha os campos obrigatórios
4. Opcionalmente, adicione detalhes como juros e impostos
5. Salve

### Adicionar Funcionário

1. Clique em "Gestão Pessoal"
2. Clique em "Novo Registro (Pessoal (RH))"
3. Preencha os dados do funcionário
4. Salve

### Visualizar Relatórios

1. Clique em "Relatórios (Gráficos)"
2. Veja a distribuição de despesas por categoria

## 🛠️ Scripts Disponíveis

```bash
npm run dev      # Inicia servidor de desenvolvimento
npm run build    # Cria build de produção
npm run preview  # Visualiza build de produção
```

## ⚠️ Importante

- Certifique-se de que o Firestore está ativado no Firebase
- Configure as regras de segurança adequadamente
- Nunca commite suas credenciais do Firebase no Git
- Use arquivo `.env` com variáveis de ambiente

## 📄 Licença

Este projeto está sob a licença MIT.

