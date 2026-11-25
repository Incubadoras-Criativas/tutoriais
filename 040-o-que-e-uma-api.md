# 040 — O que é uma API

> **Neste capítulo:** você vai entender o que é uma **API**, como um programa pede informações a outro pela internet e o que vem de volta. Depois, vai **espiar** os pedidos que um site de verdade faz, com o DevTools do navegador, e **fazer os seus próprios pedidos** pelo terminal, com o `curl`. O site que vamos investigar é o **CulturaEduca**, de onde o Território Inteligente vai buscar os equipamentos públicos (bibliotecas, escolas, unidades de saúde...) em volta de cada academia.

**Tempo estimado:** 1 aula para a teoria e o DevTools; 1 aula para o `curl`.

---

## Antes de começar

- [ ] Você terminou o capítulo **035**
- [ ] Você lembra do **restaurante** do capítulo 035: a cozinha é o servidor, e quem faz os pedidos são os clientes

---

## Parte 1 — O que é uma API

No capítulo 035, o PostgreSQL era a **cozinha** de um restaurante, e o Rails, o `psql` e o pgAdmin eram os **clientes** fazendo pedidos. Mas, num restaurante de verdade, o cliente não entra na cozinha. Ele pede ao **garçom**, a partir do **cardápio**.

Uma **API** (do inglês *Application Programming Interface*, ou "interface de programação de aplicações") é o garçom e o cardápio de um sistema:

- O **cardápio** é a lista do que se pode pedir: "os equipamentos culturais desta região", "os dados deste coletivo", "a previsão do tempo para Ceilândia".
- O **garçom** leva o pedido até a cozinha e traz a resposta.
- A **cozinha** é o sistema por dentro: o banco de dados, as regras, o código. Quem pede **não vê** a cozinha, e não precisa saber como ela funciona.

A diferença para um site comum é **para quem** a resposta é feita. Um site responde com uma página bonita, para uma **pessoa** ler. Uma API responde com **dados puros**, organizados, para um **programa** ler e usar como quiser.

> 💡 O Território Inteligente vai ser cliente de uma API. Ele vai pedir ao CulturaEduca: *"quais equipamentos públicos existem perto desta academia?"*. Com a resposta, ele desenha os pinos no mapa. O CulturaEduca continua cuidando dos dados dele; o Território Inteligente só pede e mostra.

---

## Parte 2 — Para que serve

Você usa APIs o tempo todo, sem ver:

- O **aplicativo do ônibus** pergunta à API da empresa de transporte onde está cada ônibus agora.
- A **previsão do tempo** no celular vem da API de um serviço de meteorologia.
- O **login com Google** do Território Inteligente é uma conversa entre o nosso site e a API do Google.
- O **mapa** do próprio Território Inteligente pede as imagens das ruas à API do OpenStreetMap, pedaço por pedaço, enquanto você arrasta.

As APIs permitem que sistemas diferentes, feitos por pessoas diferentes, em linguagens diferentes, **conversem**. O CulturaEduca é feito em JavaScript (Node.js); o Território Inteligente, em Ruby. Os dois nunca precisam saber disso: eles combinam só **o formato do pedido e da resposta**.

---

## Parte 3 — Como funciona

### 3.1 O pedido

Um pedido a uma API é um **endereço da web**, como os que você digita no navegador. Ele tem partes, e cada uma diz uma coisa:

```
https://api.exemplo.org/equipamentos?cidade=Ceilandia&limite=10
└─┬──┘ └──────┬──────┘└─────┬─────┘└───────────┬────────────┘
protocolo   servidor     caminho          parâmetros
```

| Parte | O que diz | No restaurante |
| --- | --- | --- |
| **Protocolo** (`https`) | Como a conversa acontece. O `s` quer dizer que ela é protegida | O restaurante |
| **Servidor** (`api.exemplo.org`) | Qual sistema vai atender | Qual restaurante |
| **Caminho** (`/equipamentos`) | O que se quer | O prato do cardápio |
| **Parâmetros** (depois do `?`) | Os detalhes do pedido, no formato `nome=valor`, separados por `&` | "Sem cebola, para dois" |

