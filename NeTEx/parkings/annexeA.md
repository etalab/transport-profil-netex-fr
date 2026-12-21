# Rappel sur les objets des autres parties du profil France

## Introduction

La partie Parking du profil France de NeTEx s'articule avec les autres parties 
de ce dernier, qui sont disponibles (réseau, horaire, tarif). Ils sont
tous complémentaires les uns des autres (sans recouvrement).
Toutes ces parties s'appuie sur la partie **NeTEx - Profil France :
Éléments communs.** Il conviendra de se référer à cette partie pour tous
les éléments utilisés dans le présent document, et dont la structure
n'est pas détaillée.

Toutefois, de façon à ce que ce document puisse être lu sans faire
d’aller-retour entre les documents, cette annexe fournis les
informations utiles à la partie Parking, mais issues des autres parties de
NeTEx. De nombreux objets présentés dans ce document héritent en effet
d’objets présentés dans d’autres profils et il est indispensable de les
connaître un minimum pour avoir une vue complète des possibilités
offertes par chaque concept.

La figure ci-dessous (distribuée sur 3 pages) donne une vue complètement
déployée de l’objet ***Parking*** et de tous les objets dont il hérite.
Cette vue permet de visualiser en une seule fois l’ensemble des
possibilités offertes par NeTEX. Elle peut être facilement obtenue à
partir de l’XSD NeTEx en utilisant des outils comme Oxygen ou XML-Spy.

![](media/image4.png) *XSD Parking*

## Partie Topologie

Note : dans le contexte du profil Parking toutes les références aux
LIEUx D’ARRÊT ci-dessous, issues de la partie topologie, sont a généraliser et
à comprendre comme s’adressant aussi aux PARKINGs (tout deux hérites des
objets PLACE et SITE et possèdent donc des caractéristiques communes).

### Attributs de Place

<div class='table-title'>Place – Element (abstrait)</div>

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
<td><em>Zone</em></td>
<td>::&gt;</td>
<td>PLACE hérite de ZONE <mark><em>(voir le document éléments
communs)</em>.</mark></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>placeTypes</strong></em></td>
<td><em>TypeOfPlaceRef</em></td>
<td><p>0:*</p>
<p><strong><mark>0:1</mark></strong></p>
<p><em><strong><mark>spécial</mark></strong></em></p></td>
<td><p><mark>Cet attribut n'est utilisé que pour les LIEUx D'ARRÊT et
les zones administratives (TOPOGRAPHIC PLACE), et il est alors
obligatoire, et sa cardinalité est alors
<strong>1:1</strong>.</mark></p>
<p><mark>Pour le LIEU D'ARRET Codification permettant de distinguer
les:</mark></p>
<ul>
<li><mark>LIEU D'ARRÊT MONOMODAL<br />
valeur: <em><strong>monomodalStopPlace</strong></em></mark></li>
<li><mark>PÔLE MONOMODAL<br />
valeur: <em><strong>monomodalHub</strong></em></mark></li>
<li><mark>LIEU D'ARRÊT MULTIMODAL<br />
valeur: <em><strong>multimodalStopPlace</strong></em></mark></li>
</ul>
<p><mark>Type de zones administratives françaises (TOPOGRAPHIC PLACE),
qui doit être cohérent avec les
<em><strong>Topographic-PlaceType</strong></em> (voir A.2.7):</mark></p>
<ul>
<li><mark>RÉGION<br />
valeur: <em><strong>region</strong></em></mark></li>
<li><mark>DÉPARTEMENT<br />
valeur: <em><strong>department</strong></em></mark></li>
<li><mark>GROUPEMENT DE COMMUNES<br />
valeur: <em><strong>urbanCommunity</strong></em></mark></li>
<li><mark>VILLE<br />
valeur: <em><strong>town</strong></em></mark></li>
<li><mark>ARRONDISSEMENT<br />
valeur: <em><strong>district</strong></em></mark></li>
</ul>
<p><mark>Pour le PARKING Codification permettant de préciser
:</mark></p>
<ul>
<li><mark>Zone « Park&amp;Ride »<br />
valeur: <em><strong>parkAndRide</strong> (On ne l’utlise que pour
qualifier une zone, PARKING AREA, particulière, la qualification globale
du parking pouvant se faire par le <strong>ParkingType</strong> du
<strong>Parking</strong> lui -même)</em></mark></li>
</ul></td>
</tr>
</tbody>
</table>

### Attributs du AddressablePlace

<div class='table-title'>AddressablePlace – Element (abstrait)</div>

<div class='attributes'>

| **Class.** | **Nom**             | **Type**              | **Card.** | **Description**                    |
|------------|---------------------|-----------------------|-----------|------------------------------------|
| *::\>*     | *::\>*              | *ADDRESSABLE* *PLACE* | *::\>*    | ADDRESSABLE PLACE hérite de PLACE. |
|            | ***Url***           | *xsd:anyURI*          | 0:1       | Url d'information associée au lieu |
|            | ***Image***         | *xsd:anyURI*          | 0:1       | Image et photo du lieu (en ligne)  |
|            | ***PostalAddress*** | *PostalAddress*       | 0:1       | Adresse postale                    |
|            | ***RoadAddress***   | *RoadAddress*         | 0:1       | Adresse sur voirie                 |

</div>

### Attributs du SiteElement

<div class='table-title'>SiteElement – Element (abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>PLACE</em></td>
<td><em>::&gt;</em></td>
<td>SITE ÉLÉMENT hérite de ADDRESSABLE PLACE.</td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>AccessibilityAssessment</strong></em></td>
<td><em>AccessibilityAssessment</em></td>
<td>0:1</td>
<td><p>Information globale précisant le niveau d'accessibilité du
<mark>LIEU D'ARRÊT, de la ZONE D'EMBARQUEMENT ou de l'ACCÈS</mark>.</p>
<p>Voir le détail ci-dessous.</p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>AccessModes</strong></em></td>
<td><em>AccessModeEnum</em></td>
<td>0:*</td>
<td><p>Liste des modes utilisables (il peut donc y en avoir plusieurs)
pour accéder à ce <mark>LIEU D'ARRÊT (renseigné uniquement pour les
LIEUx D'ARRÊT</mark>):</p>
<ul>
<li><em><strong>foot</strong></em>: À pied</li>
<li><em><strong>bicycle</strong></em> : En vélo (il y a un garage à vélo
ou une station de vélos partagés)</li>
<li><em><strong>boat</strong></em> : Bateau</li>
<li><em><strong>car</strong></em> : Voiture (il y a un parking, ou une
station d'auto partagée)</li>
<li><em><strong>taxi</strong></em> : Taxi (il y a une borne taxi)</li>
<li><em><strong>shuttle</strong></em> : Navette (une navette dessert le
lieu)</li>
</ul>
<p>Note: ne pas confondre avec le mode principal du LIEU D'ARRÊT (on
qualifie ici les façons possibles de se rendre au LIEU D'ARRÊT, par
exemple "<em>je peux me rendre à la gare en vélo…</em>" sous-entendu,
"<em>il y a bien un parking à vélo</em>"…)</p></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>alternativeNames</strong></em></td>
<td><em>AlternativeName</em></td>
<td>0:*</td>
<td><p>Nom(s) alternatif(s) (potentiellement multiple) <mark>du LIEU
D'ARRÊT, de la ZONE D'EMBARQUEMENT ou de l'ACCÈS</mark>.</p>
<p>Voir le détail dans le profil Éléments Communs.</p></td>
</tr>
<tr class="odd">
<td rowspan="2"></td>
<td><em><strong>CrossRoad</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Identification du croisement (nom des rues de l'intersection) où se
situe <mark>le LIEU D'ARRÊT, la ZONE D'EMBARQUEMENT ou
l'ACCÈS</mark>..</td>
</tr>
<tr class="even">
<td><em><strong>Landmark</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom d'un repère proche <mark>du LIEU D'ARRÊT, de la ZONE
D'EMBARQUEMENT ou de l'ACCÈS</mark> (par exemple "en face du café XXX",
"juste après la bouche d'incendie", etc.).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>SiteElementPropertiesGroup</strong></em></td>
<td><em>ElementPropertiesGroup</em></td>
<td>0:1</td>
<td>Propriétés complémentaires de l’élément, voir ci-dessous..</td>
</tr>
</tbody>
</table>

<div class='table-title'>SiteElementPropertiesGroup – Group (objet inclus)</div>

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
<td></td>
<td><em><strong>PublicUse</strong></em></td>
<td><em>PublicUseEnum</em></td>
<td>0:1</td>
<td><p>Indique par quel public le lieu est utilisable:</p>
<ul>
<li><em><strong>disabledPubicOnly</strong></em>: Personnes handicapées
uniquement</li>
<li><em><strong>authorisedPublicOnly</strong></em>: Personnes autorisées
uniquement</li>
<li><em><strong>staffOnly</strong></em>: Réservé au personnel</li>
<li><em><strong>publicOnly</strong></em>: Réservé au public</li>
<li><em><strong>all</strong></em>: Tout public</li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Covered</strong></em></td>
<td><em>CoveredEnum</em></td>
<td>0:1</td>
<td><p>Indique si le lieu est couvert</p>
<ul>
<li><em><strong>indoors</strong></em>: Intérieur</li>
<li><em><strong>outdoors</strong></em>: Extérieur</li>
<li><em><strong>covered</strong></em>: Couvert (extérieur)</li>
<li><em><strong>mixed</strong></em>: Mixte</li>
<li><em><strong>unknown</strong></em>: Information non connue</li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Gated</strong></em></td>
<td><em>GatedEnum</em></td>
<td>0:1</td>
<td><p>Indique si l'on accède au lieu par des portes :</p>
<ul>
<li><em><strong>openArea</strong></em>: Accès ouvert</li>
<li><em><strong>gatedArea</strong></em>: Accès par porte</li>
<li><em><strong>unknown</strong></em>: Information non connue</li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Lighting</strong></em></td>
<td><em>LightingEnum</em></td>
<td>0:1</td>
<td><p>Indique si le lieu est éclairé :</p>
<ul>
<li><em><strong>wellLit</strong></em>: Bien éclairé</li>
<li><em><strong>poorLit</strong></em>: Faiblement éclairé</li>
<li><em><strong>unlit</strong></em>: Non éclairé</li>
<li><em><strong>unknown</strong></em>: Information non connue</li>
</ul></td>
</tr>
</tbody>
</table>

### Attributs du Site

<div class='table-title'>Site – Element (abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteElement</em></td>
<td><em>::&gt;</em></td>
<td>SITE hérite de SITE ÉLÉMENT.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>TopographicPlaceRef</strong></em></td>
<td><em>TopographicPlaceRef</em></td>
<td>0:1</td>
<td>Référence à la zone administrative à laquelle appartient le
<mark>LIEU D'ARRÊT, la ZONE D'EMBARQUEMENT ou l'ACCÈS</mark> (il s'agira
ici uniquement d'une zone administrative de type Ville ou
Arrondissement: c'est la structure administrative elle-même qui décrira
les inclusions dans les zones administratives "supérieures").</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>additionalTopographicPlaces</strong></em></td>
<td><em>topographicPlaceRefs</em></td>
<td>0 :*</td>
<td><p>Un <mark>LIEU D'ARRÊT</mark> peut avoir des composants dans
plusieurs communes d’où la cardinalité : ce champ permet de référencer
toutes ces zones administratives (la précédente étant la
principale).</p>
<p><mark>Cet attribut n'est utilisé que pour les LIEUx
D'ARRÊT</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Locale</strong></em></td>
<td><em>Locale</em></td>
<td>0:1</td>
<td><p>Information locales liées au <mark>LIEU D'ARRÊT, ZONE
D'EMBARQUEMENT ou ACCÈS</mark> comme le fuseau horaire, la langue,
etc.</p>
<p>Voir Profil Éléments Communs.</p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>OrganisationRef</strong></em></td>
<td><em>OrganisationRef</em></td>
<td>0:1</td>
<td>Identifiant de l'exploitant du LIEU (référence une
INSTITUTION).</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>ParentSiteRef</strong></em></td>
<td><em>SiteRef</em></td>
<td>0:1</td>
<td><p><mark>Référence au LIEU D'ARRÊT "contenant" le présent LIEU.
Cette liaison est contrainte en fonction de la spécialisation du LIEU
D'ARRÊT:</mark></p>
<ul>
<li><mark>LIEU D'ARRET MONOMODAL : parent= LIEU D'ARRÊT MULTIMODAL ou
POLE MONOMODAL</mark></li>
<li><mark>POLE MONOMODAL : parent= LIEU D'ARRÊT MULTIMODAL</mark></li>
<li><mark>LIEU D'ARRÊT MULTIMODAL = pas de parent</mark>
<mark>Cet attribut n'est utilisé que pour les LIEUx D'ARRÊT</mark></li>
</ul></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>levels</strong></em></td>
<td><em>Level</em></td>
<td>0:*</td>
<td><p>Liste des niveaux (étages) du lieu d'arrêt. Ils sont identifiés
par leur nom : cela peut être "1", "A", "Banlieue", etc.</p>
<p>On aura par exemple:</p>
<div class="sourceCode" id="cb1"><pre
class="sourceCode xml"><code class="sourceCode xml"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>&lt;<span class="kw">levels</span>&gt;</span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a>  &lt;<span class="kw">levelRef</span><span class="ot"> ref=</span><span class="st">&quot;Banlieue&quot;</span>/&gt;</span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a>  &lt;<span class="kw">levelRef</span><span class="ot"> ref=</span><span class="st">&quot;GrandeLigne&quot;</span>/&gt;</span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a>&lt;/<span class="kw">levels</span>&gt;</span></code></pre></div>
<p><mark>Cet attribut n'est utilisé que pour les LIEUx
D'ARRÊT</mark></p></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>entrances</strong></em></td>
<td><em>Entrance</em></td>
<td>0:*</td>
<td><p>Lien vers les entrées du LIEU (référence des ACCÈS)</p>
<p><mark>Cet attribut n'est utilisé que pour les LIEUx
D'ARRÊT</mark></p></td>
</tr>
</tbody>
</table>

### Attributs SiteComponent

<div class='table-title'>SiteComponent – Element (abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>SiteElement</em></td>
<td><em>::&gt;</em></td>
<td>SITE COMPONENT hérite de SITE ÉLÉMENT.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>SiteRef</strong></em></td>
<td><em>SiteRef</em></td>
<td><p>0:1</p>
<p><mark>1:1</mark></p></td>
<td><p><mark>Pour une ZONE D'EMBARQUEMENT, il s'agit de l'identifiant du
LIEU D'ARRÊT MONOMODAL dont dépend la ZONE D'EMBARQUEMENT.</mark></p>
<p><mark>Pour un ACCÈS il s'agit de l'identifiant du LIEU D'ARRÊT
MONOMODAL, POLE MONOMODAL ou LIEU D'ARRÊT MULTIMODAL auquel mène
l'ACCÈS.</mark></p>
<p><mark>Cet attribut est obligatoire dans le cadre du
profil.</mark></p>
<p><mark>Note : de plus, notament pour faciliter les conversions vers le
profil Européen, on systématisera l’includion XML des
<em><strong>SiteComponents</strong></em> dans les
<em><strong>Sites.</strong></em></mark></p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>LevelRef</strong></em></td>
<td><em>LevelRef</em></td>
<td>0:1</td>
<td>Niveau (étages) du lieu d'arrêt auquel se situe la ZONE
D'EMBARQUEMENT ou l'ACCÈS. Il est identifié par son nom : cela peut être
"<strong>1</strong>", "<strong>A</strong>", "<strong>Banlieue</strong>",
etc.</td>
</tr>
</tbody>
</table>

### Entrée

<div class='table-title'>Entrance – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>ENTRANCE hérite de SITE COMPONENT.</td>
</tr>
<tr class="even">
<td rowspan="8">SITE COMPONENT GROUP</td>
<td><em><strong>PublicCode</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Code de l'accès connu du public (généralement un numéro ou une
lettre)</td>
</tr>
<tr class="odd">
<td><em><strong>Label</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Label associé à l’entrée (généralement lettre ou numéro).</td>
</tr>
<tr class="even">
<td><em><strong>EntranceType</strong></em></td>
<td><em>EntranceTypeEnum</em></td>
<td>0:1</td>
<td><p>Type codifié de l'accès :</p>
<ul>
<li><em><strong>opening</strong></em>: Ouvert</li>
<li><em><strong>openDoor</strong></em>: Porte Ouverte</li>
<li><em><strong>door</strong></em>: Porte</li>
<li><em><strong>swingDoor</strong></em>: Porte battante</li>
<li><em><strong>revolvingDoor</strong></em>: Porte à tambour</li>
<li><em><strong>automaticDoor</strong></em> Porte automatique</li>
<li><em><strong>ticketBarrier</strong></em>: Portillon à ticket</li>
<li><em><strong>gate</strong></em>: Barrière</li>
<li><em><strong>other</strong></em>: autre</li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>IsExternal</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique s'il s'agit d'un ACCÈS extérieur ou intérieur (via un centre
commercial par exemple)</td>
</tr>
<tr class="even">
<td><em><strong>IsEntry</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique que c'est une entrée</td>
</tr>
<tr class="odd">
<td><em><strong>IsExit</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique que c'est une sortie</td>
</tr>
<tr class="even">
<td><em><strong>Width</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Largeur de l’entrèe.</td>
</tr>
<tr class="odd">
<td><em><strong>Height</strong></em></td>
<td><em>LengthType</em></td>
<td>0:1</td>
<td>Hauteur de l’entrée.</td>
</tr>
<tr class="even">
<td>EXTERNAL ENTRANCE GROUP</td>
<td><em><strong>DroppedKerbOutside</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Marche abaissée à l’entrée (à mettre à false pour indiquer une
marche)</td>
</tr>
</tbody>
</table>

