# 🚀 Guia Rápido - 5 Minutos

## Comece Agora!

### 1️⃣ Instalar Dependências
```bash
npm install
```

### 2️⃣ Configurar Firebase

**Opção A - Código (Mais Rápido)**

Edite `src/App.jsx` e cole sua configuração do Firebase (linhas 10-16):
```javascript
const firebaseConfig = {
    apiKey: "COLE_SUA_API_KEY_AQUI",
    authDomain: "seu-projeto.firebaseapp.com",
    projectId: "seu-projeto-id",
    // ... resto das configurações
};
```

**Opção B - Variáveis de Ambiente (Recomendado)**

Crie `.env` na raiz:
```env
VITE_FIREBASE_API_KEY=COLE_SUA_API_KEY
VITE_FIREBASE_AUTH_DOMAIN=seu-projeto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=seu-projeto-id
VITE_FIREBASE_STORAGE_BUCKET=seu-projeto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456
VITE_FIREBASE_APP_ID=1:123456:web:abc
```

### 3️⃣ Obter Configuração do Firebase

1. Vá em: https://console.firebase.google.com/
2. Selecione/Crie projeto
3. Configurações ⚙️ > Geral > Seus apps
4. Clique em "Adicionar app" > Web (</>)
5. Copie as credenciais que aparecem

### 4️⃣ Ativar Firestore

No Firebase Console:
- Build > Firestore Database
- "Criar banco de dados"
- Escolha "Modo de teste"
- Selecione localização

### 5️⃣ Ativar Autenticação Anônima

No Firebase Console:
- Build > Authentication
- "Começar"
- Métodos de login > Ative "Anônimo"

### 6️⃣ Executar

```bash
npm run dev
```

Abra: http://localhost:5173

## ✅ Teste

1. Clique em "Novo Registro (Financeiro)"
2. Preencha: Tipo, Valor, Descrição
3. Salve
4. Verifique no Firebase Console se o documento foi criado

## 🎉 Pronto!

Agora você pode:
- ✅ Adicionar receitas e despesas
- ✅ Cadastrar funcionários (RH)
- ✅ Registrar serviços de logística
- ✅ Ver relatórios e gráficos

## 💡 Dica

Se der erro "Permission denied":
- No Firestore, vá em Regras
- Cole isto (para desenvolvimento):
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

## 📞 Precisa de Ajuda?

Consulte `README.md` e `SETUP.md` para mais detalhes!

