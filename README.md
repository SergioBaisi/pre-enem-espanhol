# Pré-ENEM Espanhol | Prof. Sergio Baisi

Aplicativo web e mobile (responsivo) com aulas, vocabulário essencial, banco de questões comentadas e simulado rápido de Língua Espanhola voltado para estudantes de escola pública que se preparam para o ENEM.

## ✨ Funcionalidades
- **Interface leve em azul claro:** Projetada para leitura confortável no celular e no computador.
- **Trilha de Aulas (Aulas 3, 4, 5, 7, 9, 10 e 11):** Resumo objetivo + vocabulário-chave com marcação de progresso.
- **Banco de Questões Estilo ENEM:** Filtro por aula, correção imediata e gabarito comentado.
- **Simulado Rápido:** Sorteio de 5 questões com cronômetro e resultado final.
- **Salvamento Local (`localStorage`):** O progresso e a taxa de acerto ficam salvos no navegador do aluno, sem necessidade de login.
- **Logo Personalizável:** Suporte automático ao arquivo `logo.png` e troca rápida clicando na imagem no cabeçalho.

## 🚀 Como rodar localmente
1. Certifique-se de colocar o arquivo **`logo.png`** na mesma pasta do **`index.html`**.
2. Abra o `index.html` no navegador ou execute um servidor local com Python:
   ```bash
   python -m http.server 8000
   ```
3. Acesse `http://localhost:8000`.

## 🌐 Como publicar no GitHub Pages
1. Suba os arquivos (`index.html`, `logo.png` e `README.md`) para um repositório no GitHub.
2. Vá em **Settings → Pages**.
3. Em **Branch**, selecione `main` e `/ (root)`, depois clique em **Save**.
4. Abra o link gerado no celular e toque em **"Adicionar à tela inicial"** para usar como aplicativo.
