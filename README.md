# Pedalando pela Esplanada

Passeio de bicicleta em 3D, em primeira pessoa, pela Esplanada dos Ministérios, em Brasília. Roda no navegador, no computador ou no celular.

![Alameda dos Estados vista da bicicleta](captura.jpg)

## Como rodar

Não há instalação nem compilação. Como a página carrega dados por `fetch`, ela precisa de um servidor (abrir o `index.html` com dois cliques não funciona):

```bash
python3 -m http.server 8000
```

Depois, abra `http://localhost:8000`. É preciso internet, porque o Three.js e a fonte vêm de CDN.

Para colocar no ar pelo GitHub Pages: **Settings → Pages → Deploy from a branch → main / (root)**.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | O app inteiro: cena, física, trânsito e interface (Three.js 0.180) |
| `cidade.json` | Vias, prédios, árvores, rotas e relevo, em metros no eixo da Esplanada |
| `bandeiras.webp` | Bandeiras dos 26 estados, do DF e do Brasil |

## Dados e créditos

- **Mapa:** © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright), licença ODbL.
- **Relevo da Esplanada:** curvas de nível de 1 m (2016), [Geoportal do GDF](https://www.ide.df.gov.br/geoportal/).
- **Relevo do entorno:** [FABDEM V1-2](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn), licença CC BY-NC-SA 4.0. **Não permite uso comercial.**
- **Bandeiras:** arquivos em domínio público do Wikimedia Commons, obtidos pelo pacote [flags-brasil](https://www.npmjs.com/package/flags-brasil).

O `cidade.json` deriva do OpenStreetMap e do FABDEM e segue as licenças deles. Mantenha o crédito que aparece na tela.

A ordem das bandeiras na Alameda dos Estados foi deduzida de fotos, não de uma lista oficial. Os prédios são modelos simplificados.
