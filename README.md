# Cognitive Lab

63 classic psychology tasks you can try in the browser, from the Stroop Test to the Iowa Gambling Task.

**[Open the live app](https://cognitive-lab-nu.vercel.app)**

## What it does

- Covers 9 domains: attention, memory, executive control, perception, reaction time, decision and bias, language and learning, social and emotion, and personality
- Explains each result in plain English
- Saves your history, streaks and favourites in your own browser, with CSV export
- Offers short task sets, such as a 5-minute screen, and a daily challenge
- Includes a dark mode

Cognitive Lab is for learning and curiosity. It is not a clinical tool and does not diagnose anything.

## Run it locally

There is nothing to install or build. You need Python for the local server and an internet connection, because React and Babel load from a CDN.

```bash
git clone https://github.com/UDKARAN5684/cognitive-lab.git
cd cognitive-lab
python -m http.server 4173
```

Then open <http://localhost:4173>.

## Project structure

```text
index.html             App shell, task list, dashboard and local storage
games/*.jsx            The tasks, grouped by domain
style.css              Styles and themes
manifest.webmanifest   Web app manifest
vercel.json            Hosting settings
```

## Built with

React 18, JavaScript (JSX compiled in the browser by Babel) and CSS. Hosted on Vercel. See [DEPLOY.md](DEPLOY.md) for deployment.
