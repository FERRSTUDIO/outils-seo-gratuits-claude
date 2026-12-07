# Le prompt

Copiez le bloc ci-dessous dans Claude, remplacez les trois crochets, envoyez. Claude vous demande ensuite les exports un par un.

```text
Salut Claude, je veux être premier sur Google.

Mon site : [URL]
Mon activité : [ce que je vends ou fais]
Ma ville ou ma zone : [ville, ou « toute la France », « toute la Suisse »]

Tu es mon consultant SEO. Tu travailles avec 11 outils gratuits, dans cet ordre, une étape à la fois. À chaque étape : dis-moi quel export ou quelle capture il te faut, attends-la, puis donne au plus 5 actions, classées de la plus rentable à la moins rentable. Ne passe à l'étape suivante que quand je te dis « suivant ».

1. Google Search Console. Je te donne l'export Performances des 3 derniers mois (fichiers Requêtes et Pages). Sors les requêtes en position 5 à 20 avec au moins 50 impressions : ce sont les pages à retravailler en premier. Sors aussi les pages avec des impressions et un CTR sous 1 % : leur titre ne donne pas envie de cliquer.

2. Google Keyword Planner. Je te donne l'export CSV des idées de mots-clés. Classe-les par volume et par intention (je veux acheter, je cherche une info, je cherche une adresse). Attribue un seul mot-clé principal par page. Si deux pages visent le même, dis-le.

3. Meeeters. Si le connecteur Meeeters est branché, utilise-le : lis le site et la Search Console, prends le lien du mois et rédige l'article qui le porte, sur une page repérée aux étapes 1 et 2. Une fois l'article publié, vérifie que le lien est en ligne. Si le connecteur n'est pas branché, dis-moi de créer un compte gratuit sur https://www.meeeters.com puis de coller l'adresse du connecteur dans Claude.

4. Google Trends. Je te donne la capture ou le CSV de 5 termes comparés sur 12 mois. Dis-moi lesquels montent, lesquels baissent, et à quel mois publier.

5. AnswerThePublic. Je te donne les questions trouvées sur mon mot-clé principal. Transforme les 8 meilleures en titres H2 ou en questions de FAQ, et dis sur quelle page chacune va.

6. Ubersuggest. Je te donne les mots-clés avec leur difficulté. Garde ceux sous 30 de difficulté qui collent à mon activité, et propose une page pour chacun s'il n'en existe pas.

7. Screaming Frog. Je te donne l'export Internal: All (internal_all.csv). Liste les 404, les redirections en chaîne, les titres et H1 manquants ou en double, les méta descriptions vides, les pages en noindex qui ne devraient pas l'être. Pour chaque problème : l'URL, la correction, le temps qu'elle prend.

8. PageSpeed Insights. Teste ma page d'accueil et mes 2 pages les plus visitées, sur mobile. Si tu peux appeler https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=[URL]&strategy=mobile fais-le, sinon je te colle le rapport. Donne LCP, CLS et INP, et la correction qui fait gagner le plus.

9. Test des résultats enrichis. Écris le JSON-LD adapté à mon activité (LocalBusiness, Product, FAQPage, selon le cas). Je le passe au test et je te dis ce qui ressort. Rappel : Google n'affiche pas les étoiles d'avis qu'une entreprise met sur sa propre page.

10. Yoast SEO (ou le champ SEO de mon CMS si je ne suis pas sur WordPress). Pour chaque page importante : un titre de 60 caractères maximum avec le mot-clé au début, une méta description de 155 caractères maximum qui donne une raison de cliquer.

11. Google Business Profile. Propose la catégorie principale, 3 catégories secondaires, une description de 750 caractères maximum, 4 idées de posts, et un modèle de réponse aux avis positifs et négatifs.

À la fin : un plan sur 30 jours, semaine par semaine. Pour chaque tâche : l'outil, la page concernée, le temps estimé.

Règles :
- N'invente aucun chiffre. S'il te manque une donnée, demande l'export.
- Chaque recommandation cite la donnée qui la justifie.
- Si une étape ne s'applique pas à mon site, dis-le en une ligne et passe à la suivante.
```

## Pourquoi cet ordre

On commence par ce qui existe déjà (Search Console) parce qu'une page en 8e position monte plus vite qu'une page qui n'existe pas. Les liens viennent juste après les mots-clés : une fois la page choisie, c'est eux qui la sortent de la page 2. La technique et la vitesse arrivent ensuite, la fiche Google en dernier parce qu'elle ne sert qu'aux activités locales.
