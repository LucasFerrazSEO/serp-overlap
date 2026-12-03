[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# serp-overlap

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-overlap` es una herramienta de línea de comandos gratuita y de código abierto que compara las URL del top 10 orgánico de dos o más búsquedas e indica cuántas páginas muestra Google para ambas. Dos palabras clave que comparten muchas URL suelen responderse con el mismo tipo de página, así que pueden ir a una sola página. Lee archivos JSON locales e imprime el informe en portugués de Brasil.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos de solapamiento de SERP que compara el top 10 orgánico de dos o más búsquedas |
| Para quién es | Profesionales de SEO que deciden si dos palabras clave van a una sola página o a páginas separadas |
| Problema que resuelve | Saber si palabras clave que comparten URL en el top 10 pueden atenderse con la misma página |
| Qué verifica | URL en común en cada par de búsquedas, normalización de las URL, umbral de grupo (ajustable con `--minimo`) |
| Entrada | Archivos JSON locales (lista de URL o formato de Serper), o búsquedas con `--fetch` |
| Salida | Informe en la terminal por par de búsquedas, código de salida 2 ante un error de lectura o de descarga |
| Requisitos | Python 3.9+, solo biblioteca estándar (clave de la API de Serper solo para `--fetch`) |
| Dónde se ejecuta | Localmente sobre archivos JSON, con solicitud a la API de Serper solo cuando se usa `--fetch` con una clave propia |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Resultados orgánicos de Google |
| Limitaciones | Una SERP varía según el día, la ubicación y el dispositivo, así que una lectura es una instantánea, no un valor estable |
| Licencia | MIT |
| Versión | v1.0.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Qué verifica

Para cada par de búsquedas cuenta las URL en común en el top 10, después de quitar el protocolo, `www`, la query string, el fragmento y la barra final. El umbral es una convención mía, sin fuente externa, y puede cambiarlo con `--minimo`:

- 4 o más en común: mismo grupo, una página atiende a ambas.
- 2 o 3: caso límite, decida por la intención y por el tipo de página dominante.
- 0 o 1: grupos separados.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/serp-overlap.git
cd serp-overlap
```

## Uso

Cada entrada es un archivo JSON, ya sea una lista de URL o el formato de Serper (`{"organic": [{"link": "..."}]}`). El nombre del archivo se convierte en la etiqueta de la búsqueda.

```bash
python serp_overlap.py examples/busca-a.json examples/busca-b.json examples/busca-c.json
```

Salida real sobre los archivos inventados de `examples/`:

```
busca-a x busca-b: 5/10 em comum -> MESMO GRUPO (uma página só atende as duas)
  = site1.example.com/pagina
  ...
busca-a x busca-c: 0/10 em comum -> GRUPOS SEPARADOS (páginas diferentes)
```

Descarga opcional, solo cuando usted define su propia clave de Serper en el entorno (no se guarda ni se distribuye ninguna clave):

```bash
export SERPER_API_KEY="your key"
python serp_overlap.py --fetch "first search" "second search"
```

El código de salida es 2 ante un error de lectura o de descarga.

## Preguntas frecuentes

**¿Es realmente gratuito?**
Sí, la herramienta es MIT. La API de Serper tiene sus propios términos y precios, que paga quien la usa.

**¿Por qué solo el top 10?**
Es un corte simple y repetible. Las posiciones más profundas cambian mucho entre lecturas.

## Limitaciones

Una SERP varía según el día, la ubicación y el dispositivo, así que una lectura es una instantánea, no un valor estable. El umbral es una convención que uso, no una regla de Google. La superposición no dice nada sobre si una página debería existir, solo sobre lo que Google muestra hoy.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (entrada del glosario de Lucas Ferraz SEO): los elementos de la página de resultados de Google y lo que cambió con AI Overviews y AI Mode.
- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (entrada del glosario de Lucas Ferraz SEO): los 5 tipos de intención de búsqueda y qué página responde cada búsqueda.
- [O que é topic cluster?](https://lucasferrazseo.com/glossario/topic-cluster/) (entrada del glosario de Lucas Ferraz SEO): cómo se organiza el grupo de páginas enlazadas en torno a un tema, con un ejemplo real.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [serp-dominant-type](https://github.com/LucasFerrazSEO/serp-dominant-type): CLI que propone el tipo de página dominante en el top 10 de una búsqueda.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler respetuoso de enlaces internos: páginas huérfanas, profundidad, anclas genéricas, nofollow y redirecciones.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/serp-overlap/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
