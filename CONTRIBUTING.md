# Como contribuir com o catálogo

Toda alteração passa por Pull Request. Não há formulário de envio nem coleta automática: uma pessoa confere as informações e as fontes de cada modelo antes do merge.

## Passo a passo

1. Crie um fork do repositório e uma branch a partir de `main`.
2. Adicione ou edite `models/<pasta-da-marca>/<slug>.json` (veja [Nomes e pastas](#nomes-e-pastas)).
3. Preencha os campos seguindo [Campos de um modelo](#campos-de-um-modelo). Dado desconhecido é `null`; não estime nem copie de outra versão do modelo.
4. Rode `bun install` uma vez e depois `bun run validar`. Corrija o que ele apontar: a mensagem diz o arquivo, o campo e o que mudar.
5. Abra o Pull Request para `main` com o nome do modelo e os links usados na descrição.
6. Espere o CI verde e a revisão humana. Depois do merge, o site busca o catálogo novo sozinho e passa a mostrar o modelo assim que o build dele passa.

Pela interface do GitHub, os passos 1 a 3 cabem em **Add file → Create new file** no seu fork; a validação roda no Pull Request do mesmo jeito.

## Nomes e pastas

- **Pasta da marca:** o nome comercial sem acento, espaço nem hífen, em minúsculas (`Two Dogs` → `twodogs`, `Caloi` → `caloi`).
- **Slug:** letras minúsculas, números e hífens (`strada-my20`). O arquivo se chama `<slug>.json`.
- **Id do modelo:** `<pasta-da-marca>/<slug>`, como `caloi/strada-my20`. É o id usado em `comparisons.json` e no endereço do site.
- **Foto:** `imagem.arquivo` é sempre `<pasta-da-marca>/<slug>.webp`, o mesmo nome do modelo.

## Campos de um modelo

O contrato completo está em [`schemas/bike.schema.json`](schemas/bike.schema.json). Campos fora do schema são recusados.

| Campo | Obrigatório | O que vai |
| --- | --- | --- |
| `marca`, `modelo` | sim | Texto, como aparece no fabricante |
| `ano` | sim | Ano-modelo de 2000 a 2100, ou `null` |
| `slug` | sim | Igual ao nome do arquivo |
| `categoria` | sim | `mtb`, `urbana`, `speed`, `gravel`, `ebike` ou `infantil` |
| `url_fabricante` | sim | Página do modelo no fabricante, ou `null` |
| `preco_sugerido_brl` | sim | Média ponderada em reais: `(2 × preço do fabricante + média dos marketplaces) ÷ 3`, arredondada na dezena; sem preço no fabricante, usa só a média dos marketplaces; sem preço em lugar nenhum, `null` |
| `atualizado_em` | sim | Data da última verificação, `AAAA-MM-DD`, não futura |
| `quadro` | sim | `material`, `tamanhos`, `aro`, `pneu_largura`, `suspensao`, `curso_mm` (cada um pode ser `null`) |
| `componentes` | sim | `grupo`, `velocidades`, `tipo_freio`, `peso_kg`, `carga_max_kg` (cada um pode ser `null`) |
| `ebike` | sim | `null` em bike sem motor; o bloco completo em `categoria: "ebike"` |
| `fontes` | sim | Ao menos uma: `url`, `tipo` (`fabricante`, `loja` ou `review`) e `acessado_em` |
| `imagem` | não | `arquivo` e `fonte_url`, preenchidos pelo mantenedor quando a foto é publicada (veja [Foto do modelo](#foto-do-modelo)) |
| `links_compra` | não | Lista de `{ "url": ... }` (veja [Link de compra](#link-de-compra)) |

### Exemplo completo

Os exemplos abaixo também estão em [`tests/fixtures/valido/`](tests/fixtures/valido/), e o teste do validador confere que eles passam. `fabricante.example` e `loja.example` são domínios reservados para documentação: use as URLs reais do modelo.

```json
{
  "marca": "Exemplo",
  "modelo": "Trilha 29",
  "ano": 2026,
  "slug": "exemplo-trilha-29",
  "categoria": "mtb",
  "url_fabricante": "https://fabricante.example/bikes/trilha-29",
  "preco_sugerido_brl": 4990,
  "atualizado_em": "2026-11-09",
  "quadro": {
    "material": "Alumínio",
    "tamanhos": ["P", "M", "G"],
    "aro": "29",
    "pneu_largura": "2.4",
    "suspensao": "hardtail",
    "curso_mm": 100
  },
  "componentes": {
    "grupo": "Shimano Cues 1x10",
    "velocidades": 10,
    "tipo_freio": "Disco hidráulico",
    "peso_kg": null,
    "carga_max_kg": 120
  },
  "ebike": null,
  "fontes": [
    {
      "url": "https://fabricante.example/bikes/trilha-29",
      "tipo": "fabricante",
      "acessado_em": "2026-11-09"
    }
  ],
  "imagem": {
    "arquivo": "exemplo/exemplo-trilha-29.webp",
    "fonte_url": "https://fabricante.example/bikes/trilha-29"
  },
  "links_compra": [
    { "url": "https://loja.example/produto/trilha-29" }
  ]
}
```

Numa e-bike, `categoria` é `"ebike"` e o bloco `ebike` traz todos os campos abaixo, com `null` nos desconhecidos, inclusive nos booleanos:

```json
"ebike": {
  "motor_tipo": "Cubo traseiro",
  "potencia_w": 350,
  "potencia_pico_w": 750,
  "torque_nm": null,
  "bateria_wh": 748.8,
  "tensao_v": 48,
  "bateria_ah": 15.6,
  "bateria_removivel": true,
  "tempo_recarga_h": 6,
  "autonomia_declarada_km": 60,
  "acelerador": false,
  "assistencia_so_com_pedal": true,
  "sensor_assistencia": "cadencia",
  "vel_max_kmh": 25,
  "vel_destravada_kmh": null,
  "largura_cm": null,
  "entre_eixos_cm": null,
  "garantia_bateria_meses": 12,
  "garantia_motor_meses": 24
}
```

- `potencia_w` é a potência nominal do motor, a que a Resolução Contran 996/2023 limita. Se a página da bike nomeia o motor, mas só dá a potência de pico (como os 600 W do Shimano EP8) ou não dá potência nenhuma, use a nominal que o fabricante do motor publica, com a página dele em `fontes`. Se ele não publicar, use `null`: a potência de pico vai em `potencia_pico_w`, nunca aqui.
- `potencia_pico_w` só entra quando o fabricante chama o número de pico ou de potência máxima. Se a página diz só "1.000 W", sem dizer qual é, o campo fica `null`. O pico não muda a classe Contran, que olha a potência nominal.
- `tensao_v` e `bateria_ah` são a tensão e a carga nominais da bateria. Quando a ficha da bateria traz também a capacidade "rated", fique com a nominal, que é a que fecha com o Wh do nome: na Shimano BT-E8036, de 630 Wh, são 36 V × 17,5 Ah. Se a bike sai de fábrica com duas baterias da mesma tensão, some a carga das duas e confira com o Wh total. Com tensões diferentes, use `null` nos dois campos.
- Com `tensao_v`, `bateria_ah` e `bateria_wh` preenchidos, a validação multiplica tensão por carga e recusa a ficha quando o resultado foge mais de 5% do Wh. Nesse caso, confira os três números na página do fabricante e use `null` no que não fechar.
- `tempo_recarga_h` é o tempo da carga completa, em horas (`2.5` para 2 h 30 min). Se o fabricante der uma faixa, como "4 a 6 horas", vale o maior valor.
- `garantia_bateria_meses` e `garantia_motor_meses` são os prazos que o fabricante declara, em meses inteiros: 2 anos são `24`. Garantia única para a bike inteira vale nos dois campos. A garantia do quadro não entra.
- `assistencia_so_com_pedal` só é `true` quando uma fonte diz que o motor assiste exclusivamente durante a pedalada. A falta de acelerador na página da bike não prova isso.
- A documentação oficial do fabricante do motor também serve de fonte para `acelerador` e `assistencia_so_com_pedal` quando diz que o sistema só assiste enquanto se pedala, ou que ele não tem acelerador e que a força do motor acompanha a força nos pedais (é o que a Shimano escreve sobre o EP6 e o EP8). Nesse caso, a bike recebe `acelerador: false` e `assistencia_so_com_pedal: true`, com essa página em `fontes` e `tipo` `"fabricante"`, a menos que a página da bike mostre um acelerador. O modo de assistência a pé, que move a bike até 6 km/h sem pedalar, não muda a resposta, porque o § 4º do art. 2º da resolução o permite na bicicleta elétrica. O recurso que segura a assistência por um instante depois da pedalada, como o Extended Boost da Bosch e o assist carry over da Shimano, também não muda. Sem essa documentação, vale o que a página da bike disser.
- `sensor_assistencia` é `"torque"` quando a fonte diz que o sensor mede a força no pedal, e `"cadencia"` quando diz que ele só percebe o giro do pedal. "Sensor PAS" ou "pedal assistido" sem dizer qual é ficam `null`: os dois tipos se chamam PAS. Quando a página da bike nomeia o motor e não o sensor, vale a documentação do fabricante do motor (a Shimano e a Bosch dizem qual sensor cada sistema usa), com a página dele em `fontes`.
- `bateria_removivel` é `true` quando a fonte diz que a bateria sai da bike para carregar, e `false` quando diz que ela é fixa. Bateria "integrada ao quadro" não basta para `false`: muitas integradas saem com chave.
- `vel_max_kmh` é a velocidade máxima com motor declarada pelo fabricante: a maior entre acelerador e assistência, a velocidade máxima de fabricação da Resolução Contran 996/2023. Numa bike com acelerador, se a fonte só informar até onde vai a assistência, use `null`. Se o fabricante vende a bike limitada e anuncia um modo destravado ("32 km/h padrão, 45 km/h destravada"), `vel_max_kmh` é a velocidade de fábrica e a outra vai em `vel_destravada_kmh`.
- `vel_destravada_kmh` é a velocidade que o próprio fabricante anuncia com o limitador de fábrica desligado, sempre maior que `vel_max_kmh`. Relato de dono, loja ou vídeo ensinando a destravar não conta. Sem anúncio do fabricante, `null`.

## Regras editoriais

- PT-BR nos textos e BRL nos preços.
- `preco_sugerido_brl` é a média ponderada entre o preço do fabricante (peso 2) e a média dos preços nos marketplaces (peso 1), arredondada na dezena. Sem preço no fabricante, vale só a média dos marketplaces; sem preço em lugar nenhum, use `null`, nunca estime.
- `autonomia_declarada_km` guarda só o valor declarado, nunca uma medição.
- Não use `0`, texto vazio ou lista vazia para dado desconhecido: use `null`.
- Quando duas fontes do fabricante dão valores diferentes, vale a mais específica do modelo: a página ou a ficha técnica dele vence o manual genérico da linha e o bloco de texto que se repete igual nas páginas de vários modelos. Entre duas fontes do próprio modelo, vale a que bate com o resto dela (a bateria cujo Wh confere com a tensão e a carga que ela mesma declara, o torque que aparece igual em todas as seções da página). Sem desempate, use `null` e conte a divergência no Pull Request.
- Em `fontes`, `tipo` diz quem publicou: `fabricante` só para o site, o manual ou a ficha da marca (ou do fabricante do motor), `loja` para página de venda e `review` para teste publicado. Reclamação, fórum e rede social não entram como fonte.
- `ebike.bateria_wh` pode ser calculado quando a fonte dá tensão e carga (48 V × 15,6 Ah = 748,8 Wh). Nenhum outro valor é calculado ou estimado, exceto `preco_sugerido_brl` (média ponderada, veja acima) e `ebike.bateria_ah` de bike com duas baterias de fábrica (a soma das duas).
- O catálogo aceita só bicicletas completas: quadro avulso, scooter e triciclo ficam de fora.
- `categoria` é `infantil` para bikes sem motor de aro até 20 ou balance, exceto as dobráveis. E-bike continua `ebike`, mesmo com aro pequeno.
- `quadro.pneu_largura` vai como o fabricante escreve: em polegadas sem aspas (`"2.4"`, `"4.0"`) ou em milímetros (`"38mm"`), e com a barra quando muda com o tamanho (`"2.25/2.4"`). Não converta uma unidade na outra. Num pneu `700x38c`, a largura é `"38mm"`. Se o pneu da frente e o de trás tiverem larguras diferentes, use `null`: a barra é só para a largura que muda com o tamanho do quadro.
- `componentes.carga_max_kg` é o peso máximo que o fabricante aceita, ciclista e carga juntos. Se a fonte só der a carga do bagageiro, ou o peso total com a bike incluída, use `null`: tirar o peso da bike seria um valor calculado.
- `quadro.tamanhos` lista os tamanhos do modelo com os rótulos que o fabricante usa na ficha dele (`"MG"`, `"XG"`, `"GG"`), sem padronizar entre marcas. Não use a tabela de tamanhos genérica da família, que costuma trazer tamanhos e rótulos de outros modelos, nem o seletor da loja, que mostra só o que está em estoque.
- `quadro.aro` vai em polegadas (`"29"`, `"27.5"`, `"27.5/29"` quando muda com o tamanho) ou `"700c"`.
- A classe Contran, o preço por Wh e o aviso de preço antigo são calculados pelo site. Não entram no JSON.

## Foto do modelo

Cada modelo pode ter uma foto lateral. Sem ela, o site mostra a silhueta da categoria.

As fotos não entram neste repositório: os direitos são dos fabricantes e das lojas, e o mantenedor guarda os arquivos e os publica no site com crédito. Por isso, não envie imagem no Pull Request. Para sugerir uma foto, cite na descrição do PR (ou numa issue) a página do fabricante ou de uma loja que já esteja nas `fontes` do modelo. Prefira a vista lateral, com a bike inteira e fundo liso, sem foto de ambiente, vista em 3/4 ou selo por cima.

Quando a foto é publicada, o mantenedor acrescenta ao JSON o caminho dela e a página de onde ela veio, que vira o crédito "Foto: <marca>" no site:

```json
"imagem": {
  "arquivo": "caloi/strada-my20.webp",
  "fonte_url": "https://fabricante.example/modelo"
}
```

A validação confere o formato do caminho, que precisa repetir a pasta da marca e o slug do modelo, e se a `fonte_url` é uma URL limpa.

## Link de compra

`links_compra` lista páginas de loja que vendem o modelo. A URL vai limpa: a página do produto como aparece no navegador, sem rastreio nem afiliado.

```json
"links_compra": [
  { "url": "https://www.amazon.com.br/dp/B0EXEMPLO1" }
]
```

A validação recusa:

- parâmetros `utm_*`, `tag`, `ref`, `matt_*` e `partner_id`;
- links encurtados (`amzn.to`, `a.co`, `shope.ee`, `s.shopee.com.br`, `mercadolivre.com/sec/...`);
- URLs de `magazinevoce.com.br`; use o mesmo produto em `magazineluiza.com.br`.

Parâmetros que identificam o produto, como cor, variante ou `seller_id`, podem ficar. A regra vale também para `url_fabricante`, `fontes`, `imagem.fonte_url` e os links das dicas.

**Por que a URL vai limpa:** um link copiado de loja costuma trazer o afiliado de quem compartilhou, e a comissão iria para outra pessoa sem ninguém perceber. O site do Catraca acrescenta os próprios parâmetros só na hora de montar o link, sempre com o rótulo "link de afiliado", e quem prefere pode ligar o "link limpo" na ficha. A explicação para quem visita está na página [Políticas](https://catraca.bike/politicas/).

## Dica de acessório

Uma dica por arquivo, em `acessorios/<slug>.json`, no formato de [`schemas/dica.schema.json`](schemas/dica.schema.json). Cada dica fala de um produto só, e os links levam a esse produto em lojas diferentes.

- `marca` e `modelo`: o nome como a marca o escreve, sem repetir a marca no modelo. Número e unidade vão separados (`18 L`, `600 ml`). Produto sem nome de modelo leva o tipo em minúsculas, como `alforje 27 L`.
- `categoria`: `capacete`, `luz`, `cadeado`, `bomba`, `ferramenta`, `bolsa` (inclui alforje e mochila de bike), `computador` (computador de bordo, GPS e sensores), `conforto` (manopla, selim, canote e fita) ou `outro`.
- `subcategoria`: a prateleira dentro da categoria, obrigatória em quatro delas. Em `luz`, `farol` ou `lanterna-traseira`. Em `bolsa`, `carga` (mochila, alforje e bolsa de quadro grande, para o trabalho e as compras) ou `kit-do-pedal` (a bolsa pequena da câmara, da ferramenta e da chave). Em `computador`, `computador-de-bordo` ou `sensor`. Em `conforto`, `manopla`, `selim`, `canote` ou `fita`. Nas outras categorias, o campo fica de fora.
- `papel` (opcional): o selo da dica na prateleira. `primeira-escolha` vale para uma dica só por prateleira; os outros são `feito-no-brasil` e `para-ebike`. Não existe selo de preço. Use só quando o resumo sustenta o selo.
- `resumo`: a primeira frase diz o que é o produto e por que vale a pena, em até 120 caracteres, e o site a mostra em destaque. As frases seguintes trazem a ressalva ou o elogio específico de quem usa. Sem preço e sem comparar preço com outra dica: nada de "barato", "custa menos", "em conta" nem "R$". Não abra frase com a origem ("No r/cycling, ...", "É dos mais citados no r/..."): o topo da página de acessórios já diz que o relato de quem usa leva à conversa no Reddit, e a fonte de cada relato vai no campo `relatos`. Atribuição só entra no texto quando ela mantém o relato honesto, como "um dono conta que...", para um relato isolado. Afirmação específica sem conversa para linkar sai do texto ou fica no que dá para sustentar sem o link.
- `relatos` (opcional): de uma a três conversas do Reddit em que a dica se apoia, cada uma como `{ "url": "...", "subreddit": "r/cycling" }`. A URL é a da conversa, `https://www.reddit.com/r/<subreddit>/comments/<id>/`, com ou sem o título e sem parâmetro (nada de `?context=3` nem `#comentário`). O `subreddit` tem de ser o da própria URL. Só entra a conversa que você leu e que sustenta o que o resumo diz.
- `ficha` (opcional): até duas linhas de rótulo e valor, conferidas na página do produto. Use os rótulos da prateleira, para as dicas lado a lado se compararem: `Certificação` e `MIPS` no capacete; `Brilho` e `Recarga` na luz; `Tipo` e `Pressão máxima` na bomba; `Onde vai` e `Capacidade` na bolsa; `Tela` e `Navegação` no computador de bordo; `Mede` e `Conexão` no sensor; `Tamanho` e `Bar end` na manopla; `Largura` e `Canal` no selim; `Curso` e `Diâmetro` no canote; `Material` e `Espessura` na fita. O rótulo tem até 16 caracteres e o valor, até 28. Valor desconhecido é `null`. Quando a página do produto não confirma a linha padrão da prateleira (a certificação de um capacete, por exemplo), troque-a por outra linha que a página confirme, para a dica não parecer a única sem a certificação.
- `imagem` (opcional): `{ "arquivo": "acessorios/<slug>.webp", "fonte_url": "<página de onde a foto veio>" }`. Não envie a imagem: cite a página do produto no Pull Request, e o mantenedor enquadra e publica a foto.
- `links`: a URL limpa do produto, como nos modelos. Sem link, use `null`.

```json
{
  "marca": "Marca Exemplo",
  "modelo": "luz traseira recarregável",
  "slug": "exemplo-luz-traseira",
  "categoria": "luz",
  "subcategoria": "lanterna-traseira",
  "resumo": "Deixa a bike visível de trás à noite e com chuva. Prefira as que piscam e carregam por USB.",
  "ficha": [
    { "rotulo": "Brilho", "valor": null },
    { "rotulo": "Recarga", "valor": "USB" }
  ],
  "relatos": [
    { "url": "https://www.reddit.com/r/cycling/comments/abc123/luz_traseira/", "subreddit": "r/cycling" }
  ],
  "links": [
    { "url": "https://loja.example/produto/luz-traseira", "rotulo": "Loja Exemplo" }
  ],
  "atualizado_em": "2026-11-09"
}
```

## Comparações prontas

`comparisons.json` lista pares de modelos que ganham uma página própria no site (`/comparar/<a>-vs-<b>/`). Qualquer par já pode ser comparado no site; a lista existe para não gerar uma página para cada combinação.

```json
[
  { "a": "caloi/explorer-sport-2026", "b": "oggi/hacker-sport" }
]
```

A validação recusa id que não existe em `models/`, par repetido (em qualquer ordem) e par de um modelo com ele mesmo.

## Mudar o contrato

Os arquivos de `schemas/` são gerados a partir do contrato que o site usa, para os dois nunca divergirem. Para propor um campo novo ou uma regra diferente, abra uma issue explicando o caso; a mudança chega aqui como um Pull Request que atualiza os schemas e os dados juntos.
