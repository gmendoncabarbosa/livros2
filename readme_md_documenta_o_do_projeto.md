# 📚 GMENDONÇA BARBOSA — Livraria Oficial (App Mobile / PWA)

Aplicação web **Mobile-First (PWA)** desenvolvida para divulgar, apresentar trechos e comercializar o acervo completo de **31 obras publicadas** do escritor **GMENDONÇA BARBOSA** (Macau/RN • Rio de Janeiro • Fortaleza/CE).

O projeto funciona diretamente em navegadores de smartphones e computadores e pode ser instalado na tela inicial de dispositivos **Android** e **iOS** como um aplicativo nativo, sem necessidade de publicação em lojas de aplicativos.

---

## ✨ Funcionalidades Principais

* **Catálogo Completo (31 Obras):** Todos os livros cadastrados com sinopse, categoria literária, preços atualizados e links diretos de compra.
* **Compra Multicanal (UICLAP & Amazon/Kindle):**
  * **31 títulos** com link direto para edição impressa na **UICLAP**.
  * **9 títulos** com selo **`Amazon + UICLAP`**, exibindo simultaneamente o valor do livro físico e do e-book Kindle com botões diretos para ambas as plataformas.
* **Vitrines Temáticas na Tela Inicial:**
  * *Disponíveis na Amazon & UICLAP (9)*
  * *Série Coronel Reyzig*
  * *Crônicas de Fortaleza & Humor*
  * *Ficção Histórica & Mistério*
  * *Edições Internacionais (Inglês)*
* **Busca Instantânea & Filtros Inteligentes:** Pesquisa por título, subtítulo, personagem ou tema, além de filtros rápidos por categoria e ordenação por ordem alfabética ou menor preço.
* **Modal de Leitura & Zoom na Capa:** Exibição detalhada da obra com ampliação da capa ao toque e leitor de trecho exclusivo com controle de tamanho de fonte (`A-` / `A+`).
* **Sacola de Pedidos Autografados via WhatsApp:** Permite ao leitor selecionar exemplares físicos, informar nome, cidade/CEP e texto para dedicatória, gerando automaticamente o pedido formatado para o WhatsApp oficial do autor: **`(85) 98949-7099`**.
* **Fallback Inteligente de Capas:** Caso alguma imagem da pasta `capas/` ainda não tenha sido enviada ou possua extensão `.jpeg` em vez de `.jpg`, o sistema tenta carregar `.jpeg` automaticamente e, na ausência do arquivo, renderiza uma capa editorial ilustrada em **SVG** com o título e a assinatura **GMENDONÇA BARBOSA**.

---

## 📂 Estrutura de Pastas do Projeto

Para que todas as capas carreguem corretamente no **GitHub Pages**, mantenha a seguinte estrutura no repositório:

```text
/
├── index.html          # Código completo do aplicativo (HTML, CSS/Tailwind, JS e Manifesto PWA)
├── README.md           # Documentação do projeto
└── capas/              # Pasta contendo as 31 imagens oficiais das capas
    ├── A CHAVE DE PEDRA.jpg
    ├── A ILUSÃO DO ÚNICO.jpg
    ├── A MARCHA DOS ESPELHOS.jpg
    ├── A ÚLTIMA CARTADA DE ZULMIRO.jpg
    ├── AS ALVES.jpg
    ├── AS MINAS DE PRATA DE MORIBECA.jpg
    ├── ATAQUE DIGITAL.jpg
    ├── BAR FLÓRIDA.jpg
    ├── CRÔNICAS ARRETADAS.jpg
    ├── CRÔNICAS CHIBATEADAS.jpg
    ├── CRÔNICAS DA CASA BRANCA.jpg
    ├── CRÔNICAS DO BAR DO CHIQUINHO.jpg
    ├── DAY TRADE MANUAL.jpg
    ├── DIGITAL ATTACK.jpg
    ├── MARGARETE.jpg
    ├── O ABISMO DE SANTA ROSA.jpg
    ├── O ARQUITETO DO CAOS.jpg
    ├── O ASTROLÁBIO DE PRATA.jpg
    ├── O CÓDICE DAS SELVAS.jpg
    ├── O CÓDIGO MAUNIER.jpg
    ├── O FEIXE DE COLARES.jpg
    ├── O MISTÉRIO DA GALINHA CHOCA.jpg
    ├── O MORRO DO CASTELO.jpg
    ├── O OFTALMOLOGISTA.jpg
    ├── O OURO DO CORSÁRIO CAVENDISH.jpg
    ├── O PACTO DE SIÃO.jpg
    ├── O QUINTO OCULTO.jpg
    ├── OS DOZE TRABALHOS DE REYZIG.jpg
    ├── THE CODE MAUNIER.jpg
    ├── ULISSES E CIRCE.jpg
    └── ULISSES E CIRCE INGLÊS.jpg
```

---

## 📖 Acervo Catalogado (31 Títulos)

