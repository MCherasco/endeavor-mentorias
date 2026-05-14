# Experiencia Endeavor Córdoba — Demos en vivo

Colección de demos construidas para eventos de mentoría de **Endeavor**.
Cada demo es un producto funcional de Next.js, hecho a medida de la idea
de un emprendedor, construido en vivo en ~20 minutos y deployado a Vercel
para entregarle la URL al voluntario.

## Cómo funciona

Cada demo arranca de un template común (`_template/`) y se adapta a una
idea concreta con [Claude Code](https://claude.com/claude-code), siguiendo
las reglas del `CLAUDE.md` que viene adentro del template.

Principios del template:

- **`/` es el producto funcionando**, no una landing. Datos cargados,
  chrome de app, varios elementos interactivos.
- **`/landing` es la página de marketing** para quien quiera entender el
  producto antes de probarlo.
- **Toda la "IA" va mockeada** — cero llamadas a APIs de LLM en vivo. El
  efecto wow lo construye el UI (typewriter falso, delays artificiales,
  variación entre runs). Así la demo arranca al toque y la respuesta es
  siempre la misma.
- **Cero librerías nuevas, todo en español rioplatense, mobile-first.**

## Estructura del repo

```
demos/
├── _template/            # template base — punto de partida de cada demo
│   └── CLAUDE.md          # reglas que sigue Claude Code al adaptar el template
├── 00-endeavor/          # demos numeradas, una carpeta por idea
├── new-demo.sh           # script para crear un demo nuevo desde el template
└── prompt_template.txt   # prompt base para arrancar una demo con Claude Code
```

## Stack

- **Next.js 14** (App Router) + TypeScript estricto
- **Tailwind CSS** + **shadcn/ui** (solo los componentes ya instalados)
- **Resend** para la waitlist (`/api/waitlist`), con fallback a archivo local
- Deploy a **Vercel**

## Crear un demo nuevo

```bash
./new-demo.sh 06-endeavor
```

El script clona `_template/`, renombra el `package.json`, inicializa un
git limpio y abre VS Code. Desde ahí se itera con Claude Code:

> "Adaptá esto a una idea de paseadores de perros en Rosario."

El formato del nombre es `NN-endeavor` (minúsculas, números y
guiones).

## Correr un demo local

```bash
cd 00-endeavor
npm install      # solo la primera vez
npm run dev
```

Abrí http://localhost:3000.

## Publicar en internet

```bash
vercel --prod --yes
```
