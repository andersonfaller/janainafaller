@README.md

## Ao editar o conteúdo

- Blog e agenda são editados só em `conteudo/` (formato no README acima); o `index.html` não precisa mudar para isso.
- Datas sempre no formato `AAAA-MM-DD`.
- Não invente datas, horários, locais, links de pagamento ou preços: pergunte.
- Depois de mexer em um JSON, confira se ele continua válido:
  `python3 -m json.tool conteudo/blog.json > /dev/null && python3 -m json.tool conteudo/workshops.json > /dev/null`
- Todo post do `blog.json` precisa ter o seu `conteudo/blog/<slug>.md`, e vice-versa.
- Não apague o arquivo `.nojekyll`.
