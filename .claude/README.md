# `.claude/` — réglages Claude Code du projet

JSON n'accepte pas de commentaires : ce qui suit documente le dispositif.

## Un seul fichier, aucun secret

`settings.json` est **versionné** et se suffit à lui-même : dix variables, toutes
publiques. Un projet neuf n'a **rien à provisionner**.

`settings.local.json` n'est plus nécessaire au démarrage. Il n'apparaît que si le
projet accumule des `permissions.allow`, et reste non versionné.

## Les trois mécanismes, qu'aucun n'implique les autres

| Ce qui est en jeu | Variables |
| --- | --- |
| **Authentifier** la connexion git | `GIT_SSH_COMMAND` — `IdentitiesOnly=yes` obligatoire, sinon ssh propose les `id_*` de Damien d'abord et GitHub retient `dClauzel`. **Nécessaire, pas suffisant** : voir « Sandbox » ci-dessous |
| **Attribuer** le commit | `GIT_AUTHOR_*`, `GIT_COMMITTER_*` — l'attribution se fait sur le **courriel**, jamais sur la clé |
| **Signer** le commit | `GIT_CONFIG_*` → `gpg.format=ssh` + `user.signingkey`. Sans eux, le `commit.gpgsign true` global de `~/.gitconfig` fait signer par la clé GPG **personnelle** de Damien, et GitHub refuse en `unknown_key` |

## Sandbox : l'authentification ne tient pas

Le sandbox Bash de Claude Code **remplace** `GIT_SSH_COMMAND` par sa commande de
proxy (`socat`, sans `-i`) : sous sandbox, un git réseau s'authentifie en
`dClauzel`, `settings.json` intact. `GIT_CONFIG_*` est en revanche **complété**
(clés 0–1 conservées) : attribution et signature tiennent. Mesures du 2026-09-24,
dClauzel-Banquise/Claude_config#34.

Parade globale, déployée par `Claude_config` : le hook
`dClauzel_garde-identite-ssh.sh` refuse `push`, `fetch`, `pull`, `clone` et
`ls-remote` sous sandbox sur un dépôt migré ; l'agent relance la même commande
hors sandbox (`dangerouslyDisableSandbox: true`, **sans** `allowed_domains`).

⛔ **Contrat avec `Claude_config`** : le hook reconnaît un dépôt migré à la chaîne
`agents@Clauzel.eu` dans `.claude/settings.json`. Renommer ou déplacer la clé
désarme le hook, sans erreur — prévenir `Claude_config` avant.

## Dépôt existant transféré dans l'organisation

Le modèle ne couvre que les dépôts **créés** à partir de lui. Sans
`.claude/settings.json`, un commit d'agent part sous le nom de Damien, signé de sa
clé GPG, et le hook ci-dessus ne protège rien (issue #2). Au transfert, **avant la
première session d'agent** :

1. copier `.claude/settings.json` et `.claude/README.md` du modèle ;
2. les versionner ;
3. ouvrir une nouvelle session, faire les contrôles ci-dessous.

## Et `gh` ?

Rien ici. Le PAT des agents vit en **portée utilisateur**, dans
`~/.claude/settings.json` (`env.GH_TOKEN`), déployé par `Claude_config` et propagé
par Syncthing. C'est une **valeur**, donc portable quel que soit le compte de la
machine — contrairement à un chemin, qui ne l'est pas (mesuré le 2026-09-16 :
Claude Code ne développe ni `~` ni `$HOME` dans `env`).

`GH_TOKEN` prime sur le `GITHUB_TOKEN` que Claude Code injecte avec le jeton de
Damien : rien à neutraliser ici. Sur un dépôt **non migré**, où les agents doivent
au contraire utiliser ses accès, poser `"GH_TOKEN": ""` dans le `settings.json` du
projet — une valeur vide en portée projet écrase bien la portée utilisateur.

⛔ **Rien de tout ça dans `git config --global`** — ce sont les réglages de Damien,
dont les commits doivent rester signés en GPG.

⛔ **Ne pas ajouter `permissions.defaultMode`** : seul `auto` est valable, et
uniquement en portée utilisateur.

⛔ **Ne pas rapatrier ces clés dans `settings.local.json`.** Les blocs `env` des
deux portées fusionnent clé à clé, le local primant : une clé des deux côtés rend
la version versionnée **inerte**, sans erreur ni signal.

## Contrôle — les quatre volets

```bash
git var GIT_AUTHOR_IDENT        # → dClauzel-agents   (attribution)
git config --get gpg.format     # → ssh               (signature)
gh api user --jq .login         # → dClauzel-agents   (écritures GitHub)
eval "$GIT_SSH_COMMAND -T git@github.com"
                                # → Hi dClauzel-agents! hors sandbox,
                                #   Hi dClauzel! dedans (authentification git)
```

`ssh -T git@github.com` ne lit jamais `GIT_SSH_COMMAND` : il ne prouve rien.

⚠️ Ces variables sont lues au **démarrage de session**, jamais dans la session en
cours.
