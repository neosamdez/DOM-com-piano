# 🎹 Keyboard (Piano) - Projeto

Este repositório contém um pequeno projeto de teclado/piano que reproduz sons quando o usuário clica nas teclas na tela ou pressiona as teclas correspondentes no teclado físico.

## 🧠 Resumo
- Projeto de demonstração DOM + áudio (fork/curso baseado em conteúdo do YouTube/Rocketseat Masterclass DOM).
- HTML, CSS e JavaScript puros.
- Sons armazenados na pasta `sounds/` como arquivos WAV.

## 📂 Estrutura do projeto

- index.html         # página principal
- main.js            # lógica de interação (cliques e keyboard)
- style/main.css     # estilos do teclado
- sounds/             # arquivos de áudio (.wav)

## 🚀 Como rodar (local)

Existem duas formas simples de rodar o projeto localmente:

- Com npm (recomendado se você tiver Node.js instalado):

```bash
# dentro da raiz do projeto
cd /caminho/para/seu/projeto

# (opcional) instalar dependências locais
npm install

# iniciar servidor (usa npx http-server)
npm start
```

O comando `npm start` executa `npx http-server -p 8000` e serve a pasta do projeto em http://localhost:8000.

- Sem Node (usando Python 3):

```bash
# dentro da raiz do projeto
python3 -m http.server 8000
```

Abra no navegador:

```
http://localhost:8000
```

## Como parar o servidor

- Se o servidor estiver rodando no terminal atual, pressione `Ctrl+C`.
- Se estiver em background, encontre o PID e mate o processo:

```bash
ps aux | grep 'http-server\|python3 -m http.server' | grep -v grep
kill <PID>
```

Se precisar trocar a porta use `-p <porta>` no comando (ex.: `npx http-server -p 9000` ou `python3 -m http.server 9000`).

## 🧩 Funcionalidades

- Clicar com o mouse em uma tecla toca o áudio correspondente.
- Pressionar a tecla do teclado (por exemplo: A, S, D, ...) toca o áudio correspondente.
- A tecla recebe a classe CSS `playing` enquanto o som toca (efeito visual via transição).

## ⚙️ Notas sobre o JavaScript

- Arquivo principal: `main.js`.
- Corrigi alguns problemas antes de testar localmente:
  - Proteção para evitar erro caso o elemento `<audio>` não exista para uma tecla (checagem antes de chamar `audio.play()`).


## 🧰 Debugging / Problemas comuns

- Problema: "O som não toca".
  - Abra o DevTools (F12) → Console e verifique se há erros JavaScript.
  - Verifique se os arquivos WAV estão presentes em `sounds/`.
  - Alguns navegadores bloqueiam reprodução automática. Interaja com a página (clique) antes de tentar tocar sons.

- Problema: servidor não inicia ou porta em uso.
  - Troque a porta (por exemplo `python3 -m http.server 9000`) ou pare o processo que está usando a porta 8000.

## 💡 Sugestões de melhorias

- Suporte a touch events para dispositivos móveis.
- Mostrar o nome da nota sendo tocada.
- Adicionar controle de volume ou seleção de instrumentos.
- Transformar em um componente reutilizável (modularizar JS).

## 🪪 Licença / Créditos

- Conteúdo próprio e baseado nos exercícios do curso/YouTube Masterclass DOM.
- Sons e recursos originais usados no tutorial.

---

💻 Desenvolvido por [Leonardo Miguel (neosamdez)](https://github.com/neosamdez)  
✨ Inspirado por [Rocketseat](https://www.rocketseat.com.br/)


