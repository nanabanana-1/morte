# morte 🕹️

A chaotic, meme-themed Python clone of the famous **Wordle** (or "Termo", its Brazilian equivalent). 

<div align="center">
  <!-- Mantenha a imagem do Orochinho se quiser, mas talvez seja melhor um print do jogo -->
  <img src="img/orochinho.jpg" alt="Morte Game Mascot" width="200">
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Tkinter-GUI-blue?style=for-the-badge" alt="Tkinter">
</p>

> 🚨 **WARNING:** This project contains high levels of goofing around, weird words, and a lot of Brazilian meme culture. 
> 
> **Note:** *The game interface is in Portuguese, as it is a direct parody of the Brazilian version of Wordle ("Termo"). The focus of this repository is the algorithm and the UI logic.*

---

## 🕹️ What is "morte"?

The goal? Guess the secret word before the game kills you out of frustration. You have **6 attempts** to get it right.

## 🧠 How to Play

The board is **dynamic**: it adapts to the length of the secret word. If there are 5 columns, the word has 5 letters, and so on (up to a maximum of 7).

- 🟩 **Green:** Correct letter in the correct position.
- 🟨 **Yellow:** Correct letter, but in the wrong position.
- ⬛ **Gray:** This letter does not exist in the word, my friend.

Type using your **physical keyboard**, press **Enter** to submit, and **Backspace** to delete. Simple as that.

---

## 🛠️ Architecture: The Brain Behind the Chaos

The project is split into two parts (because good developers don't mix up the mess — Separation of Concerns):

- **`jogo.py`**: The pure game logic. Filters `.txt` word lists, selects the random word, checks the letters, and dictates the rules.
- **`interface.py`**: The visual part with **Tkinter**. Draws the little squares, listens to the keyboard, and makes the board adapt to the word size.

### 🧠 Technical Highlights
- **Repeated Letters Algorithm:** Handling duplicate letters correctly is the trickiest part of any Wordle clone. If the secret word has repeated letters and the guess also repeats them, each occurrence must be marked only once. This logic is fully implemented in `jogo.py`.
- **Dynamic Grid Rendering:** The Tkinter interface dynamically calculates the grid size and dimensions based on the length of the chosen word, rather than using a hardcoded 5x6 layout.

---

## 🚀 How to Run

1. Make sure you have **Python 3** installed.
2. Download the project folder and ensure the `.txt` word lists are in the same folder as the `.py` files.
3. Open your terminal and run:
```bash
python interface.py
```

👩‍💻 Author

Ana Vitória — built as a fun side project to practice Python, GUI development (Tkinter), and algorithm design.

---
portuguese version:
---

<h1 align="center">morte</h1>
<div align="center">
  <img src="img/orochinho.jpg" alt="" width="300">
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Tkinter-GUI-blue?style=for-the-badge" alt="Tkinter">
</p>

> 🚨 **AVISO:** Este projeto contém altos níveis de zoeira, palavras suspeitas e verbos bizarros.

---

## 🕹️ O que é o "Morte"?

O **Morte** é a nossa versão "Milto" do famoso **Termo** (ou Wordle). O objetivo? Adivinhar a palavra secreta antes que o jogo te mate de raiva.

Você tem **6 tentativas** para acertar.

---

## 🧠 Como Jogar (As Regras)

O tabuleiro é **dinâmico**: ele se adapta ao tamanho da palavra secreta. Se tem 5 colunas, a palavra tem 5 letras, e assim por diante (o máximo é 7).

- 🟩 **Verde:** A letra tá certa no lugar certo.
- 🟨 **Amarelo:** A letra existe na palavra, mas tá no lugar errado.
- ⬛ **Cinza:** Essa letra aí não existe, mig@.

Digite pelo **teclado físico** do seu PC, aperte **Enter** para enviar e **Backspace** para apagar. Simples assim.

---

## 🛠️ O Cérebro por Trás do Caos

O projeto foi separado em duas partes (porque programadora bom não mistura a bagunça):

- **`jogo.py`**: A lógica pura. Filtra as listas `.txt`, sorteia a palavra, checa as letras (com direito a tratamento especial para letras repetidas) e dita as regras.
- **`interface.py`**: A parte visual com **Tkinter**. Desenha os quadradinhos, escuta o teclado e faz o tabuleiro se adaptar ao tamanho da palavra.

---

## Como jogar o "Morte" na sua máquina

1. Tenha o **Python 3** instalado.
2. Baixe a pasta do projeto e certifique-se de que os arquivos `.txt` estão na mesma pasta que os `.py`.
3. Abra o terminal e digite:
```bash
python interface.py