Todo pedido também tem um **verbo**, que diz o que se quer fazer. O mais comum é o **GET**, que quer dizer *"me mostre"*: só lê, não muda nada. É o único que vamos usar: o Território Inteligente só vai **ler** os dados do CulturaEduca, nunca alterar.

> Existem outros verbos: o **POST** cria algo, o **PATCH** altera, o **DELETE** apaga. Você já usou todos eles sem saber: quando cadastra uma academia, o formulário envia um POST; quando remove uma foto da galeria, um DELETE.

### 3.2 A resposta

A resposta tem duas partes.

**O código de situação**, um número de três dígitos que diz se deu certo:

| Código | Quer dizer | No restaurante |
| --- | --- | --- |
| **200** | Deu certo, e a resposta está aqui | O prato chegou |
| **404** | Não existe o que você pediu | "Esse prato não está no cardápio" |
| **500** | Deu um problema do lado do servidor | "A cozinha pegou fogo" |

Os que começam com **2** são sucesso. Com **4**, o problema está no pedido (quem pediu errou). Com **5**, o problema está no servidor (quem atende errou).

**O conteúdo**, quase sempre num formato chamado **JSON**. O JSON organiza os dados em pares de **nome e valor**, entre chaves `{ }`, e em **listas**, entre colchetes `[ ]`. Um exemplo ilustrativo:

```json
{
  "total": 2,
  "equipamentos": [
    { "nome": "Biblioteca Pública", "tipo": "biblioteca", "latitude": -15.8166, "longitude": -48.1060 },
    { "nome": "Ponto de Cultura", "tipo": "coletivo", "latitude": -15.8201, "longitude": -48.1102 }
  ]
}
```

Repare que dá para ler, mesmo sem saber programar: há um total, e uma lista de equipamentos, cada um com nome, tipo e localização. É essa a ideia do JSON: **organizado para o programa, legível para a pessoa**.

> 🕵️ **Pensamento hacker:** você já viu JSON neste curso. No 1º trimestre, nas aulas de dados com Python, e no Território Inteligente, nos pontos do mapa da ficha da academia (o `data-mapa-pontos-value`). Abra a ficha de uma academia, clique com o botão direito → **Inspecionar**, e procure esse atributo: é uma lista em JSON.

---

## Parte 4 — As responsabilidades de quem pede

Usar a API de alguém é ser cliente de um restaurante que **não é seu**: dá para pedir, mas cada pedido dá trabalho a uma cozinha que outras pessoas mantêm. Duas regras de convivência:

### 4.1 Não sobrecarregar a cozinha

Cada pedido dá trabalho ao servidor do outro. Se o Território Inteligente perguntasse ao CulturaEduca, **a cada visita** à ficha de uma academia, quais equipamentos existem em volta, seriam centenas de pedidos repetidos por dia, com a mesma resposta: os equipamentos de um bairro mudam pouco.

A solução é **anotar a resposta e reaproveitar** por um tempo. Isso se chama **cache**.

Pense no horário de funcionamento do posto de saúde do bairro. Você liga uma vez, pergunta, e **anota num bilhete na geladeira**. Quando alguém da família pergunta "até que horas o posto abre?", você olha o bilhete, sem ligar de novo. Mas horários mudam, então, de tempos em tempos, você liga outra vez e troca o bilhete.

O cache funciona igual:

- **o bilhete** é a resposta guardada;
- **olhar a geladeira** é reaproveitar a resposta, sem incomodar ninguém;
- **ligar de novo de tempos em tempos** é a **validade** do cache: depois de um prazo, a resposta é considerada velha, e o pedido é feito de novo.

Quem guarda o bilhete é **quem pergunta**, e não quem responde. Vamos construir esse cache no Território Inteligente.

### 4.2 Cuidar dos dados das pessoas

O CulturaEduca guarda informações sobre **coletivos e equipamentos culturais**, mas também sobre **pessoas**. Mesmo quando uma API devolve dados que dizem respeito a pessoas, quem pede tem a responsabilidade de **não expor** o que não deve. O Território Inteligente vai mostrar no mapa **só equipamentos e coletivos públicos**, nunca a localização de pessoas.

