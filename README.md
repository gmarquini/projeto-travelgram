# Travelgram – Perfil de Viagens

Este projeto é uma página de perfil fictícia voltada para entusiastas de viagens, desenvolvida como exercício de HTML e CSS.  
O objetivo é apresentar informações do usuário, estatísticas de viagens e uma galeria de imagens, com layout responsivo e estilização modular.

## Tecnologias utilizadas

- **HTML5** – Estruturação semântica da página, utilizando tags adequadas para navegação (`<nav>`), cabeçalho (`<header>`), conteúdo principal (`<main>`) e rodapé (`<footer>`).
- **CSS3** – Estilização com uso de:
  - `flexbox` para alinhamento e distribuição de elementos.
  - `gap` para espaçamento entre itens.
  - `object-fit` para manter proporção das imagens.
  - `padding-block` para espaçamento vertical adaptável ao sentido de escrita.
- **Google Fonts** – Importação da fonte *Poppins* com otimização via `preconnect`.

## Estrutura de estilos (CSS)

A estilização foi dividida em arquivos separados para facilitar manutenção e organização, cada um responsável por uma parte específica da página:

- **`styles/index.css`** – Arquivo principal que importa os demais estilos e define variáveis, cores e regras globais.
- **`styles/nav.css`** – Estilos da barra de navegação.
- **`styles/header.css`** – Estilização do cabeçalho e informações de perfil.
- **`styles/gallery.css`** – Configuração da galeria de imagens no `<main>`.
- **`styles/footer.css`** – Estilização do rodapé.