### Zone administrative

<div class='table-title'>TopographicPlace – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>Place</em></td>
<td>::&gt;</td>
<td>TOPOGRAPHIC PLACE hérite de PLACE.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>IsoCode</strong></em></td>
<td><em>IsoSubdvisionCodeType</em></td>
<td>0:1</td>
<td><p>Code ISO 3166-2 permettant d'identifier un pays et ses
subdivisions (voir <a
href="http://fr.wikipedia.org/wiki/ISO_3166-2:FR">http://fr.wikipedia.org/wiki/ISO_3166-2:FR</a>
)</p>
<p>Par exemple :</p>
<p>FR-Q = Haute-Normandie (région)</p>
<p>FR-15 = Cantal (département)</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Descriptor</strong></em></td>
<td><em>Descriptor</em></td>
<td>1:1</td>
<td><p>Description de la TOPOGRAPHIC PLACE.</p>
<p>Le nom de la Zone Administrative est un des attributs de cette
structure, ce qui explique son caractère obligatoire.</p>
<p><em><mark>Note: le nom peut aussi apparaître dans l'attribut
<strong>name</strong> hérité de <strong>GroupOfEntities</strong> où il
n'est pas obligatoire. Si les deux noms sont renseignés, ils doivent
naturellement être identiques (si ce n'était pas le cas, celui
obligatoire du <strong>Descriptor</strong> prévaut)</mark></em></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>TopographicPlaceType</strong></em></td>
<td><em>TopographicTypeEnum</em></td>
<td>0:1</td>
<td><p>Classification de la zone administrative:</p>
<ul>
<li><em><strong>region</strong></em> (RÉGION)</li>
<li><em><strong>area</strong></em> (utilisé pour DÉPARTEMENT en
France)</li>
<li><em><strong>conurbation</strong></em> (utilisé pour GROUPEMENT DE
COMMUNE)</li>
<li><em><strong>city</strong></em> (VILLE)</li>
<li><em><strong>quarter</strong></em> (niveau ARRONDISSEMENT)</li>
<li><em><strong>suburb</strong></em> (niveau VILLE)</li>
<li><em><strong>town</strong></em> (niveau VILLE)</li>
<li><em><strong>district</strong></em> (niveau ARRONDISSEMENT)</li>
<li><em><strong>village</strong></em> (niveau VILLE)</li>
<li><em><strong>hamlet</strong></em> (niveau VILLE)</li>
<li><em><strong>urbanCenter</strong></em> (niveau ARRONDISSEMENT)</li>
<li><em><strong>placeOfInterest</strong></em> (niveau
ARRONDISSEMENT)</li>
<li><em><strong>other</strong></em></li>
<li><em><strong>unrecorded</strong></em></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>PostCode</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Code postal associé à la Zone Administrative (peut avoir une valeur
spécifique à la zone et différente de celle de la commune
d’appartenance).</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>CountryRef</strong></em></td>
<td><em>CountryEnum</em></td>
<td>0:1</td>
<td><p>Identifiant du Pays en respectant la norme ISO 3166-1 (voir: <a
href="http://www.iso.org/iso/country_codes/iso_3166_code_lists.htm">www.iso.org/iso/country_codes/iso_3166_code_lists.htm</a>
).</p>
<p>C'est le code Alpha-2 sur 2 caractères qui est utilisé ici.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>otherCountries</strong></em></td>
<td><em>CountryRef</em></td>
<td>0:*</td>
<td>Pour les Zone Administrative à cheval sur plusieurs pays</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>ParentTopographicPlaceRef</strong></em></td>
<td><em>TopographicPlaceRef</em></td>
<td>0:1</td>
<td><p>Référence la zone administrative dans laquelle est incluse
celle-ci. <mark>Ce champ doit respecter les règles suivantes
:</mark></p>
<p><mark>• une RÉGION n'a pas de parent (voir
<em><strong>CountryRef</strong></em>)</mark></p>
<p><mark>• un DÉPARTEMENT est contenu dans une RÉGION</mark></p>
<p><mark>• un GROUPEMENT DE COMMUNES est contenu dans un DÉPARTEMENT (ou
éventuellement une région s'il est à cheval sur plusieurs
DEPARTEMENTs)</mark></p>
<p><mark>• une VILLE est contenue dans un DÉPARTEMENT (et PAS dans
GROUPEMENT DE COMMUNES: voir <em><strong>containedIn</strong></em> plus
bas)</mark></p>
<p><mark>• un ARRONDISSEMENT est contenu dans VILLE</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>containedIn</strong></em></td>
<td><em>TopographicPlaceRef</em></td>
<td>0:*</td>
<td><mark>Ce champs est utilisé pour les VILLEs uniquement et permet
d'indiquer que la VILLE fait aussi partie d'un GROUPEMENT DE
COMMUNES).</mark></td>
</tr>
</tbody>
</table>

Une Zone Administrative doit toujours avoir un nom, mais il n’est pas
rare qu’il existe plusieurs lieux du même nom dans un pays (par exemple,
il existe douze lieux appelées « Hausen » en Allemagne, et huit
« Newports » au Royaume-Uni, etc.) ou dans des pays différents (il
existe également plusieurs « Hausen » en Suisse et même « Paris,
Texas »).

Afin de distinguer les différentes instances de manière cohérente, un
nom de qualificatif peut être spécifié pour une Zone Administrative en
utilisant un élément ***TopographicPlaceDescriptor*** (par exemple,
« Newport, Gwent », « Newport, Salop », etc.).

<div class='table-title'>TopographicPlaceDescriptor – Element</div>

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
<td>::&gt;</td>
<td>::&gt;</td>
<td><em><u>VersionedChild</u></em></td>
<td>::&gt;</td>
<td>TOPOGRAPHIC PLACE DESCRIPTOR hérite de VERSIONED CHILD.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>1:1</td>
<td>Nom du descripteur</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>QualifierName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td><p>Nom utilisé pour distinguer le TOPOGRAPHIC PLACE d’autres lieux
similaires portant le même nom. Ce texte ne doit pas être inclus dans le
nom mais peut être ajouté par les applications en fonction du
contexte.</p>
<p>Le qualificatif doit être dans la même langue que le nom
<mark>(Français pour le profil)</mark></p></td>
</tr>
</tbody>
</table>

##  Véhicules

Seul le SimpleVehicleType est présenté ici, car il est à priori
suffisant pour les besoins du profil Parking (toutefois NeTEx propose
aussi un VehicleType plus complet mais dont la vocation est plus
orientée vers le transport en commun).

