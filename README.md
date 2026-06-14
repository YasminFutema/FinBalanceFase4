# FinBalance — Tela de Login

Tela de **login** do FinBalance, um aplicativo de controle financeiro pessoal.
Projeto desenvolvido para a atividade de Front-End (FIAP) - Fase 4.
Com base nas telas desenvolvidas da Fase 2 - Implementação da primeira tela (login)

## Sobre a tela
Interface de autenticação dividida em dois painéis:
- **Painel da marca** (esquerda): logo, proposta de valor e benefícios do app.
- **Formulário de login** (direita): e-mail, senha, "manter conectado",
  recuperação de senha, botão de acesso e login social (Google e Apple).

## Tecnologias
- **HTML5** (estrutura) — `pages/index.html`
- **Tailwind CSS** (framework de estilização) — `css/tailwind.min.css`
- **CSS próprio** (identidade visual) — `css/style.css`
- **Logo** em PNG (alta resolução, fundo transparente) — `images/logo800x248.png`
- Ícones de interface em **SVG inline** (sem dependência de imagens externas)


## Responsividade
Layout adaptável: duas colunas no desktop e formulário centralizado
(com logo) em dispositivos mobile, usando os utilitários responsivos do Tailwind.

## Como executar
Basta abrir o arquivo **`pages/index.html`** no navegador.
O Tailwind está incluído localmente, então o projeto funciona mesmo sem internet.

## Estrutura
```
FinBalanceFase4/
├── pages/
│   └── index.html        # Página principal (tela de login)
├── css/
│   ├── tailwind.min.css  # Framework Tailwind (local)
│   └── style.css         # Estilos personalizados da marca
├── images/
│   └── logo800x248.png   # Logo do FinBalance
└── README.md
```
