# Brief — Landing page « Geschenkabo FIT for LIFE » (Noël 2026)

> Brief pour Claude Code. Les instructions sont en français, les textes de la page en DE / FR / IT / EN.

## 1. Objectif

Une landing page sur datasport.com qui prolonge le flyer papier « Geschenk-Angebot ». Ce flyer est déposé chez des praticiens et dans des centres sportifs, et son QR code mène à cette page. **Un seul objectif de conversion** : envoyer le visiteur sur la page produit Geschenkabo de fitforlife.ch, avec la formule déjà sélectionnée.

- L'**acheteur** reçoit le **Supergutschein de 50 CHF** (digital). La **personne qui reçoit le cadeau** reçoit l'abonnement, **dès le 1er numéro**, à son adresse.
- Date limite : commander **jusqu'au 17 décembre** pour recevoir la 1re édition à Noël.
- Trafic surtout mobile, depuis un QR code. Le visiteur a déjà vu l'offre : la page doit **reprendre le flyer à l'identique** (même titre, mêmes visuels, mêmes couleurs).

Visuel de référence : `flyer-geschenkabo-reference.png` (fourni avec ce brief).

## 2. Fichiers et conventions

- `public/de/geschenkabo.html`, `public/fr/geschenkabo.html`, `public/it/geschenkabo.html`, `public/en/geschenkabo.html`
- **Avant de coder, regarder une landing page existante dans `public/`** et reprendre sa logique : header/footer Datasport, CSS commun, snippet de tracking, sélecteur de langue, balises `hreflang`, structure des assets.
- Même nom de fichier dans les 4 langues. Balises `hreflang` croisées, plus `x-default` vers la page DE.
- Branding FIT for LIFE dans le contenu :
  - rouge `#ba1422` (bandeau, boutons, badges)
  - fond beige `#e7e0d3` pour les sections alternées
  - blanc
  - éléments décoratifs : branches de sapin et boules de Noël (comme le flyer)

## 3. Données produit (vérifiées en ligne le 20.11.2026)

Page produit : `https://fitforlife.ch/produkt/geschenkabo/` (WooCommerce, produit 7044, champ `attribute_geschenkabo`).

| Formule | Prix | Prix / édition | Économie | Variation ID |
|---|---|---|---|---|
| 8 éditions (1 an) | CHF 98.– | CHF 12.25 | – | 8141 |
| 16 éditions (2 ans) | CHF 160.– | CHF 10.– | CHF 36.– par rapport à 2 × 98.– | 8142 |
| 24 éditions (3 ans) | CHF 210.– | CHF 8.75 | CHF 84.– par rapport à 3 × 98.– | 8143 |

Le bon de 50 CHF est **confirmé pour les 3 formules** (8 / 16 / 24 éditions).

Le Schnupperabo (3 éditions, CHF 20.–, variation 8140) existe aussi dans ce produit. **Il n'est pas montré sur la LP** : ce n'est pas un abonnement annuel, et un bon de 50 CHF pour un achat de 20 CHF n'aurait pas de sens.

**La pré-sélection de la variante par URL fonctionne** (testé : la variante 16 éditions arrive sélectionnée sur la page produit). Ajouter la valeur exacte de l'attribut, encodée en URL :

```
8  : https://fitforlife.ch/produkt/geschenkabo/?attribute_geschenkabo=8-Ausgaben%20FIT%20for%20LIFE%20f%C3%BCr%20nur%20CHF%2098.%E2%80%93
16 : https://fitforlife.ch/produkt/geschenkabo/?attribute_geschenkabo=16-Ausgaben%20FIT%20for%20LIFE%20f%C3%BCr%20nur%20CHF%20160.%E2%80%93
24 : https://fitforlife.ch/produkt/geschenkabo/?attribute_geschenkabo=24-Ausgaben%20FIT%20for%20LIFE%20f%C3%BCr%20nur%20CHF%20210.%E2%80%93
```

⚠️ Si quelqu'un renomme le libellé de la variante dans WooCommerce, la pré-sélection est perdue sans message d'erreur (le menu revient à « Bitte wählen… »). Mettre les 3 URL dans une seule constante JS ou un seul bloc de config, faciles à mettre à jour.

La page produit et le checkout sont **uniquement en allemand**, et le magazine paraît en allemand. Les pages FR / IT / EN doivent le dire clairement (voir les textes).