<div class='table-title'>SimpleVehicleType – Element</div>

<div class='attributes'>

| **Class.** | **Name**              | **Type**                  | **Card.** | **Description**                                                    |
|------------|-----------------------|---------------------------|-----------|--------------------------------------------------------------------|
| ::\>       | *::\>*                | *<u>TransportType</u>*    | ::\>      | SimpleVehicleType inherits from **TransportType**                  |
| « PK »     | ***id***              | *SimpleVehicleTypeIdType* | 1:1       | Identifier of SIMPLE VEHICLE TYPE.                                 |
| « enum »   | ***RequiresLicence*** | *LicenceRequirementsEnum* | 0:1       | Whether the means of transport requires a licence to use.          |
|            | ***MinimumAge***      | *xsd:integer*             | 0:1       | Minimum age required to use vehicle.                               |
| « enum »   | ***VehicleCategory*** | *VehicleCategoryEnum*     | 0:1       | Category of vehicle.                                               |
|            | ***Portable***        | *xsd:boolean*             | 0:1       | Whether the vehicle is portable, e.g., a fold up biker or scooter. |

</div>

<div class='table-title'>TransportType – Element</div>

<div class='attributes'>

| **Class.** | **Name**                           | **Type**                   | **Card.** | **Description**                                                                                                                           |
|------------|------------------------------------|----------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------|
| ::\>       | ::\>                               | *<u>DataManagedObject</u>* | ::\>      | TRANSPORT TYPE inherits from DATA MANAGED OBJECT.                                                                                         |
| « PK »     | ***id***                           | *TransportTypeIdType*      | 1:1       | Identifier of TRANSPORT TYPE.                                                                                                             |
|            | ***Name***                         | *MultilingualString*       | 0:1       | Nom du TYPE DE VEHICULE.                                                                                                                  |
|            | ***Description***                  | *MultilingualString*       | 0:1       | Description of TRANSPORT TYPE.                                                                                                            |
| XGRP       | ***TransportTypePropertiesGroup*** | ***<u>xmlGroup</u>***      | 0:1       | Elements describing the properties of a VEHICLE TYPE. See below.                                                                          |
| « enum »   | ***TransportMode***                | *AllVehicleModesEnum*      | 0:1       | Mode of transport – see allowed values for MODE.                                                                                          |
|            | ***EuroClass***                    | *xsd:normalizedString*     | 0:1       | Euroclasse du TYPE DE VEHICULE (normes européennes d'émission: <http://fr.wikipedia.org/wiki/Normes_europ%C3%A9ennes_d%27%C3%A9mission>). |
| « cntd »   | ***PassengerCapacity***            | *<u>PassengerCapacity</u>* | 0:1       | Total passenger carrying capacity of VEHICLE TYPE.                                                                                        |

</div>

<div class='table-title'>TransportTypePropertiesGroup – Group</div>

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
<td><em><strong>SelfPropelled</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>0:1</td>
<td>Indique si le TYPE DE VEHICULE est autonome, ou s'il nécessite une
motrice ou un véhicule tracteur.</td>
</tr>
<tr class="even">
<td>« enum »</td>
<td><em><strong>PropulsionType</strong></em></td>
<td><em>PropulsionTypeEnum</em></td>
<td>0:1</td>
<td><p>Type of Propulsion for VEHICLE TYPE. See allowed values below.
+v1.2.2</p>
<ul>
<li><em>Combustion</em></li>
<li><em>electric</em></li>
<li><em>hybrid</em></li>
<li><em>human</em></li>
<li><em>electricAssist</em></li>
<li><em>other</em></li>
</ul></td>
</tr>
<tr class="odd">
<td>« enum »</td>
<td><em><strong>FuelType</strong></em></td>
<td><em>FuelTypeEnum</em></td>
<td>0:1</td>
<td><p>Type of Fuel of VEHICLE TYPE. See allowed values below.</p>
<ul>
<li><em>battery</em></li>
<li><em>biodiesel</em></li>
<li><em>diesel</em></li>
<li><em>dieselBatteryHybrid</em></li>
<li><em>electricContact</em></li>
<li><em>ethanol</em></li>
<li><em>hydrogen</em></li>
<li><em>liquidGas</em></li>
<li><em>tpg (Thermochemical Power Group)</em></li>
<li><em>methane</em></li>
<li><em>petrol</em></li>
<li><em>petrolBatteryHybrid</em></li>
<li><em>other</em></li>
<li><em>none</em></li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MaximumRange</strong></em></td>
<td><em>DistanceType</em></td>
<td>0:1</td>
<td>Maximum range between refuelling.</td>
</tr>
</tbody>
</table>

## Partie Eléments Communs

### Adresses

<div class='table-title'>Address – Element (objet inclus)</div>

<div class='attributes'>

| **Class.** | **Nom**           | **Type**             | **Card.** | **Description**                         |
|------------|-------------------|----------------------|-----------|-----------------------------------------|
| « FK »     | ***CountryRef***  | *CountryEnum*        | 0:1       | Code ISO 3166 du pays (deux caractères) |
|            | ***CountryName*** | *MultilingualString* | 0:1       | Nom du pays                             |

</div>

<div class='table-title'>PostalAddress – Element (objet inclus)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>Address</em></td>
<td>::&gt;</td>
<td>POSTAL ADDRESS hérite de ADDRESS.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>HouseNumber</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Numéro du bâtiment sur la voie</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>BuildingName</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom du bâtiment</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>AddressLine1</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Complément d'adresse hors numéro, type et nom de voie.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Street</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom et type de voie</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Town</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom de la ville.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>PostCode</strong></em></td>
<td><em>PostCodeType</em></td>
<td>0:1</td>
<td>Code Postal</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>PostCodeExtension</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Extension du code postal (avec éventuel cedex ou boite postale)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>PostalRegion</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td><p><mark>Code INSEE</mark></p>
<p><mark>NOTE le code INSEE permet aussi de faire la liaison avec la
ville ou l'arrondissement (en tant que zone administrative)
d'appartenance.</mark></p>
<p><mark>NOTE si l'on souhaite mieux formaliser la relation à la
commune, l'Adresse Postale, la ZONE NeTEx dispose du "ParentZoneRef" que
l'on peut utiliser à cet effet.</mark></p>
<p><strong><mark>Champ obligatoire pour les
Parking</mark></strong></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>RoadAddress – Element (objet inclus)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>Address</em></td>
<td>::&gt;</td>
<td>ROAD ADDRESS hérite de ADDRESS.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>GisFeatureRef</strong></em></td>
<td><em>normalizedString</em></td>
<td></td>
<td><p><mark>Identification de l'objet correspondant à la voie dans une
base spatiale (type PostGIS par exemple) ou dans un SIG.</mark></p>
<p><mark>Cet attribut permettra par exemple d'établir le lien avec une
base IGN, Open Street Map, NavTeq, Teleatlas, etc.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>RoadNumber</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom de la voie sous forme codifiée (exemple: N20, A1, E11, D75,
etc.)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>RoadName</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom de la voie.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>BearingDegrees</strong></em></td>
<td><em>xsd:integer</em></td>
<td>0:1</td>
<td>Orientation de la voie, en degrés (au niveau du LIEU d'ARRÊT, de la
ZONE D'EMBARQUEMENT ou de l'ACCÈS).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>OddNumberRange</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Plage de numéros impairs dans laquelle se situe le LIEU</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>EvenNumberRange</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td><p>Plage de numéros pairs dans laquelle se situe le LIEU</p>
<p>NOTE si la parité, droite-gauche, n'est pas respectée, c'est la zone
paire qui sera renseignée.</p></td>
</tr>
</tbody>
</table>

### GroupOfEntities

***GroupOfEntities*** est défini par un type XSD abstrait, et ne peut
être instancié que dans un contexte d’héritage. Il existe toutefois une
version concrète du ***GroupOfEntities*** : le
***GeneralGroupOfEntities*** qui a pour vocation de permettre la
formation de groupe avec n’importe quels types d’objets, en particulier
ceux pour lesquels des spécialisations n’ont pas été prévues.

<div class='table-title'>GroupOfEntities – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>GROUP OF ENTITies hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td><p>0:1</p>
<p><span class="mark-gray">1:1</span></p></td>
<td><p>Nom du groupe d'entité (<mark>du LIEU D'ARRÊT, de la ZONE
D'EMBARQUEMENT, de l'ACCÈS, etc.)</mark></p>
<p><mark>Attribut rendu obligatoire dans le cadre de ce
profil</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ShortName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom court du groupe d'entité <mark>(du LIEU D'ARRÊT, de la ZONE
D'EMBARQUEMENT, de l'ACCÈS, etc.)</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Texte libre de description</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>PurposeOfGroupingRef</strong></em></td>
<td><em>PurposeOfGroupingRef</em></td>
<td>0:1</td>
<td><p>But fonctionnel pour lequel des GROUPEMENTs d'éléments sont
définis. La FINALITÉ DE GROUPEMENT peut être limitée à un ou plusieurs
types d'un objet donné.</p>
<p><mark>Le champ <em><strong>PurposeofGroupingRef</strong></em> devra
systématiquement valoir "<em><strong>groupOfStopPlace</strong></em>"
pour les GROUPEs DE LIEUX D'ARRÊT.</mark></p>
<p><mark>Dans le cas des groupes de lignes (GROUP OF LINES, voir Profil
Réseau) le <em><strong>PurposeofGroupingRef</strong></em> pourra être
utilisé pour qualifier les lignes administratives en utilisant la valeur
"<em><strong>administrativeLine</strong></em>"</mark></p></td>
</tr>
<tr class="even">
<td>« AK »</td>
<td><em><strong>PrivateCode</strong></em></td>
<td><em>PrivateCode</em></td>
<td>0:1</td>
<td><p>Code "privé" permettant de gérer une identification spécifique
indépendante de l'identification partagée<mark>. Si plusieurs
identifiants alternatifs sont nécessaires, on pourra recourir au keyList
de DataManagedObject, mais dans cette hypothèse le champ PrivateCode
devra impérativement être aussi renseigné (avec l'un des identifiants
alternatifs).</mark></p>
<p><mark>Ce champ est utilisé de différente façon suivant le contexte.
C'est un simple identifiant alternatif pour les LIEU D'ARRÊT, ZONE
D'EMBARQUEMENT, GROUPE DE LIEU et ACCÈS.</mark></p>
<p><mark>Dans le cadre des zones administratives (LIEU TOPOGRAPHIQUE) ce
code est utilisé de la façon suivante:</mark></p>
<ul>
<li><mark>Région : code NUTS</mark></li>
<li><mark>Département : code NUTS</mark></li>
<li><mark>Groupement de communes: code Postal</mark></li>
<li><mark>Ville : code INSEE</mark></li>
<li><mark>Arrondissement : code INSEE</mark></li>
</ul>
<p><mark>Note: les codes NUTS peuvent être trouvés ici: <a
href="https://eur-lex.europa.eu/eli/reg/2003/1059/2018-01-18">https://eur-lex.europa.eu/eli/reg/2003/1059/2018-01-18</a></mark></p></td>
</tr>
<tr class="odd">
<td>« ctd »</td>
<td><em><strong>(members)</strong></em></td>
<td><em>VersionOfObjectRef | GroupMember</em></td>
<td><p>0:1</p>
<p><em><strong><mark>spécial</mark></strong></em></p></td>
<td><p><strong><mark>Ce champ est apporté par
<em>GeneralGroupOfEntities</em> et n'est utilisé que dans certains cas
particuliers :</mark></strong></p>
<ul>
<li><strong><mark>Dans le cadre des GROUPEs DE LIEUX D'ARRÊT, et il est
alors obligatoire. Il contient la liste des identifiants des membres des
GROUPEs DE LIEUX D'ARRÊT (ce sont donc des identifiants de LIEU
D'ARRÊT)</mark></strong></li>
</ul></td>
</tr>
</tbody>
</table>

### Point