É a mesma regra que você já viu na galeria de fotos (o termo de consentimento) e na política de privacidade do Território Inteligente: a **LGPD**, a Lei Geral de Proteção de Dados, vale também para os dados que vêm de fora.

---

## Parte 5 — Espiando os pedidos de um site: o DevTools

Todo navegador tem uma ferramenta escondida para quem desenvolve: o **DevTools** (*ferramentas do desenvolvedor*). Uma das abas dele, a **Rede**, mostra **cada pedido** que a página faz, e a resposta de cada um. É como ficar ao lado do garçom, anotando tudo o que ele leva e traz da cozinha.

Vamos usá-la para descobrir **como o mapa do CulturaEduca consegue os seus pontos**.

### 5.1 Abrindo a aba Rede

1. Abra [culturaeduca.cc/mapa](https://culturaeduca.cc/mapa) no Chrome ou no Firefox.
2. Aperte **F12** (ou botão direito → **Inspecionar**).
3. Clique na aba **Rede** (em inglês, **Network**).
4. Aperte **F5** para recarregar a página com a aba aberta. A lista começa a se encher.

São centenas de pedidos: páginas, estilos, código, fontes, imagens. Para achar o que interessa, use os **filtros** na barra de cima:

| Filtro | O que mostra |
| --- | --- |
| **Fetch/XHR** | Pedidos de **dados**, feitos pelo código da página. É aqui que costumam estar as APIs |
| **Img** | Imagens |
| **Todos** (*All*) | Tudo |

Deixe em **Fetch/XHR**. Clique no ícone 🚫 (**Limpar**) para começar do zero.

### 5.2 A primeira surpresa: arrastar o mapa não pede dados

Arraste o mapa de São Paulo até Ceilândia, aproxime, afaste. Repare: **nenhum pedido novo aparece** em Fetch/XHR.

Agora troque o filtro para **Img** e arraste de novo. Agora sim, chovem pedidos. São as **telhas** (*tiles*) do mapa: o fundo com as ruas é um mosaico de pequenas **imagens** quadradas, pedidas pedaço por pedaço conforme você arrasta. É o mesmo que acontece no mapa do Território Inteligente.

> 💡 O filtro decide o que você enxerga. "Não apareceu nada" pode querer dizer "não aconteceu nada" ou "estou olhando no lugar errado".

### 5.3 Ligando as camadas: o código 304

Volte para **Fetch/XHR**, limpe a lista e abra o menu de camadas do mapa (o ícone 🗺️, no canto de baixo). Marque **Cultura → Bibliotecas**.

Aparecem poucos pedidos, como `bases`. Repare na coluna **Status**: em vez de **200**, pode aparecer **304**.

O **304** quer dizer *"não mudou desde a última vez"*. O navegador já tinha essa resposta guardada e perguntou ao servidor só se ela ainda valia. O servidor respondeu "vale", sem mandar tudo de novo. É o **bilhete na geladeira** da Parte 4, só que guardado pelo próprio navegador.

### 5.4 Os pontos são figuras

Com Bibliotecas marcada, **milhares** de pontos amarelos surgem no mapa, mas em Fetch/XHR não apareceu nenhuma lista com milhares de bibliotecas. De onde vieram os pontos?

Troque para **Img** e arraste o mapa um pouco. Procure pedidos com `wms` e `REQUEST=GetMap` no nome.

Os pontos chegam **desenhados**: um servidor de mapas chamado **Geoserver** pinta os pontos numa imagem transparente, e o navegador a coloca por cima do mapa de fundo. Esse jeito de servir mapas se chama **WMS** (*Web Map Service*, "serviço de mapas pela web").

### 5.5 Clicando num ponto: o `GetFeatureInfo`

Uma imagem não tem nome nem endereço. Então, como o CulturaEduca mostra o nome da biblioteca quando você clica nela?

Volte para **Fetch/XHR**, limpe a lista e **clique num ponto amarelo**. Aparece o balão com o nome, e também pedidos que começam com `wms?REQUEST=GetFeatureInfo`. Clique num deles. À direita, na aba **Cabeçalhos** (*Headers*), está o endereço completo (*Request URL*):

```
https://geoserver.culturaeduca.cc/geoserver/wms?REQUEST=GetFeatureInfo&SERVICE=WMS&...
  &LAYERS=culturaeduca:eq_bibliotecas_2023&QUERY_LAYERS=culturaeduca:eq_bibliotecas_2023
  &INFO_FORMAT=application/json&X=406&Y=356&...
```

Lendo os parâmetros, como na Parte 3:

| Parâmetro | Valor | O que diz |
| --- | --- | --- |
| `SERVICE` | `WMS` | O serviço de mapas em imagem |
| `REQUEST` | `GetFeatureInfo` | "O que existe **neste ponto da imagem**?" |
| `LAYERS`, `QUERY_LAYERS` | `culturaeduca:eq_bibliotecas_2023` | Em qual **camada** procurar |
| `INFO_FORMAT` | `application/json` | Quero a resposta em JSON |
| `X`, `Y` | `406`, `356` | O **pixel** onde a pessoa clicou |
| `WIDTH`, `HEIGHT`, `BBOX` | ... | O tamanho da tela e a região que ela mostra, para o Geoserver saber onde fica aquele pixel no mundo |

Agora abra a aba **Visualização** (*Preview*). Esta é a resposta (resumida):

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [-48.1187, -15.8118]
      },
      "properties": {
        "nome": "Biblioteca Pública de Ceilândia Carlos Drummond de Andrade",
        "logradouro": "QNN 13",
        "complemento": "Ao lado da estação de Metrô",
        "bairro": "Ceilândia",
        "uf": "DF",
        "location_t": "APPROXIMATE",
        "fonte_geo": "Google 2025",
        "latitude": -15.8118311,
        "longitude": -48.1186868
      }
    }
  ]
}
```

Esse JSON tem um formato com nome próprio: **GeoJSON**, o padrão para dados de mapa. Uma coleção (`FeatureCollection`) com uma lista de lugares (`features`); cada lugar tem uma **geometria** (onde está) e **propriedades** (o que é).

Três coisas para reparar com atenção:

1. **A ordem das coordenadas.** Em `"coordinates": [-48.1187, -15.8118]`, o primeiro número é a **longitude**, e o segundo, a **latitude**. O GeoJSON usa **[longitude, latitude]**. O Leaflet, e o mapa do Território Inteligente, usam o contrário: **[latitude, longitude]**. Trocar a ordem é o erro mais comum de quem trabalha com mapas, e manda a biblioteca de Ceilândia para o meio do oceano.
2. **`"location_t": "APPROXIMATE"`, `"fonte_geo": "Google 2025"`.** A posição foi **estimada** a partir do endereço, não medida no local. Todo dado tem uma origem, e vale saber qual é antes de confiar nele.
3. **Os dados são do equipamento, não de pessoas.** Nome, endereço, telefone da instituição. É esse tipo de dado que vamos mostrar.

### 5.6 Foto ou lista?

O Geoserver fala dois "idiomas" de mapa:

| Serviço | O que devolve | Analogia |
| --- | --- | --- |
| **WMS** (*Web Map Service*) | Uma **imagem** dos pontos, pronta para pôr em cima do mapa | Uma **foto** da vizinhança: dá para ver, mas não para listar o que tem nela |
| **WFS** (*Web Feature Service*) | Os **dados** dos pontos, em JSON | A **lista de endereços** da vizinhança |

O CulturaEduca usa a **foto** para mostrar, e o `GetFeatureInfo` para responder ao clique. O Território Inteligente precisa da **lista**: *"quais equipamentos existem em volta desta academia?"*. Para isso, vamos falar direto com o **WFS**, e não pelo navegador: pelo terminal.

---

## Parte 6 — Fazendo os seus próprios pedidos: o `curl`

O **`curl`** é um programa de terminal que faz pedidos pela web. Ele é o navegador sem a parte bonita: pede, recebe e mostra o que veio, como texto. Junto com ele vamos usar o **`jq`**, que lê JSON e mostra só a parte que interessa.

Confira se os dois estão instalados:

```bash
curl --version
jq --version
```

Se o `jq` não estiver, instale:

```bash
sudo apt install jq
```

### 6.1 Pedindo o cardápio: `GetCapabilities`

Antes de pedir, é bom ver o **cardápio**. No Geoserver, o pedido `GetCapabilities` devolve a lista de tudo o que o serviço oferece:

```bash
curl -s "https://geoserver.culturaeduca.cc/geoserver/wfs?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetCapabilities" \
  | grep -o 'culturaeduca:[a-z0-9_]*' | sort -u
