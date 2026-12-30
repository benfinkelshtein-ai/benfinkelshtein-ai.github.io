# benfinkelshtein-ai.github.io

Plain HTML, CSS and JavaScript. There is no template and no build step.

| To change | Edit |
| --- | --- |
| Any text, papers, news, jobs, talks | `index.html` |
| Colours, type, spacing | `assets/style.css` (colours are at the top) |
| The hero graph, publication filters | `assets/main.js` |
| CV | Add the PDF to `assets/pdf/`, then update both links to it in `index.html` |

**Add a paper:** in `index.html`, copy a `<li class="pub">` block into the right year. Set `data-topics` to one or more of `foundation`, `large`, `theory`, `architectures`, `robust`.

**Preview:** run `python3 -m http.server` in this folder and open http://localhost:8000.

**Publish:** push to `main`. GitHub Pages serves this branch directly.

The address `benfinkelshtein-ai.github.io` appears at the top of `index.html` (link previews). Change it there if the address changes.
