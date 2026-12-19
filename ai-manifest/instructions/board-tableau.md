# Tableau interne du Board

Le chef et les responsables peuvent lire directement les mandats, fiches et preuves. Le pilote reçoit le résultat dans le fil de direction, même si la page est fermée ou absente. La vue hors ligne ne transporte aucun message.

Préserver les vues existantes. Sur un [Board neuf](board-espace.md), après rédaction des fiches, reprendre ce modèle dans `Board/direction/tableau.py`. Depuis la racine, exécuter `python -B -X utf8 Board/direction/tableau.py`. Python 3.10+ suffit. Sinon réaliser la même vue HTML avec les moyens locaux. Inclure seulement les fiches partageables. Refuser les chemins liés ou ambigus avant toute écriture.

```python
from pathlib import Path
from html import escape
import json
import re

root = Path(__file__).resolve().parents[1]
def read(path):
    if path.resolve() != path or not path.is_relative_to(root):
        raise ValueError(path)
    text = path.read_text("utf-8").strip()
    if not text:
        raise ValueError(path)
    return text

roles = json.loads(read(root / "direction/poles.json"))
if not isinstance(roles, list) or not roles:
    raise ValueError("Annuaire vide")
read(root / "direction/index.md")
groups = set()
seen = set()
cards = []
for r in roles:
    key, note = r["id"], r["file"]
    for part in (key, note):
        if not re.fullmatch("[a-z0-9][a-z0-9-]*", part) or part in {
            "prive", "cache", "temp", "direction", "index"
        }:
            raise ValueError(part)
    if key in seen:
        raise ValueError(key)
    seen.add(key)
    group = escape(r["group"])
    groups.add(group)
    label = escape(r["name"] + " · " + r["title"])
    card = f'<article data-group="{group}"><h2>{label}</h2>{group}'
    for name, title in (("index", "Mandat"), (note, "Travail du pôle")):
        path = f"{key}/{name}.md"
        body = escape(read(root / path))
        card += f'<details><summary>{title}</summary><pre>{body}</pre></details>'
    cards.append(card + "</article>")

options = "".join(f"<option>{g}</option>" for g in sorted(groups))
page = """<!doctype html><!-- Board local v1 --><meta charset=utf-8>
<meta name=viewport content="width=device-width,initial-scale=1"><title>Coordination interne</title>
<style>body{max-width:65rem;margin:auto;padding:2rem;font:1rem/1.6 system-ui}
article{border-top:1px solid #999;padding:1rem}pre{white-space:pre-wrap;
overflow-wrap:anywhere;width:100%}summary{cursor:pointer}</style>
<h1>Coordination interne</h1><a href="direction/index.md">Priorités et mandats</a>
<p>Le chef centralise les échanges et répond au pilote dans son fil. Vue hors ligne, sans envoi.</p>
<label>Recherche <input type=search></label>
<select aria-label="Domaine"><option value="">Tous</option>""" + options
page += "</select>" + "".join(cards) + """<script>
const q=document.querySelector('input'), g=document.querySelector('select');
q.oninput=g.onchange=()=>document.querySelectorAll('article').forEach(a=>{
 a.hidden=(g.value && a.dataset.group!==g.value) ||
 !a.textContent.toLowerCase().includes(q.value.toLowerCase())
});
</script>"""
out = root / "index.html"
if out.resolve() != out:
    raise ValueError(out)
old = read(out) if out.exists() else ""
if old and not old.startswith("<!doctype html><!-- Board local v1 -->"):
    raise ValueError("Vue existante à préserver")
if old != page:
    out.write_text(page, encoding="utf-8")
```

Tester la recherche, un filtre et la lecture d’une fiche. Vérifier l’absence de consigne de copie, le refus d’un rôle invalide et la stabilité d’une seconde génération. La coordination doit fonctionner sans ouvrir cette vue.
