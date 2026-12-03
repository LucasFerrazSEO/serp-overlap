[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# serp-overlap

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-overlap` é uma ferramenta de linha de comando gratuita e de código aberto que compara as URLs orgânicas do top 10 de duas ou mais buscas e mostra quantas páginas o Google serve para as duas. Duas palavras-chave que dividem muitas URLs costumam ser atendidas pelo mesmo tipo de página, então podem ir para uma página só. Lê arquivos JSON locais.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Ferramenta de linha de comando de sobreposição de SERP que compara o top 10 orgânico de duas ou mais buscas |
| Para quem é | Profissionais de SEO que decidem se duas palavras-chave vão para uma página só ou para páginas separadas |
| Problema que resolve | Saber se palavras-chave que dividem URLs no top 10 podem ser atendidas pela mesma página |
| O que verifica | URLs em comum em cada par de buscas, normalização das URLs, limiar de grupo (ajustável com `--minimo`) |
| Entrada | Arquivos JSON locais (lista de URLs ou formato do Serper), ou buscas com `--fetch` |
| Saída | Relatório no terminal por par de buscas, código de saída 2 em erro de leitura ou de busca |
| Requisitos | Python 3.9+, só biblioteca padrão (chave da API do Serper só para `--fetch`) |
| Onde roda | Localmente sobre arquivos JSON, com requisição à API do Serper só quando `--fetch` é usado com a sua chave |
| Idioma do relatório | Português do Brasil |
| Superfícies relacionadas | Resultados orgânicos do Google |
| Limitações | A SERP varia por dia, local e dispositivo, então uma leitura é um retrato, não um valor estável |
| Licença | MIT |
| Versão | v1.0.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## O que a ferramenta verifica

Para cada par de buscas, conta as URLs em comum no top 10, depois de tirar protocolo, `www`, query string, fragmento e barra final. O limiar é convenção minha, sem fonte externa, e pode ser mudado com `--minimo`:

- 4 ou mais em comum: mesmo grupo, uma página atende as duas.
- 2 ou 3: fronteira, decidir pela intenção e pelo tipo de página dominante.
- 0 ou 1: grupos separados.

## Requisitos

Python 3.9 ou superior. Só biblioteca padrão.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/serp-overlap.git
cd serp-overlap
```

## Uso

Cada entrada é um arquivo JSON, lista de URLs ou formato do Serper (`{"organic": [{"link": "..."}]}`). O nome do arquivo vira o rótulo da busca.

```bash
python serp_overlap.py examples/busca-a.json examples/busca-b.json examples/busca-c.json
```

Busca opcional, só quando você define a sua própria chave do Serper no ambiente (nenhuma chave é guardada ou distribuída):

```bash
export SERPER_API_KEY="sua chave"
python serp_overlap.py --fetch "primeira busca" "segunda busca"
```

O código de saída é 2 em erro de leitura ou de busca. Os arquivos de `examples/` são inventados.

## Perguntas frequentes

**É gratuita mesmo?**
Sim, a ferramenta é MIT. A API do Serper tem termos e preços próprios, pagos por quem usa.

**Por que só o top 10?**
É um recorte simples e repetível. As posições mais fundas mudam muito entre leituras.

## Limitações

A SERP varia por dia, local e dispositivo, então uma leitura é um retrato, não um valor estável. O limiar é uma convenção que eu uso, não regra do Google. A sobreposição não diz se uma página deve existir, só o que o Google serve hoje.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (verbete do glossário da Lucas Ferraz SEO): os elementos da página de resultados do Google e o que mudou com AI Overviews e AI Mode.
- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (verbete do glossário da Lucas Ferraz SEO): os 5 tipos de intenção de busca e qual página responde cada pesquisa.
- [O que é topic cluster?](https://lucasferrazseo.com/glossario/topic-cluster/) (verbete do glossário da Lucas Ferraz SEO): como se organiza o grupo de páginas ligadas em torno de um assunto, com um exemplo real.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [serp-dominant-type](https://github.com/LucasFerrazSEO/serp-dominant-type): CLI que propõe o tipo de página dominante no top 10 de uma busca.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encontra consultas do Google Search Console divididas entre duas ou mais URLs do site.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidade de palavra-chave e n-gramas mais frequentes, ajustada para o português do Brasil.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler educado de links internos: páginas órfãs, profundidade, âncoras genéricas, nofollow e redirecionamentos.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/serp-overlap/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja [LICENSE](LICENSE).
