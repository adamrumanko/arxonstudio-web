# arxonstudio.com – statický web

Čistý HTML web (bez buildu). Štruktúra:

```
index.html        hlavná stránka (CSS + JS sú priamo v súbore)
dakujeme.html     stránka po odoslaní formulára
favicon.svg
robots.txt
assets/img/       fotky
```

## 1. GitHub
1. Vytvor nový repozitár (napr. `arxonstudio-web`).
2. Nahraj všetky súbory z tohto priečinka (cez „Add file → Upload files“ alebo `git push`).

## 2. Cloudflare Pages
1. Cloudflare → **Workers & Pages → Create → Pages → Connect to Git** → vyber repozitár.
2. Framework preset: **None**, Build command: *(prázdne)*, Build output directory: `/`.
3. Deploy. Potom v **Custom domains** pridaj `arxonstudio.com` (a `www`).

Každý ďalší push do GitHubu web automaticky aktualizuje.

## 3. Formulár (FormSubmit)
Formulár posiela dopyty cez bezplatnú službu formsubmit.co na **info@arxonstudio.com** – vrátane prílohy (max. 10 MB).

**Prvé spustenie:** po nasadení webu odošli testovací dopyt. Na info@arxonstudio.com príde od FormSubmit e-mail s tlačidlom **Activate** – klikni naň. Až potom budú dopyty chodiť. (Pozri aj priečinok Spam.)

**Odporúčanie:** v aktivačnom e-maile dostaneš aj náhodný alias (napr. `https://formsubmit.co/el/xyz123`). Nahraď ním v `index.html` adresu v `action="https://formsubmit.co/info@arxonstudio.com"`, aby e-mail nebol viditeľný v zdrojovom kóde (menej spamu).

Odpoveď na dopyt: v e-maile stačí dať „Odpovedať“ – ide priamo zákazníkovi.

## Úpravy
- Farby sú na začiatku `<style>` v `index.html` (`--accent: #d4ff3a` = farba tlačidiel).
- Otázky Q&A sú v sekcii `id="qa"` – každá otázka je jeden blok `<details>`.
- Fotky vymeníš v `assets/img/` (ponechaj rovnaký názov súboru alebo uprav cestu v HTML).
