<h1 align="center">🌳 Huffman Tree — Compressão de Texto em C++</h1>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Graphviz-DOT-2596be" alt="Graphviz">
  <img src="https://img.shields.io/badge/UTF--8-suportado-success" alt="UTF-8">
  <img src="https://img.shields.io/badge/economia-~43%25-brightgreen" alt="Economia">
</p>

<p align="center">
  Implementação do <b>algoritmo de Huffman</b> para compressão sem perdas de texto: conta as frequências dos caracteres,
  monta a árvore com uma fila de prioridade, gera os códigos binários, <b>desenha a árvore com Graphviz</b>
  e grava o arquivo comprimido bit a bit.
</p>

<p align="center"><i>Trabalho final da disciplina de Estrutura de Dados II.</i></p>

---

## 📸 Exemplo pequeno: `"abracadabra arara"`

Antes da árvore completa, um exemplo pequeno para mostrar como ela funciona. Cada **folha** mostra
`'caractere' | frequência` e, embaixo, o **código de Huffman**. Cada **nó interno** guarda a soma das frequências
dos filhos. Ir para a esquerda vale `0` e para a direita vale `1`.

<p align="center">
  <img src="assets/exemplo_abracadabra.png" alt="Árvore de Huffman para abracadabra arara" width="420">
</p>

| Caractere | Frequência | Código |
|:---:|:---:|:---:|
| `a` | 8 | `0` |
| `r` | 4 | `10` |
| `b` | 2 | `1111` |
| `c` | 1 | `1101` |
| `d` | 1 | `1100` |
| `SPACE` | 1 | `1110` |

O `a` é o caractere mais frequente e fica com o código mais curto (1 bit). O texto cai de **136 bits para 36 bits**,
uma **economia de 73,5%**.

---

## 🌲 Saída real: *Clarissa* (Samuel Richardson)

O programa foi executado sobre [`clarissa.txt`](clarissa.txt), o volume 1 de *Clarissa* do Project Gutenberg
(**~5,5 MB**, **5.398.221 caracteres**, **109 símbolos distintos**, incluindo acentos e pontuação tipográfica).
A árvore gerada automaticamente pelo programa:

<p align="center">
  <a href="assets/arvore_huffman_clarissa.svg">
    <img src="assets/arvore_huffman_clarissa.png" alt="Árvore de Huffman completa gerada a partir de Clarissa">
  </a>
  <br>
  <sub>🔍 Clique na imagem para abrir a versão <b>SVG</b>, que permite dar zoom sem perder qualidade.</sub>
</p>

Repare como a árvore fica **desbalanceada**: os caracteres frequentes ficam perto da raiz e os raros descem muito.

| Caractere | Frequência | Código | Bits |
|:---:|---:|:---:|:---:|
| `SPACE` | 922.845 | `110` | 3 |
| `e` | 507.241 | `001` | 3 |
| `t` | 369.853 | `1010` | 4 |
| `a` | 304.480 | `0111` | 4 |
| `{` | 1 | `0100001001111100011101` | 22 |

### 📉 Resultado da compressão

```
_______________  Compressão Estimada   _______________
======================================================
Total de bits sem compressão = 4.31858e+07 bits.
Total de bits comprimido = 2.4734e+07 bits.
------------------------------------------------------
Economia = 42.7264%
======================================================
```

| | Tamanho |
|---|---:|
| `clarissa.txt` (original, UTF-8) | 5.513.970 bytes |
| `arquivo_comprimido.bin` | **3.077.353 bytes** |
| **Redução real em disco** | **≈ 44%** |

---

## ⚙️ Como funciona

```mermaid
flowchart LR
    A[📄 clarissa.txt] --> B[Contagem de<br>frequências]
    B --> C[Fila de prioridade<br>min-heap]
    C --> D[Construção da<br>árvore de Huffman]
    D --> E[Geração dos<br>códigos binários]
    E --> F[🖼️ arvore_gerada.png<br>via Graphviz]
    E --> G[📊 contagens_huffman_<br>compressao.txt]
    E --> H[📦 arquivo_comprimido.bin]
```

1. **Leitura UTF-8**: o arquivo é lido como `wchar_t` (`wifstream` com `codecvt_utf8`), então acentos e símbolos
   como `—`, `“` e `£` são tratados como um único caractere.
2. **Frequências**: são contadas em um `unordered_map<wchar_t, int>`.
3. **Árvore**: cada caractere vira uma folha em uma `priority_queue` ordenada pela menor frequência. A cada passo
   o programa retira os dois nós menos frequentes e os junta em um novo nó com a soma das frequências, até restar
   apenas a raiz.
4. **Códigos**: uma travessia recursiva (`codificar`) gera o código de cada folha. Esquerda vale `0` e direita vale `1`.
5. **Visualização**: `exportar_dot` percorre a árvore em largura (BFS) e escreve um arquivo `.dot` com nós no
   formato `record`. Caracteres especiais ganham nomes legíveis (`SPACE`, `Nova Linha`, `Pipe`...). Depois o
   Graphviz renderiza o PNG.
6. **Compressão**: os códigos são concatenados em um buffer e gravados em grupos de 8 bits (`bitset<8>`). O último
   byte é completado com zeros.

### Estruturas principais

```cpp
struct nodo {
    wchar_t caractere;   // '\0' nos nós internos
    int     frequencia;
    nodo   *esquerdo;    // aresta '0'
    nodo   *direito;     // aresta '1'
};

struct prioridade {      // transforma a priority_queue em min-heap
    bool operator()(nodo* a, nodo* b) { return a->frequencia > b->frequencia; }
};
```

---

## 🚀 Como executar

### Pré-requisitos
- Compilador C++ com suporte a C++17 (g++ / MinGW / TDM-GCC / clang)
- [Graphviz](https://graphviz.org/download/) com o comando `dot` disponível no `PATH`

### Compilar e rodar

O programa usa caminhos relativos (`../clarissa.txt`, `../arvore_gerada.png` etc.), então ele deve ser executado
**de dentro de uma subpasta** do projeto, por exemplo `output/`:

```bash
git clone https://github.com/IgorZanette/Huffman-Tree.git
cd Huffman-Tree/output

g++ -std=c++17 -O2 ../trabalho_final.cpp -o huffman
./huffman          # no Windows: huffman.exe
```

### Arquivos gerados

| Arquivo | Onde | Conteúdo |
|---|---|---|
| `arvore_gerada.png` | raiz do projeto | Imagem da árvore de Huffman |
| `contagens_huffman_compressao.txt` | raiz do projeto | Tabela caractere / frequência / código + estatísticas |
| `arquivo_comprimido.bin` | raiz do projeto | Texto comprimido em binário |
| `arquivo_pronto.dot` | pasta de execução | Descrição da árvore no formato Graphviz |

> 💡 Para comprimir outro texto, substitua o conteúdo de `clarissa.txt` (ou altere o caminho em `main()`).

---

## 📁 Estrutura do projeto

```
Huffman-Tree/
├── trabalho_final.cpp     # Implementação completa
├── clarissa.txt           # Texto de entrada (Project Gutenberg)
├── output/                # Pasta de execução + saídas de versões anteriores
└── assets/                # Imagens deste README
```

---

## 🔭 Possíveis melhorias

- Gravar a tabela de frequências no cabeçalho do `.bin` para permitir a **descompressão**
- Liberar a memória da árvore ao final da execução
- Receber os caminhos de entrada e saída por argumentos de linha de comando

---

<p align="center">
  Feito por <a href="https://github.com/IgorZanette">Igor Zanette</a>
</p>
