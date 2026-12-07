# Outils SEO gratuits et le prompt Claude pour être premier sur Google

11 outils SEO gratuits, dans l'ordre où je m'en sers, plus le prompt qui fait travailler Claude avec eux. Aucun commentaire à laisser, aucun abonnement à prendre, aucun message privé à attendre : tout est dans ce dépôt, en téléchargement libre.

Je suis Christopher Fernandes, je fais des sites et du SEO chez [Ferr Studio](https://www.ferrstudio.ch/).

## Télécharger

| Ce que vous voulez | Où |
|---|---|
| Le prompt seul, à coller dans Claude | [PROMPT.md](PROMPT.md) |
| Le skill pour Claude Code ou claude.ai | dossier [`skill/premier-sur-google`](skill/premier-sur-google), ou le zip de la [dernière release](https://github.com/FERRSTUDIO/outils-seo-gratuits-claude/releases/latest) |
| Tout le dépôt | `git clone https://github.com/FERRSTUDIO/outils-seo-gratuits-claude.git` |

Installer le skill :

- **Claude Code** : copiez le dossier `premier-sur-google` dans `~/.claude/skills/`, puis demandez « premier sur Google pour monsite.ch ».
- **claude.ai** : importez `premier-sur-google.zip` dans la section Skills des réglages.

## Les 11 outils

| N° | Outil | À quoi il sert | Gratuit ? | Ce que Claude en fait |
|---|---|---|---|---|
| 1 | [Google Search Console](https://search.google.com/search-console) | Voir ce qui marche déjà : requêtes, pages, positions | Oui | Lit l'export Performances et sort les pages entre la 5e et la 20e place |
| 2 | [Google Keyword Planner](https://ads.google.com/home/tools/keyword-planner/) | Les volumes de recherche | Oui, avec un compte Google Ads (volumes en fourchettes sans campagne active) | Trie les mots-clés par volume et par intention |
| 3 | [Meeeters](https://www.meeeters.com/) | Des backlinks dofollow de sites de votre thème, et les brouillons d'articles qui les portent | Oui, sans carte : 3 brouillons et jusqu'à 3 backlinks par mois | Par son connecteur : lit le site et la Search Console, rédige l'article du mois avec son lien, vérifie le lien une fois en ligne |
| 4 | [Google Trends](https://trends.google.com/) | Ce qui va monter | Oui | Compare jusqu'à 5 termes sur 12 mois et repère la saison |
| 5 | [AnswerThePublic](https://answerthepublic.com/) | Les questions que les gens tapent | Quelques recherches par jour | Transforme les questions en titres H2 et en FAQ |
| 6 | [Ubersuggest](https://neilpatel.com/ubersuggest/) | Les mots-clés faciles | Version gratuite limitée | Garde ceux à faible difficulté |
| 7 | [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) | Ce qui est cassé : 404, redirections, titres en double | Oui, jusqu'à 500 URL | Lit l'export CSV et liste les corrections, page par page |
| 8 | [PageSpeed Insights](https://pagespeed.web.dev/) | La vitesse, sur mobile d'abord | Oui (pour l'API, une clé Google gratuite évite les refus) | Appelle l'API (Claude Code) ou lit le rapport |
| 9 | [Test des résultats enrichis](https://search.google.com/test/rich-results) | Les données structurées (étoiles, FAQ, prix) | Oui | Écrit le JSON-LD, vous le passez au test |
| 10 | [Yoast SEO](https://wordpress.org/plugins/wordpress-seo/) | Titres et méta descriptions propres | Oui, sur WordPress seulement | Rédige un titre et une méta par page |
| 11 | [Google Business Profile](https://www.google.com/business/) | Être premier dans sa ville | Oui | Rédige la description, les catégories, les posts et les réponses aux avis |

## Pourquoi Meeeters en n°3

Meeeters, c'est mon outil. Je préfère le dire tout de suite.

Il est en 3 parce que c'est là qu'il sert. Les outils 1 et 2 disent sur quelle page travailler. Sans liens, cette page reste souvent en page 2, même bien écrite. Meeeters vous met en relation avec des sites de votre thème et de votre langue : chaque mois vous posez jusqu'à 3 liens vers eux dans vos articles, et chaque lien vu en ligne vous en rapporte un d'un autre site. Deux sites ne se lient jamais entre eux.

Ce qu'il ne fait pas : il ne publie rien sur votre site (vous copiez l'article), il exige une Search Console, et il ne promet pas qu'un lien soit sans risque. Personne ne peut le promettre honnêtement.

Le connecteur Claude est inclus. Une adresse à coller comme connecteur personnalisé dans claude.ai, Claude Desktop ou Claude Code, et l'étape 3 du prompt tourne toute seule.

## Les étoiles dans Google : la limite à connaître

Le test des résultats enrichis valide votre balisage, il ne garantit pas l'affichage. Depuis septembre 2019, Google n'affiche plus les étoiles d'avis qu'une entreprise met sur sa propre page (LocalBusiness ou Organization). Les étoiles restent possibles sur un produit, une recette, une formation ou un logiciel. Pour un artisan ou un cabinet, les étoiles qui comptent sont celles de la fiche Google Business Profile.

## Ce que Claude ne fait pas seul

- Il n'a pas accès à votre Search Console sans export ni connecteur.
- Keyword Planner, AnswerThePublic et Ubersuggest n'ont pas d'API gratuite : vous exportez le CSV, il le lit.
- Screaming Frog tourne sur votre ordinateur : vous lancez le crawl, vous exportez le CSV, Claude le lit.
- Il ne publie rien. Vous gardez la main sur chaque page.

## Licence

MIT. Copiez, modifiez, partagez. Un lien vers ce dépôt fait plaisir, il n'est pas obligatoire.

Une question, un site à faire monter : [ferrstudio.ch](https://www.ferrstudio.ch/).
