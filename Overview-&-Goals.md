# Overview & Goals

## Overview
FigureJS is a Pre-Alpha templating language heavily inspired by Dust.

# Goals
- modernize
  - ES6 support (Map, Set, async/await)
- simplify the grammar and syntax
  - Dust's syntax is powerful and has a learning curve, that's not such a bad thing, but the grammar for describing the syntax is disparate.
  - Figure aims at creating a clear grammar for the syntax and providing documentation separate from guides (both LinkedIn and the original Dust failed to do this)
- analyze the syntax of other templating systems and debate/discuss the benefits/drawbacks
  - mustache, handlebars, ember handlebars, ejs
- analyze open issues on both the LinkedIn fork and the original dust repo to see what the community thinks
- provide a stable API and grammar that from version 1 will follow the practice of Accretion vs Breaking Changes
- Written in TypeScript
- Aimed at server-side rendering exclusively and dropping browser support entirely
  - focusing on tooling in Editors, and Build systems
    - Webpack, rollup, etc