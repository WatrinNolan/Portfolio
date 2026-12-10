# Mon portfolio

Site statique (HTML, CSS, JS). Aucun outil à installer.

## Structure

```
index.html          le site (design et logique)
data/content.json   votre profil et vos articles
assets/             vos images (à créer)
```

## Publier sur GitHub Pages

1. Créez un dépôt sur GitHub (ex. `portfolio`) et envoyez-y ces fichiers.
2. Dans le dépôt : **Settings → Pages**.
3. **Source** : « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. Après une minute, le site est en ligne sur `https://VOTRE-PSEUDO.github.io/portfolio/`.

## Ajouter un article

Ouvrez `data/content.json` (directement sur GitHub avec l'icône crayon), ajoutez un bloc dans `"articles"`, puis validez (« Commit »). Le site se met à jour en une minute.

**Article publié chez un média** (le lien s'ouvre sur son site) :

```json
{
  "slug": "mon-interview",
  "titre": "Titre de l'article",
  "date": "2026-12-10",
  "media": "Nom du média",
  "resume": "Une ou deux phrases.",
  "url": "https://lien-vers-l-article",
  "tags": ["Interview"]
}
```

**Article écrit sur le site** (sans `url`, avec `contenu`) : voir l'exemple dans le fichier. Un texte seul est un paragraphe, `{ "titre": "..." }` un intertitre, `{ "image": "assets/photo.jpg", "alt": "...", "credit": "..." }` une image.

Règles : le `slug` est unique, sans espace ni accent. La `date` est au format `AAAA-MM-JJ`. Les articles sont triés automatiquement du plus récent au plus ancien. Attention aux virgules entre blocs.

## Tester en local

Le navigateur bloque la lecture du JSON si vous double-cliquez sur `index.html`. Dans le dossier du projet :

```
python3 -m http.server
```

Puis ouvrez http://localhost:8000.
