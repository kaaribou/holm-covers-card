# Changelog

## 1.5.0
- **Position My Somfy** ([PR #10](https://github.com/kaaribou/holm-covers-card/pull/10) de @SpiderSeb) : sur un volet dont l'appareil a une entité `number` « My position » (Overkiz / TaHoma, `…_my_position`), le bouton ■ devient **my** quand le volet est à l'arrêt (■ pendant le mouvement, comme la touche my). Bouton **my** aussi sur les étages et dans l'en-tête dès qu'un volet Somfy s'y trouve. La commande est `set_cover_position` à la valeur de la position My (bornée par `min_position`) ; volet en mouvement ou sans position My : `stop_cover`. Les groupes de volets sont parcourus. Option par volet `my_entity` (éditeur et YAML) si l'entité n'est pas détectée.
- Entités « My position » recherchées une fois par version du registre des entités (et non à chaque rafraîchissement), aussi via `platform: overkiz` + `translation_key: my_position`.
- **Boutons « Tous » sans entité** (d'après la [PR #10](https://github.com/kaaribou/holm-covers-card/pull/10)) : option `show_all` (désactivée par défaut) ; sans `all`, « Tous » ▼ / ▲ / my commandent les volets de la carte. Réglage dans l'éditeur, 8 langues.

## 1.4.0
- **Position la plus fermée** ([#7](https://github.com/kaaribou/holm-covers-card/issues/7), d'après la [PR #8](https://github.com/kaaribou/holm-covers-card/pull/8) de @developpeurbox) : option `min_position` (carte, groupe ou volet ; le volet l'emporte). Le bouton ▼, « Tout fermer », « Tous » ▼ et l'appui court envoient `set_cover_position` à cette position au lieu de `close_cover` ; curseur et raccourcis bornés (zone hachurée, raccourcis grisés) ; un volet à sa position la plus fermée s'affiche « Fermé » et ne compte plus comme ouvert. Avec « Tous », les membres du groupe `all` non affichés se ferment normalement. Sans `min_position`, les commandes sont strictement les mêmes qu'avant. Réglages dans l'éditeur, 8 langues.
- **Masquer les compteurs** ([#6](https://github.com/kaaribou/holm-covers-card/issues/6)) : `show_counts: false` masque les « x/y ouverts » de l'en-tête et des groupes.
- Version affichée dans la console du navigateur.
- README en anglais (`README.en.md`).

## 1.3.0
- **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, carte et éditeur. Langue du profil Home Assistant (anglais si la langue n'est pas traduite) ; option `language`.

## 1.2.0
- **Une couleur par groupe** ([#4](https://github.com/kaaribou/holm-covers-card/issues/4)) : `color` colore les icônes et le titre du groupe ; `tint` ajoute un fond teinté (`tint_opacity`) ; `color` aussi possible volet par volet.
- **Volets sans retour d'état** ([#3](https://github.com/kaaribou/holm-covers-card/issues/3)) : `show_state: false` (carte ou volet) masque « Ouvert / Fermé », la position et la jauge ; `state_entity` affiche l'état d'après un capteur d'ouverture (binary_sensor). Les compteurs « ouverts » ne comptent que les volets dont l'état est connu.
- **Appui court** ([#5](https://github.com/kaaribou/holm-covers-card/issues/5)) : `tap_action` au choix (ouvrir / fermer, curseur de position, fiche du volet, aucune action) ; un toucher qui glisse (défilement sur mobile) n'est plus pris pour un appui court ni long.
- **Jauge de position** sur toute la largeur, jusqu'aux boutons ([#5](https://github.com/kaaribou/holm-covers-card/issues/5)).
- Éditeur : appui court et état pour toute la carte, couleur et fond par groupe, **réglages par volet** (nom court, capteur d'ouverture, couleur, état).

## 1.1.2
- **iPhone / iPad : la page ne remonte plus toute seule.** Quand la carte se redessinait (à chaque mouvement d'un volet ou à l'ouverture d'un curseur), la page pouvait remonter d'un coup sur iOS (Safari et application Home Assistant). La carte garde maintenant sa hauteur pendant qu'elle se redessine, et la position de défilement est conservée.

## 1.1.1
- Volet seul dans une demi-colonne : quand la carte est étroite, les boutons ▼ ■ ▲ passent sous le nom au lieu d'être coupés.

## 1.1.0
- **Volet seul** (#1) : option `entity` pour afficher un seul volet, sans titre ni groupe ; choix *Volet seul / Groupes de volets* dans l'éditeur.
- **Position précise dans la tuile** (#2) : à l'appui long, le curseur s'ouvre dans la tuile du volet au lieu de prendre toute la largeur de la carte ; le volet voisin ne bouge plus.

## 1.0.0
Première version publique.

- Volets compacts regroupés par étage, boutons ▼ ■ ▲ et position en clair.
- Résumé ouverts / en mouvement, commandes groupées par maison et par étage.
- Appui court : ouvrir / fermer / stopper ; appui long : curseur de position.
- Éditeur visuel des groupes.
