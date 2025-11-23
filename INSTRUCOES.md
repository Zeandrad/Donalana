# 📖 Instruções de Uso - Sistema de Gestão Modular

## Índice
1. [Primeiros Passos](#primeiros-passos)
2. [Como Usar - Gestão Financeira](#gestão-financeira)
3. [Como Usar - Gestão de RH](#gestão-de-rh)
4. [Como Usar - Gestão Logística](#gestão-logística)
5. [Recursos Avançados](#recursos-avançados)

---

## 🚀 Primeiros Passos

### 1. Instalação
```bash
npm install
```

### 2. Configuração do Firebase
Veja `QUICK_START.md` para instruções rápidas ou `SETUP.md` para detalhes completos.

### 3. Executar o Sistema
```bash
npm run dev
```

Acesse: http://localhost:5173

---

## 💰 Gestão Financeira

### Adicionar uma Receita

1. Clique na aba **"Financeiro (Tabela)"**
2. Clique em **"Novo Registro (Financeiro)"**
3. Preencha:
   - **Tipo**: Selecione "RECEITA"
   - **Valor**: Digite o valor (ex: 5000.00)
   - **Descrição**: Ex: "Salário Mensal"
   - **Categoria**: Ex: "Salário"
   - **Importância**: Alta, Média ou Baixa
   - **Urgência**: Urgente ou Não Urgente
   - **Fluxo**: FIXA (valores fixos) ou RELATIVA (variáveis)

4. **Detalhes Opcionais**:
   - Juros (%): Se aplicável
   - Bandeira do Cartão: Visa, Mastercard, etc.
   - Imposto (R$): Valor do imposto

5. Clique em **"Salvar Registro"**

### Adicionar uma Despesa

Siga os mesmos passos, mas selecione **"DESPESA"** no campo Tipo.

### Tags de Classificação

- **Importância**: Alta, Média, Baixa
- **Urgência**: Urgente, Não Urgente
- **Fluxo**:
  - **FIXA**: Despesas/receitas fixas (aluguel, salário)
  - **RELATIVA**: Valores variáveis (comissões, extras)

### Ver Relatórios

1. Clique na aba **"Relatórios (Gráficos)"**
2. Veja a distribuição de despesas por categoria
3. Observe percentuais e valores totais

### Dashboard

O dashboard mostra automaticamente:
- **Saldo Líquido**: Receitas - Despesas
- **Receitas Totais**: Soma de todas as receitas
- **Despesas Totais**: Soma de todas as despesas (incluindo juros e impostos)

---

## 👥 Gestão de RH

### Cadastrar Funcionário

1. Clique na aba **"Gestão Pessoal"**
2. Clique em **"Novo Registro (Pessoal (RH))"**
3. Preencha:
   - **Nome do Funcionário** *(obrigatório)*
   - **Função** *(obrigatório)*
   - **Situação**: Assinado ou Não Assinado
   - **CPF**: Documento do funcionário
   - **Telefone**: Contato
   - **Benefícios**: VT, VR, plano de saúde, etc.
   - **Valor (Dia 30 - R$)**: Remuneração no dia 30

4. Clique em **"Salvar Registro"**

### Situação do Funcionário

- **Assinado**: Funcionário com contrato assinado (verde)
- **Não Assinado**: Aguardando assinatura (vermelho)

---

## 🚚 Gestão Logística

### Registrar Serviço

1. Clique na aba **"Gestão Logística"**
2. Clique em **"Novo Registro (Logística)"**
3. Preencha:
   - **Local** *(obrigatório)*: Endereço do serviço
   - **Tipo do Serviço** *(obrigatório)*: Instalação, manutenção, etc.
   - **Responsável**: Quem vai executar
   - **Dia**: Segunda a Domingo
   - **Horário**: Ex: 08:00
   - **Previsão**: Duração estimada (ex: 02:00)
   - **Transporte**: Carro, Moto, Van, Pé
   - **Gasto Previsto (R$)** *(obrigatório)*

4. Clique em **"Salvar Registro"**

### Exemplo

**Local**: Rua das Flores, 123
**Tipo**: Instalação de Antena
**Dia**: Segunda
**Horário**: 14:00
**Previsão**: 02:00
**Transporte**: Carro
**Gasto**: R$ 150,00

---

## 🔧 Recursos Avançados

### Formatação de Valores

- Use ponto (.) para decimais: `1500.50`
- Sistema converterá automaticamente para formato brasileiro: `R$ 1.500,50`

### Cálculos Automáticos

O sistema calcula automaticamente:
- **Despesas com Juros**: Valor + (Valor × Taxa de Juros)
- **Despesas com Impostos**: Valor + Imposto
- **Total de Despesas**: Soma de valores + juros + impostos

### Modo Escuro (Dark Mode)

O sistema detecta automaticamente as preferências do sistema.
- Modo claro durante o dia
- Modo escuro à noite

### Excluir Registro

1. Clique no ícone de lixeira (🗑️) ao lado do registro
2. O registro será removido imediatamente
3. Mudanças sincronizam em tempo real

### Sincronização em Tempo Real

- Todos os dados sincronizam automaticamente com Firebase
- Múltiplos usuários podem trabalhar simultaneamente
- Mudanças aparecem instantaneamente para todos

---

## 💡 Dicas

1. **Categorias consistentes**: Use sempre a mesma categoria para facilitar relatórios
2. **Tags importantes**: Use "Alta" para despesas essenciais
3. **Fluxo FIXA**: Marque aluguel, salário, etc. como FIXA
4. **Fluxo RELATIVA**: Use para valores variáveis
5. **Relatórios**: Visualize sempre os relatórios para entender onde está gastando

---

## ⚠️ Importante

- Todos os dados são salvos em tempo real no Firebase
- Backup automático garantido pelo Firebase
- Dados por usuário são isolados
- Deleções são permanentes (sem confirmação por padrão)

---

## 🆘 Suporte

Consulte:
- `QUICK_START.md`: Início rápido
- `SETUP.md`: Configuração detalhada
- `README.md`: Documentação completa