<div class='table-title'>Point – Element (Abstrait)</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>POINT hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom du POINT.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Location</strong></em></td>
<td><em>Location</em></td>
<td><p>0:1</p>
<p><strong><mark>1 :1</mark></strong></p></td>
<td>Localisation du POINT <mark>(obligatoire dans le profil)</mark></td>
</tr>
<tr class="even">
<td>« »</td>
<td><em><strong>PointNumber</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td><p>Identifiant alternatif du point POINT.</p>
<p><mark>On utilisera le champ PointNumber pour ordonner des points (par
exemple les POINTs D’ARRÊT PLANIFIÉs d’une ligne que l’on veut ordonner
sur une fiche horaire), avec la convention suivante :</mark></p>
<ul>
<li><mark>On privilégiera une valeur purement numérique pour ce champ
(avec un classement classique du plus petit au plus grand)</mark></li>
<li><mark>Si ce n’était pas le cas le classement sera réalisé de façon
alphanumérique (et non alphabétique), aussi appelé classement naturel,
en intégrant donc une reconnaissance de l’éventuelle partie numérique.
(voir <a
href="http://rosettacode.org/wiki/Natural_sorting">http://rosettacode.org/wiki/Natural_sorting</a>
par exemple)</mark></li>
</ul></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>projections</strong></em></td>
<td><em>Projection</em></td>
<td>0:*</td>
<td><p>Projections du POINT.</p>
<p><mark>La PROJECTION n’est utilisée que pour permettre de mettre en
lien l’offre de transport en commun et une description de
l’infrastructure (route, rail, etc.). On référencera donc typiquement un
jeu de données OSM, NavTeQ Here, etc.</mark></p></td>
</tr>
</tbody>
</table>

### Location

