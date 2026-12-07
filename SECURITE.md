# Sécurité du site dedcut.com

Le site est statique : il n'a ni base de données, ni compte, ni formulaire, ni clé secrète. Rien ne tourne sur un serveur à nous : GitHub Pages sert les fichiers tels quels.

## Ce qui protège chaque page

Au début du `<head>` de **chaque** page HTML, juste après `<meta charset="utf-8">`, il y a ce bloc :

```html
<!--secu--><meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; media-src 'self'; font-src 'self'; connect-src 'self' https://api.github.com; object-src 'none'; base-uri 'self'; form-action 'none'; frame-src 'none'; worker-src 'none'; manifest-src 'self'; upgrade-insecure-requests"><meta name="referrer" content="strict-origin-when-cross-origin"><script>if(window.top!==window.self){try{window.top.location.replace(location.href)}catch(e){document.documentElement.style.display="none"}}</script><!--/secu-->
```

- **Content-Security-Policy** : la page ne peut charger que ses propres fichiers et ne peut appeler que `api.github.com`, pour lire la dernière version. Un script, une image ou un envoi de données vers un autre site est bloqué par le navigateur.
- **referrer** : quand on clique vers un autre site, seul `https://dedcut.com` est transmis, jamais l'adresse complète de la page.
- **Petit script anti-cadre** : si un faux site affiche dedcut.com dans un cadre (`iframe`) pour piéger les visiteurs, la page se cache.

⚠ **Quand les pages sont refaites par le générateur du site, ce bloc doit être remis dans toutes les pages.**

Si une page a besoin d'un nouveau site extérieur (une vidéo YouTube, une police en ligne, etc.), ajoute-le dans la bonne règle :

| Ce qu'on ajoute | Règle à compléter |
|---|---|
| un script | `script-src` |
| une image | `img-src` |
| une vidéo intégrée | `frame-src` |
| un appel `fetch` | `connect-src` |

Sinon, le navigateur la bloque.

## Remettre le bloc dans toutes les pages

Lance cette commande depuis le dossier du site. Elle enlève l'ancien bloc s'il existe, puis remet le nouveau : on peut la lancer plusieurs fois sans risque.

```bash
python3 - <<'PY'
import subprocess,re
CSP=("default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; media-src 'self'; font-src 'self'; connect-src 'self' https://api.github.com; object-src 'none'; base-uri 'self'; form-action 'none'; frame-src 'none'; worker-src 'none'; manifest-src 'self'; upgrade-insecure-requests")
B=('<!--secu--><meta http-equiv="Content-Security-Policy" content="'+CSP+'"><meta name="referrer" content="strict-origin-when-cross-origin">'
   '<script>if(window.top!==window.self){try{window.top.location.replace(location.href)}catch(e){document.documentElement.style.display="none"}}</script><!--/secu-->')
for f in subprocess.run(['git','ls-files','*.html'],capture_output=True,text=True).stdout.split():
  s=open(f,encoding='utf-8').read();t=re.sub(r'<!--secu-->.*?<!--/secu-->\n?','',s,flags=re.S).replace('<meta charset="utf-8">','<meta charset="utf-8">\n'+B,1)
  if t!=s:open(f,'w',encoding='utf-8').write(t)
PY
```

## Autres fichiers

- `.well-known/security.txt` : l'adresse officielle pour signaler une faille (`bugs@dedcut.com`). Change la date `Expires` avant fin 2027.
- `.nojekyll` : il doit rester. Sans lui, GitHub Pages ne sert pas le dossier `.well-known`.

## À vérifier dans les comptes (hors de ce dépôt)

1. **GitHub** :
   - mets la double authentification, avec une clé d'accès (passkey) ou une application, pas les SMS ;
   - c'est le point le plus important : avec ce compte, on peut changer l'installateur que tout le monde télécharge.
2. **GitHub > Settings > Pages** :
   - « Enforce HTTPS » doit être coché ;
   - dans les paramètres du compte, « Pages > Verified domains », vérifie le domaine `dedcut.com` (protection contre le vol du domaine).
3. **Le site où tu as acheté dedcut.com** :
   - mets la double authentification ;
   - verrouille le domaine (« transfer lock »).
4. **E-mails `@dedcut.com`** :
   - ajoute dans les DNS un enregistrement SPF et un enregistrement DMARC (`_dmarc`) ;
   - sans eux, n'importe qui peut envoyer un faux e-mail « de » `bugs@dedcut.com`.
