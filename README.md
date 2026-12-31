[Read this page in English](README.en.md)

# Plantilla para tu defensa de título en la UTEM

Te ayuda a preparar las láminas, lo que vas a decir y los ensayos de tu defensa.

![Tres pasos: entregas tu tesis, la IA escribe un borrador y tú lo revisas y ensayas.](docs/images/from-thesis-to-defense.es.svg)

## La idea en un minuto

Terminaste tu tesis y en unas semanas la presentas ante una comisión. Tienes que resumir muchas páginas en pocos minutos, con el estilo de la universidad.

Con esta plantilla:

1. **📄 Entrega** tu tesis a Claude Code.
2. **✍️ Recibe** un primer borrador de las láminas, el guion y el plan de ensayos.
3. **🔍 Revisa** el texto y completa lo que falta. Los datos que no estén quedan entre corchetes.
4. **⏱️ Ensaya** con reloj.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| UTEM | Universidad Tecnológica Metropolitana. |
| Claude Code | Un asistente de inteligencia artificial que lee y escribe archivos en tu computador. |
| Guion | Lo que vas a decir en cada lámina. |
| Modelo de lámina | Una lámina con el diseño hecho, donde va tu texto. |
| Terminal | La ventana donde se dan órdenes escritas al computador. |

## Inicio rápido

Necesitas una cuenta de GitHub, [Git](https://git-scm.com/downloads) y [Python](https://www.python.org/downloads/) 3.11. Para el borrador automático, también [Claude Code](https://claude.com/claude-code).

1. Pulsa **Use this template** en GitHub para crear tu copia. Déjala privada si tu tesis todavía no es pública.
2. Descarga tu copia, abre una terminal en su carpeta e instala lo necesario:

```bash
pip install -r requirements.txt
```

3. Crea la carpeta `thesis` y guarda ahí el PDF de tu tesis. Esa carpeta no se sube a GitHub.
4. Abre Claude Code en la carpeta y escribe `/build-defense`.
5. Revisa el texto y arma la presentación:

```bash
python scripts/build_deck.py
```

Con el contenido de ejemplo aparece algo así, además de avisos sobre lo que falta:

```text
Wrote ...build\defensa.pptx (18 slides) and ...build\guion.md. Visible slides: 665 s.
```

Sin Claude Code puedes editar `content/01-defensa.yml` a mano.

## Un paso más: qué pasa por dentro

![Un archivo tiene el texto de cada lámina, un programa lo copia en los modelos y crea la presentación con su guion.](docs/images/how-it-works.es.svg)

El texto de cada lámina vive en un archivo. Un programa copia uno de los 17 modelos, lo llena con ese texto y guarda el guion en las notas. También avisa si te pasas del tiempo.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Preparar la defensa paso a paso | [Guía](content/00-guia.md) |
| Entender el programa | [Cómo funciona (en inglés)](docs/how-it-works.md) |
| Ver todos los pasos y carpetas | [Referencia (en inglés)](docs/reference.md) |

## Contribuir

Abre una tarea en la pestaña Issues. Las reglas están en [AGENTS.md](AGENTS.md) y los comandos para revisar el repositorio en la [referencia](docs/reference.md#standard).

## Licencia

[CC-BY-4.0](LICENSE), que permite usar y adaptar el contenido si das crédito. Los logos y el manual de identidad de `templates/` pertenecen a la UTEM y no están cubiertos por esta licencia.