```

| Pedaço | O que faz |
| --- | --- |
| `curl -s` | Faz o pedido, sem mostrar a barra de progresso (`-s` de *silent*, silencioso) |
| `\|` | Passa a resposta para o próximo comando |
| `grep -o 'culturaeduca:[a-z0-9_]*'` | Pesca só os nomes das camadas |
| `sort -u` | Põe em ordem e tira as repetições |

Vem uma lista com dezenas de camadas. Os nomes se organizam em famílias:

| Começa com | O que é | Exemplos |
| --- | --- | --- |
| `dtb_` | Os **contornos** da divisão do território feita pelo IBGE | `dtb_ufs_2022`, `dtb_bairros_2022` |
| `eq_` | Os **equipamentos públicos** | `eq_bibliotecas_2023`, `eq_cras_2023`, `eq_saude_2025` |
| `eq_..._view` | **Recortes** de uma camada de equipamentos, já filtrados por tipo | `eq_saude_2025_unidade_basica_view` (as UBS) |
| `view_rede_` | A rede de coletivos, projetos e atividades | `view_rede_agentes_coletivos` |

Os números no fim do nome (`2023`, `2025`) são o **ano** dos dados.

> ⚠️ Na lista também aparece uma camada sobre **pessoas** (`view_rede_agentes_individuais`). Lembre da Parte 4: o Território Inteligente **não usa** essa camada, e ela também fica de fora dos nossos exercícios.

### 6.2 Pedindo uma lista: `GetFeature`

Agora o pedido que interessa: *"me dê as bibliotecas dentro deste retângulo"*.

Um endereço com muitos parâmetros fica comprido e difícil de ler. O `curl` deixa escrever cada parâmetro numa linha, com `-G` e `-d`:

```bash
curl -sG "https://geoserver.culturaeduca.cc/geoserver/wfs" \
  -d SERVICE=WFS \
  -d VERSION=1.0.0 \
  -d REQUEST=GetFeature \
  -d TYPENAME=culturaeduca:eq_bibliotecas_2023 \
  -d BBOX=-48.1281,-15.8208,-48.1093,-15.8028 \
  -d MAXFEATURES=10 \
  -d OUTPUTFORMAT=application/json \
  | jq '.features[].properties | {nome, latitude, longitude}'