<div class='table-title'>Location – Element (abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>srsName</strong></em></td>
<td><em>LocatingSystemNameType</em></td>
<td>0:1</td>
<td><p>Référentiel géographique: il s'appliquera aux Latitude et
Longitude (permettant ainsi d'utiliser d'autres référentiels géodésiques
que WGS84).</p>
<p>À utiliser au format GML (ex urn:ogc:def:crs:EPSG::4326 pour WGS84,
voir <a href="http://www.epsg.org">http://www.epsg.org</a> et <a
href="http://www.opengeospatial.org/ogcUrnPolicy">http://www.opengeospatial.org/ogcUrnPolicy</a>
)</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Longitude</strong></em></td>
<td><em>LongitudeType</em></td>
<td>1:1</td>
<td>Latitude du centroïd (point "central" du lieu d'arrêt) – WGS84 par
défaut (-180 à +180)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Latitude</strong></em></td>
<td><em>LatitudeType</em></td>
<td>1:1</td>
<td>Longitude du centroïd (point "central" du lieu d'arrêt) – WGS84 par
défaut (-90 à +90)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Altitude</strong></em></td>
<td><em>AltitudeType</em></td>
<td>0:1</td>
<td>Altitude du centroïd (mètres au-dessus du niveau de la mer)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Coordinates</strong></em></td>
<td><em>CoordinateString</em> <em><strong>gml:pos</strong></em></td>
<td>0:1</td>
<td><p>Localisation dans un référentiel géographique quelconque (format
ISO/OGC) exprimé sous forme d'une chaine de caractère, contenant
éventuellement le référentiel de projection (si différent du champ
suivant SrsName).</p>
<p>Exemple:</p>
<div class="sourceCode" id="cb1"><pre
class="sourceCode xml"><code class="sourceCode xml"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>&lt;<span class="kw">gml:pos</span><span class="ot"> srsName=</span><span class="st">&quot;urn:ogc:def:crs:EPSG::4326&quot;</span>&gt;</span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a>  -59.478340 -52.226578</span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a>&lt;/<span class="kw">gml:pos</span>&gt;</span></code></pre></div></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Precision</strong></em></td>
<td><em>xsd:decimal</em></td>
<td>0:1</td>
<td>Précision de localisation (en mètres).</td>
</tr>
</tbody>
</table>

### Zone

<div class='table-title'>Zone – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>GroupOfPoints</em></td>
<td>::&gt;</td>
<td><p>ZONE hérite de GROUP OF POINTs (note : le
<em><strong>GroupOfPoint</strong></em> n’apporte pas d’autres ajouts au
<em><strong>GroupOfEntities</strong></em> que l’attribut
<em><strong>members</strong></em> spécialisé pour ne référencer que des
points).</p>
<p><mark>Le champ <em><strong>members</strong></em> n’est utilisé que
dans le cas particulier du transport à la demande, pour permettre
d’identifier les arrêts (POINT D’ARRÊT PLANIFIÉs) d’une zone dans le cas
de TAD zonal avec arrêt.</mark></p></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>members</strong></em></td>
<td><em>PointRef</em></td>
<td>0:*</td>
<td>Liste des POINT contenus dans la ZONE.</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>Centroid</strong></em></td>
<td><em>Point</em></td>
<td>0:1</td>
<td><p>Point représentatif de la ZONE <mark>(LIEU D'ARRÊT, ZONE
D'EMBARQUEMENT, LIEU TOPOGRAPHIQUE, ACCES, POINT D’ARRÊT PLANIFIÉ,
etc.).</mark></p>
<p>Ce point n'a pas à être le centre, ou le barycentre, de la zone, mais
un point qui la localisera de façon satisfaisante (sur un fond de carte
par exemple).</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Gml:Polygon</strong></em></td>
<td><em>gml:Polygon</em></td>
<td>0:*</td>
<td><p>Polygone de contour de la zone.</p>
<p>C'est une séquence ordonnée de points représentant une surface fermée
et permettant de décrire le contour géographique de la ZONE.</p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>projections</strong></em></td>
<td><em>Projection</em></td>
<td>0:*</td>
<td><p>Liste des PROJECTIONs de la ZONE.</p>
<p><mark>La PROJECTION n’est utilisée que pour permettre de mettre en
lien l’offre de transport en commun et une description de
l’infrastructure (route, rail, etc.). On référencera donc typiquement un
jeu de données OSM, NavTeQ Here, etc.</mark></p></td>
</tr>
</tbody>
</table>

### DataManagedObject

Le ***DataManagedObject*** permet l'attribution d'une ***version***, des
informations de responsabilité (et rôles associés) à une
***EntityInVersion*** ainsi qu'une ou plusieurs instances de
***ValidityCondition*.**

<div class='table-title'>DataManagedObject – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>EntityInVersion</em></td>
<td>::&gt;</td>
<td>DATA MANAGED OBJECT hérite de ENTITY IN VERSION.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>responsibilitySetRef</strong></em></td>
<td><em>ResponsibilitySetIdType</em></td>
<td>1:1</td>
<td>Pointe les roles et responsabilités associés au LIEU D'ARRÊT, à la
ZONE D'EMBARQUEMENT ou à l'ACCÈS (généralisable à tous les objets, voir
le modèle en <em>A.4.16</em>).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>KeyList</strong></em></td>
<td><em>KeyList</em></td>
<td>0:1</td>
<td><p><mark>Ensemble de couples clé-valeur utilisé pour décrire les
identifiants secondaires de l'objet (LIGNE, LIEU D'ARRÊT, ZONE
D'EMBARQUEMENT, POINT D’ARRET PLANIFIÉ, COURSE, etc.): c’est-à-dire tel
qu'il peut être identifié dans des systèmes tiers: billettique,
information voyageur, etc. La clé permet de nommer l'identifiant (et
donc de faire référence au système tiers), la valeur étant l'identifiant
lui-même.</mark></p>
<p><mark>Cette identification servira principalement d'identification
croisée, permettant au fournisseur de retrouver facilement, dans ses
systèmes, l'origine de l'objet.</mark></p>
<p><mark>La liste des identifiants secondaires est spécifique à chaque
fournisseur.</mark></p>
<p><mark>Voir aussi <em><strong>PrivateCode</strong></em> du
<strong>GroupOfEntities</strong> pour les identifiants alternatifs: les
KeyList ne sont à utiliser que s'il y a plusieurs identifiants
alternatifs, et si elles sont utilisées, le
<em><strong>PrivateCode</strong></em> doit impérativement être aussi
renseigné.</mark></p>
<p><mark>Il est interdit, dans le profil, d’utiliser le système de
clé/valeur pour décrire des informations qui pourraient être fournies
avec des attributs NeTEx existants (même s’ils ne sont pas retenus par
le profil).</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>BrandingRef</strong></em></td>
<td><em>BrandingRefStructure</em></td>
<td>0:1</td>
<td>Référence à une marque (comme par exemple Navigo, Destineo, OùRA,
etc.).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>alternativeTexts</strong></em></td>
<td><em><u>AlternativeText</u></em></td>
<td>0:*</td>
<td>Additional Translations of text elements.</td>
</tr>
</tbody>
</table>

<div class='table-title'>Entity – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>NameOfClass</strong></em></td>
<td><em>NameOfClass</em></td>
<td><em>::&gt;</em></td>
<td>Nom de la classe de l'ENTITÉ.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>ObjectIdType</em></td>
<td>1:1</td>
<td><p>Identifiant unique (et pérenne autant que possible) de
l'objet.</p>
<p><mark>Tous les objets métiers "racine" (c’est-à-dire les objets
situés au niveau <em><strong>members</strong></em> des FRAME: voir
<strong>Erreur ! Source du renvoi introuvable.</strong>) doivent
impérativement être identifiés. Par contre les objets inclus (au sens
XML) dans un un autre objet ne seront généralement pas identifiés
(l'identification n'est toutefois pas interdite).</mark></p>
<p><strong><mark>Cette remarque est valable pour la totalité des
attributs du DataManagedObject (version, validité, etc. ne sont
nécessaires que pour les objets racines).</mark></strong></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>EntityInVersion – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>Entity</em></td>
<td><em>::&gt;</em></td>
<td>ENTITY ON VERSION hérite de ENTITY.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>dataSourceRef</strong></em></td>
<td><em>DataSourceIdType</em></td>
<td>0:1</td>
<td>Identifiant de la source des données (voir INSTITUTION pour la
description détaillée d'une source).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>created</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de création de l'ENTITÉ</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>changed</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de la dernière modification de l'ENTITÉ</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>modification</strong></em></td>
<td><em>ModificationEnum</em></td>
<td>0:1</td>
<td><p>Nature de la dernière modification:</p>
<ul>
<li><strong>new</strong> (création)</li>
<li><strong>revise</strong> (mise à jour)</li>
<li><strong>delete</strong> (suppression)</li>
</ul></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>version</strong></em></td>
<td><em>VersionIdType</em></td>
<td>0:1</td>
<td>Identifiant de version (généralement un numéro)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>status</strong></em></td>
<td><em>VersionStatusEnum</em></td>
<td>0:1</td>
<td><p>Statut de la version:</p>
<ul>
<li><strong>active</strong> (objet actif)</li>
<li><strong>inactive</strong> (objet non actif, de façon à pouvoir
"désactiver" un objet pendant un certain temps sans pour autant le
supprimer, par exemple pour un arrêt qui ne sera plus utilisé pendant
quelques mois).</li>
</ul></td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>derivedFromObjectRef</strong></em></td>
<td><em>ObjectIdType</em></td>
<td>0:1</td>
<td><p>Identifiant d'une ENTITÉ dont celle-ci est dérivée.</p>
<p><mark>Dans le contexte du profil, ce champ est utilisé
<strong>uniquement</strong> pour lier des objets pour lesquels on a
réalisé une variante fonctionnelle. Typiquement, dans le cas d'une ligne
de substitution (voir Profil Réseau) on pourra utiliser le
<em><strong>derivedFromObjectRef</strong></em> pour la relier à la ligne
qu'elle remplace temporairement.</mark></p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>compatibleWithVersionRef</strong></em></td>
<td><em>VersionIdType</em></td>
<td>0:1</td>
<td><p><mark>Cet attribut est utilisé uniquement pour les CADREs DE
VERSION (VERSION FRAME).</mark></p>
<p>Indique alors la version de l'instance de CADRE DE VERSION avec
laquelle cette version d'objet est compatible. Ce CADRE DE VERSION porte
le même identifiant que celui du cadre impliqué dans l'échange courant,
mais avec un numero de version différent.</p></td>
</tr>
<tr class="even">
<td rowspan="2">(choice)</td>
<td><em><strong>validityConditions</strong></em></td>
<td><em>ValidityCondition</em></td>
<td>0:*</td>
<td>CONDITIONs DE VALIDITÉ de l’ENTITÉ.</td>
</tr>
<tr class="odd">
<td><em><strong>ValidBetween</strong></em></td>
<td><em>ValidBetweenStructure</em></td>
<td>0:*</td>
<td><em>Optimisation :</em> version simplifiée de CONDITIONs DE VALIDITÉ
(simple période entre deux dates)</td>
</tr>
</tbody>
</table>

<div class='table-title'>KeyList – Element (Abstrait)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>typeOfKey</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td><p>Type de clé.</p>
<p><mark>Seule la valeur "ALTERNATE_IDENTIFIER" est reconnue dans le
cadre du profil. Tout autre type de type de clé devra être ignoré (sans
toutefois générer d'erreur).</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Key</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>1:1</td>
<td>Nom de la clé.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Value</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>1:1</td>
<td>Valeur associée à la clé</td>
</tr>
</tbody>
</table>

### ValidityCondition

<div class='table-title'>ValidityCondition – Element (objet inclus)</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td><em>::&gt;</em></td>
<td><p>Inherits from DATA MANAGED OBJECT.</p>
<p><mark>L’héritage reste naturellement valable, mais aucun des
attributs qu’il apporte ne sera utilisé.</mark></p></td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>ConditionedObjectRef</strong></em></td>
<td><em>ObjectRef</em></td>
<td>0:1</td>
<td><p>Référence de l’objet sur lequel porte la <mark>CONDITION DE
VALIDITÉ.</mark></p>
<p><mark>Cet attribut n’est utilisé que si la condition de validité est
fournie comme un objet indépendant au sein d’une FRAME (voir
<strong>Erreur ! Source du renvoi introuvable.</strong>). Dans tous les
autre cas (la CONDITION DE VALIDITÉ est dans l’arborescence XML d’un
objet) c’est le contexte qui fournit cette information, et ce champ sera
ignoré. On n’utilisera les conditions de validité comme un objet
indépendant que pour pouvoir les référencer avec un
<em><strong>WithConditionRef</strong></em> (champ
suivant)</mark></p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>WithConditionRef</strong></em></td>
<td>ValidityConditionRef</td>
<td>0:1</td>
<td><p>Cet attribut permet de chaîner plusieurs CONDITIONs DE VALIDITÉ
qui seront alors logiquement combinées par l’opérateur logique ET.</p>
<p><mark>On pourra ainsi gérer une période combinée à des exclusions,
combiner des périodes et des évènements déclencheurs, etc.</mark></p>
<p><mark>Pour la gestion des exceptions, on exprimera toujours une
CONDITION DE VALIDITÉ « principale » et on y associera des exceptions
par <em><strong>WithConditionRef</strong></em> et non l’inverse. Pour
toutes les combinaisons on procédera de même si une CONDITION DE
VALIDITÉ « principale » peut être identifiée.</mark></p></td>
</tr>
</tbody>
</table>

Deux spécialisations des conditions de validité sont utilisées dans le
cadre des profils NeTEx : les conditions de disponibilité qui sont les
conditions temporelles, et les déclencheurs de validité qui sont des
événements rendant l’ENTITÉ disponibles (pour, par exemple, les
itinéraires en cas de crue, la modification de service ou d’ouverture en
cas de match ou d’évènement sportif autour d’un lieu comme un stade,
etc.)

<div class='table-title'>AvailabilityCondition – Element (objet inclus)</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>ValidityCondition</em></td>
<td>::&gt;</td>
<td>AVAILABILITY CONDITION hérite de VALIDITY CONDITION.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>FromDate</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de début de validité (inclusif)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ToDate</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de fin de validité (inclusif)</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>IsAvailable</strong></em></td>
<td><em>xsd:boolean</em></td>
<td>1:1</td>
<td><p>Indique si la CONDITION DE VALIDITÉ correspond à une
disponibilité (VRAI) ou une indisponibilité (FAUX).</p>
<p>Ce champ sert principalement à exprimer les exceptions (par exemple :
sauf le 1<sup>er</sup> avril) par combinaison de CONDITIONs DE VALIDITÉ
avec <em><strong>WithConditionRef</strong></em> (voir plus
haut).</p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>dayTypes</strong></em></td>
<td><em>DayTypeRef</em></td>
<td>0:*</td>
<td><p>TYPE DE JOUR pendant lesquels la CONDITIONs DE VALIDITÉ
s’applique.</p>
<p><mark>On n’utilisera pas simultanément
<em><strong>dayTypes</strong></em> et
<em><strong>operatingDays</strong></em> dans une même CONDITION DE
VALIDITÉ.</mark></p></td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>timeBands</strong></em></td>
<td><em>TimeBand</em></td>
<td>0:*</td>
<td><p>TRANCHEs HORAIREs pendant lesquelles la CONDITIONs DE VALIDITÉ
s’applique.</p>
<p><mark>Permet essentiellement d’exprimer les heures
d’ouverture.</mark></p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>operatingDays</strong></em></td>
<td><em>OperatingDay</em></td>
<td>0:*</td>
<td><p>Jours d’exploitation pendant lesquels la CONDITIONs DE VALIDITÉ
s’applique.</p>
<p><mark>On n’utilisera pas simultanément
<em><strong>dayTypes</strong></em> et
<em><strong>operatingDays</strong></em> dans une même CONDITION DE
VALIDITÉ.</mark></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>ValidityTrigger – Element (objet inclus)</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>ValidityCondition</em></td>
<td>::&gt;</td>
<td>VALIDITY TRIGGER hérite de VALIDITY CONDITION.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>TriggerObjectRef</strong></em></td>
<td><em>ObjectRef</em></td>
<td>0:1</td>
<td><p>Référence (identifiant) de l’objet déclencheur de la
validité.</p>
<p><mark>De façon pratique, plutôt que de réel identifiant d’objet, on
utilisera ici des valeurs codifiées dont les valeurs possibles seront
précisées dans les spécifications d’interface du système producteur. Par
convention on utilisera autant que possible les codes
<em><strong>reason</strong></em>, <em><strong>subreason</strong></em> et
<em><strong>PublicEvent</strong></em> proposés par le service SIRI
Situation Exchange.</mark></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>ValidBetween – Element (objet inclus)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>FromDate</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de début de validité (inclusif)<br />
<mark>Le <em><strong>FromDate</strong></em> est obligatoire dans le
cadre du profil (le <em><strong>ToDate</strong></em> ne l’est pas, et
s’il n’est pas rempli, la validété débute au
<em><strong>FromDate</strong></em> sans limite de fin.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ToDate</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>0:1</td>
<td>Date et heure de fin de validité (inclusif)</td>
</tr>
</tbody>
</table>

### ResponsibilitySet

<div class='table-title'>ResponsibilitySet – Element</div>

<div class='attributes'>

| **Class.** | **Name**    | **Type**                       | **Card.** | **Description**                                                |
|------------|-------------|--------------------------------|-----------|----------------------------------------------------------------|
| ::\>       | ::\>        | *DataManagedObject*            | ::\>      | RESPONSIBILITY SET hérite de DATA MANAGED OBJECT.              |
| « cntd »   | ***roles*** | *ResponsibilityRoleAssignment* | 1:\*      | AFFECTATIONs de ROLE constituant l'ENSEMBLE DE RESPONSABILITÉ. |

</div>

<div class='table-title'>ResponsibilityRoleAssignment – Element (objet inclus)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>VersionedChild</em></td>
<td></td>
<td><p>RESPONSIBILITY ROLE hérite de VERSIONED CHILD.</p>
<p><mark>Non utilisé quand inclus comme roles de
<em><strong>ResponsabilitySet</strong> (l’inclusion est la solution
retenue par le profil)</em></mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Description textuelle du rôle</td>
</tr>
<tr class="odd">
<td>« PK »</td>
<td><em><strong>DataRoleType</strong></em></td>
<td><em>DataRoleTypeEnum</em></td>
<td>0:1</td>
<td><p>Rôle(s) attribué(s) dans la gestion des données. Les valeurs
possibles sont :</p>
<ul>
<li><em><strong>collects</strong></em></li>
<li><em><strong>validates</strong></em></li>
<li><em><strong>aggregates</strong></em></li>
<li><em><strong>distributes</strong></em></li>
<li><em><strong>redistributes</strong></em></li>
<li><em><strong>creates</strong></em></li>
</ul></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>StakeholderRoleType</strong></em></td>
<td><em>StakeholderRoleTypeEnum</em></td>
<td>0:1</td>
<td><p>Rôle(s) opérationel(s) attribué(s). Les valeurs possibles sont
:</p>
<ul>
<li><em><strong>planning</strong></em></li>
<li><em><strong>operation</strong></em></li>
<li><em><strong>control</strong></em></li>
<li><em><strong>reservation</strong></em></li>
<li><em><strong>entityLegalOwnership</strong></em></li>
<li><em><strong>fareManagement</strong></em></li>
<li><em><strong>securityManagement</strong></em></li>
<li><em><strong>dataRegistrar</strong></em></li>
<li><em><strong>other</strong></em></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>TypeOfResponsibilityRoleRef</strong></em></td>
<td><em>TypeOfResponsibility RoleRef</em></td>
<td></td>
<td><p>Référence à un type de responsabilité.</p>
<p><mark>On utilisera notamment ce champ pour référencer un type de
contrat quand cela est nécessaire.</mark></p></td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>ResponsibleOrganisationRef</strong></em></td>
<td><em>OrganisationRef</em></td>
<td>0:1</td>
<td>Référence l'institution concernée</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>ResponsibleAreaRef</strong></em></td>
<td><em>AdministrativeZoneRef</em></td>
<td>0:1</td>
<td>Référence la zone administrative concernée</td>
</tr>
</tbody>
</table>

### Notes

<div class='table-title'>Notice – Element</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>NOTICE hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom de la NOTE.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Text</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Texte de la NOTE</td>
</tr>
<tr class="even">
<td>« AK »</td>
<td><em><strong>PublicCode</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>1:1</td>
<td>Code publique de la NOTE <mark>(numéro de renvoi sur la fiche
horaire par exemple)</mark></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>TypeOfNoticeRef</strong></em></td>
<td><em>TypeOfNoticeRef</em></td>
<td>1:1</td>
<td><p>Type de NOTE.</p>
<p><mark>On pourra ainsi catégoriser les NOTEs, par exemple:</mark></p>
<ul>
<li><mark>Exception de circulation (<em>sauf</em>…)</mark></li>
<li><mark>Restriction de circulation (<em>ne circule que</em>
…..)</mark></li>
<li><mark>Etc.</mark></li>
</ul>
<p><mark>Ces codes sont ouverts et sont définis par le producteur des
données qui en précisera les valeurs possibles dans sa spécification
d'interface.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><del>CanBeAdvertised</del></strong></em></td>
<td></td>
<td></td>
<td><mark>Dans le cadre des profils NeTEx, toutes les notes sont à
vocation d'information voyageur et donc publiques.</mark></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>variants</strong></em></td>
<td><em>DeliveryVariant</em></td>
<td>0:*</td>
<td>VARIANTEs DE DIFFUSION pour la note (rédaction adaptée à différents
type de médias).</td>
</tr>
</tbody>
</table>

Le tableau ci-dessous présente l'affectation de NOTE: seul les deux
attributs retenus y sont présentés (l'affectation est très paramétrable,
mais la grande majorité des attributs ne sont pas retenus dans le
profil).

<span class="mark">Les NoticeAssignments doivent être intégré en ligne à
l'élément annoté et non placé séparément. Ils peuvent faire référence à
une NOTICE déjà défini dans un NOTICE ASSIGNMENT antérieur.</span>

<div class='table-title'>Notice Assignment – Element</div>

<table>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th colspan="2"><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td colspan="2">::&gt;</td>
<td><em><u>DataManagedObject</u></em></td>
<td>::&gt;</td>
<td>NOTICE ASSIGNMENT inherits from DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td colspan="2"><em><strong>id</strong></em></td>
<td><em>TypeOfNoticeAssignmentIdType</em></td>
<td>1:1</td>
<td>Identifiant du NOTICE ASSIGNMENT.</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>a</strong></em></td>
<td><em><strong>NoticeRef</strong></em></td>
<td><em>NoticeRef</em></td>
<td>0:1</td>
<td>Reference à une NOTE</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>c</strong></em></td>
<td><em><strong>Notice</strong></em></td>
<td><em><u>Notice</u></em></td>
<td>0:1</td>
<td><p>Description de la NOTE elle même.</p>
<p><mark>On préférera toujours <em><strong>Notice</strong></em> à
<em><strong>NoticeRef</strong></em> (utilisez uniquement
<em><strong>NoticeRef</strong></em> pour les NOTEs
partagés).</mark></p></td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td colspan="2"><em><strong>NoticedObjectRef</strong></em></td>
<td><em>VersionOfObjectRef</em></td>
<td>0:1</td>
<td>Objet auquel la NOTE est associée. Si donné par le contexte peut
être omis.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td colspan="2"><em><strong>StartPointInPatternRef</strong></em></td>
<td><em>PointInSequenceRef</em></td>
<td>0:1</td>
<td>POINT à partir duquel la NOTE devient applicatble (dans un
PARCOURS).</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td colspan="2"><em><strong>EndPointInPatternRef</strong></em></td>
<td><em>PointInSequenceRef</em></td>
<td>0:1</td>
<td>POINT à partir duquel la NOTE n’est plus applicatble (dans un
PARCOURS).</td>
</tr>
</tbody>
</table>

### Accessibilité

Les informations concernant l'ACCESSIBILITÉ sont utilisées de la même
façon pour les PARKINGs, les LIEUx D'ARRÊT, les LIGNEs et les COURSEs.
L’information d’accessibilité présentée ici correspond à une information
minimale (le profil NeTEx pour l’accessibilité propose une version
beaucoup plus détaillée de cette information, incluant les cheminements,
les équipements, etc.). Il s'agit d'une information générique permettant
d'indiquer si un SITE permet une accessibilité de type:

- *WheelchairAccess*: accessible en fauteuil roulant
- *StepFreeAccess*: l'accès est possible sans franchissement de marche
  ou d'escalier<img src="media/image5.png" class="icon"
  alt="Icône libellé StepFreeAccess" />
- *EscalatorFreeAccess*: l'accès est possible sans utiliser
  d'escalator<img src="media/image6.png" class="icon"
  alt="Icône libellé EscalatorFreeAccess" />
- *LiftFreeAccess*: l'accès est possible sans utiliser
  d'ascenseur<img src="media/image7.png" class="icon"
  alt="Icône libellé LiftFreeAccess" />
- *AudibleSignalsAvailable*: une signalétique auditive est
  disponible<img src="media/image8.jpeg" class="icon"
  alt="Icône libellé AudibleSignalsAvailable" />
- *VisualSignsAvailable*: une signalétique visuelle est
  disponible<img src="media/image9.jpeg" class="icon"
  alt="Icône libellé VisualSignsAvailable" />

Cela correspond, dans les grandes lignes aux principaux pictogrammes
d'accessibilité classiquement rencontrés.

<div class='table-title'>AccessibilityAssessment – Element (objet inclus)</div>

<table class="attributes">
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>ACCESSIBILITY ASSESSMENT hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MobilityImpairedAccess</strong></em></td>
<td><em>AccessibilityEnumeration</em></td>
<td>1:1</td>
<td><p>Indication globale d'accessibilité (de la LIGNE ou du LIEU).</p>
<p>Il peut valoir <em>true</em> (accessible), <em>false</em> (non
accessible), <em>partial</em> ou <em>unknown</em></p></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>limitations</strong></em></td>
<td><em>AccessibilityLimitation</em></td>
<td>0:1</td>
<td>Limitations d'accessibilité</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Comment</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td><p>Commentaire complémentaire sur l'accessibilité.</p>
<p><mark>Ce champ a pour vocation à compléter, en termes d'information
voyageur, l'information générale de la structure
<em>AccessibilityLimitation</em>. Il a donc pour vocation à être affiché
avec les informations d'accessibilité.</mark></p></td>
</tr>
</tbody>
</table>

NOTE L'attribut ***MobilityImpairedAccess*** n'a pas été retenu dans le
cadre des travaux sur le modèle d'arrêt partagé (car considéré comme
trop générique). Toutefois, ce champ étant obligatoire dans NeTEx, il
devra être présent dans les échanges. Les valeurs qu'il peut prendre
étant ***true***/***false***/***unknow***/***partial***, il est
recommandé (pour des raisons de cohérence) que sa valeur soit:

- ***true*** si tous les champs de ***AccessibilityLimitation*** sont à
  ***true***
- ***false*** si tous les champs de ***AccessibilityLimitation*** sont à
  ***false***
- ***partial*** si seulement certains champs de
  ***AccessibilityLimitation*** sont à ***true***
- ***unknow*** dans tous les autres cas

<div class='table-title'>AccessibilityLimitation – Element (objet inclus)</div>

<div class='attributes'>

| **Class.** | **Nom**                     | **Type**               | **Card.** | **Description**                                                                                                                                 |
|------------|-----------------------------|------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
|            | ***WheelchairAccess***      | *LimitationStatusEnum* | 1:1       | Indique si l'accès est possible sans fauteuil roulant (codification: ***true***/***false***/***unknow***/***partial***).                        |
|            | ***StepFreeAccess***        | *LimitationStatusEnum* | 0:1       | Indique si l'accès est possible sans franchissement de marche ou d'escalier (codification: ***true***/***false***/ ***unknow***/***partial***). |
|            | ***EscalatorFreeAccess***   | *LimitationStatusEnum* | 0:1       | Indique si l'accès est possible sans utiliser d'escalator (codification: ***true***/***false***/***unknow***/ ***partial***).                   |
|            | ***LiftFreeAccess***        | *LimitationStatusEnum* | 0:1       | Indique si l'accès est possible sans utiliser d'ascenseur (codification: ***true***/***false***/***unknow***/ ***partial***).                   |
|            | ***AudibleSignsAvailable*** | *LimitationStatusEnum* | 0:1       | Indique si une signalétique auditive est disponible (codification: ***true***/***false***/***unknow***/***partial***).                          |
|            | ***VisualSignsAvailable***  | *LimitationStatusEnum* | 0:1       | Indique si une signalétique visuelle est disponible (codification: ***true***/***false***/***unknow***/***partial***).                          |

</div>

<span class="mark">Chaque fois que pour ***LimitationStatus*** la valeur
"partial" est utilisée, une "***ValidityCondition-\> Description***"
(dans l’objet ***AccessibilityAssessment***) doit être fournie en
conséquence pour expliquer pourquoi l'accessibilité n'est que partielle
(notez que seule la ***Description*** de la ***ValidityCondition*** peut
être remplie). Les informations textuelles contenues doivent pouvoir
être présentées au public sans autre modification.</span>

### Nom alternatif

<div class='table-title'>AlternativeName – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>NamedObjectRef</strong></em></td>
<td><em>VersionOfObjectRef</em></td>
<td>0:1</td>
<td><p>Référence de l’objet pour lequel on fourni un nom alternatif.</p>
<p><mark>Cet attribut n’est utilisé que si le nom alternatif est fourni
comme un objet indépendant au sein d’une FRAME (voir <strong>Erreur !
Source du renvoi introuvable.</strong>). Dans tous les autre cas (le NOM
ALTERNATIF est dans l’arborescence XML d’un objet) c’est le contexte qui
fournit cette information, et ce champ sera ignoré.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Lang</strong></em></td>
<td><em>Language</em></td>
<td>0:1</td>
<td>Langue utilisée pour ces alias (codification RFC 1766)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>NameType</strong></em></td>
<td><em>NameTypeEnum</em></td>
<td>0:1</td>
<td><p>Type de nom alternatif:</p>
<ul>
<li><em><strong>alias</strong></em>: Alias</li>
<li><em><strong>translation</strong></em>: Traduction</li>
<li><em><strong>other</strong></em>: Autre</li>
</ul>
<p>Il existe deux autres possibilités qui ne sont pas utilisées dans le
cadre du profil: <em><strong>copy</strong></em> et
<em><strong>label</strong></em></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>TypeOfName</strong></em></td>
<td><em>NormalizedString</em></td>
<td>0:1</td>
<td>Description de type de nom (ex: " <em>Libellé de la synthèse
vocale</em> ")</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>1:1</td>
<td>Texte du nom alternatif</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ShortName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Version courte du nom alternatif</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Abbreviation</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Abréviation du nom alternatif</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>QualifierName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Texte utilisé pour qualifier le nom ("gare de", "mairie de",
etc.)</td>
</tr>
</tbody>
</table>

### Texte Alternatif (AlternativeText)

Il est parfois nécessaire de fournir plusieurs variantes d’un nom ou un
autre texte descriptif, en particulier si les informations sont requises
dans plusieurs langues. **AlternativeText** est un moyen générique de
fournir de telles variantes pour tout attribut textuel d'un
**DataManagedObject**. Il peut être considéré comme un complément au
mécanisme **AlternativeName** (décrit plus ci-dessus) et peut être
utilisé pour n’importe quel nom, description ou autre texte.

Note: l’élément ***AlternativeName*** (en comparaison à
***AlternativeText***) sera préféré pour les alias de nom propre (par
exemple *“Bercy”; POPB*”, ”AccorHotels Arena”, ”Palais omnisports de
Paris-Bercy”), alors qu’***AlternativeText*** servira essentiellement
pour les traductions (par exemple. “en.London”, “fr.Londres”,
“it.Londra”, “cn.倫敦”, “ge.ლონდონი”, etc).

<span class="mark">Dans le profil, **AlternativeText** sera toujours
utilisé comme balise incluse (et non comme élément racine).</span>

<div class='table-title'>AlternativeText – XML Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em><u>VersionedChild</u></em></td>
<td>::&gt;</td>
<td><strong>AlternativeText</strong> hérite de VERSIONED CHILD.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>attributeName</strong></em></td>
<td><em>xsd:NCName</em></td>
<td><u>0:1</u></td>
<td>Nom de l'attribut de texte pour lequel il s'agit du texte de
remplacement. Doit être un nom d'attribut existant.</td>
</tr>
<tr class="odd">
<td>« PK »</td>
<td><em><strong>useForLanguage</strong></em></td>
<td><em>xsd:language</em></td>
<td><u>0:1</u></td>
<td><p>Langage utilisé pour cette variante</p>
<p><mark>« fr » n’est pas accepté dans le profil,
<strong>AlternativeText</strong> étant réservé aux
traductions.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td>Text</td>
<td>MultilingualString (Language + Text)</td>
<td>1:1</td>
<td>Variante du texte original, dans le langage spécifié</td>
</tr>
</tbody>
</table>

### Type de Valeur

Les types de valeur sont utiles pour préciser et personnaliser toutes
les codifications ouvertes (TypeOfXxxxx, comme les ***TypeOfNoticeRef***
par exemple).

<div class='table-title'>TypeOfValue – Element (abstrait)</div>

<div class='attributes'>

| **Class.** | **Nom**           | **Type**             | **Card.** | **Description**                              |
|------------|-------------------|----------------------|-----------|----------------------------------------------|
| ::\>       | ::\>              | *DataManagedObject*  | ::\>      | TYPE OF VALUE hérite de DATA MANAGED OBJECT. |
|            | ***Name***        | *MultilingualString* | 0:1       | Nom du TYPE DE VALEUR.                       |
|            | ***Description*** | *MultilingualString* | 0:1       | Description du TYPE OF VALUE.                |
|            | ***Image***       | *anyURI*             | 0:1       | Image associée au TYPE OF VALUE.             |
|            | ***Url***         | *anyURI*             | 0:1       | URL associée au TYPE OF VALUE.               |

</div>

### Presentation

La Présentation fournit des informations de graphisme et de style de
représentation associés à un objet (couleurs, police de caractère,
etc.).

<div class='table-title'>Presentation – Type (objet inclus)</div>

<div class='attributes'>

| **Class.** | **Name**                   | **Type**               | **Card.** | **Description**                                                                                                                                                                                                                                                       |
|------------|----------------------------|------------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|            | ***Colour***               | *ColourValue*          | 0:1       | Couleur <span class="mark">(format RVB)</span>                                                                                                                                                                                                                        |
|            | ***ColourName***           | *xsd:normalizedString* | 0:1       | Nom de la couleur                                                                                                                                                                                                                                                     |
|            | ***BackGroundColour***     | *ColourValueType*      | 0:1       | Valeur RVB de la couleur de fond (par exemple la couleur de la ligne de transport)                                                                                                                                                                                    |
|            | ***BackgroundColourName*** | *xsd:String*           | 0:1       | Nom de la couleur de fond dans le *ColourSystem*.                                                                                                                                                                                                                     |
|            | ***TextColour***           | *ColourValue*          | 0:1       | Couleur du texte <span class="mark">(format RVB)</span>                                                                                                                                                                                                               |
|            | ***TextColourName***       | *xsd:normalizedString* | 0:1       | Nom de la couleur du texte                                                                                                                                                                                                                                            |
|            | ***TextFont***             | *xsd:normalizedString* | 0:1       | Identifiant de la police de caractère                                                                                                                                                                                                                                 |
|            | ***TextFontName***         | *xsd:normalizedString* | 0:1       | Nom de la police de caractère                                                                                                                                                                                                                                         |
|            | ***InfoLink***             | *InfoLink*             | 0:1       | URL d'un élément graphique de représentation (généralement une icône).                                                                                                                                                                                                |
|            | ***ColourSystem***         | *xsd:String*           | 0:1       | Nom du système de couleur utilisé pour le nommage: par exemple RAL, https://en.wikipedia.org/wiki/RAL_colour_standard, DIN 6164 http://www.dtpstudio.de/atlas/farbsysteme/DIN%206164_bs00_3.htm, Pantone (attention Pantone est une classification commerciale), etc. |

</div>

### Branding

Le Branding corresponf aux informations permettant la descriptrion des
marques.

<div class='table-title'>Branding – Element (objet inclus)</div>

<div class='attributes'>

| **Class.** | **Nom**            | **Type**                | **Card.** | **Description**                                                                |
|------------|--------------------|-------------------------|-----------|--------------------------------------------------------------------------------|
| ::\>       | ::\>               | *DataManagedObject*     | ::\>      | BRANDING hérite de TYPE OF VALUE.                                              |
|            | ***Presentation*** | *PresentationStructure* | 0:1       | Iinformations de graphisme et de style de représentation associés à la marque. |

</div>

### Institutions (exploitants)

<div class='table-title'>Organisation et GeneralOrganisation – Element</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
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
<td>ORGANISATION hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td>« AK »</td>
<td><em><strong>PublicCode</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Identifiant (code) public de l'INSTITUTION (exemples: STIF, SNCF,
etc.)</td>
</tr>
<tr class="odd">
<td>« AK »</td>
<td><em><strong>CompanyNumber</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td><p>Numéro d'enregistrement de l'institution<span
class="mark-gray">(type code transporteur affecté par l'AO, NAO de la
norme 99-502 pour les AOT, etc.)</span></p>
<p><strong><mark>Numéro SIRET (champ obligatoire) pour les exploitants
et propriétaire de parkings.</mark></strong></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Nom de l'organisation</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ShortName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom court de l'ORGANISATION</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>LegalName</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom légal de l'ORGANISATION</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>alternativeNames</strong></em></td>
<td><em><u>AlternativeName</u></em></td>
<td>0:*</td>
<td><p>Nom alternative pour l’ORGANISATION.</p>
<p>Note: les éventuelles traductions utiliseront
<strong>AlternativeText</strong> et non
<strong>alternativeNames</strong>.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Texte descriptif associé à l'INSTITUTION.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ContactDetails</strong></em></td>
<td><em>ContactDetails</em></td>
<td>0:1</td>
<td>Contact details for ORGANISATION for public use.</td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>OrganisationType</strong></em></td>
<td><em>TypeOfOrganisationEnum</em></td>
<td><p>0:1</p>
<p><span class="mark-gray">1:1</span></p></td>
<td><p>Type d'organisation codifié:</p>
<ul>
<li><strong>authority</strong> : Autorité organisatrice</li>
<li><strong>operator</strong> : Exploitant</li>
<li><strong>railOperator</strong> : Exploitant Ferré</li>
<li><strong>railFreightOperator</strong> : Exploitant fret</li>
<li><strong>statutoryBody</strong> : Collectivité</li>
<li><strong>facilityOperator</strong> : Société de service</li>
<li><strong>travelAgent</strong> : Agence de voyage</li>
<li><strong>servicedOrganisation</strong> : Etablissement de service
public</li>
<li><em><strong>other</strong></em> : Autre</li>
</ul></td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>parts</strong></em></td>
<td><em>OrganisationPart</em></td>
<td>0:*</td>
<td><p>Ensemble des entités constituant ou faisant partie de
l'INSTITUTION (UNITÉ ORGANISATIONELLE ou DÉPARTEMENT).</p>
<p><span class="mark-gray">Seules les UNITÉs ORGANISATIONELLEs seront
utilisées dans le cadre des profils NeTEx.</span></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>ContactDetails – Element (objet inclus)</div>

<div class='attributes'>

| **Class.** | **Nom**              | **Type**               | **Card.** | **Description**                      |
|------------|----------------------|------------------------|-----------|--------------------------------------|
|            | ***ContactPerson***  | *xsd:normalizedString* | 0:1       | Nom de la personne de contact.       |
|            | ***Email***          | *EmailAddressType*     | 0:1       | Email de contact au format ISO.      |
|            | ***Phone***          | *PhoneNumberType*      | 0:1       | Numéro de téléphone de contact       |
|            | ***Fax***            | *PhoneNumberType*      | 0:1       | Numéro de fax                        |
|            | ***Url***            | *xsd:anyURI*           | 0:1       | Site web de contact et d'information |
|            | ***FurtherDetails*** | *xsd:string*           | 0:1       | Information en texte libre           |

</div>

### Responsabilités

<div class='table-title'>ResponsibilitySet – Element</div>

<div class='attributes'>

| **Class.** | **Name**    | **Type**                       | **Card.** | **Description**                                                |
|------------|-------------|--------------------------------|-----------|----------------------------------------------------------------|
| ::\>       | ::\>        | *DataManagedObject*            | ::\>      | RESPONSIBILITY SET hérite de DATA MANAGED OBJECT.              |
| « cntd »   | ***roles*** | *ResponsibilityRoleAssignment* | 1:\*      | AFFECTATIONs de ROLE constituant l'ENSEMBLE DE RESPONSABILITÉ. |

</div>

<div class='table-title'>ResponsibilityRoleAssignment – Element (objet inclus)</div>

<table class='attributes'>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::&gt;</td>
<td>::&gt;</td>
<td><em>VersionedChild</em></td>
<td></td>
<td><p>RESPONSIBILITY ROLE hérite de VERSIONED CHILD.</p>
<p><span class="mark-gray">Non utilisé quand inclus comme roles de
<em><strong>ResponsabilitySet</strong> (l’inclusion est la solution
retenue par le profil)</em></span></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Description textuelle du rôle</td>
</tr>
<tr class="odd">
<td>« PK »</td>
<td><em><strong>DataRoleType</strong></em></td>
<td><em>DataRoleTypeEnum</em></td>
<td>0:1</td>
<td><p>Rôle(s) attribué(s) dans la gestion des données. Les valeurs
possibles sont :</p>
<ul>
<li><em><strong>collects</strong></em></li>
<li><em><strong>validates</strong></em></li>
<li><em><strong>aggregates</strong></em></li>
<li><em><strong>distributes</strong></em></li>
<li><em><strong>redistributes</strong></em></li>
<li><em><strong>creates</strong></em></li>
</ul></td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>StakeholderRoleType</strong></em></td>
<td><em>StakeholderRoleTypeEnum</em></td>
<td>0:1</td>
<td><p>Rôle(s) opérationel(s) attribué(s). Les valeurs possibles sont
:</p>
<ul>
<li><em><strong>planning</strong></em></li>
<li><em><strong>operation</strong></em></li>
<li><em><strong>control</strong></em></li>
<li><em><strong>reservation</strong></em></li>
<li><em><strong>entityLegalOwnership</strong></em></li>
<li><em><strong>fareManagement</strong></em></li>
<li><em><strong>securityManagement</strong></em></li>
<li><em><strong>dataRegistrar</strong></em></li>
<li><em><strong>other</strong></em></li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>TypeOfResponsibilityRoleRef</strong></em></td>
<td><em>TypeOfResponsibility RoleRef</em></td>
<td></td>
<td><p>Référence à un type de responsabilité.</p>
<p><span class="mark-gray">On utilisera notamment ce champ pour
référencer un type de contrat quand cela est nécessaire.</span></p></td>
</tr>
<tr class="even">
<td>« FK »</td>
<td><em><strong>ResponsibleOrganisationRef</strong></em></td>
<td><em>OrganisationRef</em></td>
<td>0:1</td>
<td>Référence l'institution concernée</td>
</tr>
<tr class="odd">
<td>« FK »</td>
<td><em><strong>ResponsibleAreaRef</strong></em></td>
<td><em>AdministrativeZoneRef</em></td>
<td>0:1</td>
<td>Référence la zone administrative concernée</td>
</tr>
</tbody>
</table>

## Partie Offre

![](media/image10.png)

### Site Connection

Les correspondances entre sites permettent de créer simplement des
relations entre LIEUX D'ARRÊT et les Points Of Interest (POI) sans avoir
à descendre au niveau du NAVIGATION PATH (détail du cheminement piéton,
dont on ne fera ici qu'une description minimale permettant d'indiquer la
présence des principaux équipements, comme les ascenseurs, etc.). La
structure est la même que pour les CORRESPONDANCEs, avec une
spécialisation des extrémités et la possibilité de faire référence à un
NAVIGATION PATH.

Cette structure permet aussi de caractériser de façon un peu plus
détaillée les cheminements accès (STOP PLACE ENTRANCE) vers ZONE
D'EMBARQUEMENT (QUAY).

<div class='table-title'>SiteConnection – Element</div>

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
<td><em>::&gt;</em></td>
<td><em>::&gt;</em></td>
<td><em>Transfer</em></td>
<td><em>::&gt;</em></td>
<td>SITE CONNECTION hérite de TRANSFER.</td>
</tr>
<tr class="even">
<td>« cntd »</td>
<td><em><strong>From</strong></em></td>
<td><em>SiteConnectionEnd</em></td>
<td>0:1</td>
<td>Origine du lien entre sites</td>
</tr>
<tr class="odd">
<td>« cntd »</td>
<td><em><strong>To</strong></em></td>
<td><em>SiteConnectionEnd</em></td>
<td>0:1</td>
<td>Fin du lien entre sites</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>navigationPaths</strong></em></td>
<td><em>navigationPaths</em></td>
<td>0:1</td>
<td><p>Description du cheminement utilisé pour cette correspondance.</p>
<p><mark>Dans le cadre du Profil Réseau, le NAVIGATION PATH n'est
utilisé que pour indiquer de façon générale les contraintes
d'accessibilité du cheminement (champs
<em><strong>AccessFeatureList</strong></em> et NavigationType). La
description complète et détaillée du NAVIGATION PATH n'interviendra que
dans un profil dédié.</mark></p></td>
</tr>
</tbody>
</table>

<div class='table-title'>SiteConnectionEnd – Element (objet inclus)</div>

<table>
<thead>
<tr class="header">
<th><strong>Class.</strong></th>
<th colspan="2"><strong>Name</strong></th>
<th><strong>Type</strong></th>
<th><strong>Card.</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td
colspan="2"><em><strong><del>ScheduledStopPointRef</del></strong></em></td>
<td></td>
<td></td>
<td><mark>On limite dans le profil le SITE CONNECTION aux
correspondances entre sites (LIEU D'ARRÊT, PARKING, POI) de façon à
simplifier l'analyse des données et éviter toute possible confusion
sémantique.</mark></td>
</tr>
<tr class="even">
<td>Choice</td>
<td colspan="2"><em><strong>StopPlaceRef</strong></em></td>
<td><em>StopPlaceRef</em></td>
<td>0:1</td>
<td>Reference to destination STOP PLACE of SITE CONNECTION.</td>
</tr>
<tr class="odd">
<td></td>
<td><em>Choice</em></td>
<td><em><strong>QuayRef</strong></em></td>
<td><em>QuayRef</em></td>
<td>0:1</td>
<td>Référence à une ZONE D'EMBARGEMENT <mark>(voir profil NeTEx
Arrêt)</mark></td>
</tr>
<tr class="even">
<td></td>
<td colspan="2"><em><strong>StopPlaceEntranceRef</strong></em></td>
<td><em>StopPlaceEntranceRef</em></td>
<td>0:1</td>
<td><p>Référence à une entrée (entrée à utiliser pour cette
correspondance)</p>
<p><mark>(voir profil NeTEx Arrêt)</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td colspan="2"><em><strong>PointOfInterestEndGroup</strong></em></td>
<td><em>PointOfInterestEndGroup</em></td>
<td>0:1</td>
<td><p>Eléments pour identifier un POI à la l’extrémité d’un SITE
CONNECTION.</p>
<p><mark>On pourra utilisera
<em><strong>PointOfInterestRef</strong></em> avec une référence
externe.</mark></p>
<p><em><mark>Note: la valeur de ce champ sera précisée quand on
disposera d'un profil pour les POIs.</mark></em></p></td>
</tr>
<tr class="even">
<td></td>
<td colspan="2"><em><strong>ParkingEndGroup</strong></em></td>
<td><em>ParkingEndGroup</em></td>
<td>0:1</td>
<td><p>Eléments pour identifier un PARKING à l’extrémité d’un SITE
CONNECTION.</p>
<p><mark>On utilisera <em><strong>PakingRef</strong></em> avec une
référence externe.</mark></p>
<p><em><mark>Note: la valeur de ce champ sera précisée quand on
disposera d'un profil pour les PARKINGs.</mark></em></p></td>
</tr>
</tbody>
</table>

<u>EXEMPLE XML</u>

L’exemple suivant illustre l’utilisation de références à des POI
externes, la première provenant d’OSM en France et la seconde d’INSPIRE
en Slovaquie. Notez que l’attribut versionRef est obligatoire pour les
objets externes (la valeur peut être “any” si la version est inconnue ou
le numéro de version réel du POI s’il est connu).

``` xml
<PointOfInterestRef ref=“FR_OSM_Poi:node:55711945” versionRef=“any” />

<PointOfInterestRef ref=“SK_INSPIRE_Poi:SK.SOPSK.SKUEV0319” versionRef=“any” />
```

## Équipements, cheminements et accessibilité

Précision pour l’accessibilité des places

<table>
<tbody>
<tr class="odd">
<td>Localisation de la place</td>
<td><p><strong>Bay.centroid.location</strong> pour un ponctuel</p>
<p><strong>Bay.Polygon.exterior</strong> pour une surface</p></td>
</tr>
<tr class="even">
<td><p>Type de stationnement</p>
<p><em>(longitudinal à droite, longitudinal à gauche, épi,
perpendiculaire)</em></p></td>
<td><p>Par défaut Perpendiculaire en Parking d’ouvrage.</p>
<p>Si ce n’est pas le cas le préciser dans
<strong>ParkingArea.BayGeometry</strong></p></td>
</tr>
<tr class="odd">
<td>Type de sortie <em>( classique / classique + sortie arrière /
classique + sortie latérale / classique + arrière + latérale)</em></td>
<td>Semble plus lié aux véhicules en fonction des dimensions de la
place : au niveau du parking lui-même l’ensemble de options sont
possibles (donc <em>classique + arrière + latérale</em>)</td>
</tr>
<tr class="even">
<td>Dimension A (longueur de la place)</td>
<td><strong>Bay.Length</strong></td>
</tr>
<tr class="odd">
<td>Dimension B (largeur de la place)</td>
<td><strong>Bay.Width</strong></td>
</tr>
<tr class="even">
<td>Dimension C (largeur trottoir)</td>
<td>Non applicable en Parking d’ouvrage (information dans
Bay.Description si nécessaire)</td>
</tr>
<tr class="odd">
<td>Marquage au sol / panneau / commentaire</td>
<td><p><strong>Bay.facilities.<em>AccessibilityAssesment</em>.AccessibilityLimitation.VisualSignsAvailable
= true/false</strong></p>
<p>Pour le commentaire</p>
<p><strong>Bay.Description</strong></p></td>
</tr>
<tr class="even">
<td>Date de création de l’emplacement</td>
<td>Attribut <em><strong>created</strong></em></td>
</tr>
</tbody>
</table>

Note : ***Bay.AccessibilityAssesment*** ou
***ParkingArea.AccessibilityAssesment*** peuvent aussi préciser les
caractéristiques d’accessibilité de la place ou de la zone, et
l’ensemble du Profil Accessibilité est disponible pour un Parking
(services, équipements, cheminements, etc.).

### Services disponibles

FacilitySets

![](media/image11.png)

### Equipement et Cheminenment

![](media/image12.png)

![](media/image13.png)

## Partie Tarifs

<div class='table-title'>FarePrice – Element</div>

<div class='attributes'>

| **Class.** | **Name**                        | **Type**                | **Card.** | **Description**                                                                      |
|------------|---------------------------------|-------------------------|-----------|--------------------------------------------------------------------------------------|
| ::\>       | ::\>                            | *<u>VersionedChild</u>* | ::\>      | FARE PRICE inherits from VERSIONED CHILD                                             |
| « PK »     | ***id***                        | *FarePriceIdType*       | 1:1       | Identifier of FARE PRICE.                                                            |
|            | ***Name***                      | *MultilingualString*    | 0:1       | Name of PRICE.                                                                       |
|            | ***Description***               | *MultilingualString*    | 0:1       | Description of PRICE. +v1.1                                                          |
|            | ***PrivateCode***               | *PrivateCode*           | 0:1       | External identifier of PRICE. +v1.1                                                  |
|            | ***StartDate***                 | *xsd:date*              | 0:1       | Start date for PRICE validity.                                                       |
|            | ***EndDate***                   | *xsd:date*              | 0:1       | End date for PRICE validity.                                                         |
|            | ***Amount***                    | *AmountType*            | 0:1       | Price in a specified currency.                                                       |
|            | ***Currency***                  | *CurrencyType*          | 0:1       | Currency ISO 4217 code (This in an optimization to allow PRICE UNITs to be omitted). |
| « FK »     | ***PriceUnitRef***              | *PriceUnitRef*          | 0:1       | Reference to a PRICE UNIT; may be a currency.                                        |
|            | ***Units***                     | *xsd:decimal*           | 0:1       | Amount in designated unit.                                                           |
| « FK »     | ***PricingServiceRef***         | *PricingServiceRef*     | 0:1       | Reference to a PRICE SERVICE which can provide / provided price.                     |
| XGRP       | ***FarePriceCalculationGroup*** | ***<u>xmlGroup</u>***   | 0:1       | Elements governing the calculation of prices.                                        |
|            | ***Ranking***                   | *xsd:integer*           | 0:1       | Relative ranking of price relative to other prices.                                  |

</div>

<div class='table-title'>TariffDescriptionGroup – Group</div>

<div class='attributes'>

| **Class.** | **Name**                | **Type**             | **Card.** | **Description**                             |
|------------|-------------------------|----------------------|-----------|---------------------------------------------|
|            | ***Name***              | *MultilingualString* | 0:1       | Name of TARIFF.                             |
| « cntd »   | ***alternativeNames***  | *AlternativeName*    | 0:\*      | Alternative names for TARIFF.               |
|            | ***Description***       | *MultilingualString* | 0:1       | Description of TARIFF.                      |
| « cntd »   | ***noticeAssignments*** | *NoticeAssignment*   | 0:\*      | NOTICE ASSIGNMENTs for TARIFF.              |
| « cntd »   | ***documentLinks***     | *InfoLink*           | 0:\*      | Links for documents associated with TARIFF. |

</div>

<div class='table-title'>TariffOrganisationGroup – Group</div>

<div class='attributes'>

| **Class.** | **Name**                      | **Type**                  | **Card.** | **Description**                                 |
|------------|-------------------------------|---------------------------|-----------|-------------------------------------------------|
| « FK »     | ***OrganisationRef***         | *(OrganisationRef)*       | 0:1       | ORGANISATION to which TARIFF applies.           |
| « FK »     | ***GroupOfOrganisationsRef*** | *GroupOfOrganisationsRef* | 0:1       | GROUP OF ORGANISATIONs to which TARIFF applies. |

</div>

<div class='table-title'>TariffTimeGroup – Group</div>

<div class='attributes'>

| **Class.** | **Name**                   | **Type**              | **Card.** | **Description**                                |
|------------|----------------------------|-----------------------|-----------|------------------------------------------------|
| « FK »     | ***TimeUnitRef***          | *TimeUnitRef*         | 0:1       | Reference to TIME UNIT for TARIFF.             |
| « cntd »   | ***timeIntervals***        | *TimeInterval*        | 0:\*      | TIME INTERVALs associated with TARIFF.         |
| « cntd »   | ***timeStructureFactors*** | *TimeStructureFactor* | 0:\*      | TIME STRUCTURE FACTORs associated with TARIFF. |

</div>

<div class='table-title'>TariffQualityGroup – Group</div>

<div class='attributes'>

| **Class.** | **Name**                      | **Type**                 | **Card.** | **Description**                                   |
|------------|-------------------------------|--------------------------|-----------|---------------------------------------------------|
| « cntd »   | ***qualityStructureFactors*** | *QualityStructureFactor* | 0:\*      | QUALITY STRUCTURE FACTORs associated with TARIFF. |

</div>

<div class='table-title'>TimeInterval – Element</div>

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
<td><em><u>FareInterval</u></em></td>
<td>::&gt;</td>
<td>TIME INTERVAL inherits from FARE INTERVAL.</td>
</tr>
<tr class="even">
<td>« PK »</td>
<td><em><strong>id</strong></em></td>
<td><em>TimeIntervalIdType</em></td>
<td>1:1</td>
<td>Identifier of TIME INTERVAL.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>StartTime</strong></em></td>
<td><em>xsd:time</em></td>
<td>0:1<br />
<mark>1 :1</mark></td>
<td>Start of TIME INTERVAL.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>EndTime</strong></em></td>
<td><em>xsd:time</em></td>
<td>0:1<br />
<mark>1 :1</mark></td>
<td>End of TIME INTERVAL.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>DayOffset</strong></em></td>
<td><em>DayOffsetType</em></td>
<td>0:1</td>
<td>Day offset of end time from start time.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Duration</strong></em></td>
<td><em>xsd:duration</em></td>
<td>0:1</td>
<td>Interval expressed as duration.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>MinimumDuration</strong></em></td>
<td><em>xsd:duration</em></td>
<td>0:1</td>
<td>Minimum Duration for TIME INTERVAL. +v1.1</td>
</tr>
</tbody>
</table>

<div class='table-title'>TimeStructureFactor – Element</div>

<div class='attributes'>

| **Class.** | **Name**                        | **Type**                     | **Card.** | **Description**                                            |
|------------|---------------------------------|------------------------------|-----------|------------------------------------------------------------|
| ::\>       | ::\>                            | *<u>FareStructureFactor</u>* | ::\>      | TIME STRUCTURE FACTOR inherits from FARE STRUCTURE FACTOR. |
| « PK »     | ***id***                        | *TimeStructureFactorIdType*  | 1:1       | Identifier of TIME STRUCTURE FACTOR.                       |
| « FK »     | ***TimeIntervalRef***           | *TimeIntervalRef*            | 0:1       | Reference to TIME INTERVAL associated with factor.         |
| « FK »     | ***TimeUnitRef***               | *TimeUnitRef*                | 0:1       | Reference to TIME UNIT associated with factor.             |
| « FK »     | ***QualityStructureFactorRef*** | *QualityStructureFactorRef*  | 0:\*      | QUALITY FACTOR associated with the TIME STRUCTURE FACTOR.  |

</div>