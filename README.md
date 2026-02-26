# 📖 Manual de Boas Práticas de Desenvolvimento

Este documento estabelece as diretrizes fundamentais para garantir a qualidade, a manutenibilidade e a escalabilidade do nosso código.

---

## 1. Padrão de Nomes (Naming Conventions)
Nomes devem ser descritivos e revelar a intenção do código sem a necessidade de comentários excessivos.

* **Linguagem:** Todo o código (variáveis, funções, classes e commits) deve ser escrito em **Inglês**.
* **Variáveis e Funções:** Utilizar `camelCase`.
    * *Bom:* `fetchActiveUsers()`, `retryCount`.
    * *Ruim:* `pegar_users()`, `x`.
* **Classes:** Utilizar `PascalCase`.
    * *Exemplo:* `PaymentProcessor`, `UserSession`.
* **Constantes:** Utilizar `SCREAMING_SNAKE_CASE`.
    * *Exemplo:* `API_MAX_TIMEOUT`, `DEFAULT_PAGE_SIZE`.

## 2. Organização de Pastas
A estrutura de diretórios deve ser intuitiva e separar as responsabilidades da aplicação.

```text
src/
├── assets/          # Arquivos estáticos (imagens, fontes)
├── components/      # Componentes reutilizáveis de UI
├── services/        # Integrações com APIs e serviços externos
├── utils/           # Funções utilitárias e helpers
├── tests/           # Suíte de testes unitários e integração
└── main.js          # Ponto de entrada da aplicação