```

O `-G` diz ao `curl`: *"junte todos os `-d` no endereço, depois do `?`, separados por `&`"*. O pedido é o mesmo que um endereço comprido numa linha só, só que mais fácil de ler e de mudar.

A resposta:

```json
{
  "nome": "Biblioteca Pública de Ceilândia Carlos Drummond de Andrade",
  "latitude": -15.8118311,
  "longitude": -48.1186868
}
```

É a mesma biblioteca do clique da Parte 5. Desta vez, porém, não clicamos em nada: pedimos **uma região**.

Compare com o pedido do clique:

| `GetFeatureInfo` (WMS, o clique) | `GetFeature` (WFS, a lista) |
| --- | --- |
| `SERVICE=WMS` | `SERVICE=WFS` |
| `REQUEST=GetFeatureInfo` | `REQUEST=GetFeature` |
| `LAYERS` | `TYPENAME` |
| `INFO_FORMAT` | `OUTPUTFORMAT` |
| `X`, `Y`, `WIDTH`, `HEIGHT` | Somem: não há imagem nem pixel |
| `FEATURE_COUNT` | `MAXFEATURES`: no máximo quantos itens devolver |

E o que o `jq` fez com a resposta:

| Pedaço | O que faz |
| --- | --- |
| `.features[]` | Entra na lista `features` e passa por cada item |
| `.properties` | De cada item, pega as propriedades |
| `{nome, latitude, longitude}` | E mostra só esses três campos |

### 6.3 Montando o retângulo

O `BBOX` (*bounding box*, "caixa que envolve") são quatro números:

```
BBOX=-48.1281,-15.8208,-48.1093,-15.8028
     └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘
    lng mín  lat mín  lng máx  lat máx
