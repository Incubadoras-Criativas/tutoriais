# 041 — Escolhendo os equipamentos do entorno

> **Nesta aula:** vocês vão decidir **quais equipamentos públicos** aparecem em volta de cada academia no mapa do Território Inteligente. Para cada um, vão descobrir no Geoserver do CulturaEduca **onde está o nome**, escrever a camada no arquivo de configuração e conferir o resultado no mapa. No fim, abrem um **pull request** com a escolha do grupo.

**Tempo estimado:** 1 aula, em um único grupo, numa só máquina.

---

## Antes de começar

- [ ] Já completou o tutorial **040** (o que é uma API, DevTools, `curl` e `jq`)
- [ ] A máquina tem o projeto atualizado:

```bash
cd ~/projetos/territorio-inteligente
git switch main
git pull
bundle install
git switch -c aula/camadas-do-entorno
```

O código que busca os pontos e os desenha no mapa **já está pronto**. O trabalho de vocês é dizer **o que buscar**, e isso fica num único arquivo:

```
config/camadas_culturaeduca.yml
```

Abram esse arquivo e leiam os comentários do começo. Ele já tem duas camadas, de bibliotecas e de UBS, que servem de modelo.

---

## Passo 1 — Escolher as camadas

Peçam o cardápio ao Geoserver (tutorial 040, seção 6.1), filtrando só os equipamentos:

```bash
curl -s "https://geoserver.culturaeduca.cc/geoserver/wfs?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetCapabilities" \
  | grep -o 'culturaeduca:eq_[a-z0-9_]*' | sort -u
```

Discutam em grupo: **o que faz sentido mostrar perto de uma academia ao ar livre?** Pensem em quem usa a academia e no que essa pessoa gostaria de encontrar por perto. Anotem as escolhas e o **porquê** de cada uma: isso vai para a descrição do PR.

Três regras:

1. **Só camadas que começam com `culturaeduca:eq_`**, de equipamentos públicos. Um teste automático, que roda no GitHub quando vocês abrem o PR, recusa qualquer outra.
2. **Não repitam pontos.** Uma camada-mãe, como `eq_saude_2025`, já contém todas as suas `_view` (`eq_saude_2025_unidade_basica_view`, `eq_saude_2025_hospital_view`...). Se usarem a mãe e uma filha juntas, o mesmo posto aparece duas vezes no mapa. Escolham **ou** a mãe, **ou** as filhas que interessam.
3. **Usem o ano mais recente.** Se existe `_2024` e `_2025` da mesma camada, fiquem com a `_2025`.

---

## Passo 2 — Descobrir onde está o nome

Cada camada tem o seu formato (tutorial 040, seção 6.4). Para cada camada escolhida, peçam **um único exemplo** e olhem o dado inteiro.

Usem a localização de uma academia de verdade. Abram a ficha de uma academia no Território Inteligente, cliquem em **"Ver no OpenStreetMap"** e copiem a latitude e a longitude do endereço. Montem o retângulo de 1 km para cada lado:

- longitude − 0,0094 e longitude + 0,0094
- latitude − 0,009 e latitude + 0,009

```bash
curl -sG "https://geoserver.culturaeduca.cc/geoserver/wfs" \
  -d SERVICE=WFS \
  -d VERSION=1.0.0 \
  -d REQUEST=GetFeature \
  -d TYPENAME=culturaeduca:NOME_DA_CAMADA \
  -d BBOX=LNG_MIN,LAT_MIN,LNG_MAX,LAT_MAX \
  -d MAXFEATURES=1 \
  -d OUTPUTFORMAT=application/json \
  | jq '.features[0].properties'
```

Se vier `null`, não há nenhum ponto dessa camada no retângulo: aumentem o retângulo, ou troquem de academia.

Na resposta, procurem:

- **o campo que tem o nome** do lugar. Pode se chamar `nome`, `no_fantasia`, ou outra coisa. Atenção: escolham o nome **que uma pessoa reconheceria** ("UBS 2 CEILANDIA"), e não um nome jurídico ou um código;
- **um campo com um link** (`http...`), se houver. Ele é opcional.

---

## Passo 3 — Escrever no arquivo

Para cada camada, acrescentem uma entrada no fim do `config/camadas_culturaeduca.yml`, no mesmo formato das que já estão lá:

```yaml
  - typename: culturaeduca:NOME_DA_CAMADA
    rotulo: Como o tipo aparece no mapa
    campo_nome: o_campo_que_tem_o_nome
    campo_link: o_campo_do_link   # só se existir
```

Cuidados com o YAML:

- **Só espaços, nunca Tab.** O YAML não aceita Tab, e a quantidade de espaços importa: copiem o alinhamento das entradas que já existem.
- O `rotulo` é para pessoas: "Centro de Referência de Assistência Social (CRAS)", e não `eq_cras_2023`.

---

## Passo 4 — Conferir

No navegador:

```bash
bin/dev
```

Abram a ficha de uma academia. Ela abre na hora com o pino **laranja** da academia, e logo depois aparecem os pinos **azuis** do entorno. Cliquem em cada tipo de pino novo.

> 🕵️ **Pista:** se o balão de um pino mostra **só o rótulo** ("Escola", "CRAS"...) e não o nome do lugar, o `campo_nome` daquela camada está errado: o sistema não achou o campo e usou o rótulo no lugar. Voltem ao Passo 2.

Se os pinos não aparecerem, usem o que aprenderam no tutorial 040: aba **Rede** do DevTools, filtro **Fetch/XHR**, e procurem o pedido `entorno.json`.

---

## Passo 5 — O tamanho da vizinhança

No começo do arquivo está o `raio_km: 1`. Testem `0.5` e `2`, recarregando a ficha da academia depois de cada mudança, e decidam juntos:

- Com 2 km, o mapa fica cheio demais?
- Com 500 metros, sobra alguma coisa?
- Até onde uma pessoa **vai a pé** a partir da academia?

Deixem no arquivo o valor que o grupo escolheu.

---

## Passo 6 — O pull request

```bash
git status
git add config/camadas_culturaeduca.yml
git commit -m "Escolhe as camadas do entorno das academias"
git push -u origin aula/camadas-do-entorno
```

No GitHub, abram o PR. Na descrição, escrevam:

- quais camadas o grupo escolheu, e **por quê**;
- quais ficaram de fora, e por quê;
- o raio escolhido, e por quê.

O CI vai rodar os testes, inclusive o que confere as regras do arquivo.

---

## Para conversar

- Os dados de saúde vêm do **CNES**, e os de educação, do **Censo Escolar**. Quem mantém esses dados atualizados? O que acontece no nosso mapa se uma UBS fechar?
- O nosso sistema guarda as respostas do Geoserver por **90 dias**. É muito? É pouco? O que muda se for 1 dia?
- Na lista do Passo 1 não aparece a camada de **pessoas**, porque ela não começa com `eq_`. Por que o nosso sistema não deve mostrar onde as pessoas estão, mesmo que a API permita?
