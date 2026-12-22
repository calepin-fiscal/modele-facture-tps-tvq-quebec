# Modèle de facture et suivi TPS/TVQ (Québec) — Excel gratuit

Deux classeurs Excel gratuits, en français, pour les travailleurs autonomes et pigistes du Québec. Sans macro, sans inscription. Ils s'ouvrent dans Excel, Numbers et Google Sheets.

| Fichier | À quoi il sert |
|---|---|
| [modele-facture-tps-tvq.xlsx](modele-facture-tps-tvq.xlsx) | Facture avec TPS et TVQ calculées, ou sans taxes si vous n'êtes pas inscrit. Il indique les renseignements exigés selon le montant. |
| [suivi-tps-tvq-trimestre.xlsx](suivi-tps-tvq-trimestre.xlsx) | Un trimestre de factures et de dépenses : taxes perçues, CTI, RTI et montant net à remettre. |

Pour télécharger : ouvrez le fichier, puis « Download raw file » (icône ⬇ en haut à droite).

## Les calculs utilisés

- **TPS** : 5 % du prix avant taxes.
- **TVQ** : 9,975 % du prix avant taxes (jamais sur un montant qui contient déjà la TPS).
- **Retrouver le prix avant taxes** : total ÷ 1,14975.
- **Taxe nette** : TPS perçue − CTI, et TVQ perçue − RTI, chacune de son côté. Repas et frais de représentation : 50 % des taxes payées.

Exemple : 600,00 $ avant taxes → TPS 30,00 $ + TVQ 59,85 $ = 689,85 $.

Formules Excel, avec le prix avant taxes en `B2` :

```
TPS    =ARRONDI(B2*5%;2)
TVQ    =ARRONDI(B2*9,975%;2)
Total  =B2+ARRONDI(B2*5%;2)+ARRONDI(B2*9,975%;2)
```

## Ce que doit montrer une facture

| Total, taxes comprises | Renseignements |
|---|---|
| Moins de 100 $ | Nom du fournisseur, date, total (pour la TVQ : aussi le montant de taxe et la description) |
| De 100 $ à 499,99 $ | En plus : montant de chaque taxe et numéros d'inscription TPS et TVQ |
| 500 $ ou plus | En plus : nom du client, modalités de paiement, description |

Pas inscrit (petit fournisseur, ventes taxables d'au plus 30 000 $) ? Aucune taxe et aucun numéro de taxe sur la facture.

## Dates limites 2027 (déclarants trimestriels, trimestres civils)

1er février · 30 avril · 2 août · 1er novembre 2027 (reports officiels compris).

- [Trouver votre date exacte et l'ajouter à votre agenda](https://calepin-fiscal.github.io/dates-limites-declaration-tps-tvq.html)
- [Déclaration annuelle : 30 avril et 15 juin, test des acomptes](https://calepin-fiscal.github.io/declaration-annuelle-tps-tvq-travailleur-autonome.html)

## Autres outils

Gratuits, sans inscription : [calculateur TPS/TVQ](https://calepin-fiscal.github.io/), [seuil de 30 000 $](https://calepin-fiscal.github.io/seuil-petit-fournisseur.html), [méthode rapide ou régulière](https://calepin-fiscal.github.io/methode-rapide-tps-tvq.html).

Payants, par le même éditeur : la [trousse Excel](https://calepin-fiscal.github.io/trousse.html) (année complète, 4 trimestres, seuil de 30 000 $ ; 14 $, paiement unique) et le [cahier pratique 2027](https://calepin-fiscal.github.io/cahier-pratique-tps-tvq.html) (livre Kindle, 7,99 $).

## Utilisation

Usage gratuit pour vous et votre entreprise. Vous pouvez partager le lien de cette page ; la revente des fichiers n'est pas permise.

Une erreur ou une idée ? Ouvrez une *issue*.

Sources : pages TPS/TVH et TVQ de [Revenu Québec](https://www.revenuquebec.ca/fr/entreprises/taxes/tpstvh-et-tvq/). Information générale, pas un avis fiscal ; ne remplace pas un comptable.