| # | Título da Obra | UICLAP (R$) | Amazon / Kindle (R$) |
| :-: | :--- | :---: | :---: |
| 01 | **A Chave de Pedra** (*As Crônicas do Quinto Oculto — Livro II*) | R$ 32,97 | — |
| 02 | **A Ilusão do Único (Poesias Haycay)** | R$ 33,11 | — |
| 03 | **A Marcha dos Espelhos** (*O Código de Brás Taveira*) | R$ 36,97 | — |
| 04 | **A Última Cartada de Zulmiro** | R$ 32,08 | — |
| 05 | **As Alves** | R$ 37,86 | — |
| 06 | **As Minas de Prata de Moribeca** | R$ 32,97 | — |
| 07 | **Ataque Digital** (*Reyzig em Perigo*) | R$ 37,55 | R$ 25,89 |
| 08 | **Bar Flórida: O Segredo de 62** | R$ 36,97 | — |
| 09 | **Crônicas Arretadas** (*No Bar do Chiquinho*) | R$ 37,40 | — |
| 10 | **Crônicas Chibateadas** | R$ 37,99 | — |
| 11 | **Crônicas da Casa Branca** | R$ 31,64 | — |
| 12 | **Crônicas do Bar do Chiquinho** | R$ 38,63 | — |
| 13 | **Day Trade: Manual** | R$ 32,10 | — |
| 14 | **Digital Attack (Inglês)** | R$ 38,00 | R$ 25,89 |
| 15 | **Margarete** | R$ 37,56 | — |
| 16 | **O Abismo de Santa Rosa** | R$ 36,93 | R$ 14,91 |
| 17 | **O Arquiteto do Caos** | R$ 29,15 | R$ 15,20 |
| 18 | **O Astrolábio de Prata** (*As Crônicas do Quinto Oculto — Livro I*) | R$ 33,56 | — |
| 19 | **O Códice das Selvas** | R$ 32,68 | — |
| 20 | **O Código Maunier** | R$ 32,48 | R$ 25,00 |
| 21 | **O Feixe de Colares** (*A Terceira Via da Operação Prato*) | R$ 36,08 | R$ 14,96 |
| 22 | **O Mistério da Galinha Choca** | R$ 29,79 | R$ 15,20 |
| 23 | **O Morro do Castelo** | R$ 37,41 | — |
| 24 | **O Oftalmologista** | R$ 28,83 | — |
| 25 | **O Ouro do Corsário Cavendish** | R$ 34,45 | — |
| 26 | **O Pacto de Sião** | R$ 45,41 | — |
| 27 | **O Quinto Oculto (Trilogia)** | R$ 66,16 | — |
| 28 | **Os Doze Trabalhos de Reyzig** | R$ 34,60 | — |
| 29 | **The Code Maunier (Inglês)** | R$ 33,27 | R$ 15,99 |
| 30 | **Ulisses e Circe** (*A Ilha de Âmbar e Sal*) | R$ 42,75 | — |
| 31 | **Ulisses e Circe (Inglês)** | R$ 34,90 | R$ 27,55 |

---

## 🚀 Como Hospedar no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `livros`).
2. Envie o arquivo `index.html`, este `README.md` e a pasta `capas/` com as imagens.
3. Acesse **Settings** > **Pages** no menu do repositório.
4. Em **Branch**, selecione **`main`** (pasta `/root`) e clique em **Save**.
5. Aguarde cerca de 2 minutos para que o endereço público `https://<seu-usuario>.github.io/livros/` fique ativo.

---

## 📱 Como Instalar no Celular (PWA)

* **Android (Google Chrome):** Abra o link publicado, toque no menu **`⋮`** (canto superior direito) e selecione **"Adicionar à tela inicial"** ou **"Instalar aplicativo"**.
* **iPhone / iPad (Safari):** Abra o link publicado, toque no ícone de **Compartilhar** (quadrado com seta para cima) e selecione **"Adicionar à Tela de Início"**.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Semântico & PWA Manifest Inline** (ícone e configuração standalone embutidos)
* **Tailwind CSS** (via CDN, com paleta editorial personalizada em Azul Meia-Noite, Dourado e Marfim)
* **Tipografia Google Fonts:** *Playfair Display*, *Cormorant Garamond* e *Plus Jakarta Sans*
* **Phosphor Icons**
* **JavaScript Vanilla (ES6+)** com persistência local (`localStorage`) para a sacola de pedidos

---

## ✒️ Sobre o Autor & Contato Oficial

**GMENDONÇA BARBOSA** é escritor natural de Macau/RN, com trajetória no Rio de Janeiro e radicado em Fortaleza/CE. Licenciado em Letras (Português–Grego) pela UERJ e Coronel R/1 do Exército Brasileiro, é autor de romances históricos, thrillers investigativos, crônicas urbanas e poesia filosófica.

* **Site Oficial:** [sites.google.com/view/gmendoncabarbosa](https://sites.google.com/view/gmendoncabarbosa)
* **WhatsApp para Pedidos e Eventos:** `(85) 98949-7099`