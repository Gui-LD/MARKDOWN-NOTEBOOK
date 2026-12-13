# 📝 Bloco de Notas Markdown

Um editor de texto em Markdown leve, rápido e **100% autocontido** em um único arquivo HTML, sem dependências externas ou necessidade de backend.

## ✨ Funcionalidades

* **Visualização em Tempo Real:** Alterne facilmente entre os modos **Editar**, **Dividido** (lado a lado com rolagem sincronizada) e **Prévia**.
* **Salvamento Automático:** Suas notas e preferências de visualização são salvas automaticamente no `localStorage` do navegador conforme você digita.
* **Barra de Formatação Rápida:** Botões intuitivos para títulos (H1–H3), negrito, itálico, tachado, listas (simples, numeradas e de tarefas), citações, código em linha, blocos de código e links.
* **Suporte Completo a Markdown:** Inclui renderização segura (com sanitização contra XSS) de tabelas, listas aninhadas, *task lists* (`[x]`), links automáticos e blocos de código com identificação de linguagem.
* **Importação e Exportação:**
  * Abra arquivos locais (`.md`, `.markdown`, `.txt`) via botão ou arrastando e soltando (*drag & drop*) direto na janela.
  * Exporte sua nota como arquivo **`.md`** ou como uma página **`.html`** estilizada e independente (o nome do arquivo é gerado automaticamente a partir do primeiro título da nota).
* **Tema Claro e Escuro:** Adapta-se automaticamente às preferências do sistema operacional (`prefers-color-scheme`).
* **Contador Inteligente:** Exibe em tempo real a contagem de palavras e caracteres no rodapé.

## ⌨️ Atalhos de Teclado

| Atalho | Ação |
| :--- | :--- |
| `Ctrl` + `B` (ou `Cmd` + `B`) | Aplica ou remove **negrito** |
| `Ctrl` + `I` (ou `Cmd` + `I`) | Aplica ou remove *itálico* |
| `Ctrl` + `S` (ou `Cmd` + `S`) | Baixa a nota atual em formato `.md` |
| `Tab` | Indenta a linha ou o bloco selecionado (2 espaços) |
| `Shift` + `Tab` | Remove a indentação da linha ou seleção |
| `Esc` seguido de `Tab` | Sai do foco da área de edição (acessibilidade) |
| `Enter` | Continua automaticamente listas, tarefas e citações |

## 🚀 Como Usar

Por ser uma aplicação *zero-dependency* contida inteiramente no arquivo `index.html`:

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno.
3. Comece a escrever!

## 🔒 Segurança e Privacidade

* **Privacidade total:** Nenhum dado é enviado para servidores externos; tudo permanece armazenado localmente no seu navegador.
* **Prevenção contra XSS:** O parser de Markdown embutido escapa todo HTML bruto digitado e valida esquemas de URL (`http`, `https`, `mailto`, `tel` e imagens em base64 seguras), garantindo que links e pré-visualizações sejam seguros.