## 4. Structure de la page (mobile-first)

1. **Hero**
   - logo FIT for LIFE et accroche « Das Schweizer Magazin für Aktivsport »
   - H1 (titre du flyer), sous-titre avec la date limite
   - bouton principal → ancre `#angebot`
   - visuel : 2 ou 3 couvertures et le bandeau rouge « 50 Franken Supergutschein »
   - logos des partenaires du bon (« Einlösbar z.B. bei »)
   - sous le bouton, une ligne de réassurance avec 3 coches
2. **Compte à rebours** : « Noch X Tage bis Bestellschluss » jusqu'au 17.12.2026, 23:59 (Europe/Zurich), à placer sous le hero ou en bandeau en haut de page.
3. **So funktioniert's** : 3 étapes avec icônes.
4. **Le magazine** : titre « Expertenwissen für den Trainingsalltag », 4 ou 5 thèmes en icônes ou tags, 3 ou 4 couvertures.
5. **Offre `#angebot`** : 3 cartes (8 / 16 / 24 éditions). Chacune affiche le prix, le prix par édition, l'économie (16 et 24), « + 50 Franken Supergutschein » et un bouton vers la page produit avec la variante pré-sélectionnée. Badge « Bester Preis pro Ausgabe » sur la carte 24. Sur mobile, les cartes s'empilent ; la carte 8 éditions est en premier (prix d'entrée le plus bas).
6. **Le bon d'achat** : rappel des 50 CHF pour l'acheteur, avec les logos des partenaires.
7. **FAQ** en accordéon (`<details>`).
8. **Dernier bouton**, puis le **texte des conditions**.
9. **Barre fixe en bas d'écran sur mobile** (≤ 768 px) : « Geschenkabo ab CHF 98.– » et un bouton vers `#angebot`. Elle s'affiche quand le bouton du hero n'est plus visible, et disparaît quand la section `#angebot` est à l'écran.

**Moyens de paiement** (confirmés) : carte bancaire, Apple Pay, Google Pay, Klarna, facture. Possibilité d'afficher une petite rangée de logos de paiement sous les cartes de l'offre.

**Après la date limite** (à partir du 18.12.2026, 00:00 Europe/Zurich, contrôle en JS côté client) :
- masquer le compte à rebours ;
- remplacer la phrase sur la date limite par le texte « après la date limite » (voir les textes) ;
- garder le reste.

Mettre la date limite dans une constante. Le bon de 50 CHF n'a **pas de date de fin** : aucune durée de validité ne doit apparaître sur la page.

## 5. Tracking

**URL du QR code** (à générer par lieu) :
`https://www.datasport.com/de/geschenkabo.html?utm_source=flyer&utm_medium=print&utm_campaign=geschenkabo-xmas26&utm_content=<lieu>`
Valeurs prévues pour `utm_content` : `physio`, `fitnesscenter`, `sportshop`… Vérifier le chemin public réel de `public/de/`.

**UTM sur les liens vers fitforlife.ch** (Matomo y mesure les ventes) :
- Si la LP a été ouverte avec des `utm_*`, les **transmettre tels quels** aux liens vers fitforlife.ch, pour garder l'attribution au flyer et au lieu.
- Sinon, utiliser les valeurs par défaut : `utm_source=datasport.com&utm_medium=landingpage&utm_campaign=geschenkabo-xmas26`.
- Toujours ajouter `utm_term=<lang>-<formule>-<position>` (ex. `de-16-cards`, `fr-8-final`).
- Ajouter ces paramètres en plus de `attribute_geschenkabo`, sans le remplacer.

**Événements** : reprendre la méthode de tracking des LP existantes. Envoyer un événement `geschenkabo_cta_click` avec `{lang, variant, position}` à chaque clic sur un bouton qui sort vers fitforlife.ch, et `geschenkabo_scroll_offer` quand `#angebot` est à l'écran.

## 6. Technique

- HTML/CSS/JS vanilla, comme les autres LP. Pas de nouvelle dépendance.
- Images en WebP, `loading="lazy"` sauf pour le hero, attributs `width`/`height` renseignés (pas de décalage de mise en page).
- Accessibilité : contrastes suffisants (blanc sur `#ba1422` OK), `alt` sur les couvertures et les logos, accordéon utilisable au clavier.
- SEO : `<title>` et meta description par langue (ci-dessous), Open Graph avec le visuel du hero, page indexable.
- Liens vers fitforlife.ch dans le même onglet.
- Assets à demander à l'équipe FFL s'ils manquent (sinon placeholders bien nommés) :
  - logo FFL en SVG/PNG
  - 3–4 couvertures récentes
  - logos Decathlon, Zalando, Transa, Sponser
  - visuel sapin / boules

## 7. Textes

Ton : **DE « du »** (comme le flyer), **FR « vous »**, **IT « tu »**, **EN « you »**.

### DE

- **Title** : Geschenkabo FIT for LIFE – plus 50 Franken Supergutschein für dich
- **Meta** : Verschenke ein Abo des Schweizer Magazins für Aktivsport und erhalte einen 50-Franken-Supergutschein. Bis 17. Dezember bestellen – Lieferung zu Weihnachten.
- **Kicker** : Das Schweizer Magazin für Aktivsport
- **H1** : Verschenke ein Jahresabo und profitiere von einem 50 Franken Supergutschein
- **Sous-titre** : Jetzt bis am 17. Dezember bestellen – die erste Ausgabe kommt pünktlich zu Weihnachten.
- **Sous-titre après la date limite** : Die erste Ausgabe wird innert 3 Arbeitstagen nach der Bezahlung an die beschenkte Person verschickt.
- **Bouton** : Jetzt Geschenkabo wählen
- **Réassurance** : ✓ Versandkostenfrei in der Schweiz · ✓ Keine automatische Verlängerung · ✓ Gutschein innert 3 Arbeitstagen per E-Mail
- **Compte à rebours** : Noch {n} Tage bis Bestellschluss für die Lieferung zu Weihnachten
- **Partenaires** : Einlösbar z.B. bei:
- **So funktioniert's**
  1. **Abo wählen** – 8, 16 oder 24 Ausgaben. Gib die Adresse der beschenkten Person an.
  2. **Gutschein erhalten** – Dein 50-Franken-Supergutschein kommt innert 3 Arbeitstagen nach der Bezahlung per E-Mail.
  3. **Freude schenken** – Die erste Ausgabe kommt rechtzeitig zu Weihnachten direkt zur beschenkten Person.
- **Magazine — H2** : Expertenwissen für den Trainingsalltag
- **Magazine — texte** : FIT for LIFE begleitet alle, die sich gerne bewegen – mit fundierten Trainingstipps, Ausrüstungstests, Ernährungswissen und Reportagen aus der Schweizer Sportszene.
- **Magazine — tags** : Running · Velo & Bike · Langlauf · Ernährung · Sportmedizin
- **Offre — H2** : Wähle dein Geschenkabo
- **Cartes**
  - 8 Ausgaben · 1 Jahr · CHF 98.– · CHF 12.25 pro Ausgabe
  - 16 Ausgaben · 2 Jahre · CHF 160.– · CHF 10.– pro Ausgabe · Du sparst CHF 36.–
  - 24 Ausgaben · 3 Jahre · CHF 210.– · CHF 8.75 pro Ausgabe · Du sparst CHF 84.– · Badge : Bester Preis pro Ausgabe
  - Ligne commune : + 50 Franken Supergutschein für dich
  - Bouton : Dieses Abo verschenken
- **Bon — H2** : 50 Franken für dich
- **Bon — texte** : Du verschenkst Lesefreude – und gönnst dir selbst etwas. Den Supergutschein kannst du z.B. bei Decathlon, Zalando, Transa oder Sponser einlösen.
- **FAQ**
  - *Wer erhält den Gutschein?* – Du als Käuferin oder Käufer. Die beschenkte Person erhält das Abo.
  - *Wann kommt die erste Ausgabe?* – Das erste Magazin wird innert 3 Arbeitstagen nach der Bezahlung direkt an die beschenkte Person verschickt. Bei Bestellung bis 17. Dezember ist es rechtzeitig zu Weihnachten da.
  - *Verlängert sich das Abo automatisch?* – Nein. Das Geschenkabo endet nach der gewählten Anzahl Ausgaben.
  - *Kann ich jemandem ein Abo schenken, der bereits abonniert ist?* – Nein, das Angebot gilt nicht für bestehende Abonnentinnen und Abonnenten.
  - *Liefert ihr auch ins Ausland?* – Nein, das Angebot gilt nur für Lieferungen in die Schweiz.
  - *Wie kann ich bezahlen?* – Online per Karte, Apple Pay, Google Pay, Klarna oder auf Rechnung.
- **Dernier bouton — H2** : Das Geschenk für alle, die sich gerne bewegen
- **Dernier bouton** : Jetzt Geschenkabo wählen
- **Conditions** : Angebot nicht gültig für bestehende Abonnentinnen und Abonnenten. Angebot gilt nur für Lieferungen in die Schweiz. Das erste Magazin und der Gutschein (digital) werden innerhalb von 3 Arbeitstagen nach der Bezahlung verschickt.

### FR

- **Title** : Abonnement cadeau FIT for LIFE – avec un bon de 50 francs pour vous
- **Meta** : Offrez un abonnement au magazine suisse du sport actif et recevez un Supergutschein de 50 francs. Commandez jusqu'au 17 décembre pour une livraison à Noël.
- **Kicker** : Le magazine suisse du sport actif (en allemand)
- **H1** : Offrez un abonnement annuel et recevez un bon de 50 francs
- **Sous-titre** : Commandez jusqu'au 17 décembre : le premier numéro arrive à temps pour Noël.
- **Sous-titre après la date limite** : Le premier numéro est envoyé à la personne à qui vous l'offrez dans les 3 jours ouvrables suivant le paiement.
- **Bouton** : Choisir l'abonnement cadeau
- **Réassurance** : ✓ Livraison gratuite en Suisse · ✓ Pas de renouvellement automatique · ✓ Bon envoyé par e-mail sous 3 jours ouvrables
- **Compte à rebours** : Plus que {n} jours pour une livraison à Noël
- **Partenaires** : Valable par ex. chez :
- **Encadré langue** (sous le hero et dans la section offre) : FIT for LIFE paraît en allemand. La commande se fait sur fitforlife.ch (page en allemand).
- **Comment ça marche**
  1. **Choisissez l'abonnement** – 8, 16 ou 24 numéros. Indiquez l'adresse de la personne à qui vous l'offrez.
  2. **Recevez votre bon** – Votre Supergutschein de 50 francs arrive par e-mail sous 3 jours ouvrables après le paiement.
  3. **Faites plaisir** – Le premier numéro arrive à temps pour Noël, directement chez la personne à qui vous l'offrez.
- **Magazine — H2** : L'expertise au service de l'entraînement
- **Magazine — texte** : FIT for LIFE accompagne toutes celles et ceux qui aiment bouger : conseils d'entraînement, tests de matériel, nutrition et reportages sur la scène sportive suisse.
- **Magazine — tags** : Course à pied · Vélo & VTT · Ski de fond · Nutrition · Médecine du sport
- **Offre — H2** : Choisissez votre abonnement cadeau
- **Cartes**
  - 8 numéros · 1 an · CHF 98.– · CHF 12.25 par numéro
  - 16 numéros · 2 ans · CHF 160.– · CHF 10.– par numéro · Vous économisez CHF 36.–
  - 24 numéros · 3 ans · CHF 210.– · CHF 8.75 par numéro · Vous économisez CHF 84.– · Badge : Meilleur prix par numéro
  - Ligne commune : + bon de 50 francs pour vous
  - Bouton : Offrir cet abonnement
- **Bon — H2** : 50 francs pour vous
- **Bon — texte** : Vous offrez le plaisir de lire et vous vous faites plaisir aussi. Le Supergutschein est valable par exemple chez Decathlon, Zalando, Transa ou Sponser.
- **FAQ**
  - *Qui reçoit le bon ?* – Vous, en tant qu'acheteur ou acheteuse. La personne à qui vous l'offrez reçoit l'abonnement.
  - *Quand arrive le premier numéro ?* – Il est envoyé directement à la personne à qui vous l'offrez, dans les 3 jours ouvrables suivant le paiement. Pour une commande passée jusqu'au 17 décembre, il arrive à temps pour Noël.
  - *L'abonnement se renouvelle-t-il automatiquement ?* – Non. L'abonnement cadeau s'arrête après le nombre de numéros choisi.
  - *Puis-je l'offrir à une personne déjà abonnée ?* – Non, l'offre n'est pas valable pour les abonné·e·s existant·e·s.
  - *Livrez-vous à l'étranger ?* – Non, l'offre est valable uniquement pour des livraisons en Suisse.
  - *En quelle langue paraît le magazine ?* – En allemand.
  - *Comment payer ?* – En ligne par carte bancaire, Apple Pay, Google Pay, Klarna ou sur facture.
- **Dernier bouton — H2** : Le cadeau idéal pour celles et ceux qui aiment bouger
- **Dernier bouton** : Choisir l'abonnement cadeau
- **Conditions** : Offre non valable pour les abonné·e·s existant·e·s. Offre valable uniquement pour des livraisons en Suisse. Le premier magazine et le bon (digital) sont envoyés dans les 3 jours ouvrables suivant le paiement.

### IT

- **Title** : Abbonamento regalo FIT for LIFE – con un buono da 50 franchi per te
- **Meta** : Regala un abbonamento alla rivista svizzera dello sport attivo e ricevi un Supergutschein da 50 franchi. Ordina entro il 17 dicembre per la consegna a Natale.
- **Kicker** : La rivista svizzera dello sport attivo (in tedesco)
- **H1** : Regala un abbonamento annuale e ricevi un buono da 50 franchi
- **Sous-titre** : Ordina entro il 17 dicembre: il primo numero arriva in tempo per Natale.
- **Sous-titre après la date limite** : Il primo numero viene spedito alla persona a cui lo regali entro 3 giorni lavorativi dal pagamento.
- **Bouton** : Scegli l'abbonamento regalo
- **Réassurance** : ✓ Spedizione gratuita in Svizzera · ✓ Nessun rinnovo automatico · ✓ Buono via e-mail entro 3 giorni lavorativi
- **Compte à rebours** : Ancora {n} giorni per la consegna a Natale
- **Partenaires** : Utilizzabile ad es. presso:
- **Encadré langue** : FIT for LIFE è pubblicata in tedesco. L'ordine si effettua su fitforlife.ch (pagina in tedesco).
- **Come funziona**
  1. **Scegli l'abbonamento** – 8, 16 o 24 numeri. Indica l'indirizzo della persona a cui lo regali.
  2. **Ricevi il buono** – Il tuo Supergutschein da 50 franchi arriva via e-mail entro 3 giorni lavorativi dal pagamento.
  3. **Fai un regalo** – Il primo numero arriva in tempo per Natale, direttamente alla persona a cui lo regali.
- **Magazine — H2** : Competenza per l'allenamento di tutti i giorni
- **Magazine — texte** : FIT for LIFE accompagna chi ama muoversi: consigli di allenamento, test di attrezzatura, alimentazione e reportage dalla scena sportiva svizzera.
- **Magazine — tags** : Corsa · Bici & MTB · Sci di fondo · Alimentazione · Medicina dello sport
- **Offre — H2** : Scegli il tuo abbonamento regalo
- **Cartes**
  - 8 numeri · 1 anno · CHF 98.– · CHF 12.25 a numero
  - 16 numeri · 2 anni · CHF 160.– · CHF 10.– a numero · Risparmi CHF 36.–
  - 24 numeri · 3 anni · CHF 210.– · CHF 8.75 a numero · Risparmi CHF 84.– · Badge : Miglior prezzo a numero
  - Ligne commune : + buono da 50 franchi per te
  - Bouton : Regala questo abbonamento
- **Bon — H2** : 50 franchi per te
- **Bon — texte** : Regali il piacere della lettura e ti fai un regalo anche tu. Il Supergutschein è utilizzabile ad esempio presso Decathlon, Zalando, Transa o Sponser.
- **FAQ**
  - *Chi riceve il buono?* – Tu, che acquisti. La persona a cui lo regali riceve l'abbonamento.
  - *Quando arriva il primo numero?* – Viene spedito direttamente alla persona a cui lo regali, entro 3 giorni lavorativi dal pagamento. Ordinando entro il 17 dicembre arriva in tempo per Natale.
  - *L'abbonamento si rinnova automaticamente?* – No. L'abbonamento regalo termina dopo il numero di uscite scelto.
  - *Posso regalarlo a chi è già abbonato?* – No, l'offerta non è valida per chi ha già un abbonamento.
  - *Spedite all'estero?* – No, l'offerta vale solo per consegne in Svizzera.
  - *In che lingua è la rivista?* – In tedesco.
  - *Come posso pagare?* – Online con carta, Apple Pay, Google Pay, Klarna o su fattura.
- **Dernier bouton — H2** : Il regalo per chi ama muoversi
- **Dernier bouton** : Scegli l'abbonamento regalo
- **Conditions** : Offerta non valida per chi è già abbonato. Offerta valida solo per consegne in Svizzera. La prima rivista e il buono (digitale) vengono spediti entro 3 giorni lavorativi dal pagamento.

### EN

- **Title** : FIT for LIFE gift subscription – plus a CHF 50 voucher for you
- **Meta** : Give a subscription to Switzerland's magazine for active sport and get a CHF 50 Supergutschein. Order by 17 December for Christmas delivery.
- **Kicker** : Switzerland's magazine for active sport (in German)
- **H1** : Give a one-year subscription and get a CHF 50 voucher
- **Sous-titre** : Order by 17 December – the first issue arrives in time for Christmas.
- **Sous-titre après la date limite** : The first issue is shipped to the recipient within 3 working days of payment.
- **Bouton** : Choose your gift subscription
- **Réassurance** : ✓ Free delivery in Switzerland · ✓ No automatic renewal · ✓ Voucher by email within 3 working days
- **Compte à rebours** : {n} days left for Christmas delivery
- **Partenaires** : Redeemable e.g. at:
- **Encadré langue** : FIT for LIFE is published in German. You order on fitforlife.ch (page in German).
- **How it works**
  1. **Choose a subscription** – 8, 16 or 24 issues. Enter the recipient's address.
  2. **Get your voucher** – Your CHF 50 Supergutschein arrives by email within 3 working days of payment.
  3. **Make someone happy** – The first issue goes straight to the recipient, in time for Christmas.
- **Magazine — H2** : Expert know-how for everyday training
- **Magazine — texte** : FIT for LIFE is for everyone who loves to move: training advice, gear tests, nutrition and stories from the Swiss sports scene.
- **Magazine — tags** : Running · Road & mountain bike · Cross-country skiing · Nutrition · Sports medicine
- **Offre — H2** : Choose your gift subscription
- **Cartes**
  - 8 issues · 1 year · CHF 98.– · CHF 12.25 per issue
  - 16 issues · 2 years · CHF 160.– · CHF 10.– per issue · Save CHF 36.–
  - 24 issues · 3 years · CHF 210.– · CHF 8.75 per issue · Save CHF 84.– · Badge : Best price per issue
  - Ligne commune : + CHF 50 voucher for you
  - Bouton : Give this subscription
- **Bon — H2** : CHF 50 for you
- **Bon — texte** : You give the joy of reading – and treat yourself too. The Supergutschein can be redeemed e.g. at Decathlon, Zalando, Transa or Sponser.
- **FAQ**
  - *Who gets the voucher?* – You, the buyer. The recipient gets the subscription.
  - *When does the first issue arrive?* – It ships directly to the recipient within 3 working days of payment. Order by 17 December and it arrives in time for Christmas.
  - *Does the subscription renew automatically?* – No. The gift subscription ends after the chosen number of issues.
  - *Can I give it to someone who already subscribes?* – No, the offer is not valid for existing subscribers.
  - *Do you deliver abroad?* – No, the offer is only valid for delivery within Switzerland.
  - *What language is the magazine in?* – German.
  - *How can I pay?* – Online by card, Apple Pay, Google Pay, Klarna or invoice.
- **Dernier bouton — H2** : The perfect gift for everyone who loves to move
- **Dernier bouton** : Choose your gift subscription
- **Conditions** : Offer not valid for existing subscribers. Offer only valid for delivery within Switzerland. The first magazine and the voucher (digital) are sent within 3 working days of payment.

## 8. Points à confirmer avant la mise en ligne

- [ ] **Pas de renouvellement automatique** sur le Geschenkabo : à confirmer par l'Aboverwaltung (c'est dans la ligne de réassurance et la FAQ).
- [ ] **Assets** : couvertures, logos des partenaires (vérifier les droits d'utilisation avec le fournisseur du Supergutschein), visuel du hero.
- [ ] **Relecture des textes par des natifs** : IT en priorité, puis FR.
