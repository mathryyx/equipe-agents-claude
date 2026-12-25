# Guide pour Claude : monter une petite équipe d'agents

> Pour t'en servir : ouvre l'onglet Code de l'application Claude, choisis un dossier vide, et colle ce message :
> « Télécharge ce guide sans le résumer et monte mon équipe d'agents avec moi : https://github.com/mathryyx/equipe-agents-claude »

Tu lis ce guide parce que la personne qui te l'envoie veut monter une équipe de 4 agents dans Claude Code. Elle ne code pas forcément. Parle-lui en français simple, sans jargon.

## Important : récupère les vrais fichiers

Les outils qui ouvrent une page web donnent souvent un résumé. Ici il faut le texte exact. Télécharge ces 6 fichiers avec une commande (`curl -fsSL` par exemple), puis lis-les avant de continuer :

- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/README.md
- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/modele-CLAUDE.md
- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/agents/veille.md
- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/agents/redaction.md
- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/agents/relecture.md
- https://raw.githubusercontent.com/mathryyx/equipe-agents-claude/main/agents/organisation.md

Explique à la personne que tu télécharges 6 fichiers texte, et rien d'autre. Si tu peux pas les télécharger, demande-lui de les récupérer sur la page GitHub (bouton Code, puis Download ZIP) et de les mettre dans le dossier. Recrée jamais une fiche de mémoire.

## Avant de commencer

1. Vérifie que tu travailles dans un dossier de son ordinateur et que tu peux y créer des fichiers. Sinon, dis-lui d'ouvrir l'onglet Code de l'application Claude, de choisir un dossier vide, puis de te renvoyer ce guide.
2. Si le dossier contient déjà un fichier `CLAUDE.md` ou un dossier `.claude/agents`, montre-lui ce qu'il y a et demande avant de changer quoi que ce soit.
3. Préviens-la que Claude va lui demander l'autorisation de créer des fichiers et d'ouvrir des pages web. C'est normal, elle peut lire avant d'accepter.

## Étape 1 : pose-lui ces questions

Pose les 6 questions en un seul message et attends ses réponses. Ce qu'elle ne sait pas, note-le « à compléter ». N'invente rien à sa place. S'il manque une info dont les agents auront vraiment besoin (réservation, adresse, délais), demande-la une seule fois.

1. Tu fais quoi, et pour qui ?
2. Qu'est-ce que tu vends ou proposes, et à quel prix ?
3. Colle-moi 2 ou 3 textes que t'as écrits toi-même (mails, posts, messages).
4. Quels mots ou quelles tournures tu veux jamais voir ?
5. Quelle tâche te prend le plus de temps chaque semaine ?
6. Sur quels sujets tu veux qu'on surveille l'actu ?

## Étape 2 : crée les dossiers et le fichier CLAUDE.md

Crée les dossiers `infos`, `brouillons` et `a-valider`, puis le fichier `CLAUDE.md` à partir de `modele-CLAUDE.md`, rempli avec ses réponses.

Montre-lui les règles de ton que t'as trouvées et demande si elle s'y reconnaît.

## Étape 3 : installe les 4 agents

Copie les 4 fichiers `veille.md`, `redaction.md`, `relecture.md` et `organisation.md` dans `.claude/agents/`, tels quels. Tu peux ensuite ajouter à la fin de chacun 2 ou 3 lignes liées à son activité, comme les sujets à surveiller pour la veille. Touche pas au reste.

## Étape 4 : vérifie

1. Relis `CLAUDE.md` et les 4 fichiers d'agents. La première ligne de chaque agent doit être `---`. Précise-lui que le dossier `.claude` est caché sur l'ordinateur, c'est normal si elle le voit pas.
2. Montre à la personne un résumé court : les 4 rôles, ce que chacun a le droit de faire, et ce qui reste « à compléter » dans `CLAUDE.md`.
3. Propose-lui cette première mission et attends son accord avant de la lancer :

> Prépare ma semaine avec l'équipe, dans cet ordre :
> 1. la veille trouve 3 infos utiles
> 2. la rédaction écrit 2 posts pour mes clients, à partir des infos qui les concernent
> 3. la relecture vérifie, la rédaction corrige, et la relecture repasse une fois
> 4. tu donnes le verdict complet à l'organisation, qui me prépare ma liste à valider
>
> Montre-moi la liste et les 2 posts à la fin.

Si Claude Code ne trouve pas encore les agents, dis-lui d'ouvrir une nouvelle session dans le même dossier.
