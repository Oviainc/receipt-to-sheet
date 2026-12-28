# Reçu en tableau

Reçu en tableau transforme une photo de reçu ou un texte de reçu collé en une ligne vérifiée d'un tableau de dépenses avec export CSV, pour les petites entreprises et les travailleurs indépendants.

![Aperçu de l'outil : un tableau de dépenses avec trois lignes de reçus et une ligne de totaux](assets/preview.svg)

**Essayez-le :** https://oviainc.github.io/receipt-to-sheet/

## Ce que nous avons construit

Nous avons construit cet outil pour la pile que toute petite entreprise connaît bien : des reçus papier dans un tiroir, dans une boîte à gants, dans une poche de manteau, chacun une petite dépense dont les livres ont besoin et que personne ne veut taper. Ici, un reçu devient une ligne en moins d’une minute, et le tableau est prêt à télécharger chaque fois que les livres en ont besoin.

Avec cet outil, nous pouvons :

- Ouvrir sur une **entreprise fictive de démonstration**, Verano Studio, dont les trois reçus fictifs siègent déjà extraits en lignes sur le tableau, sous une bannière clairement indiquée, pour que les totaux et le téléchargement CSV aient déjà de quoi travailler ; un clic efface la démonstration définitivement et repart de zéro
- Ajouter une **photo** de reçu et lire son texte sur l’appareil lorsque le navigateur le permet (le moteur de lecture Tesseract.js tourne dans la page, chargé depuis un réseau public de diffusion), ou **coller le texte du reçu** directement ; la photo elle-même n’est jamais stockée et ne quitte jamais l’appareil
- **Extraire le reçu en une ligne du tableau** : magasin, date, un résumé des articles, sous-total, une première colonne de taxe, une deuxième colonne de taxe, total, mode de paiement et catégorie, lus depuis le texte du reçu en français, en anglais ou en espagnol, avec décimales à virgule ou à point
- Garder **vides les champs qu’un reçu ne montre pas, jamais inventés** : une ligne de taxe absente laisse sa colonne de taxe vide, un reçu sans date laisse la date vide, et chaque chiffre du tableau peut être vérifié contre le papier avant que la ligne parte où que ce soit
- Garder **chaque cellule du tableau modifiable sur place** : sélectionnez une cellule et tapez pour la corriger, ajoutez une ligne à la main, ou supprimez une ligne ; la ligne des totaux recalcule le sous-total, les deux colonnes de taxes et le total à partir des lignes telles qu’elles sont
- **Garder la devise sur la ligne** : chaque ligne de reçu porte son propre code de devise à trois lettres, rempli depuis le reçu lorsque le reçu en nomme une et laissé vide sinon, et le code voyage dans le CSV et la sauvegarde JSON
- **Classer chaque reçu sous son mois**, lu depuis la date déjà portée par sa ligne, sans rien changer à la façon dont le dossier est stocké : un sélecteur de mois au-dessus du tableau montre un mois à la fois ou tous les mois, une bande récapitulative donne à chaque mois son nombre de reçus, son sous-total, ses taxes et son total, et le choix d’un mois réduit le tableau, les chiffres en un coup d’oeil et la ligne des totaux à ce mois ; modifier la date d’une ligne reclasse la ligne aussitôt, et un reçu sans date siège dans un groupe Sans date clairement indiqué, en dernier dans la liste
- **Signaler le reçu qui peut figurer deux fois sur le tableau** : deux lignes avec le même magasin, la même date, le même total et la même devise sont listées dans une section Contrôle des doublons avec le montant compté en trop, et une ligne qui correspond à une ligne déjà sur le tableau est signalée au moment de son extraction ; le contrôle signale seulement, une personne décide, et rien n’est retiré ni fusionné, parce que deux achats réels peuvent se ressembler
- **Relire le tableau par catégorie** : une section Par catégorie regroupe chaque ligne selon la catégorie qui y est écrite, avec le nombre de reçus, le sous-total, les taxes et le total dans chaque catégorie et la part de chaque catégorie dans le total du tableau, la plus grosse d’abord ; une ligne sans catégorie écrite se tient dans son propre groupe, pour que les dépenses non classées soient un chiffre lu à la clôture, pas une surprise dedans
- **Relire le tableau par magasin** : une section Par magasin regroupe chaque ligne selon le magasin qui y est écrit, avec le nombre de reçus, le sous-total, les taxes et le total dans chaque magasin et la part de chaque magasin dans le total du tableau, le plus gros d’abord ; une ligne sans magasin écrit se tient dans son propre groupe, pour que les dépenses sans magasin au dossier soient un chiffre lu à la clôture, pas un nom manquant dedans
- **Relire le tableau par mode de paiement** : une section Par mode de paiement regroupe chaque ligne selon le mode de paiement qui y est écrit, avec le nombre de reçus, le sous-total, les taxes et le total payé de chaque façon et la part de chaque mode dans le total du tableau, le plus gros d’abord ; une ligne sans mode de paiement écrit se tient dans son propre groupe, pour que les dépenses sans façon de payer au dossier soient un chiffre lu à la clôture, pas un manque trouvé dedans
- **Relire le tableau par devise** : une section Par devise regroupe chaque ligne selon la devise qui y est écrite, avec le nombre de reçus, le sous-total, les taxes et le total dans chaque devise, chaque total dans cette devise seulement et jamais ajouté à une autre, le plus de reçus d’abord ; une ligne sans devise écrite se tient dans son propre groupe, pour que les dépenses sans devise au dossier soient un chiffre lu à la clôture, pas un ajout silencieux à un total auquel elles n’appartiennent pas
- **Contrôler la complétude du tableau** : une section Contrôle de complétude relit chaque ligne selon ce qui lui manque encore, compte les lignes à qui manque chaque champ essentiel, magasin, date, articles, sous-total, total, catégorie, mode de paiement et devise, et les lignes qui les portent tous, pour que les lignes incomplètes soient un chiffre lu à la clôture, pas un manque trouvé par le comptable
- **Télécharger le tableau en CSV à tout moment** : tout le tableau, ou le mois affiché lorsqu’un mois est choisi, une ligne par reçu, des colonnes prêtes pour la comptabilité, et une ligne de totaux, prêt pour la tenue des livres ; le nom du fichier porte le mois lorsqu’un seul mois est téléchargé (par exemple receipt-to-sheet-2026-12.csv)
- Exporter et importer une **sauvegarde JSON** de tout, dans le même format familial que les autres outils OVIA utilisent, pour que le dossier puisse passer à un autre appareil ou d’un outil à l’autre
- Travailler dans l’ensemble complet des langues OVIA depuis un seul **sélecteur de 76 langues**, avec les exports et les en-têtes du CSV écrits en français, en anglais ou en espagnol

## Pour qui nous l’avons construit

Les petites entreprises, les métiers, les équipes de terrain, les studios et les indépendants qui dépensent de l’argent réel contre des reçus papier chaque semaine et remettent la pile à un comptable, à une tenue de livres ou à un tableur à la fin du mois, dans une langue ou dans trois.

## Les langues, correctement

L’interface porte l’ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l’anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. L’extraction lit le texte des reçus en **français, en anglais et en espagnol** dès le départ, y compris les libellés de taxes que ces langues impriment, l’IVA compris sur les reçus en espagnol, et les en-têtes du CSV ainsi que les textes du tableau sont écrits en **français, anglais ou espagnol**, dans la langue rédigée à la main qui est choisie. Rien ici ne passe par une traduction automatique mot à mot dans ces trois langues.

## Comment l’avantage se construit

- **Vos dossiers s’accumulent ici.** Chaque reçu vérifié dans le tableau s’ajoute à une archive de dépenses structurée : magasins, dates, catégories, taxes et totaux qui peuvent se chercher, s’additionner et se remettre. Ce dossier qui grandit est un coût de changement qu’aucune boîte de papier ne peut égaler.
- **La profondeur des langues est le créneau.** Les outils mondiaux de dépenses lisent les reçus en anglais et traitent les reçus en français comme une pensée tardive. Nous lisons les trois dès le départ, décimales à virgule comprises, avec les deux colonnes de taxes gardées séparées comme les reçus les impriment, et l’interface porte 76 langues.
- **La routine hebdomadaire des dépenses crée l’habitude.** Les reçus arrivent chaque semaine, et le tableau est l’endroit où ils atterrissent : numériser, vérifier, télécharger. Un outil qui tient dans le rythme hebdomadaire reste.
- **Les catégories sont là où se lit l’histoire de l’argent.** Un tableau qui ne fait que tout additionner dit ce qui a été dépensé, jamais en quoi. La vue Par catégorie relit les lignes accumulées selon la catégorie de chacune, pour que les plus grosses catégories, et les lignes qui ne portent encore aucune catégorie, soient visibles à chaque clôture, et que les catégories contre lesquelles l’import de Ledger Estimate comptabilise soient vérifiées avant que les lignes partent.
- **Les magasins sont là où l’argent se concentre.** Un tableau qui ne fait que tout additionner dit ce qui a été dépensé, jamais où. La vue Par magasin relit les lignes accumulées selon le magasin de chacune, pour que les magasins qui portent le plus de dépenses, et les lignes qui ne portent encore aucun magasin, soient visibles à chaque clôture, prêts pour la lecture mensuelle par fournisseur et pour le rapprochement avec le relevé.
- **Les modes de paiement sont là où le rapprochement avec le relevé se fait.** Un tableau qui ne fait que tout additionner dit ce qui a été dépensé, jamais comment cela a été payé. La vue Par mode de paiement relit les lignes accumulées selon le mode de paiement de chacune, pour que le total payé sur chaque carte ou compte, et les lignes qui ne portent encore aucun mode, soient visibles à chaque clôture, prêts à filtrer et à comparer aux relevés bancaires et de carte.
- **Les devises ne s’additionnent jamais.** Un total qui mélange les devises est un chiffre qui n’est dans aucune devise. La vue Par devise relit les lignes accumulées selon la devise de chacune, pour que ce qui a été dépensé dans chaque devise se tienne dans cette devise, prêt à rapprocher du relevé débité dans celle-ci, et les lignes qui ne portent encore aucune devise sont visibles à chaque clôture au lieu de se cacher dans un total mélangé.
- **Ce qui manque est nommé, pas découvert.** Un dossier qui ne peut pas dire qui a été payé, quand, pour quoi, combien, ni de quelle façon est une question qui attend à la clôture. Le contrôle de complétude relit les lignes accumulées champ par champ, pour que les lignes à qui manque encore un magasin, une date, leurs articles, un sous-total, un total, une catégorie, un mode de paiement ou une devise soient visibles à chaque clôture, pendant que l’achat est encore assez frais pour être complété.
- **Un doublon repéré, c’est de l’argent compté une fois.** Le même reçu arrive par photo, par papier et par courriel, et chaque voie peut le remettre sur le tableau. Le contrôle des doublons lit les lignes déjà sur le tableau, alors plus l’archive grandit, plus le contrôle a de matière à comparer.
- **Le rien inventé fait la confiance.** Un numériseur qui devine un chiffre empoisonne les livres en silence. Ici, un champ non lu reste vide et visible, pour que le tableau se vérifie ligne par ligne, et la vérification prend quelques secondes parce que seules les cellules douteuses demandent des yeux.
- **Le tableau voyage.** Le CSV entre dans le travail de comptabilité de Ledger Estimate, et les mêmes lignes passent par le format de sauvegarde JSON partagé, pour qu’un reçu capté sur un téléphone finisse le mois dans les livres sans être tapé deux fois.

## Intégration avec les autres outils

Le CSV de ce tableau entre directement dans le travail de comptabilité de **Ledger Estimate**, où les factures, les paiements et les relevés sont conservés. Les totaux de dépenses de ce tableau alimentent le même dossier que **Quote Invoice Chase** relance pour les paiements, pour que l’argent qui sort et l’argent dû tiennent dans une seule histoire. Les lignes passent d’un outil à l’autre par CSV et par le format de sauvegarde JSON partagé.

## Local d’abord et privé

Il n’y a ni compte ni serveur pour le dossier. Tout est stocké uniquement dans le stockage local du navigateur, sur l’appareil où l’outil est utilisé. Les photos de reçus sont lues sur l’appareil et ne sont jamais stockées ni envoyées nulle part par cet outil. Une exception honnête : lorsqu’une langue hors des trois rédigées à la main est choisie, le texte de l’interface passe par le même flux de traduction que le site OVIA, qui peut appeler un service de traduction web pour les seuls textes de l’interface, jamais pour les données des reçus. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

## Limites honnêtes

La précision de la lecture dépend de la photo : un reçu net, plat et bien éclairé se lit bien, et un reçu pâli ou froissé peut mal se lire. La lecture de photo dépend aussi du navigateur ; lorsque le moteur de lecture est indisponible ou qu’une lecture échoue, l’application le dit clairement et le chemin du texte collé fonctionne toujours. L’extraction est un brouillon à vérifier, pas un livre final : le tableau est construit pour que chaque ligne extraite soit vérifiée par l’utilisateur, cellule par cellule, avant l’export.

## Pour commencer

Ouvrez l’outil, ajoutez une photo de reçu ou collez le texte du reçu, extrayez, vérifiez la ligne sur le tableau, et téléchargez le CSV chaque fois que les livres en ont besoin. Aucune étape d’inscription ne se met en travers.

## La version gérée : Get Paid and Stop Leaking

Nous avons conçu Reçu en tableau comme la porte d’entrée gratuite de **Get Paid and Stop Leaking**, le système OVIA pour l’argent qui entre et l’argent qui sort. Le tableau reste gratuit dans tous les cas, et le dossier reste le vôtre. Lorsque la pile hebdomadaire de reçus dépasse un tableau vérifié à la main, le système géré reprend le même rythme : reçus lus à leur arrivée, lignes vérifiées et classées, totaux de dépenses prêts pour les livres, et la relance de l’argent dû qui tourne à côté. Le système est simplement là lorsque le travail mérite d’être confié.

## Licence

MIT, voir `LICENSE`.
