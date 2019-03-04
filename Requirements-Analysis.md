## Overview
- Requirements
  - Lexer/Parser
  - Compiler
  - Syntax
  - Grammar
    - What are the terms used to describe the syntax?
  - CLI
  - API
  - Tooling
    - IDE's/Editor's
    - Build Tools
  - Documentation
    - should not be a guide
    - grammar should be consistent
      - use the same terms for all entities
    - provide a thorough description of the syntax
    - provide a thorough description of the API surface
    - provide a thorough description of the CLI
    - should be a reference for developers when using the language
    - provide examples in the docs or somewhere else?
      - collapsed by default?
      - runnable?
  - Guides
    - should not be documentation
    - grammar should be consistent
      - use the same terms for all entities
    - installation/setup
    - overviews
    - tooling
    - cli
- Prior Art
  - Syntax
    - What is the learning curve?
    - How expressive is it?
    - Logic or logicless?
    - Extendable?
    - What does the community have to say about it?
  - Compiler
    - How easy is it to use?
    - How performant is it?
    - Does performance matter?

<small><i>TODO:  Add additional questions that should be asked.</i></small>

<hr/>

## Summary

### Requirements
#### Lexer/Parser/Compiler
Currently targeting [NearleyJS][nearley]. NearleyJS is hosted on [GitHub][nearley-vcs].
The other target I've been contemplating is [Antlr][antlr]. Antlr is much more complex and would limit compiler contributors to those that have Java knowledge. However, it can [build too many different build targets][antlr-targets].

Other Lexer/Parsers that generate compilers:
- [Antlr][antlr]
  - Java
  - lots of build target
  - complex
- [Parboiled][parboiled]
  - Java or Scala
  - lots of build target
- [PegJS][pegjs]
  - Javascript
  - [VCS][pegjs-vcs]
- [NearleyJS][nearley]
  - Javascript
  - 

#### Templating
- [LinkedIn Dust][li-dust]
  - [VCS][li-dust-vcs]
- [Dust][dust]
  - [VCS][dust-vcs]
- [Handlebars][handlebars]
  - [VCS][handlebars-vcs]
- [Ember Handlebars][ember-handlebars]
  - [VCS][ember-handlebars-vcs]
- [Mustache][mustache]
  - [VCS][mustache-vcs] (javascript implementation)
- [Jinja][jinja]
  - [VCS][jinja-vcs]
- [Template Toolkit][tmpl-toolkit]
  - [VCS][tmpl-toolkit-vcs]

[antlr-vcs]: https://github.com/antlr/antlr4
[antlr]: https://www.antlr.org
[antlr-targets]: https://github.com/antlr/antlr4/blob/master/doc/targets.md
[nearley]: https://nearley.js.org
[nearley-vcs]: https://github.com/kach/nearley
[pegjs]: https://pegjs.org
[pegjs-vcs]: https://github.com/pegjs/pegjs
[parboiled]: https://github.com/sirthias/parboiled/wiki

[li-dust]: http://www.dustjs.com
[li-dust-vcs]: https://github.com/linkedin/dustjs
[dust]: http://akdubya.github.io/dustjs
[dust-vcs]: https://github.com/akdubya/dustjs
[handlebars]: http://handlebarsjs.com
[handlebars-vcs]: https://github.com/wycats/handlebars.js
[ember-handlebars]: https://guides.emberjs.com/release/templates/handlebars-basics
[ember-handlebars-vcs]: https://github.com/emberjs/ember.js
[mustache]: https://mustache.github.io/mustache.5.html
[mustache-vcs]: https://github.com/janl/mustache.js
[jinja]: http://jinja.pocoo.org
[jinja-vcs]: https://github.com/pallets/jinja
[tmpl-toolkit]: http://template-toolkit.org
[tmpl-toolkit-vcs]: http://template-toolkit.org/download/index.html