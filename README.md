# Alessio Brunello — Portfolio

**Tech Lead · Frontend e AI per lo sviluppo**

[Sito](https://brunelloalessio-dev.github.io) · [Italiano](https://brunelloalessio-dev.github.io/it/) · [English](https://brunelloalessio-dev.github.io/en/)

[![Build site](https://github.com/brunelloalessio-dev/brunelloalessio-dev.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/brunelloalessio-dev/brunelloalessio-dev.github.io/actions/workflows/deploy.yml)

![Anteprima del portfolio](public/og-image.jpg)

## Cosa c'è nel sito

- Profilo, competenze, esperienza e casi concreti sul lavoro con l'AI in team
- [Fioca](https://github.com/brunelloalessio-dev/local-llm-ui), il mio assistente AI open source che gira sul computer di casa
- Progetti pubblici, divulgazione e certificazioni
- CV in italiano e inglese, stampabile in PDF
- Pagina privacy: niente analytics né cookie di profilazione

## Com'è fatto

| | |
| --- | --- |
| Framework | [Astro](https://astro.build), sito statico |
| Stile | [Tailwind CSS](https://tailwindcss.com), tema chiaro e scuro |
| Animazioni | [GSAP](https://gsap.com) e ScrollTrigger |
| Linguaggio | TypeScript |
| Font | Manrope, servito dallo stesso dominio |
| Hosting | GitHub Pages |

## In locale

Serve Node.js 22.23.4 o successivo.

```bash
npm ci
```

```bash
npm run dev
```

Il sito risponde su `http://localhost:4321`.

## Struttura

```
src/
  components/   sezioni della pagina
  i18n/         testi in italiano (it.json) e inglese (en.json)
  layouts/      <head>, SEO e Open Graph
  pages/        home, CV e privacy per ogni lingua
  scripts/      animazioni e interazioni
  styles/       stili globali
public/         immagini, icone e licenze
scripts/        sorgente dell'immagine di anteprima (og-card.html)
docs/           sito generato, pubblicato da GitHub Pages
```

I testi si modificano in `src/i18n/`. Il nome del progetto personale è in `src/i18n/utils.ts`.

## Pubblicazione

GitHub Pages pubblica la cartella `docs/` del branch `main`. Dopo una modifica:

```bash
npm run build
```

poi si fa il commit anche di `docs/` e il push. Il workflow `Build site` controlla soltanto che la build riesca.

## Contatti

[brunelloalessio@gmail.com](mailto:brunelloalessio@gmail.com) · [LinkedIn](https://www.linkedin.com/in/alessio-brunello-dev) · [GitHub](https://github.com/brunelloalessio-dev)

## Licenza

- **Contenuti** (testi, CV, immagini, biografia): © Alessio Brunello, tutti i diritti riservati.
- **Codice sorgente:** [MIT](LICENSE).
- **Terze parti:** Manrope (SIL Open Font License 1.1) e icone Devicon (MIT), con i testi in `public/licenses/`.
