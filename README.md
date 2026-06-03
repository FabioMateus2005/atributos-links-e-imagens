# Projeto: Atributos, Links e Imagens em HTML

Este projeto demonstra os fundamentos de como utilizar atributos, links e imagens no desenvolvimento de uma página HTML simples, simulando um portfólio profissional.

## 🛠️ O que foi feito neste arquivo `index.html`?

### 1. Atributos
Atributos são usados para fornecer informações adicionais sobre os elementos HTML. No projeto, eles aparecem em várias formas:
*   **No elemento `<html>`**: O atributo `lang="en"` define o idioma da página.
*   **Nas Meta Tags**: `charset="UTF-8"` (codificação de caracteres) e `name="description"` (descrição para motores de busca).
*   **Atributos de Funcionalidade**: `src` (fonte), `alt` (texto alternativo), `href` (destino do link) e `target` (comportamento de abertura).

### 2. Imagens
As imagens foram inseridas utilizando a tag `<img>`, um elemento de fechamento automático:
*   **`src`**: Indica o caminho do arquivo (ex: `images/João Silva.png`).
*   **`alt`**: Texto alternativo para acessibilidade e caso a imagem falhe ao carregar. Fundamental para SEO e leitores de tela.

### 3. Links
Os links foram criados com a tag `<a>` (*anchor*) e utilizam o atributo `href` para definir o destino:
*   **Links Externos**: URLs como `http://google.com` ou `http://youtube.com`.
*   **Abertura em Nova Aba**: O uso do atributo `target="_blank"` garante que o link seja aberto em uma nova guia.
*   **Protocolos de Comunicação**:
    *   **E-mail**: Protocolo `mailto:` para abrir o cliente de e-mail (ex: `mailto:joao@email.com`).
    *   **Telefone**: Protocolo `tel:` para permitir chamadas diretas (ex: `tel:+55119999999`).

## 📁 Estrutura de Arquivos
- `index.html`: Arquivo principal contendo a estrutura da página.
- `images/`: Pasta contendo as imagens utilizadas no projeto.