```

Mais uma vez, **longitude antes de latitude**, como no GeoJSON.

> ⚠️ Essa ordem vale para a **versão 1.0.0** do WFS, a que estamos usando. Na versão 2.0.0, a ordem do `BBOX` se inverte. É por isso que fixamos `VERSION=1.0.0`: num pedido a uma API, **cada parâmetro conta**.

Para montar um retângulo em volta de um ponto, some e subtraia um pouco de cada lado. Aqui no DF, uma conta de cabeça que funciona:

- **0,009 grau de latitude** é cerca de **1 km**;
- **0,0094 grau de longitude** é cerca de **1 km**.

O retângulo acima é a biblioteca (`-15.8118`, `-48.1187`) com **1 km para cada lado**: um quadrado de 2 km × 2 km.

### 6.4 Cada camada tem o seu formato

Troque a camada pelas UBS (`eq_saude_2025_unidade_basica_view`) e rode de novo:

```json
{ "nome": null, "latitude": -15.80777305, "longitude": -48.12051283127775 }
{ "nome": null, "latitude": -15.80323185, "longitude": -48.11186882260654 }
```

Vieram duas UBS, mas **sem nome**. Será que as unidades de saúde não têm nome? Em vez de adivinhar, vamos **olhar o dado inteiro**. Para isso, basta um exemplo, então peça só um item (`MAXFEATURES=1`) e mostre todas as propriedades dele:

```bash
curl -sG "https://geoserver.culturaeduca.cc/geoserver/wfs" \
  -d SERVICE=WFS \
  -d VERSION=1.0.0 \
  -d REQUEST=GetFeature \
  -d TYPENAME=culturaeduca:eq_saude_2025_unidade_basica_view \
  -d BBOX=-48.1281,-15.8208,-48.1093,-15.8028 \
  -d MAXFEATURES=1 \
  -d OUTPUTFORMAT=application/json \
  | jq '.features[0].properties'
```

Um trecho da resposta:

```json
{
  "co_cnes": "10987",
  "no_razao_social": "UNIDADE BASICA DE SAUDE N 2 DA CEILANDIA",
  "no_fantasia": "UBS 2 CEILANDIA",
  "no_logradouro": "QNN 15 LOTE F",
  "no_bairro": "CEILANDIA NORTE",
  "tp_unidade": "2",
  "latitude": -15.80777305,
  "longitude": -48.12051283127775,
  "url_cnes": "https://cnes.datasus.gov.br/pages/estabelecimentos/ficha/index.jsp?coUnidade=5300100010987"
}
```

O nome está lá, mas num campo chamado **`no_fantasia`**. Os dados de saúde vêm do **CNES** (o Cadastro Nacional de Estabelecimentos de Saúde, do Ministério da Saúde), que usa um padrão próprio de nomes:

| Começo | Quer dizer | Exemplo |
| --- | --- | --- |
| `no_` | **No**me | `no_fantasia` |
| `nu_` | **Nú**mero | `nu_endereco` |
| `co_` | **Có**digo | `co_cnes` |
| `tp_` | **Tip**o | `tp_unidade` (`2` = Centro de Saúde/Unidade Básica; `4` = Policlínica) |

A lição vale para qualquer API: **antes de usar um campo, olhe o dado inteiro pelo menos uma vez.** Cada camada foi montada a partir de uma fonte diferente, e cada fonte tem os seus nomes.

> 💡 Repare no `url_cnes`: um link pronto para a ficha oficial da unidade. É um ótimo candidato para o balão do pino no mapa do Território Inteligente.

### 6.5 Contando

Às vezes, a pergunta não é *"quais?"*, mas *"quantos?"*. O `jq` conta os itens de uma lista com `length`:

```bash
curl -sG "https://geoserver.culturaeduca.cc/geoserver/wfs" \
  -d SERVICE=WFS \
  -d VERSION=1.0.0 \
  -d REQUEST=GetFeature \
  -d TYPENAME=culturaeduca:eq_saude_2025 \
  -d BBOX=-48.1281,-15.8208,-48.1093,-15.8028 \
  -d MAXFEATURES=50 \
  -d OUTPUTFORMAT=application/json \
  | jq '.features | length'
