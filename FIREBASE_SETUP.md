# 🔥 Configuração Completa do Firebase

## Passo a Passo Detalhado

### 1️⃣ Criar Projeto no Firebase

1. Acesse: https://console.firebase.google.com/
2. Clique em **"Adicionar projeto"** (ou use um existente)
3. Digite um nome para o projeto (ex: "Gestao Modular")
4. Clique em **"Continuar"**
5. **Opcional**: Desative Google Analytics (pode reativar depois)
6. Clique em **"Criar projeto"**
7. Aguarde a criação finalizar (~30 segundos)
8. Clique em **"Continuar"**

---

### 2️⃣ Obter Credenciais

1. No painel do Firebase, clique no ícone de **engrenagem (⚙️)** no canto superior esquerdo
2. Clique em **"Configurações do projeto"**
3. Role até a seção **"Seus apps"**
4. Clique no ícone **"Web"** (</>)
5. Registre seu app:
   - Nome do app: `Gestao Modular` (qualquer nome serve)
   - Marque a caixa "Também configurar o Firebase Hosting" (opcional)
6. Clique em **"Registrar app"**
7. **COPIE TODO O CÓDIGO DE CONFIGURAÇÃO** que aparece:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyBxxxx...",
  authDomain: "seu-projeto.firebaseapp.com",
  projectId: "seu-projeto-id",
  storageBucket: "seu-projeto.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456",
  measurementId: "G-XXXXXXXXXX"
};
```

---

### 3️⃣ Configurar Firestore Database

1. No menu lateral esquerdo, clique em **"Build"** > **"Firestore Database"**
2. Clique em **"Criar banco de dados"**
3. Escolha **"Começar em modo de teste"** (recomendado para desenvolvimento)
4. Clique em **"Próxima"**
5. Selecione uma **localização** (escolha a mais próxima - ex: us-central)
6. Clique em **"Habilitar"**

#### ⚠️ Importante: Regras de Segurança

No Firestore, clique em **"Regras"** e cole isto:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Para desenvolvimento - permite tudo
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Clique em **"Publicar"**

> ⚠️ **ATENÇÃO**: Esta regra permite acesso total. Para produção, use regras mais restritivas!

---

### 4️⃣ Configurar Autenticação Anônima

1. No menu lateral, clique em **"Build"** > **"Authentication"**
2. Clique em **"Começar"**
3. Vá na aba **"Métodos de login"**
4. Encontre **"Anônimo"** e clique nele
5. Clique em **"Ativar"**
6. Clique em **"Salvar"**

---

### 5️⃣ Adicionar Credenciais ao Projeto

#### Opção A: Usando Arquivo .env (Recomendado)

1. Crie o arquivo `.env` na raiz do projeto
2. Cole as seguintes linhas (substitua pelos valores que copiou):

```env
VITE_FIREBASE_API_KEY=AIzaSyBxxxx...
VITE_FIREBASE_AUTH_DOMAIN=seu-projeto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=seu-projeto-id
VITE_FIREBASE_STORAGE_BUCKET=seu-projeto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789012
VITE_FIREBASE_APP_ID=1:123456789012:web:abcdef123456
VITE_FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX
VITE_APP_ID=finance-manager-app
```

#### Opção B: Editar src/App.jsx

Edite o arquivo `src/App.jsx` e modifique as linhas 11-21:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSyBxxxx...",
    authDomain: "seu-projeto.firebaseapp.com",
    projectId: "seu-projeto-id",
    storageBucket: "seu-projeto.appspot.com",
    messagingSenderId: "123456789012",
    appId: "1:123456789012:web:abcdef123456",
    measurementId: "G-XXXXXXXXXX"
};
```

---

### 6️⃣ Testar Conexão

1. Execute: `npm run dev`
2. Abra o console do navegador (F12)
3. Verifique se não há erros
4. Tente adicionar um registro financeiro
5. No Firebase Console, vá em **"Firestore Database"**
6. Veja se o documento foi criado em:
   - `artifacts/finance-manager-app/users/[user-id]/financial_records/[doc-id]`

---

## ✅ Checklist de Configuração

Marque cada item ao concluir:

- [ ] Projeto criado no Firebase
- [ ] Credenciais copiadas
- [ ] Firestore Database criado
- [ ] Regras de segurança configuradas
- [ ] Autenticação anônima ativada
- [ ] Credenciais adicionadas ao projeto (.env ou código)
- [ ] Teste de conexão bem-sucedido
- [ ] Dados sendo salvos no Firestore

---

## 🐛 Solução de Problemas

### Erro: "Permission denied"

**Solução**: Verifique as regras do Firestore e certifique-se de que permite `allow read, write: if true;`

### Erro: "Configuração do Firebase não encontrada"

**Solução**: Verifique se as variáveis de ambiente estão definidas ou se o código está correto.

### Dados não aparecem

**Solução**:
1. Verifique o console do navegador (F12) para erros
2. Confirme que o Firestore está ativo
3. Verifique se as regras permitem leitura

### Erro de autenticação

**Solução**: Certifique-se de que a autenticação anônima está ativada no Firebase Console.

---

## 🔒 Segurança para Produção

Quando for colocar em produção:

1. **Regras mais restritivas**:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/{collection=**} {
      // Só permite acesso aos próprios dados
      allow read, write: if request.auth.uid == userId;
    }
  }
}
```

2. **Desabilitar autenticação anônima** (se não precisar)

3. **Ativar limites de quota** no Firebase Console

4. **Configurar backup automático**

---

## 📚 Próximos Passos

Após configurar:
1. Consulte `INSTRUCOES.md` para aprender a usar o sistema
2. Veja `QUICK_START.md` para início rápido
3. Leia `README.md` para documentação completa

---

## 🆘 Precisa de Ajuda?

- Firebase Docs: https://firebase.google.com/docs
- Firestore Docs: https://firebase.google.com/docs/firestore
- Vite Docs: https://vitejs.dev

