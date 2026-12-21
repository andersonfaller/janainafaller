# Site Janaina Faller

Site de página única publicado pelo GitHub Pages. Veio do template do WordPress
(`site/site-single-page.php`, no repositório `portal-janainafaller`), agora como HTML puro.

## Estrutura

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro. Cada página é um `<div class="page-view">` aberto pelo endereço depois do `#` (ex.: `#workshops`, `#blog`, `#agenda`). |
| `conteudo/blog.json` | Lista de posts do blog (título, data, resumo...). |
| `conteudo/blog/<slug>.md` | Texto de cada post, em Markdown. |
| `conteudo/workshops.json` | Agenda de workshops: turmas com data e workshops gravados. |
| `assets/images/` | Fotos do site (ver "Fotos" abaixo). |
| `.nojekyll` | **Não apagar.** Faz o GitHub Pages entregar os arquivos `.md` como estão, sem convertê-los. |

Endereços das páginas: `#home`, `#diagnostico`, `#manual`, `#workshops`, `#agenda`, `#mentoria`,
`#checklist-360`, `#mapa`, `#treinamentos`, `#espaco-tempo`, `#tempo-no-papel`, `#clube`, `#blog`
e `#blog/<slug>` para cada post.

## Fotos

| Arquivo | Onde aparece | Formato do quadro |
|---|---|---|
| `assets/images/foto_janaina.jpg` | Seção "Quem está por trás", na página inicial | Vertical (4:5) |
| `assets/images/foto_espaco_1.jpg` | Página Espaço-Tempo, à esquerda | Horizontal (16:9) |
| `assets/images/foto_espaco_2.jpg` | Página Espaço-Tempo, à direita | Horizontal (16:9) |

Para trocar uma foto, substitua o arquivo mantendo o nome. A foto é cortada para caber no quadro,
sempre a partir do centro. Se o arquivo não existir, aparece um quadro cinza no lugar.

## Blog

### Publicar um post

1. Crie `conteudo/blog/<slug>.md` com o texto do post.
2. Acrescente o post em `conteudo/blog.json`, dentro de `"posts"`:

```json
{
  "slug": "como-planejar-a-semana",
  "titulo": "Como planejar a semana em 15 minutos",
  "data": "2027-01-10",
  "categoria": "Planejamento",
  "resumo": "Um ritual simples para começar a segunda-feira sabendo o que importa.",
  "imagem": "assets/blog/planejar-semana.jpg"
}
```

| Campo | Obrigatório | Regras |
|---|---|---|
| `slug` | sim | Nome do arquivo `.md` e final do endereço (`#blog/<slug>`). Só letras minúsculas sem acento, números e hífens. |
| `titulo` | sim | Aparece no cartão, no topo do post e na aba do navegador. |
| `data` | não | `AAAA-MM-DD`. Os posts aparecem do mais recente para o mais antigo. |
| `categoria` | não | Texto curto, ex.: `Organização`. |
| `resumo` | não | Uma ou duas frases. Aparece no cartão e abaixo do título do post. |
| `imagem` | não | Capa do post. Coloque o arquivo em `assets/blog/` e use o caminho a partir da raiz do site. |

### Escrever o texto (Markdown)

- Não repita o título no `.md`: ele já vem do `blog.json`.
- Subtítulos com `## `, listas com `- `, destaque com `> `, negrito com `**texto**`.
- Imagens: `![descrição](assets/blog/foto.jpg)` (caminho a partir da raiz do site).
- Links para páginas do site: `[Teste sua Organização Pessoal](#diagnostico)`,
  `[outro post](#blog/outro-slug)`. Links externos abrem em outra aba.

Para tirar um post do ar, remova-o do `blog.json` (e apague o `.md`, se não for mais usar).

## Agenda de workshops

Em `conteudo/workshops.json`:

```json
{
  "turmas": [
    {
      "titulo": "Agenda 360 ao vivo",
      "data": "2027-02-06",
      "horario": "9h às 12h",
      "formato": "presencial",
      "local": "Espaço-Tempo",
      "resumo": "Estruture a sua rotina e saia com a semana planejada.",
      "link": "https://pay.kiwify.com.br/xxxxxxx",
      "texto_botao": "Garantir minha vaga",
      "esgotado": false
    }
  ],
  "gravados": [
    {
      "titulo": "Agenda 360",
      "resumo": "A versão gravada do workshop...",
      "link": "https://pay.kiwify.com.br/0hbRiYK",
      "texto_botao": "Comprar o workshop gravado"
    }
  ]
}
```

**Turmas** (`turmas`):

| Campo | Obrigatório | Regras |
|---|---|---|
| `titulo` | sim | |
| `data` | sim | `AAAA-MM-DD`. Turmas com data passada somem sozinhas; as próximas aparecem da mais perto para a mais longe. |
| `horario` | não | Texto livre, ex.: `19h às 21h`. |
| `formato` | não | `online` ou `presencial`. |
| `local` | não | Ex.: `Espaço-Tempo`, `Google Meet`. |
| `resumo` | não | |
| `link` | não | Link de inscrição ou pagamento. Sem link, o botão abre o WhatsApp com uma mensagem pronta sobre a turma. |
| `texto_botao` | não | Padrão: `Quero me inscrever`. |
| `esgotado` | não | `true` mostra "Turma esgotada" e desativa o botão. |

**Gravados** (`gravados`): `titulo` (obrigatório), `resumo`, `link`, `texto_botao` (padrão: `Quero assistir`).
Aparecem sempre, abaixo das turmas.

Sem nenhuma turma futura, a agenda mostra "Novas turmas em breve" com um botão para o WhatsApp.

## Ver o site no computador

Abrir o `index.html` direto no navegador não carrega o blog nem a agenda (o navegador bloqueia
a leitura de arquivos assim). Rode um servidor local na pasta do repositório:

```bash
python3 -m http.server 8000
```

e abra http://localhost:8000.

## Publicar no GitHub Pages

1. No GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, pasta `/ (root)`.
2. Para usar o domínio próprio (ex.: `janainafaller.com.br`), informe-o em **Settings → Pages → Custom domain**
   e aponte o DNS do domínio para o GitHub Pages.
3. O reCAPTCHA do Teste de Organização Pessoal só funciona nos domínios cadastrados na chave.
   Se o endereço do site mudar, inclua o novo domínio no painel do Google reCAPTCHA.

Depois de publicado, cada alteração enviada para a `main` entra no ar em cerca de um minuto.