```

A camada `eq_saude_2025`, que reúne **todos** os estabelecimentos de saúde, devolve **3** nesse quadrado: as duas UBS e mais um.

### 6.6 Pedindo com educação

Lembre da Parte 4: o Geoserver do CulturaEduca é uma cozinha que **outras pessoas mantêm**. Nos nossos pedidos:

- **pedimos uma região pequena** (um quadrado em volta de um ponto), e não o Brasil inteiro;
- **limitamos a quantidade** com `MAXFEATURES`;
- **pedimos um exemplo só** (`MAXFEATURES=1`) quando queremos apenas conhecer o formato.

Na aba Rede, enquanto usava a Busca Avançada do CulturaEduca, você pode ter visto um pedido como `data_table?page=1&perPage=99999`: *"me dê até 99.999 itens de uma vez"*. É justamente o que **não** vamos fazer.

---

## Exercícios

**1. O filtro certo.** No mapa do CulturaEduca, com a aba Rede aberta, ligue a camada **Educação → Creche**. Em qual filtro (Fetch/XHR ou Img) aparecem os pedidos que trazem os pontos? Qual é o nome da camada no Geoserver?

<details>
<summary>Resposta</summary>

Em **Img**, nos pedidos `wms?REQUEST=GetMap`: os pontos chegam como imagem. O nome da camada aparece no parâmetro `LAYERS`. Clicar numa creche e olhar o `QUERY_LAYERS` do `GetFeatureInfo` também mostra o nome. Compare com a lista do `GetCapabilities`: deve ser `culturaeduca:eq_educacao_basica_2025_creche_view`.

</details>

**2. Em volta da sua academia.** Abra no Território Inteligente a ficha de uma academia da sua turma e anote a latitude e a longitude dela. Monte um quadrado de 2 km × 2 km em volta e descubra, pelo `curl`, quais **CRAS** (`culturaeduca:eq_cras_2023`) existem ali. Antes, descubra com `MAXFEATURES=1` em qual campo está o nome.

<details>
<summary>Dica</summary>

`BBOX=` longitude − 0,0094, latitude − 0,009, longitude + 0,0094, latitude + 0,009. Cuidado com os sinais: aqui, latitude e longitude são negativas. "Menos 0,009" deixa o número **mais negativo**. Se não vier nada, aumente o quadrado: talvez não haja CRAS tão perto.

</details>

**3. O ponto que não veio.** No mapa do CulturaEduca, com **Estabelecimentos de Saúde** ligado, aparecem mais pontos vermelhos em volta da biblioteca de Ceilândia do que os 3 que o `curl` da seção 6.5 devolveu. Clique num ponto da borda da tela e descubra **por que** ele não veio na resposta.

<details>
<summary>Resposta</summary>

O `GetFeatureInfo` mostra as coordenadas do ponto. A Policlínica da Região Oeste, por exemplo, está em longitude `-48.1033` e latitude `-15.8296`: mais a leste e mais ao sul que os limites do nosso `BBOX`. Ela está **fora** do quadrado. O `BBOX` do próprio pedido do mapa mostra que a tela cobria cerca de 4 km × 4 km, quatro vezes a área que pedimos. **O mapa e a resposta não mostravam a mesma região.**

</details>

**4. Trocando a ordem.** Pegue o pedido de bibliotecas da seção 6.2 e escreva o `BBOX` com a latitude antes da longitude (`-15.8208,-48.1281,-15.8028,-48.1093`). O que volta? Por quê?

<details>
<summary>Resposta</summary>

A biblioteca não vem. O Geoserver leu o primeiro número como longitude e o segundo como latitude, e montou um retângulo num lugar que não tem nada a ver com Ceilândia (uma "latitude" de -48 fica perto da Antártida). O pedido "funciona", mas pergunta a coisa errada. Esse é o tipo de erro que não aparece como erro: só como uma resposta vazia.

</details>

**5. Desafio: o balão completo.** Monte um único comando `curl` + `jq` que mostre, para cada UBS do quadrado da seção 6.4, só o **nome** (`no_fantasia`) e o **link da ficha** (`url_cnes`).

---

## Palavras novas deste capítulo

| Palavra | O que significa |
| --- | --- |
| **API** | O garçom e o cardápio de um sistema: o jeito combinado de um programa pedir dados a outro. |
| **Endereço** (URL) | O endereço completo de um pedido: protocolo, servidor, caminho e parâmetros. |
| **Parâmetro** | Um detalhe do pedido, no formato `nome=valor`, depois do `?`. |
| **GET** | O verbo do pedido que só lê, sem mudar nada. |
| **Código de situação** | O número que diz se o pedido deu certo: 200, 404, 500... |
| **JSON** | O formato de dados com pares de nome e valor `{ }` e listas `[ ]`. |
| **Cache** | Guardar uma resposta para reaproveitar, sem pedir de novo. |
| **304** | O código de situação que diz "não mudou desde a última vez": pode usar o que já tem guardado. |
| **LGPD** | A Lei Geral de Proteção de Dados Pessoais. |
| **DevTools** | As ferramentas do desenvolvedor no navegador (F12). A aba **Rede** mostra cada pedido da página. |
| **Geoserver** | O servidor de mapas que guarda e entrega as camadas do CulturaEduca. |
| **Camada** | Um conjunto de pontos (ou contornos) do mesmo tipo: bibliotecas, UBS, bairros... |
| **WMS** | O serviço de mapas que devolve **imagens**: a foto da vizinhança. |
| **WFS** | O serviço de mapas que devolve **dados**: a lista de endereços da vizinhança. |
| **GeoJSON** | O JSON padrão para dados de mapa, com geometria e propriedades. Coordenadas em [longitude, latitude]. |
| **BBOX** | O retângulo de uma região: longitude mínima, latitude mínima, longitude máxima, latitude máxima. |
| **`curl`** | O programa de terminal que faz pedidos pela web. |
| **`jq`** | O programa de terminal que lê JSON e mostra só a parte que interessa. |

---

## O que aprendemos

- Uma **API** é o jeito combinado de um programa pedir dados a outro, sem precisar ver por dentro.
- Um pedido é um **endereço**, com um **verbo**; o GET só lê.
- A resposta traz um **código de situação** e, quase sempre, os dados em **JSON**.
- Quem usa a API de outro **não sobrecarrega** o servidor dele e **cuida dos dados das pessoas**.
- A aba **Rede** do DevTools mostra o que um site pede por baixo dos panos, e o **filtro** decide o que você enxerga.
- O mapa do CulturaEduca mostra os pontos como **imagens** (WMS); para obter a **lista** de equipamentos de uma região, pedimos ao **WFS**.
- O **GeoJSON** escreve as coordenadas em **[longitude, latitude]**, ao contrário do Leaflet.
- Com `curl` e `jq`, fazemos pedidos pelo terminal e lemos só o que interessa.
- **Cada camada tem o seu formato**: antes de usar um campo, olhe o dado inteiro uma vez.

**Próximo capítulo:** em breve.

---

## Fontes

- [MDN — Uma visão geral do HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Overview)
- [MDN — Métodos de requisição HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods)
- [MDN — Códigos de status de respostas HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status)
- [MDN — Trabalhando com JSON](https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/Objects/JSON)
- [Chrome DevTools — Inspecionar a atividade de rede](https://developer.chrome.com/docs/devtools/network?hl=pt-br)
- [Geoserver — Referência do WFS](https://docs.geoserver.org/stable/en/user/services/wfs/reference.html)
- [Geoserver — Referência do WMS](https://docs.geoserver.org/stable/en/user/services/wms/reference.html)
- [RFC 7946 — O formato GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946)
- [Manual do `curl`](https://curl.se/docs/manpage.html)
- [Manual do `jq`](https://jqlang.github.io/jq/manual/)
- [CNES — Cadastro Nacional de Estabelecimentos de Saúde](https://cnes.datasus.gov.br/)
- [Lei Geral de Proteção de Dados (Lei nº 13.709/2018)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
