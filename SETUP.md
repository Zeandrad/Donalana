# Guia Rápido de Configuração

## 1. Instalação Rápida

```bash
# Instalar dependências
npm install

# Iniciar servidor de desenvolvimento
npm run dev
```

## 2. Configurar Firebase (OBRIGATÓRIO)

### Opção 1: Via Variáveis de Ambiente (Recomendado)

Crie o arquivo `.env` na raiz do projeto:

```env
VITE_FIREBASE_API_KEY=AIza...
VITE_FIREBASE_AUTH_DOMAIN=seu-projeto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=seu-projeto-id
VITE_FIREBASE_STORAGE_BUCKET=seu-projeto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abc123
VITE_APP_ID=finance-manager-app
```

### Opção 2: Modificar Código Diretamente

Edite `src/App.jsx` e modifique as linhas 9-11:

```javascript
const appId = 'finance-manager-app';
const firebaseConfig = {
    apiKey: "AIza...",
    authDomain: "seu-projeto.firebaseapp.com",
    projectId: "seu-projeto-id",
    storageBucket: "seu-projeto.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abc123"
};
const initialAuthToken = null; // Ou seu token customizado
```

## 3. Como Obter Credenciais do Firebase

1. Acesse https://console.firebase.google.com/
2. Crie um novo projeto ou selecione existente
3. Vá em Configurações do Projeto (ícone de engrenagem)
4. Role até "Seus apps" e clique em Web (</>)
5. Registre o app (pode dar qualquer nome)
6. Copie as credenciais que aparecem

## 4. Ativar Firestore Database

1. No Firebase Console, vá em "Build" > "Firestore Database"
2. Clique em "Criar banco de dados"
3. Escolha "Modo de teste" para desenvolvimento
4. Selecione uma localização

## 5. Configurar Regras de Segurança

No Firestore Console, clique em "Regras" e cole:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Permitir tudo para desenvolvimento (remova em produção)
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

## 6. Ativar Autenticação Anônima (Recomendado)

1. No Firebase Console, vá em "Build" > "Authentication"
2. Clique em "Começar"
3. Clique na aba "Métodos de login"
4. Ative "Anônimo"
5. Salve

## 7. Testar Aplicação

1. Execute `npm run dev`
2. Abra http://localhost:5173
3. Tente adicionar um registro financeiro
4. Verifique no Firebase Console se o documento foi criado em:
   - `artifacts/finance-manager-app/users/[seu-user-id]/financial_records/[doc-id]`

## ⚠️ Problemas Comuns

### Erro: "Configuração do Firebase não encontrada"
- Certifique-se de que as variáveis de ambiente estão definidas
- Ou modifique diretamente o código em `src/App.jsx`

### Erro: "Permission denied"
- Verifique as regras do Firestore
- Certifique-se de que a autenticação anônima está ativada

### Dados não aparecem
- Verifique o console do navegador (F12)
- Verifique se o Firestore está ativo
- Confirme que as regras permitem leitura

## 📚 Próximos Passos

Após configurar, você pode:
- Adicionar registros financeiros
- Cadastrar funcionários
- Agendar serviços de logística
- Visualizar relatórios

Boa sorte! 🚀

