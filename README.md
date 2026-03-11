# cy-web - Testes E2E com Cypress

Automação de testes end-to-end para validar funcionalidades críticas de um aplicativo web de e-commerce, incluindo fluxos de login e checkout.

## 🎯 Objetivo

Garantir a qualidade e funcionamento correto dos principais fluxos de usuário através de testes automatizados, reduzindo bugs em produção e mantendo a confiabilidade da plataforma.

## 🛠️ Tecnologias

- **Cypress** (v15.9.0) - Framework de testes E2E
- **Faker.js** (v10.2.0) - Geração de dados fictícios
- **Node.js** - Runtime

## 📋 Pré-requisitos

- Node.js >= 14.x
- npm ou yarn

## 🚀 Instalação

```bash
# Clone o repositório
git clone <seu-repositorio>

# Instale as dependências
npm install
```

## ▶️ Execução

**Abrir interface do Cypress (modo interativo):**
```bash
npm run cy:open
```

**Executar testes em modo headless:**
```bash
npm run cy:run
```

## 📁 Estrutura do Projeto

```
cypress/
├── e2e/                      # Arquivos de teste
│   ├── login.cy.js          # Testes de autenticação
│   ├── checkout.cy.js       # Testes de compra
│   └── comandos_basicos.cy.js
├── support/                  # Custom commands e configurações
│   ├── loginCommands.js     # Comandos reutilizáveis de login
│   ├── checkoutCommands.js  # Comandos reutilizáveis de checkout
│   └── e2e.js
└── fixtures/                # Dados de teste
```

## 🧪 Casos de Teste Implementados

### Login
- ✅ Login com credenciais válidas
- ✅ Login com credenciais inválidas
- ✅ Tentativa de login sem senha

### Checkout
- ✅ Fluxo completo de compra
- ✅ Testes responsivos (iPhone 6, iPad 2, MacBook 16, Samsung S10)
- ✅ Validação de múltiplos viewports

## 🎨 Padrões de Design

O projeto implementa **Custom Commands** do Cypress para facilitar a manutenção e reutilização de código:

```javascript
// Exemplo: cy.preencheLogin(email)
Cypress.Commands.add('preencheLogin', (email) => {
  cy.get('#user').type(email)
})
```

## 📊 Cobertura de Testes

- **3 suites** de teste
- **Testes responsivos** em 4 diferentes resoluções
- **Dados dinâmicos** gerados com Faker.js

## 🔗 Links Úteis

- [Documentação Cypress](https://docs.cypress.io)
- [Faker.js](https://fakerjs.dev)
- [Site de prática testado](https://automationpratice.com.br)

## 👤 Autor

Everton Oliveira

## 📝 Licença

ISC

---

## 💡 Dicas para Melhorar e Deixar Mais Robusto

### 1. **Organização & Estrutura**
- [ ] Adicionar arquivo `.env` para gerenciar URLs, credenciais e ambientes
- [ ] Criar pasta `cypress/fixtures/` com dados JSON mockados
- [ ] Separar comandos em múltiplos arquivos por funcionalidade

### 2. **Qualidade dos Testes**
- [ ] **Page Object Model (POM)**: Encapsular seletores em classes
- [ ] Implementar **data-testid** ao invés de classes/IDs genéricos
- [ ] Adicionar validações mais robustas (assertions explícitas)
- [ ] Implementar **waits inteligentes** ao invés de esperas fixas

### 3. **Tratamento de Erros**
- [ ] Adicionar **retry logic** em comandos críticos
- [ ] Capturar **screenshots/videos** em caso de falha
- [ ] Implementar logs detalhados

### 4. **CI/CD & Integração**
- [ ] Configurar pipeline no **GitHub Actions / GitLab CI / Jenkins**
- [ ] Testes executados automaticamente em PRs
- [ ] Arquivo `cypress.env.json` gitignored

### 5. **Melhorar package.json**
```json
{
  "scripts": {
    "cy:run": "cypress run",
    "cy:open": "cypress open",
    "cy:run:headless": "cypress run --headless --browser chrome",
    "cy:run:mobile": "cypress run --config viewportWidth=375,viewportHeight=667",
    "cy:debug": "cypress run --debug"
  }
}
```

### 6. **Adicionar Validações de Acessibilidade**
- [ ] Instalar `cypress-axe` para testes de acessibilidade
- [ ] Validar WCAG compliance

### 7. **Configuração Avançada (cypress.config.js)**
```javascript
{
  projectId: "seu-id",
  e2e: {
    baseUrl: "https://automationpratice.com.br",
    setupNodeEvents(on, config) { /* ... */ },
    specPattern: "cypress/e2e/**/*.cy.{js,jsx,ts,tsx}",
    supportFile: "cypress/support/e2e.js",
    video: true,
    screenshotOnRunFailure: true
  }
}
```

### 8. **Exemplo de Page Object Model**
```javascript
// cypress/pages/loginPage.js
export class LoginPage {
  userInput = '#user'
  passwordInput = '#password'
  submitBtn = '#btnLogin'
  
  preencherEmail(email) {
    cy.get(this.userInput).type(email)
    return this
  }
  
  preencherSenha(senha) {
    cy.get(this.passwordInput).type(senha)
    return this
  }
  
  clicarLogin() {
    cy.get(this.submitBtn).click()
  }
}
```

### 9. **Documentação Complementar**
- [ ] Criar `CONTRIBUTING.md` para guidelines
- [ ] Adicionar `docs/TEST_STRATEGY.md` explicando a estratégia
- [ ] Documentar como rodar testes localmente

### 10. **Análise e Relatórios**
- [ ] Adicionar `mochawesome` para relatórios HTML bonitos
- [ ] Integrar com **Cypress Dashboard** (já tem projectId configurado)
