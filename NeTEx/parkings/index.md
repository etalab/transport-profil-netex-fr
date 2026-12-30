---
title: "NeTEx - Profil France v2.4 - Parkings"
date: 2025-12-191T11:05:00+00:00
draft: false
tags: ["NeTEx"]
autonumbering: true
weight: 7
---

Cette partie du profil France a pour objectif de décrire et de structurer
précisément les éléments nécessaires à une bonne information de
description **des parkings**.

Les éléments présentés ci-dessous couvrent donc l’ensemble des concepts
propres à la description des parkings.

Cette partie comporte également une annexe intitulée Traçabilité avec les éléments d’entrée.

Des exemples sont également disponibles dans le répertoire [GitHub du profil France](https://github.com/etalab/transport-profil-netex-fr).

# Domaine d'application

Le présent document constitue le profil de la CEN/TS 16614 (NeTEx) pour
l'échange de données de description des parkings en France. Il permet de
décrire les parkings et la manière dont ils pourront être structurés
pour des échanges entre systèmes d'information ainsi que pour leur
présentation aux voyageurs.

# Symboles et abréviations

## AO

Autorité Organisatrice de Transports

## PMR

Personne à Mobilité Réduite

# Exigences minimales liées au code des transports et la règlementation européenne

La mise à disposition des données, quand elles existent, est obligatoire et se conforme aux exigences :
- Au niveau européen, du règlement délégué (UE) 2017/1926 de la Commission du 31 mai 2017 modifié par le
  règlement délégué (UE) 2024/490 de la Commission du 29 novembre 2023 (<https://eur-lex.europa.eu/eli/reg_del/2017/1926/2024-03-04>), dit "règlement MMTIS" ;
- Au niveau français, des articles L. 1115-1 à L. 1115-7 , D. 1115-1, R. 1115-2 à R. 1115-8 et D. 1115-9 à D. 1115-11 du code du transports,
  notamment créés ou modifiés par les articles 25 et 27 de loi n° 2019-1428 du 24 décembre 2019 d’orientation des mobilités, dites loi « LOM ».
  Ces mêmes articles de la LOM précise le calendrier de mise à disposition des données.

Le tableau ci-dessous résulte de l’analyse du code des transports et du règlement
MMTIS et fournit la liste des concepts concernés dans le présent
profil correspondant aux données mentionnées dans l’annexe du règlement. Il sera donc nécessaire de fournir ces données pour être
conforme au cadre réglementaire (il s’agit bien de mettre à disposition toutes
les données existantes dans les SI, et non de créer des
données qui n’existeraient pas encore sous forme informatique).

Attention, certaines données considérées comme facultatives dans ce profil peuvent être exigées 
par le règlement MMTIS si celles-ci sont disponibles dans les SI. Dans ce cas, il est recommandé de les fournir.
En cas de doute, se référer au règlement et notamment à son annexe pour connaître les catégories de données à ouvrir.

Notez que beaucoup de concepts dépendent d’autres concepts (soit par héritage soit par relation, au sens UML des termes). 
Ces éléments d’héritage et de relations sont présentés dans les autres parties du profil France, 
mais pas dans ce tableau.

De plus, les noms des catégories (colonnes Catégorie et Détail) ont été
conservés dans la langue originale du document (l’anglais) pour éviter
tout risque de confusion. Pour la même raison, les noms des concepts
concernés sont ceux de la version originale de Transmodel.

Pour certaines catégories de données, il peut arriver que les concepts
correspondants soient multiples, mais aussi qu’ils soient différents
suivant le niveau de précision porté par la donnée. La colonne
« Concepts à minima » correspond alors au minimum à fournir pour
répondre à la catégorie en question et les colonnes « Autres concepts »
décrit des informations complémentaires qui, si elles sont utiles, ne
sont pas indispensables pour répondre à cette catégorie (notez que dans
certains cas, ces concepts additionnels peuvent relever d’autres
profils : ceci est précisé dans le tableau quand c’est le cas). Il faut
toutefois garder à l’esprit que toute information existante est supposée
être mise à disposition (que cela relève de la première ou de la seconde
colonne).

La première colonne reprend la notion de *niveau* tel qu’il est décrit
et utilisé par le règlement européen et a notamment une incidence sur le
calendrier de mise à disposition de la donnée (voir le règlement pour
plus de détails).

Les différents concepts présentés ne sont bien sûr pas détaillés dans ce
tableau, mais dans le profil lui-même. C’est aussi dans la description
du profil que l’on trouvera les détails concernant les attributs
(obligatoire/facultatif, règles de remplissage, codification, etc.).
Pour ce qui est des attributs facultatifs, la règle reste que, pour les
objets ci-dessous, toute information disponible est supposée être
fournie (mais on ne crée pas d’information si elle n’est pas
disponible).

Note : en complément du tableau ci-dessous, le tableau en
***Annexe B-Traçabilité avec les éléments d’entrée*** fournit une
analyse attribut par attribut des éléments attendus.

<div class='table-title'>Concepts relatifs à la LOM et à la Règlementation Européenne</div>

<table class="concepts">
<thead>
<tr class="header">
<th><strong>Niveau</strong></th>
<th><strong>Catégorie</strong></th>
<th><strong>Détail</strong></th>
<th><strong>Concepts à minima pour le profil</strong></th>
<th><strong>Autres concepts</strong></th>
<th><strong>Commentaire</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="6"><strong>COMMISSION DELEGATED REGULATION (UE)
2017/1926</strong></td>
</tr>
<tr class="even">
<td><strong>2</strong></td>
<td><em><strong>Location search (origin/ destination)</strong></em></td>
<td>Address identifiers (building number, street name, postcode)</td>
<td><strong>ENTRANCE (VEHICLE and PASSENGER)<br />
PARKING</strong></td>
<td></td>
<td>L’Adresse est incluse dans tous les objets héritant d'ADRESSABLE
PLACE<br />
Au-delà du Profil Arrêt, les informations d’adresse sont donc attendues
pour tous les objets susceptibles d’en porter.</td>
</tr>
<tr class="odd">
<td><strong>2</strong></td>
<td><em><strong>Location search (demand-responsive
modes)</strong></em></td>
<td><ul><li>Park &amp; Ride stops</li>
<li>Bike sharing stations</li>
<li>Car-sharing stations</li>
<li>Publicly accessible refuelling stations <em>(for petrol, diesel,
CNG/LNG, hydrogen powered vehicles, charging stations for electric
vehicles)</em></li>
<li>Secure bike parking (such as locked bike garages)</li></ul></td>
<td><strong>PARKING</strong></td>
<td><p><strong>PARKING AREA</strong></p>
<p><strong>REFUELLING EQUIPMENT</strong></p>
<p><strong>VEHICLE CHARGING EQUIPMENT</strong></p></td>
<td>Voir le profil Accessibilité pour le détail d’utilisation des
équipements</td>
</tr>
<tr class="even">
<td><strong>2</strong></td>
<td><em><strong>Information service</strong></em></td>
<td>Where and how to buy tickets for scheduled modes, demand responsive
modes and car parking (all scheduled modes and demand-responsive incl.
retail channels, fulfilment methods, payment methods)</td>
<td><strong>PARKING</strong> <em>(attributs relatif à la
tarification)</em></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><strong>3</strong></td>
<td><em><strong>Special Fare Products</strong></em></td>
<td>Aggregated products combining different products and add on products
such as parking and travel, minimum stay</td>
<td><strong>PARKING</strong> <em>(fare related attributes)</em></td>
<td><p><strong><u>PARKING TARIFF</u></strong></p>
<p><em>(profil Accessibilité)</em></p>
<p><strong><u>FARE TABLE</u></strong></p>
<p><strong><u>USER PROFILE</u></strong></p></td>
<td>Le Profil NeTEx Tarif propose les éléments nécessaires à une
description détaillées des tarifs.</td>
</tr>
<tr class="even">
<td><strong>3</strong></td>
<td><em><strong>Information service</strong></em></td>
<td>Where how to pay for car parking, public charging stations for
electric vehicles and refuelling points for CNG/LNG, hydrogen, petrol
and diesel powered vehicles (incl. retail channels, fulfilment methods,
payment methods)</td>
<td><strong>PARKING</strong> <em>(fare related attributes)</em></td>
<td><p><strong><u>PARKING TARIFF</u></strong></p>
<p><em>(profil Tarif)</em></p>
<p><strong><u>FARE TABLE</u></strong></p>
<p><strong><u>USER PROFILE</u></strong></p>
<p><em>(profil Accessibilité)</em></p>
<p><strong><u>TICKETING EQUIPMENT</u></strong></p></td>
<td>Le Profil NeTEx Tarif propose les éléments nécessaires à une
description détaillées des tarifs.</td>
</tr>
<tr class="odd">
<td colspan="6"><strong>COMMISSION DELEGATED REGULATION (EU)
2015/962</strong></td>
</tr>
<tr class="even">
<td><strong>1</strong></td>
<td><em><strong>The types of the static road data</strong></em></td>
<td>Location of parking places and service areas</td>
<td><strong>PARKING</strong></td>
<td><strong>PARKING AREA</strong></td>
<td></td>
</tr>
<tr class="odd">
<td><strong>1</strong></td>
<td><em><strong>The types of the static road data</strong></em></td>
<td>Location of charging points for electric vehicles and the conditions
for their use</td>
<td><p><strong>REFUELLING EQUIPMENT</strong></p>
<p><strong>VEHICLE CHARGING EQUIPMENT</strong></p></td>
<td></td>
<td>Voir le profil Accessibilité pour le détail d’utilisation des
équipements</td>
</tr>
<tr class="even">
<td><strong>1</strong></td>
<td><em><strong>The types of the static road data</strong></em></td>
<td>Location of compressed natural gas, liquefied natural gas, liquefied
petroleum gas stations</td>
<td><p><strong>REFUELLING EQUIPMENT</strong></p>
<p><strong>VEHICLE CHARGING EQUIPMENT</strong></p></td>
<td></td>
<td>Voir le profil Accessibilité pour le détail d’utilisation des
équipements</td>
</tr>
</tbody>
</table>

## Extrait des règlements Européens

Les extraits des règlements concernant les parkings sont présentés
ci-dessous (volontairement laissés en anglais, langue utilisée pour leur
rédaction).

### COMMISSION DELEGATED REGULATION (UE) 2017/1926

*<u>Level of service 2</u>*

\(a\) Location search (demand-responsive modes):

> \(i\) Park & Ride stops
>
> \(ii\) Bike sharing stations
>
> \(iii\) Car-sharing stations
>
> \(iv\) Publicly accessible refuelling stations for petrol, diesel,
> CNG/LNG, hydrogen powered vehicles, charging stations for electric
> vehicles
>
> \(v\) Secure bike parking (such as locked bike garages)

\(b\) Information service:

Where and how to buy tickets for scheduled modes, demand responsive
modes and car parking (all scheduled modes and demand-responsive incl.
retail channels, fulfilment methods, payment methods)

*<u>Level of service 3</u>*

Special Fare Products: … aggregated products combining different
products and add on products such as parking and travel, minimum stay

\(b\) Information service (all modes):

> \(iii\) Where how to pay for car parking, public charging stations for
> electric vehicles and refuelling points for CNG/LNG, hydrogen, petrol
> and diesel powered vehicles (incl. retail channels, fulfilment
> methods, payment methods)
>
> **Types of the dynamic travel and traffic data**
>
> \(iii\) Status of access node features (including dynamic platform
> information, operational lifts/escalators, closed entrances and exit
> locations — all scheduled modes)
>
> \(b\) Information service:
>
> Availability of publicly accessible charging stations for electric
> vehicles and refuelling points for CNG/LNG, hydrogen, petrol and
> diesel powered vehicles
>
> \(c\) Availability check:
>
> \(i\) Car-sharing availability, bike sharing availability
>
> \(ii\) Car parking spaces available (on and off-street), parking
> tariffs, road toll tariffs

---

###  COMMISSION DELEGATED REGULATION (EU) 2015/962

<u>1. The types of the static road data include in particular:</u>

> \(i\) location of parking places and service areas;
>
> \(j\) location of charging points for electric vehicles and the
> conditions for their use;
>
> \(k\) location of compressed natural gas, liquefied natural gas,
> liquefied petroleum gas stations;
>
> \(l\) location of public transport stops and interchange points;
>
> \(m\) location of delivery areas.

<u>2. The types of the dynamic road status data include in
particular:</u>

> \(l\) availability of parking places;
>
> \(m\) availability of delivery areas;
>
> \(n\) cost of parking;
>
> \(o\) availability of charging points for electric vehicles;

# Description du profil d’échange

## Conventions de représentation

### Tableaux d’attributs

NOTE Tous les profils NeTEx partagent les mêmes conventions.

Les messages constituant ce profil d'échange sont décrits ci-dessous
selon un double formalisme : une description sous forme de diagrammes
XSD (leur compréhension nécessite une connaissance préalable de XSD: XML
Schema Definition) et une description sous forme tabulaire. Les tableaux
proposent ces colonnes :

<div id="attributes-definition">

| **Classification** | **Nom** | **Type** | **Cardinalité** | **Description** |
|--------------------|---------|----------|-----------------|-----------------|

</div>

- **Classification** : permet de catégoriser l'attribut. Les principales
  catégories sont:
  - PK (Public Key) que l'on peut interpréter comme Identifiant Unique:
    il permet à lui seul d'identifier l'objet, de façon unique, pérenne
    et non ambiguë. C'est l'identifiant qui sera utilisé pour référencer
    l'objet dans les relations.
  - AK (Alternate Key) est un identifiant secondaire, généralement
    utilisé pour la communication, mais qui ne sera pas utilisé dans les
    relations.
  - FK (Foreign Key) indique que l'attribut contient l'identifiant
    unique (PK) d'un autre objet avec lequel il est en relation.
  - GROUP est un groupe XML nommé (ensemble d'attributs utilisables dans
    différents contextes) (voir
    <http://www.w3.org/TR/2001/REC-xmlschema-0-20010502/#AttrGroups> )
- **Nom** : nom de l'élément ou attribut XSD
- **Type** : type de l'élément ou attribut XSD (pour certains d'entre
  eux, il conviendra de se référer à la XSD NeTEx)
- **Cardinalité** : cardinalité de l'élément ou attribut XSD exprimée
  sous la forme "***minimum:maximum***" ("0:1" pour au plus une
  occurrence; "1:\*" au moins une occurrence et sans limites de nombre
  maximal; "1:1" une et une seule occurrence; etc.). Quand le profil
  modifie la cardinalité NeTEx (champ facultatif rendu obligatoire),
  cette modification apparait surlignée en Jaune.
- Description : texte de description de l'élément ou attribut XSD (seul
  les attributs retenus par le profil ont un texte en français; les
  textes surlignés en jaune indiquent une spécificité du profil par
  rapport à NeTEx).

Les textes surlignés en <span class="mark">Jaune</span> sont ceux
présentant une particularité (spécialisation) par rapport à NeTEx: une
codification particulière, une restriction d'usage, etc.

La description XSD utilisée est strictement celle de NeTEx, sans aucune
modification (ceci explique notamment que tous les commentaires soient
en anglais).

Les attributs et éléments rendus obligatoires dans le cadre de ce profil
restent facultatifs dans l'XSD (le contrôle de cardinalité devra donc
être réalisé applicativement).

###  Valeurs de code de profil

Dans la mesure du possible, le profil sélectionne les valeurs de code à
utiliser pour caractériser des éléments et les limite à un ensemble de
valeurs documentées. NETEX propose plusieurs mécanismes différents pour
spécifier les valeurs de code autorisées :

- des énumérations fixes définies dans le cadre du schéma XSD NeTEx. Le
  profil impose alors un sous-ensemble des codes NeTEx.
- des spécialisations de TYPE OF VALUE, utilisées pour définir des
  ensembles de codes ouverts pouvant être ajoutés au fil du temps sans
  modifier le schéma, par exemple, pour enregistrer des classifications
  d'entités héritées. Le profil lui-même utilise le mécanisme TYPE OF
  VALUE dans quelques cas pour spécifier des codes normalisés
  supplémentaires : ceux-ci sont affectés à un CODESPACE
  « FR_IV_metadata » (https://netex-cen.eu/FR_IV) indiqué par un préfixe
  « FR_IV ». (par exemple, « FR_IV: monomodal ».
- des instances TypeOfFrame: le profil utilise plusieurs TYPES DE FRAME
  pour spécifier l'utilisation de VERSION FRAME dans le profil.

### Indication des classes abstraites

NeTEx et Transmodel utilisent largement l'héritage de classe; cela
simplifie considérablement la spécification en évitant les répétitions
puisque les attributs partagés sont déclarés par une superclasse et que
des sous-classes viennent ensuite les spécialiser sans avoir à répéter
ces attributs et en n’ajoutant que ceux qui lui sont spécifiques. La
plupart des superclasses sont « abstraites » - c’est-à-dire qu’il
n’existe aucune instance concrète; seules les sous-classes terminales
sont « concrètes ».

Un inconvénient de l'héritage est que si l'on veut comprendre les
propriétés d'une classe concrète unique, il faut également examiner
toutes ses super-classes. Pour cette raison, le profil inclut les
classes abstraites nécessaires pour comprendre les classes concrètes,
même si ces classes concrètes ne sont jamais directement instanciées
dans un document NeTEx.

- Les super-classes sont signalées dans les en-têtes par le suffixe
  « *(abstrait)* »
- Dans les diagrammes UML (comme pour NeTEx et Transmodel), les noms des
  classes abstraites sont indiqués en italique et les classes abstraites
  sont de couleur gris clair.
- Certaines super-classes ne sont techniquement pas abstraites dans
  NeTEx, mais ne sont pas utilisées comme classes concrètes dans le
  profil : elles sont signalées avec la même convention que les classes
  abstraites.

### Classes de sous-composants

Un certain nombre de classes ont des sous-composants qui constituent
leur définition. Celles-ci fournissent des détails auxiliaires (par
exemple, AlternativeText, AlternativeName, TrainComponent) et sont
signalées dans les en-têtes par le suffixe « *(objet inclus)* ».

## Modèle de données

![](media/image1.png) *PARKING – Modèle conceptuel*

L'objet le plus haut dans l'arbre d'héritage est la ZONE, décrivant un
objet générique à deux dimensions. Une ZONE peut être définie par un
GROUPE DE POINTS appartenant à la ZONE, et peut également être définie
comme une zone géométrique, bordée d'un polygone.

Une ZONE peut contenir d'autres ZONEs plus petites. Ceci est exprimé par
la relation réflexive sur ZONE et donc un PARKING peut inclure d'autres
PARKING comme tous les objets qui héritent de la
<span class="mark">ZONE : dans le contexte du profil Parking , on se
limitera à **3** niveaux au maximum (un PARKING de plus haut niveau,
pouvant contenir un ou plusieurs Parkings, chacun pouvant à leur tour
contenir un ou plusieurs Parkings mais sans pouvoir descendre plus
« bas »).</span>

Une ZONE peut être représentée par un seul POINT (par l'attribut
**Centroïd*) ***qui peut être utilisé comme une référence ponctuelle à
la ZONE elle-même. Ceci est utile pour représenter les systèmes de
transport flexibles (où un arrêt est souvent un ZONE). Concrètement pour
un PARKING, cela signifie que sa géométrie peut être décrite par une
surface, un ponctuel ou les deux.

Le deuxième niveau de la hiérarchie est la PLACE, qui représente
n'importe quel endroit significatif qu'un modèle de transport peut
vouloir décrire, et pour lequel la possibilité de voyage peut exister
(départ, arrivée ou point de passage). Une PLACE peut être spécialisée
de diverses manières, notamment une TOPOGRAPHIC PLACE (une ville, un
département ou une région nommée), ou une ADDRESSABLE PLACE spécifique
ayant une ADRESSE qui est soit un ROAD ADDRESS, soit un POSTAL ADDRESS.

L’élément de site spécialisé ADDRESSABLE PLACE peut être utilisé pour
ajouter l'accessibilité (voir ACCESSIBILITY ASSESMENT dans le Profil
Éléments Communs) et d'autres propriétés communes à tout lieu pouvant
être parcouru par un passager. Le SITE spécialise l’ELEMENT DE SITE pour
fournir une description générale des propriétés communes d'un lieu, tel
qu'une station ou un point d'intérêt, y compris ses entrées, niveaux,
équipements, cheminements, propriétés d'accessibilité, etc. Le SITE est
lui-même spécialisé en STOP PLACE, POINT D'INTERET, PARKING, etc.

Un PARKING est un type de SITE qui décrit la possibilité du
stationnement pour différents types de véhicules, ainsi que les
relations avec d'autres SITE tels que les gares.

Un PARKING peut être décrit de façon résumée et de façon détaillée - par
exemple, un parking de 50 places, ou encore le même PARKING peut être
décomposé en ZONES DE STATIONNEMENT (chacune sur un NIVEAU), chacune
contenant des PLACEs DE PARKING individuelles d'une taille désignée.

Un PARKING peut avoir des ENTRÉES DE VÉHICULE ainsi que des ENTRÉEs
PIETONNEs.

![](media/image2.png) *PARKING – Vue détaillée incluant les principaux
attributs*

### Parking

<span class="mark">**\[Code PAYS\]:\[Code commune
INSEE\]:\[Parking\]:\[Code parking spécifique\]:\[Code émetteur du code
technique ou LOC\]**, on aura donc :</span>

- <span class="mark">**\[Code PAYS\]**: Identifiant du Pays en
  respectant la norme ISO 3166-1 (voir:
  [www.iso.org/iso/country_codes/iso_3166_code_lists.htm](http://www.iso.org/iso/country_codes/iso_3166_code_lists.htm),
  **FR** pour la France ).</span>
- <span class="mark">**\[Code commune INSEE\]**: 5 caractères (exemple :
  78297 pour Guyancourt), 2 caractères pour le département et 3 pour la
  commune elle-même en France métropolitaine et 3 2 caractères pour le
  département et 2 pour la commune elle-même pour l’outre-mer.
  Ce code commune pourra, de façon optionnelle, être complété par le
  numéro d’arrondissement de commune précédé d’un « - » (tiret, ASCII
  code 45) codé sur un ou deux caractères numériques.
  En cas de mise à jour du code commune par l’INSEE, par souci de
  pérennité de l’identifiant, on conservera le code attribué
  initialement (pas de suivi d’un éventuel changement de codification
  INSEE donc).</span>
- **<span class="mark">\[Type d’objet\]: Parking</span>**
- <span class="mark">**\[Code arrêt spécifique\]** : code technique
  libre</span>
- <span class="mark">**\[Code émetteur du code technique\]** :
  Identifiant de l’attributeur de code technique, par exemple EFFIA,
  QParK, Indigo, Parcub, ou l’identifiant de la collectivité en charge
  du parking. **LOC** permet de préciser que l'identifiant a été défini
  de façon locale entre les parties engagées dans l'échange, et qu'il ne
  fait donc pas partie du référentiel partagé (local, régional, national,
  etc.) L'utilisation de ce qualificatif est obligatoire quand
  l'identifiant est local. Pour les objets faisant partie de
  référentiels partagés on peut le remplacer par un \[NomAttributaire\]
  qui le nom (ou code) du système référentiel utilisé pour attribuer
  l’identifiant.</span>

<span class="mark">Exemple ***FR:75105:Parking:076:LOC***</span>

Pour mémoire, les élément constitutif de cet identifiant n’ont pour
vocation que de garantir l’unicité et la pérennité quel que soit le
contexte géographique et organisationel: à aucun moment cet identifiant
ne doit être utilisé pour en extraire des information sémantique (ces
information figure dans les attributs des objets). En corollaire, une
fois un identifiant attribué, il ne doit plus être modifié, même si l’un
des constitutifs utilisé était amené à changer.

<span class="mark">Note : dans le cas de parkings pour lesquels un
identifiant unique aurait été délivré par le Point d’accès national sous
la forme ***INSEE-P-xxx*** (où INSEE est le code ***INSEE*** de la
commune et ***xxx*** est le numéro d’ordre sur 3 chiffres) le code INSEE
sera réutilisé dans la structuration ci-dessus et ***xxx*** sera utilisé
pour le **\[Code arrêt spécifique\]**, le **\[Code émetteur du code
technique\]** sera « **NAP** ».</span>

<div class='table-title'>Parking – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>Site</em></td>
<td><em>::&gt;</em></td>
<td><p>PARKING hérite de SITE.<br />
Voir <em>A.2-Profil Arrêt</em> pour les détails.</p>
<p>Note : beaucoups d’éléments important comme la gestion des version,
les conditions de validité ou des attibuts classique comme le nom, la
description, ou encore la géométrie et la position sont issu de cet
héritage.</p>
<p><mark>Note : dans la chaine d’héritage, <em><strong>Id</strong></em>
et <em><strong>Name, AvaliabilityCondition
Centroid.Location.Longitude/Latitude</strong></em> sont des attributs
obligatoire pour le profi Parking.</mark></p></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingIdType</em></td>
<td>1:1</td>
<td><p>Identifiant du PARKING.</p>
<p><em>Voir codification ci-dessus</em></p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td>(<em>SiteAccessGroup</em>)</td>
<td><em>SiteAccessGroup</em></td>
<td>0:1</td>
<td>Description des lieux liés au Parking et des cheminement qui y amène
(voir SiteConnection et NavigationPath dans le profil
Accessibilité).</td>
</tr>
<tr class="even">
<td>« AK »</td>
<td><em><strong>PublicCode</strong></em></td>
<td><em>StopPlaceCodeType</em></td>
<td>0:1</td>
<td>Code Publique utilisé pour le PARKING.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Label</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Label associé au parking PARKING.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ParkingType</strong></em></td>
<td><em>ParkingTypeEnum</em></td>
<td><p>0:*</p>
<p><strong><mark>1:1</mark></strong></p></td>
<td><p>Nature du PARKING.</p>
<blockquote>
<p><em>parkAndRide (P+R)</em></p>
<p><em>liftShareParking (parking pour covoiturage)</em></p>
<p><em>urbanParking (parking urbain)</em></p>
<p><em>airportParking (parking d’aéroport)</em></p>
<p><em>trainStationParking (parking de gare)</em></p>
<p><em>exhibitionCentreParking (parking de park d’exposition)</em></p>
<p><em>rentalCarParking (parking pour loueur)</em></p>
<p><em>shoppingCentreParking (parking de centre comercial)</em></p>
<p><em>motorwayParking (parking d’autoroute</em></p>
<p><em>roadside (parking en voirie)</em></p>
<p><em>parkingZone (zone de parking)</em></p>
<p><em>undefined (type non précisé)</em></p>
<p><em>cycleRental (Parking de location de
vélo/trotinettes/etc.)</em></p>
<p><em>other <mark>(note : devra systématiquement donner lieu au
renseignement de <strong>TypeOfParkingRef</strong>)</mark><br />
</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>TypeOfParkingRef</strong></em></td>
<td><em>TypeOfParking</em></td>
<td>0:1</td>
<td>Reference à un TYPE OF PARKING (valeur libre non précodée
<mark>uniquement pour les type non proposés par
<em><strong>ParkingType</strong></em></mark>)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ParkingVehicleTypes</strong></em></td>
<td><em>VehicleTypeList</em></td>
<td><p>0 :*</p>
<p><strong><mark>1:*</mark></strong></p></td>
<td><p>Types de Vehicle autorisés dans le PARKING.</p>
<blockquote>
<p><em>pedalCycle (vélo avec pédales, iclus les vélos
électriques)</em></p>
<p><em>moped (vélomoteur)</em></p>
<p><em>motorcycle (moto)</em></p>
<p><em>motorcycleWithSidecar (moto avec sidecar)</em></p>
<p><em>motorScooter (scooter)</em></p>
<p><em>twoWheeledVehicle (véhicule à 2 roues)</em></p>
<p><em>threeWheeledVehicle (véhicules à 3 roues)</em></p>
<p><em>car (voiture)</em></p>
<p><em>smallCar (petite voiture)</em></p>
<p><em>passengerCar (de microcar jusqu’à 9 personnes)</em></p>
<p><em>largeCar (grosse voiture)</em></p>
<p><em>fourWheelDrive (4x4)</em></p>
<p><em>taxi (taxi)</em></p>
<p><em>camperCar (campingcar)</em></p>
<p><em>carWithTrailer (voiture avec remorque)</em></p>
<p><em>carWithCaravan (voiture avec caravane)</em></p>
<p><em>minibus (minibus)</em></p>
<p><em>bus (bus)</em></p>
<p><em>van (van, fourgonnette)</em></p>
<p><em>largeVan (gros van, fourgonnette)</em></p>
<p><em>highSidedVehicle (véhcule haut, au dela de 2.90 m)</em></p>
<p><em>lightGoodsVehicle (utilitaire léger)</em></p>
<p><em>heavyGoodsVehicle (utilitaire lourd)</em></p>
<p><em>agriculturalVehicle (engin agricole)</em></p>
<p><em>tanker (camion citerne)</em></p>
<p><em>truck (camion)</em></p>
<p><em>tram (tram)</em></p>
<p><em>articulatedVehicle (vehicule articulé)</em></p>
<p><em>vehicleWithTrailer (camion remoque)</em></p>
<p><em>lightGoodsVehicleWithTrailer (utilitaire léger avec
remorque)</em></p>
<p><em>heavyGoodsVehicleWithTrailer (utilitaire lourd avec
remorque)</em></p>
<p><em>undefined (non précisé)</em></p>
<p><em>allPassengerVehicles (tous vehicules pour passagers hors fret et
utilitaires donc)</em></p>
<p><em>all (tous)</em></p>
<p><em>other <mark>(note : devra systématiquement donner lieu au
renseignement de <strong>vehicleTypes</strong>)</mark></em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>vehicleTypes</strong></em></td>
<td><em>TransportTypeRef</em></td>
<td>0:1</td>
<td>Type de véhicule en complément du champ précédent (valeur libre non
précodée <mark>uniquement pour les types non proposés par
<em><strong>ParkingVehicleTypes</strong></em></mark>)<br />
<mark>Note : les information liées aux types de carburant nécessitent
l’utilisation des VehicleType (VehicleType.FuelType, par exemple pour le
GPL, voir A.3-</mark>Véhicules<mark>)</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ParkingLayout</strong></em></td>
<td><em>ParkingLayoutEnum</em></td>
<td><p>0:1</p>
<p><strong><mark>1:1</mark></strong></p></td>
<td><p>Nature du PARKING.</p>
<blockquote>
<p><em>Covered (couvert)</em></p>
<p><em>openSpace (espace ouvert)</em></p>
<p><em>multistorey (à plusieur étages/niveaux)</em></p>
<p><em>underground (sous terrain)</em></p>
<p><em>roadside (bord de route)</em></p>
<p><em>undefined (non précisé)</em></p>
<p><em>other (autre… <mark>renseigner la description dans ce
cas</mark>)</em></p>
<p><em>cycleHire (location de cycle et trotinettes, inclus les vehicules
partagés)</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>NumberOfParkingLevels</strong></em></td>
<td><em>xsd:nonNegativeInteger</em></td>
<td>0:1</td>
<td>Nombre total de niveaux</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>TotalCapacity</strong></em></td>
<td><em>NumberOfSpaces</em></td>
<td><p>0:1</p>
<p><strong><mark>1:1</mark></strong></p></td>
<td>Capacité totale (incluant les places handicapées, réservées,
etc.)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>OvernightParkingPermitted</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Signale si les véhicules peuvent rester la nuit.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ProhibitedForHazardousMaterials</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Parking interdit pour les vehicules transportant des matériaux
dangereux.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>RechargingAvailable</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si le parking dispose de bornes de recharge.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Secure</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si le parking est sécurisé (gardiénage, surveillance,
etc.)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>RealTimeOccupancyAvailable</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si le parking dispose d’une information temps réel sur les
places disponibles.</td>
</tr>
<tr class="even">
<td colspan="5"><strong>Éléments génériques de
tarification</strong></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingPaymentProcess</strong></em></td>
<td><em>PaymentProcessEnum</em></td>
<td><p>0:*</p>
<p><strong><mark>1:*</mark></strong></p></td>
<td><p>Modes des paiement disponible</p>
<blockquote>
<p><em>free (gatuit)</em></p>
<p><em>payAtBay (aux bornes de sortie)</em></p>
<p><em>payAndDisplay (horodateur)</em></p>
<p><em>payAtExitBoothManualCollection (manuel à la sortie)</em></p>
<p><em>payAtMachineOnFootPriorToExit (en machine, à pied, avant de
sortir)</em></p>
<p><em>payByPrepaidToken (prépaiement)</em></p>
<p><em>payByMobileDevice (par mobile)</em></p>
<p><em>undefined (non précisé)</em></p>
<p><em>other (autre)</em></p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>PaymentMethods</strong></em></td>
<td><em>PaymentMethodList</em></td>
<td><p>0:*</p>
<p><strong><mark>1:*</mark></strong></p></td>
<td><p>Méthodes de paiement utilisées dans le PARKING.</p>
<blockquote>
<p><em>cash (liquide)</em></p>
<p><em>cashExactChangeOnly (miquide sans rendu de monaie)</em></p>
<p><em>cashAndCard (liquide et cartes)</em></p>
<p><em>coin (pièces)</em></p>
<p><em>banknote (billets)</em></p>
<p><em>cheque (chèque)</em></p>
<p><em>travellersCheque (traveller chèque)</em></p>
<p><em>postalOrder (mandat postal)</em></p>
<p><em>companyCheque (chèque d’entreprise)</em></p>
<p><em>creditCard (carte de crédit)</em></p>
<p><em>debitCard (carte de débit)</em></p>
<p><em>cardsOnly (cartes uniquement)</em></p>
<p><em>travelCard (carte de transport)</em></p>
<p><em>contactlessPaymentCard (paiement sans contact)</em></p>
<p><em>contactlessTravelCard (carte de transport sans contact)</em></p>
<p><em>directDebit (prélèvement)</em></p>
<p><em>bankTransfer (virement bancaire)</em></p>
<p><em>epayDevice (paiement électronique)</em></p>
<p><em>epayAccount (compte électronique)</em></p>
<p><em>sms (par SMS)</em></p>
<p><em>mobilePhone (par télépohne portable)</em></p>
<p><em>mobileApp (par Application sur téléphone ou ordinateur)</em></p>
<p><em>voucher (voucher/bon)</em></p>
<p><em>token (jeton)</em></p>
<p><em>warrant (madat)</em></p>
<p><em>mileagePoints (miles)</em></p>
<p><em>other (autre)</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>typesOfPaymentMethod</strong></em></td>
<td><em>TypeOfPaymentMethodRef</em></td>
<td>0 :*</td>
<td>Method of Payment (valeur libre non précodée <mark>uniquement pour
les type non proposés par
<em><strong>PaymentMethods</strong></em></mark>)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>DefaultCurrency</strong></em></td>
<td><em>CurrencyType</em></td>
<td>0:1</td>
<td>Devise par défaut <mark>(Euros en France… même si le champs n’est
pas rempli)</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>CurrenciesAccepted</strong></em></td>
<td><em>CurrencyList</em></td>
<td>0:1</td>
<td>Devises acceptées.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>CardsAccepted</strong></em></td>
<td>xsd:NMTOKENS</td>
<td>0:1</td>
<td><p>Indique les carte de payment acceptées</p>
<p><mark>Le Profil prédéfini quelque code de
<em>TypeOfPaymentMethod </em>:</mark></p>
<ul>
<li><em><mark>VISA</mark></em></li>
<li><em><mark>MASTERCARD</mark></em></li>
<li><em><mark>CB</mark></em></li>
<li><em><mark>TOTAL (GR)</mark></em></li>
<li><em><mark>LIBERTE</mark></em></li>
</ul>
<p>Plusieurs cartes peuvent naturellement être indiquées (in sépare la
noms pas des espaces)</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingReservations</strong></em></td>
<td><em>ParkingReservationEnum</em></td>
<td>0:1</td>
<td><p>Type de réservation</p>
<ul>
<li><em>reservationRequired (réservation nécessaire)</em></li>
<li><em>reservationAllowed (réservation possible)</em></li>
<li><em>noReservations (pas de réservation)</em></li>
<li><em>registrationRequired (enregistrement nécessaire pour accéder au
parking)</em></li>
<li><em>other (autre)</em></li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>BookingUrl</strong></em></td>
<td><em>xsd:anUri</em></td>
<td>0:1</td>
<td>URL poiur la réservation.</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>PaymentByMobile</strong></em></td>
<td><em>PaymentByMobile</em></td>
<td>0:1</td>
<td>Comment payer par téléphone ou via une app.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>FreeParkingOutOfHours</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si le parking est accessible et gratuit en dehors des heures
d’ouvertures.</td>
</tr>
<tr class="odd">
<td colspan="5"><strong>Constituants</strong></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>parkingProperties</strong></em></td>
<td><em>ParkingProperties</em></td>
<td>0 :*</td>
<td><p>Proriétés détaillées du PARKING.</p>
<p><mark>Note : On ne remplira qu’un unique block
<em>ParkingProperties</em> global au parking, les propriétés spécifique
aux Areas seront directement renseignées dans les bloc Area eux
même</mark></p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>parkingAreas</strong></em></td>
<td><em>ParkingArea</em></td>
<td>0 :*</td>
<td><p>PARKING AREAs (zon de parking) faisant partie de ce PARKING.</p>
<p><mark>Note : Comme dans tous les profile Français de NeTEx on
utilisera ici l’inclusion XML et non les références.</mark></p></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>entrances</strong></em></td>
<td><em>StopPlaceEntrance</em></td>
<td>0 :*</td>
<td>Liste des entrées pour les véhicules et les piértons.</td>
</tr>
</tbody>
</table>

<div class='table-title'>PaymentByMobile – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>PhoneNumberToPay</strong></em></td>
<td><em>PhoneType</em></td>
<td>0:1</td>
<td>Numéro de téléphone pour le paiement (appel et/ou SMS)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>SupportPhoneNumber</strong></em></td>
<td><em>PhoneType</em></td>
<td>0:1</td>
<td>Numéro de téléphone pour l’assistance.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>PaymentUrl</strong></em></td>
<td><em>xsd:anyUri</em></td>
<td>0:1</td>
<td>URL pour le paiement.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>PaymentAppDownloadUrl</strong></em></td>
<td><em>xsd:anyUri</em></td>
<td>0:1</td>
<td><p>URL pour télécharger l’application de paiement.</p>
<p>Note : s’il y a plusieurs application de paiement, ou plus
classiquement des accès à l’application différentiés par type de
plateforme (IOS, Android, etc.), l’URL fournisra un lien d’accès à une
page fournissant l’ensemble de liens de téléchargement.</p></td>
</tr>
</tbody>
</table>

<div class='table-title'>TypeOfPaymentMethod – Element</div>

<div class='attributes'>

| **Class.** | **Name**            | **Type**                    | **Card.** | **Description**                                                                                       |
|------------|---------------------|-----------------------------|-----------|-------------------------------------------------------------------------------------------------------|
| ::\>       | ::\>                | *<u>TypeOfValue</u>*        | ::\>      | TYPE OF PAYMENT METHOD hérite de TYPE OF VALUE (voir Profil Éléments Communs).                        |
| « PK »     | ***id***            | *TypeOfPaymentMethodIdType* | 1:1       | Identifiant du TYPE OF PAYMENT METHOD.                                                                |
| « enum »   | ***PaymentMethod*** | *PaymentMethodEnum*         | 0:1       | Type de méthode de paiement prédéfinie que l’on peut associée à ce TYPE OF PAYMENT METHOD spécifique. |
|            | ***AutomatedUse***  | xsd:boolean                 | 0:1       | Indique si le paiement peut être automatisé (débit direct, etc.).                                     |

</div>

#### Exemple

``` xml
<Parking id="FR:75105:Parking:076:Qpark" version="2" responsibilitySetRef="FR:ResponsibilitySet:0123:LOC">
  <validityConditions>
    <AvailabilityCondition id="FR:AvailabilityCondition:01:Qpark" version="any">
      <!-- Ouverture semaine et samedi-->
      <IsAvailable>true</IsAvailable>
      <dayTypes>
        <DayType version="any" id="FR:DayType:01:Qpark">
          <properties>
            <PropertyOfDay>
              <DaysOfWeek>Weekdays Weekend</DaysOfWeek>
            </PropertyOfDay>
          </properties>
          <timebands id="FR:timebands:01:Qpark">
            <Timeband id="FR:Timeband:01:Qpark" version="any">
              <StartTime>07:00:00</StartTime>
              <EndTime>20:00:00</EndTime>
            </Timeband>
          </timebands>
        </DayType>
      </dayTypes>
    </AvailabilityCondition>
  </validityConditions>
  <Name>PATRIARCHES</Name>
  <ParkingType>urbanParking</ParkingType>
  <ParkingVehicleTypes>car</ParkingVehicleTypes>
  <ParkingLayout>underground</ParkingLayout>
  <TotalCapacity>334</TotalCapacity>
  <ParkingPaymentProcess>payAtMachineOnFootPriorToExit payAtBay</ParkingPaymentProcess>
  <PaymentMethods>cashAndCard epayDevice contactlessPaymentCard</PaymentMethods>
  <ParkingReservation>noReservations</ParkingReservation>
  <parkingProperties>
    <ParkingProperties id="FR:ParkingProperties:1:Qpark" version="any">
      <ParkingUserTypes>allUsers</ParkingUserTypes>
    </ParkingProperties>
  </parkingProperties>
  <!-- … etc. (ParkingAreas, Entrances …) -->
</Parking>
```

### Composants des Parkings

<div class='table-title'>ParkingArea – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteComponentGroup</em></td>
<td><em>::&gt;</em></td>
<td><p>PARKING AREA hérite de PARKING COMPONENT.</p>
<p>Note : beaucoups d’éléments important comme la gestion des version,
les conditions de validité ou des attibuts classique comme le nom, la
description, ou encore la géométrie et la position sont issu de cet
héritage.</p></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingAreaIdType</em></td>
<td>1 :1</td>
<td><p>Identifiant du PARKING AREA.</p>
<p>Forme :</p>
<p><mark><strong>[</strong><em>Code fournisseur</em><strong>]:[ParkingArea] :[</strong><em>Code technique</em><strong>]:LOC</strong></mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>TotalCapacity</strong></em></td>
<td><em>NumberOfSpaces</em></td>
<td>0:1</td>
<td>Capacité totale du PARKING AREA.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>NumberOfBaysWithRecharging</strong></em></td>
<td><em>NumberOfSpaces</em></td>
<td>0:1</td>
<td>Nombre de places disposant d’une borne de recharge électrique dans le PARKING AREA.</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>ParkingProperties</strong></em></td>
<td><em>ParkingProperties</em></td>
<td>0:1</td>
<td>Propriétés détaillée du PARKING AREA.</td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>bays</strong></em></td>
<td><em>ParkingBay</em></td>
<td>0 :*</td>
<td><p>Détail des place individuelles dans le PARKING AREA.</p>
<p><mark>Note : Comme dans tous les profile Français de NeTEx on
utilisera ici l’inclusion XML et non les références.</mark></p>
<p><mark>Note : la description détaillée des places de parking est
nécessaire en particulier dans le contexte des place
PMR.</mark></p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>entrances</strong></em></td>
<td><em>SiteEntrance</em></td>
<td>0 :*</td>
<td>ENTRANCEs of PARKING COMPONENT.</td>
</tr>
</tbody>
</table>

<div class='table-title'>ParkingComponent – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteComponent</em></td>
<td><em>::&gt;</em></td>
<td>PARKING COMPONENT hérite de SITE COMPONENT.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingComponentIdType</em></td>
<td>1:1</td>
<td>Identifiant du PARKING COMPONENT.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingPaymentCode</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Code de paiement associé au PARKING COMPONENT</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Label</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Label additionel désignant le PARKING COMPONENT.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>MaximumLength</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Longueur maximale des véhicules dans le PARKING AREA.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MaximumWidth</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Largeur maximale des véhicules dans le PARKING AREA.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>MaximumHeight</strong></em></td>
<td><em>LengthType</em></td>
<td><p>0:1</p>
<p><strong><mark>1:1</mark></strong></p></td>
<td>Hauteur maximale des véhicules dans le PARKING AREA.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MaximumWeight</strong></em></td>
<td><em>WeightType</em></td>
<td>0:1</td>
<td>Poids maximal des véhicules dans le PARKING AREA.</td>
</tr>
</tbody>
</table>

La ***ParkingBay*** correspond à l’emplacement pour garer un véhicule.

<div class='table-title'>ParkingBay – Élement</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteComponent</em></td>
<td><em>::&gt;</em></td>
<td><p>PARKING BAY hérite de SITE COMPONENT.</p>
<p>Note : beaucoups d’éléments importants comme la gestion des versions,
les conditions de validité ou encore la géométrie, la position et
l’accessibilité de la place sont issus de cet héritage. Pour les détails sur l'accessibilité, voir l'annexe 9 du profil accessibilité.</p></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingBayIdType</em></td>
<td>1:1</td>
<td>Identifiant du PARKING BAY.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingVehicleType</strong></em></td>
<td><em>ParkingVehicleEnum</em></td>
<td>0:1</td>
<td>TYPEs of VEHICLE qui peuvent utiliser cette place.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Length</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Longueur de la place.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Width</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Largeur de la place.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Height</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Hauteur de la place.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Weight</strong></em></td>
<td><em>WeightType</em></td>
<td>0:1</td>
<td>Poids maximal pour la place.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>RechargingAvailable</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si une borne de recharge est disponible à la place. Voir
EQUIPMENT pour plus de détails.</td>
</tr>
</tbody>
</table>

***ParkingProperties*** décrit les propriétés générale du PARKING et de
ses constituants, à l’exception des caractéristiques de capacité.

<div class='table-title'>ParkingProperties – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>VersionedChild</em></td>
<td><em>::&gt;</em></td>
<td>PARKING PROPERTies hérite de VERSIONED CHILD.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingPropertiesIdType</em></td>
<td>1:1</td>
<td>Identifiant du PARKING PROPERTies.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0 :1</td>
<td>Nom associé à ces propiétés (permet de les identifer clairement
quand il y a plusieurs groupes de propriétés)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ParkingUserType</strong></em></td>
<td><em>ParkingUserEnum</em></td>
<td>0 :*</td>
<td><p>Types d’utilisateurs admis</p>
<blockquote>
<p><em>allUsers (pas de restriction)</em></p>
<p><em>staff (personnel du parking)</em></p>
<p><em>visitors (visiteurs)</em></p>
<p><em>registeredDisabled (personnes handicapées enregistrèes)</em></p>
<p><em>registered (personnes enregistrées)</em></p>
<p><em>rental (location… personnes louant la place)</em></p>
<p><em>doctors (docteurs et personels médicaux)</em></p>
<p><em>residentsWithPermits (résident avec permis)</em></p>
<p><em>reservationHolders (personnes ayant réservé)</em></p>
<p><em>emergencyServices (services d’urgence)</em></p>
<p><em>taxi (taxi)</em></p>
<p><em>vehicleSharing (partage de véhicule)</em></p>
<p><em>other (autre)</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingVehicleTypes</strong></em></td>
<td><em>VehicleTypeList</em></td>
<td><p>0 :*</p>
<p><strong><mark>1:*</mark></strong></p></td>
<td><p>Types de véhicles autorisés :</p>
<blockquote>
<p><em>pedalCycle (vélo avec pédales, iclus les vélos
électriques)</em></p>
<p><em>moped (vélomoteur)</em></p>
<p><em>motorcycle (moto)</em></p>
<p><em>motorcycleWithSidecar (moto avec sidecar)</em></p>
<p><em>motorScooter (scooter)</em></p>
<p><em>twoWheeledVehicle (véhicule à 2 roues)</em></p>
<p><em>threeWheeledVehicle (véhicules à 3 roues)</em></p>
<p><em>car (voiture)</em></p>
<p><em>smallCar (petite voiture)</em></p>
<p><em>passengerCar (de microcar jusqu’à 9 personnes)</em></p>
<p><em>largeCar (grosse voiture)</em></p>
<p><em>fourWheelDrive (4x4)</em></p>
<p><em>taxi (taxi)</em></p>
<p><em>camperCar (campingcar)</em></p>
<p><em>carWithTrailer (voiture avec remorque)</em></p>
<p><em>carWithCaravan (voiture avec caravane)</em></p>
<p><em>minibus (minibus)</em></p>
<p><em>bus (bus)</em></p>
<p><em>van (van, fourgonnette)</em></p>
<p><em>largeVan (gros van, fourgonnette)</em></p>
<p><em>highSidedVehicle (véhcule haut, au dela de 2.90 m)</em></p>
<p><em>lightGoodsVehicle (utilitaire léger)</em></p>
<p><em>heavyGoodsVehicle (utilitaire lourd)</em></p>
<p><em>agriculturalVehicle (engin agricole)</em></p>
<p><em>tanker (camion citerne)</em></p>
<p><em>truck (camion)</em></p>
<p><em>tram (tram)</em></p>
<p><em>articulatedVehicle (vehicule articulé)</em></p>
<p><em>vehicleWithTrailer (camion remoque)</em></p>
<p><em>lightGoodsVehicleWithTrailer (utilitaire léger avec
remorque)</em></p>
<p><em>heavyGoodsVehicleWithTrailer (utilitaire lourd avec
remorque)</em></p>
<p><em>undefined (non précisé)</em></p>
<p><em>allPassengerVehicles (tous vehicules pour passagers hors fret et
utilitaires donc)</em></p>
<p><em>all (tous)</em></p>
<p><em>other <mark>(note : devra systématiquement donner lieu au
renseignement de <strong>vehicleTypes</strong>)</mark></em></p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>vehicleTypes</strong></em></td>
<td><em>TransportTypeRef</em></td>
<td>0:1</td>
<td>Type de véhicule en complément du champ précédent (valeur libre non
précodée <mark>uniquement pour les type non proposés par
<em><strong>ParkingVehicleTypes</strong></em></mark>)<br />
<mark>Note : les information lées aux types de carburant nécessitent
l’utilisation des VehicleType (VehicleType.FuelType, par exemple pour le
GPL, voir A.3-</mark>Véhicules<mark>)</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ParkingStayList</strong></em></td>
<td><em>ParkingStayEnumeration</em></td>
<td>0 :*</td>
<td><p>Type de durée de stationnement</p>
<blockquote>
<p><em>shortStay (courte durée)</em></p>
<p><em>midTerm (moyenne durée)</em></p>
<p><em>longTerm (longue durée)</em></p>
<p><em>dropoff (déponse minute)</em></p>
<p><em>unlimited (non limité)</em></p>
<p><em>other (autre)</em></p>
<p><em>all (toutes les possibilités)</em></p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MaximumStay</strong></em></td>
<td><em>xsd:duration</em></td>
<td>0 :1</td>
<td>Durée maximale du stationnement</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>BayGeometry</strong></em></td>
<td><em>BayGeometryEnumeration</em></td>
<td></td>
<td><p>Type de positionnement des véhicule</p>
<blockquote>
<p><em>Unspecified (non précisé)<br />
orthogonal (perpendiculaire)<br />
angled (en épis)<br />
parallel (logitudinal)<br />
freeFormat (libre)<br />
other (autre)</em></p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ParkingVisibility</strong></em></td>
<td><em>ParkingVisibilityEnumeration</em></td>
<td></td>
<td><p>Type de marquage des places</p>
<blockquote>
<p><em>Unmarked (non marqué)<br />
signageOnly (signalisation par panneau ou sinalétique)<br />
demarcated (marquage au sol)<br />
docks (démarquation physique)<br />
other (autre)</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td>« contents »</td>
<td><em><strong>spaces</strong></em></td>
<td><em>ParkingCapacity</em></td>
<td><p>0 :*</p>
<p><strong><mark>1:*</mark></strong></p></td>
<td><p>Capacité de cet espace</p>
<p><mark>Note : Comme dans tous les profile Français de NeTEx on
utilisera ici l’inclusion XML et non les références.</mark></p></td>
</tr>
</tbody>
</table>

***ParkingCapacity*** décrit les caractéristiques de capacité du PARKING
et de ses constituants.

<div class='table-title'>ParkingCapacity – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em><u>VersionedChild</u></em></td>
<td><em>::&gt;</em></td>
<td>PARKING CAPACITY hérite de VERSIONED CHILD.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingCapacityIdType</em></td>
<td>1:1</td>
<td>Identifiant du PARKING CAPACITY.</td>
</tr>
<tr class="odd">
<td>« enum »</td>
<td><em><strong>ParkingUserType</strong></em></td>
<td><em>ParkingUserEnum</em></td>
<td>0:1</td>
<td>Type d’utilisateur concerné par cette capacité</td>
</tr>
<tr class="even">
<td>« enum »</td>
<td><em><strong>ParkingVehicleType</strong></em></td>
<td><em>ParkingVehicleEnum</em></td>
<td>0:1</td>
<td>Type de véhicule concerné par cette capacité</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>TransportTypeRef</strong></em></td>
<td><em>TransportTypeRef</em></td>
<td>0:1</td>
<td>Type de véhicule en complément du champ précédent (valeur libre non
précodée <mark>uniquement pour les type non proposés par
<em><strong>ParkingVehicleTypes</strong></em></mark>)<br />
<mark>Note : les information lées aux types de carburant nécessitent
l’utilisation des VehicleType (VehicleType.FuelType, par exemple pour le
GPL, voir A.3-</mark>Véhicules<mark>)</mark></td>
</tr>
<tr class="even">
<td>« enum »</td>
<td><em><strong>ParkingStayType</strong></em></td>
<td><em>ParkingStayEnum</em></td>
<td>0:1</td>
<td><p>Durée de stationnement pour ce PARKING CAPACITY.</p>
<blockquote>
<p><em>shortStay (courte durée)</em></p>
<p><em>midTerm (moyenne durée)</em></p>
<p><em>longTerm (longue durée)</em></p>
<p><em>dropoff (déponse minute)</em></p>
<p><em>unlimited (non limité)</em></p>
<p><em>other (autre)</em></p>
<p><em>all (toutes les possibilités</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>NumberOfSpaces</strong></em></td>
<td><em>NumberOfVehicles</em></td>
<td>0:1</td>
<td>Nombre total de places de parking.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>NumberOfSpacesWithRechargePoint</strong></em></td>
<td><em>NumberOfVehicles</em></td>
<td>0:1</td>
<td>Dont, nombre de places de parking équipé en bornes de recharge.</td>
</tr>
</tbody>
</table>

#### Exemple

``` xml
<ParkingArea id="FR:ParkingArea:76-1:Qpark" version="any">
  <Name>Zone PMR</Name>
  <AccessibilityAssessment version="any" id="FR:AccessibilityAssessment:01:Qpark">
    <MobilityImpairedAccess>true</MobilityImpairedAccess>
  </AccessibilityAssessment>
  <PublicUse>disabledPublicOnly</PublicUse>
  <Label>Zone VERTE</Label>
  <MaximumHeight>190</MaximumHeight>
  <TotalCapacity>7</TotalCapacity>
</ParkingArea>
```

### Entrées des Parkings

***ParkingEntranceForVehicle*** décrit une possibilité d’accès au
PARKING depuis la voirie.

<div class='table-title'>ParkingEntranceForVehicle – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteEntrance</em></td>
<td><em>::&gt;</em></td>
<td><p>PARKING VEHICLE ENTRANCE hérite de ENTRANCE.</p>
<p>Voir <em><strong>A.2.6-Entrée</strong></em></p>
<p>Notez notamment l’élément IsExternal qui permettre de distinguer les
entrées extérieures de celles intérieures, entre zones du parking
(séparation d’une zone Premium ou d’une zone dédiée à la location ou à
l’autopartage, etc.)</p>
<p><mark>Note : dans la chaine d’héritage
<em><strong>Centroid.Location.Longitude / Latitude</strong></em> sont
des attributs obligatoire pour le profi Parking.</mark></p></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>VehicleEntranceIdType</em></td>
<td>1:1</td>
<td>Identifiand du PARKING VEHICLE ENTRANCE.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ModeOfOperationRef</strong></em></td>
<td><em>ModeOfOperationRef</em></td>
<td>0 :*</td>
<td><p>Types de services auxquel cette entrèe est dédiée.</p>
<p>Le ModeOfOperation permettra de spécialiser les entrées : pour
l’autopartage, les locations, le covoiturage, etc.</p></td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>areas</strong></em></td>
<td><em>ParkingAreaRef</em></td>
<td>0:1</td>
<td>PARKING AREAs auquel le PARKING VEHICLE ENTRANCE donne accès.</td>
</tr>
</tbody>
</table>

***ParkingPassengerEntrance*** décrit une possibilité d’accès au PARKING
pour les piétons (incluant les accès type fauteils roulant, etc.).

<div class='table-title'>ParkingPassengerEntrance – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>Entrance</em></td>
<td><em>::&gt;</em></td>
<td><p>PARKING PASSENGER ENTRANCE hérite de ENTRANCE.</p>
<p>Voir <em><strong>A.2.6-Entrée</strong></em></p>
<p><mark>Note : Les caractéristiques d’accessibilité des entrées de
parking peuvent être détaillées par les classiques ACCESSIBILITY
ASSESMENTs (voir annexe 9 du profil Accessibilité) et il est aussi 
possible d’y associer des FACILITY SET
(services et équipement disponibles)</mark></p>
<p><mark>Note : dans la chaine d’héritage
<em><strong>Centroid.Location.Longitude / Latitude</strong></em> sont
des attributs obligatoire pour le profi Parking.</mark></p></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>PassengerEntranceIdType</em></td>
<td>1:1</td>
<td>identifiant PARKING PASSENGER ENTRANCE.</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>areas</strong></em></td>
<td><em>ParkingAreaRef</em></td>
<td>0:1</td>
<td>PARKING AREAs auquel le PARKING VEHICLE ENTRANCE donne accès.</td>
</tr>
</tbody>
</table>

#### Exemple

``` xml
<vehicleEntrances>
  <ParkingEntranceForVehicles id="FR:ParkingEntranceForVehicles:1:Qpark" version="any">
    <Name>Entr&#xE9;e/sortie principale pour les v&#xE9;hicules</Name>
    <Centroid>
      <Location>
        <Longitude>2.3508884</Longitude>
        <Latitude>48.8403437</Latitude>
      </Location>
    </Centroid>
  </ParkingEntranceForVehicles>
</vehicleEntrances>
```

``` xml
<ParkingPassengerEntrance id="FR:ParkingPassengerEntrance:1:Qpark" version="any">
  <Name>Entr&#xE9;e pi&#xE9;tone principale</Name>
  <Centroid>
    <Location>
      <Longitude>2.3508884</Longitude>
      <Latitude>48.8403437</Latitude>
    </Location>
  </Centroid>
</ParkingPassengerEntrance>
```

### Parking – Offre tarifaire détaillée

Les éléments ci-dessus n’ont donnés que des informations très générales
sur la tarification des parking (mode de paiements acceptés, URL de
réservation, etc.) : le modèle ci-dessous permet d’en fournir une
description plus détaillée.

De plus, le stationnement est souvent au sein d'un trajet multimodal en
voiture et en transports en commun et certains PRODUITS TARIFAIREs du
transport en communs peuvent inclure des éléments de stationnement; par
exemple, le stationnement dans une gare peut être inclus dans le prix
global d'un billet. Le modèle suivant montre comment les TARIFs DE
PARKINGs peuvent être décrit avec dans les structures tarifaires de
NeTEx.

#### Tarification des parkings

Le modèle de tarif de stationnement propose une vue simplifiée des tarif
NeTEx adaptée aux parkings.

Les tarifs de stationnement peuvent être spécifiés pour un PARKING et/ou
sa subdivision PARKING AREA à l’aide d’un élément PARKING PROPERTIES.

Un tarif de stationnement est composé d’une ou de plusieurs périodes de
stationnement (PARKING CHARGE BAND) pour un ensemble donné de TYPE DE
VÉHICULE. Chaque période peu naturellement avoir une traification
différente.

Ce modèle permettra essentiellement de renseigner les tarifications sur
base horaire ; les tarifications par abonnement seront décrites en
utilisant les tableaux tarifaires (FareTable) et descriptions des droits
tels que définis dans le Profil France Tarif de NeTEx (un exemple
typique d’utilisation de tableaux tarifaires et fourni par l’exemple
comple en annexe de ce document).

.

![](media/image3.png) *Parking Tariff – Conceptual Model*

#### Parking Tariff – Attributes and XSD

Ensemble de frais de stationnement qui décrivent le coût de
l’utilisation d’un PARKING ou d’une PARKING AREA.

<div class='table-title'>ParkingTariff – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>DataManagedObject</em></td>
<td>::&gt;</td>
<td>PARKING TARIFF hérite de TARIFF.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingTariffIdType</em></td>
<td>1:1</td>
<td>Identifiant du PARKING TARIFF.</td>
</tr>
<tr class="odd">
<td>XGRP</td>
<td><em><strong>TariffDescriptionGroup</strong></em></td>
<td><em><strong><u>xmlGroup</u></strong></em></td>
<td>0:1</td>
<td>Voir A.7-Profil Tarif</td>
</tr>
<tr class="even">
<td>XGRP</td>
<td><em><strong>TariffOrganisationGroup</strong></em></td>
<td><em><strong><u>xmlGroup</u></strong></em></td>
<td>0:1</td>
<td>Voir A.7-Profil Tarif</td>
</tr>
<tr class="odd">
<td>XGRP</td>
<td><em><strong>TariffTimeGroup</strong></em></td>
<td><em><strong><u>xmlGroup</u></strong></em></td>
<td>0:1</td>
<td>Voir Profil Tarif</td>
</tr>
<tr class="even">
<td>XGRP</td>
<td><em><strong>TariffQualityGroup</strong></em></td>
<td><em><strong><u>xmlGroup</u></strong></em></td>
<td>0:1</td>
<td>Voir Profil Tarif</td>
</tr>
<tr class="odd">
<td>« enum »</td>
<td><em><strong>ParkingUserType</strong></em></td>
<td><em>ParkingUserEnumeration</em></td>
<td>0:1</td>
<td>Type d’utilisateur concerné par ce TARIFF</td>
</tr>
<tr class="even">
<td>« enum »</td>
<td><em><strong>ParkingStayType</strong></em></td>
<td><em>ParkingStayEnum</em></td>
<td>0:1</td>
<td><p>Durée de stationnement pour ce TARIFF.</p>
<blockquote>
<p><em>shortStay (courte durée)</em></p>
<p><em>midTerm (moyenne durée)</em></p>
<p><em>longTerm (longue durée)</em></p>
<p><em>dropoff (déponse minute)</em></p>
<p><em>unlimited (non limité)</em></p>
<p><em>other (autre)</em></p>
<p><em>all (toutes les possibilités</em></p>
</blockquote></td>
</tr>
<tr class="odd">
<td>« enum »</td>
<td><em><strong>ParkingVehicleType</strong></em></td>
<td><em>ParkingVehicleEnum</em></td>
<td>0:1</td>
<td>Types de véhicule concerné par ce tarif.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>vehicleTypes</strong></em></td>
<td><em>transportTypeRefs_RelStructure</em></td>
<td>0:*</td>
<td>Type de véhicule en complément du champ précédent (valeur libre non
précodée <mark>uniquement pour les type non proposés par
<em><strong>ParkingVehicleTypes</strong></em></mark>)<br />
<mark>Note : les information lées aux types de carburant nécessitent
l’utilisation des VehicleType (VehicleType.FuelType, par exemple pour le
GPL, voir A.3-</mark>Véhicules<mark>)</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>appliesTo</strong></em></td>
<td><em>parkingRefs_RelStructure</em></td>
<td>0:*</td>
<td>PARKINGs concernés par ce tarif (cela permet de mutualiser une
tarification entre plusieurs parkings)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>AdditionalTax</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si des taxes additionnelles (TVA, taxe locale, etc.) sont à
prévoir</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>parkingChargeBands</strong></em></td>
<td><em>ParkingChargeBand</em></td>
<td>0:*</td>
<td>Tranches horaires du PARKING TARIFF.</td>
</tr>
</tbody>
</table>

Frais de stationnement qui décrivent le coût d’utilisation d’un PARKING
ou d’une PARKING AREA pour une période donnée.

<div class='table-title'>ParkingChargeBand – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>TimeStructureFactor</em></td>
<td>::&gt;</td>
<td>PARKING CHARGE BAND hérite de TIME STRUCTURE FACTOR (lui-même étant
un PRICEABLE OBJECT).</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ParkingChargeBandIdType</em></td>
<td>1:1</td>
<td>Identifiant de la tranche horaire PARKING CHARGE BAND.</td>
</tr>
<tr class="odd">
<td>« enum »</td>
<td><em><strong>ParkingVehicleType</strong></em></td>
<td><em>ParkingVehicleEnum</em></td>
<td>0:1</td>
<td>Type de véhicule associé à cette tranche horaire PARKING CHARGE
BAND.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MaximumStay</strong></em></td>
<td><em>xsd:duration</em></td>
<td>0:1</td>
<td><p>Durée (maximum, borne supérieur donc) du PARKING CHARGE BAND.</p>
<p><mark>ParkingChargeBand.TimeUnitRef peut spécifier l'unité de temps :
sans précision c’est la minute qui sera utilisée par défaut dans le
profil</mark>.</p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>prices</strong></em></td>
<td><em>ParkingPrice</em></td>
<td>0:1</td>
<td>Prix de la tranche horaire PARKING CHARGE BAND.</td>
</tr>
</tbody>
</table>

#### Exemple de grille horaire

``` xml
<ParkingTariff id="FR:75105:ParkingTariff:076:Qpark" version="any">
  <Name>Tarif principal</Name>
  <noticeAssignments>
    <NoticeAssignmentView>
      <Text>Gratuit pour les personnes &#xE0; mobilit&#xE9; r&#xE9;duite</Text>
    </NoticeAssignmentView>
  </noticeAssignments>
  <ParkingUserType>allUsers</ParkingUserType>
  <!--peut prendre des valeurs comme "registered-Disabled"-->
  <appliesTo>
    <ParkingRef ref="FR:75105:Parking:076:Qpark"/>
    <!--Note: plusieurs Parkings peuvent partager la même tarification-->
  </appliesTo>
  <parkingChargeBands>
    <ParkingChargeBand>
      <MaximumStay>PT1H</MaximumStay>
      <prices>
        <TimeIntervalPrice id="FR:TimeIntervalPrice:01:LOC" version="any">
          <Amount>4.4</Amount>
        </TimeIntervalPrice>
      </prices>
    </ParkingChargeBand>
    <ParkingChargeBand>
      <MaximumStay>PT2H</MaximumStay>
      <prices>
        <TimeIntervalPrice id="FR:TimeIntervalPrice:02:LOC" version="any">
          <Amount>7.7</Amount>
        </TimeIntervalPrice>
      </prices>
    </ParkingChargeBand>
    <ParkingChargeBand>
      <MaximumStay>PT3H</MaximumStay>
      <prices>
        <TimeIntervalPrice id="FR:TimeIntervalPrice:03:LOC" version="any">
          <Amount>12.1</Amount>
        </TimeIntervalPrice>
      </prices>
    </ParkingChargeBand>
    <ParkingChargeBand>
      <MaximumStay>PT4H</MaximumStay>
      <prices>
        <TimeIntervalPrice id="FR:TimeIntervalPrice:04:LOC" version="any">
          <Amount>16.5</Amount>
        </TimeIntervalPrice>
      </prices>
    </ParkingChargeBand>
    <ParkingChargeBand>
      <MaximumStay>P1D</MaximumStay>
      <prices>
        <TimeIntervalPrice id="FR:TimeIntervalPrice:05:LOC" version="any">
          <Amount>39.6</Amount>
        </TimeIntervalPrice>
      </prices>
    </ParkingChargeBand>
  </parkingChargeBands>
</ParkingTariff>
```

#### Exemple d’abonnement (basé sur le profil tarifaire)

``` xml
<ParkingTariff id="FR:75105:ParkingTariff:077:Qpark" version="any">
  <Name>Tarif abonnement</Name>
  <appliesTo>
    <ParkingRef ref="FR:75105:Parking:076:Qpark"/>
    <!-- Note: plusieurs Parkings peuvent partager la même tarification -->
  </appliesTo>
</ParkingTariff>
<UserProfile id="FR-Tarif-Example:UserProfile:001:LOC" version="any">
  <!-- tarif résident -->
  <Name>R&#xE9;sident</Name>
  <Description>Profil r&#xE9;sident pour tarif r&#xE9;duit</Description>
  <LocalResident>true</LocalResident>
</UserProfile>
<UserProfile id="FR-Tarif-Example:UserProfile:002:LOC" version="any">
  <!-- Plein tarif classique -->
  <Name>Non R&#xE9;sident</Name>
  <Description>Profil non r&#xE9;sident</Description>
  <LocalResident>false</LocalResident>
</UserProfile>
<UsageValidityPeriod version="any" id="FR-Tarif-Example:UsageValidityPeriod:001:LOC">
  <ValidityPeriodType>seasonTicket</ValidityPeriodType>
  <StandardDuration>P1M</StandardDuration>
</UsageValidityPeriod>
<!-- FARE TABLE -->
<!-- Pour chaque cellule: Prix / ParkingTariff-UsageValidityPeriodRef-UserProfile -->
<FareTable version="any" id="FR-Tarif-Example:FareTable:001:LOC">
  <Name> Tarifs particuliers the Parking PATRIARCHES</Name>
  <cells>
    <Cell version="any" id="FR-Tarif-Example:Cell:001:LOC" order="1">
      <ParkingPrice id="lFR-Tarif-Example:ParkingPrice:001:LOC" version="any">
        <Name>Tarif r&#xE9;sident</Name>
        <Amount>232</Amount>
      </ParkingPrice>
      <PriceableObjectRef ref="FR:75105:ParkingTariff:077:Qpark"/>
      <!-- Pour faire le lien avec le Parking -->
      <UserProfileRef version="any" ref="FR-Tarif-Example:UserProfile:001:LOC"/>
      <!-- reference vers "résident" -->
      <UsageValidityPeriodRef ref="FR-Tarif-Example:UsageValidityPeriod:001:LOC"/>
    </Cell>
    <Cell version="any" id="FR-Tarif-Example:Cell:002:LOC" order="2">
      <ParkingPrice id="FR-Tarif-Example:Cell:002:LOC" version="any">
        <Name>Tarif non r&#xE9;sident</Name>
        <Amount>290</Amount>
      </ParkingPrice>
      <PriceableObjectRef ref="FR:75105:ParkingTariff:077:Qpark"/>
      <!-- Pour faire le lien avec le Parking -->
      <UserProfileRef version="any" ref="FR-Tarif-Example:UserProfile:002:LOC"/>
      <!-- reference vers "non résident" -->
      <UsageValidityPeriodRef ref="FR-Tarif-Example:UsageValidityPeriod:001:LOC"/>
    </Cell>
    <!-- etc. -->
  </cells>
</FareTable>
```

### Equipements de recharge et réapprovisionnement en carburant

Les équipements de recharge et réapprovisionnement en carburant étant
ciblé par le règlement Européen, ils sont succinctement présentés ici.
La façon d’inclure les équipements dans un lieu (en l’occurrence un
Parking) et décrite de façon détaillée dans le profil accessibilité.

<div class='table-title'>RefuellingEquipment – Element</div>

<div class='attributes'>

| **Class.** | **Name**                  | **Type**                    | **Card.** | **Description**                                     |
|------------|---------------------------|-----------------------------|-----------|-----------------------------------------------------|
| ::\>       | ::\>                      | *PlaceEquipment*            | ::\>      | REFUELLING EQUIPMENT hérite de PLACE EQUIPMENT      |
| « PK »     | ***Id***                  | *RefuellingEquipmentIdType* | 1:1       | Identifiant du REFUELLING G EQUIPMENT.              |
|            | ***TypeOfFuelAvailable*** | *FuelTypeEnum*              | 1:1       | Type de carburant disponible (inclus l’électrique). |

</div>

<div class='table-title'>VehicleChargingEquipment – Element</div>

<div class='attributes'>

| **Class.** | **Name**             | **Type**                     | **Card.** | **Description**                                      |
|------------|----------------------|------------------------------|-----------|------------------------------------------------------|
| ::\>       | ::\>                 | *PlaceEquipment*             | ::\>      | VEHICLE CHARGING EQUIPMENT hérite de PLACE EQUIPMENT |
| « PK »     | ***id***             | *VehicleChargingEquipmentId* | 1:1       | Identifiant du VEHICLE CHARGING EQUIPMENT.           |
|            | ***FreeRecharging*** | *xsd:boolean*                | 0:1       | Indique si la recharge est gratuite.                 |
|            | ***Reservation***    | *xsd:boolean*                | 0:1       | Indique si une réservation est nécessaire.           |
|            | ***ReservationUrl*** | *xsd:anyURI*                 | 0:1       | URL de réservation.                                  |

</div>

<span class="mark">Note : si l’on souhaite décrire les équipements de
recharge de de façon détaillée (types de prise, puissance, voltage,
fabriquant, etc.), NeTEx dispose d’un ***ChargingEquipmentProfile*** qui
n’est pas décrit ici.</span>

# Entêtes NeTEx

*Note: les FRAMEs et entêtes NeTEx sont présentés dans le document éléments communs. Seules les spécificités de la partie "Parkings" sont présentées ici.*

Pour rappel, la liste des fichiers d'un export NeTEx profil France est décrite dans Éléments Communs.

Une GeneralFrame de type **NETEX_PARKING** est utilisée pour échanger la description des parkings dans le fichier "parking.xml". À noter que la tarification des parkings dépend de le partie "Tarifs" du profil France et est attendue dans le fichier "fare.xml". Les objets partagés du profil (par exemple Branding ou VehicleType) sont regroupés dans le fichier "resource.xml".

## TypeOfFrame : type spécifique *NETEX_PARKING*

Lorsqu'une FRAME a pour TypeOfFrame la valeur `NETEX_PARKING`, seuls les objets de premier niveau suivants sont autorisés : 
- PARKING (contiendra par inclusion tous les autres objets comme PARKING AREAs, VEHICLE ENTRANCEs, etc.)
- PARKING BAY

Voici un exemple de cadre du fichier `parking.xml` :

```xml
<?xml version="1.0" encoding="utf-8"?>
<PublicationDelivery xmlns="http://www.netex.org.uk/netex" version="2.0:FR-NETEX-2.4">
  <PublicationTimestamp>2026-02-17T00:00:00.0Z</PublicationTimestamp>
  <ParticipantRef>Exemple</ParticipantRef>
  <dataObjects>
    <GeneralFrame id="exemple:GeneralFrame:NETEX_Parking-sample" version="2.0:FR-NETEX-2.4">
      <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_PARKING" />
      <members>
        <!--
          Parking (contiendra par inclusion tous les autres objets comme PARKING AREAs, VEHICLE ENTRANCEs, etc.)
          ParkingBay
          -->
      </members>
    </GeneralFrame>
  </dataObjects>
</PublicationDelivery>
```

# Modalités d’échange

Une seule typologies d’échange est envisagées pour les parkings: un
échange de fichier (sous quelque forme que ce soit : FTP, mail, etc.).
Les mécanismes de sécurité et d’authentification seront gérés par le
protocole d’accès au fichier. Par souci de compacités des échanges les
fichiers seront compressés au format ZIP classique.

L’échange par fichier est assez simple : le fichier est un fichier XML
classique qui ne contiendra qu’un seul élément racine :
***PublicationDelivery*** (voir exemples en annexe).

# Bibliographie

AFIMB - groupe de travail Qualité des Données - Modèle d'arrêts
partagé - Version 1.5

EN 15531-1, Public transport - Service interface for real-time
information relating to public transport operations - Part 1: Context
and framework

EN 15531-2, Public transport - Service interface for real-time
information relating to public transport operations - Part 2:
Communications infrastructure3

EN 15531-3, Public transport - Service interface for real-time
information relating to public transport operations - Part 3: Functional
service interfaces4

CEN/TS 15531-4, Public transport - Service interface for real-time
information relating to public transport operations - Part 4: Functional
service interfaces: Facility Monitoring

CEN/TS 15531-5, Public transport - Service interface for real-time
information relating to public transport operations - Part 5: Functional
service interfaces - Situation Exchange


<style>
  .mark      { background-color: yellow; }
  .mark-gray { background-color: lightgray; }

  .red { color: red; }

  /* Hide terms & definitions lists in ToC */
  .toc.autonumbering .inner > ul > li:nth-of-type(3) > ul { display: none; }
  .toc.autonumbering .inner > ul > li:nth-of-type(4) > ul { display: none; }

  /* Renumber annexes in ToC */
  .toc.autonumbering {
    counter-set: lvl1 0;
  }
  .toc.autonumbering .inner > ul > li:nth-child(n+10)::before {
    counter-increment: lvl1;
    content: 'Annexe 'counter(lvl1, upper-alpha)' – ';
  }
  .toc.autonumbering .inner > ul > li:nth-child(n+10) > ul {
    counter-set: lvl2 0;
  }
  .toc.autonumbering .inner > ul > li:nth-child(n+10) > ul ul {
    counter-set: lvl3 0;
  }
  .toc.autonumbering .inner > ul > li:nth-child(n+10) > ul > li::before {
    counter-increment: lvl2;
    content: counter(lvl1, upper-alpha)'.' counter(lvl2)'.';
  }
  .toc.autonumbering .inner > ul > li:nth-child(n+10) > ul > li > ul > li::before {
    counter-increment: lvl3;
    content: counter(lvl1, upper-alpha)'.' counter(lvl2)'.' counter(lvl3)'.';
  }
  /* But hide numbering for Bibliographie */
  .toc.autonumbering .inner > ul > li:nth-child(9)::before {
    content: "";
  }

  /* Renumber annexes in body */
  .annexes {
    counter-set: h1 0 h2 0 h3 0;
  }
  .annexes h1::before {
    content: 'Annexe 'counter(h1, upper-alpha)' – ';
  }
  .annexes h2::before {
    counter-increment: h2;
    content: counter(h1, upper-alpha)'.' counter(h2)'. ';
  }
  .annexes h3::before {
    counter-increment: h3;
    content: counter(h1, upper-alpha)'.' counter(h2)'.' counter(h3)'. ';
  }
  /* But hide numbering for Bibliographie */
  h1#bibliographie::before {
    content: "";
  }

  .post-content img {
    margin-inline: auto;
    width: unset;
    max-width: 100%;
  }

  .post-content img.icon {
    max-width: unset;
    margin: 0;
    height: 2rem;
    display: inline-block;
    vertical-align: middle;
  }

  #attributes-definition table {
    width: 100%;
    display: table;
    table-layout: fixed;
  }
  #attributes-definition table thead th {
    background-color: #d0cece;
    text-align: center;
  }

  table.concepts thead th {
    background-color: #ffc000;
    text-align: center;
  }
  table.concepts tbody td:first-of-type {
    background-color: #c6e0b4;
    text-align: center;
  }
  table.concepts td[colspan="6"]:first-of-type {
    background-color: #d0cece;
  }

  table td[colspan="5"] {
    text-align: center;
  }

  table.mapping {
    position: relative;
  }
  table.mapping tr.header th {
    background-color: #c00000;
    color: white;
    position: sticky;
    top: 0;
  }
  table.mapping tr.header th:nth-child(n+6) {
    background-color: #0070c0;
  }
  table.mapping td.yellow-cell {
    background-color: yellow;
  }
  table.mapping td.salmon-cell {
    background-color: #fde9d9;
  }
  table.mapping del {
    color: red;
    background: linear-gradient(to right,red 100%,transparent 0)0/1px 1px repeat-x;
  }
  table.mapping th:nth-child(3),
  table.mapping td:nth-child(3) {
    min-width: 300px;
  }

  table.attributes, div.attributes table {
    font-size: 12px;
    display: table;
  }

  div.attributes table th:nth-child(1),
  div.attributes table td:nth-child(1),
  div.attributes table th:nth-child(4),
  div.attributes table td:nth-child(4),
  table.attributes th:nth-child(1),
  table.attributes td:nth-child(1),
  table.attributes th:nth-child(4),
  table.attributes td:nth-child(4) {
    min-width: unset;
  }

  div.attributes table th:nth-child(2),
  div.attributes table td:nth-child(2),
  div.attributes table th:nth-child(3),
  div.attributes table td:nth-child(3),
  table.attributes th:nth-child(2),
  table.attributes td:nth-child(2),
  table.attributes th:nth-child(3),
  table.attributes td:nth-child(3) {
    min-width: unset;
    width: min-content;
  }

  table.attributes th:nth-child(5),
  table.attributes td:nth-child(5),
  div.attributes table th:nth-child(5),
  div.attributes table td:nth-child(5) {
    min-width: 300px;
  }
</style>
