# Modalités d’échange

Deux grandes typologies d’échange peuvent être envisagées : par échange
de fichiers (sous plusieurs formes : FTP, mail, etc.) ou au
travers de web services.

## Règles générales
- **Pas de duplication de ressources NeTEx** : pas de duplication des données “classe - identifiant - version” ce qui signifie que deux versions différentes d’un même objet peuvent coexister
- **Éviter les sur-informations** : Éviter l'ajout d'informations dont l'utilité n'est pas clairement identifiée.  

## Export sous forme de fichier

Un export NeTEx au profil France est une archive ZIP respectant plusieurs contraintes : 
- le nom du fichier est libre, mais il est recommandé de préciser qu'il s'agit d'un fichier NeTEx ;
- l'archive ne contient pas de dossiers, tous les fichiers sont listés à la racine ; 
- les fichiers binaires, exécutables et sous-archives sont interdits ;
- d'autres fichiers de type texte ou json peuvent figurer dans l’archive mais seront ignorés à l’import ;
- des mesures de sécurité “propres à chaque consommateur” pourront conduire à des exigences complémentaires.

Les noms des fichiers doivent respecter les contraintes suivantes : 
- pas de majuscule ;
- le séparateur est “_” ;
- pas de caractère accentué ;
- pas d'espace ;
- une taille maximale de 250 caractères hors extension.

Les fichiers attendus dans l'archive sont les suivants : 
| **Fichier** |  **Description** |
|--------------------|--------------------------------------------|
| accessibility.xml  | Fichier regroupant les équipements et les informations de cheminement, incluant leur caractéristiques d'accessibilité |
| network.xml        | Fichier regroupant les informations sur les réseaux et les groupes de lignes |
| stop.xml           | Fichier regroupant les informations sur les arrêts, les quais, etc. |
| line_xyz.xml       | Chaque fichier contient la description complète d'une ligne de transport en commun (parcours, courses, horaires, etc.). La partie "xyz" du nom de fichier est laissée libre, à condition de respecter l'unicité et les contraintes associées aux noms de fichiers. Il est conseillé d'utiliser des libellés courts comme les codes des lignes par exemple. |
| fare.xml           | Fichier regroupant les informations sur les tarifs, que ce soit pour les transports en commun, les parkings ou autres |
| parking.xml        | Fichier regroupant les informations sur les parkings |
| poi.xml            | Fichier regroupant les points d'intérêts et les informations associées |
| resource.xml       | Fichier contenant toutes les informations qui ne sont pas collectés dans des fichiers thématiques (correspondances, calendriers, commentaires, etc.) |

Chaque fichier ne contiendra qu’un seul élément racine : ***PublicationDelivery*** (voir 7.1).
Le fichier XSD de plus haut niveau à utiliser est *NeTEx_publication.xsd*.

Notes : 
- Même dans le cas où l'export NeTEx ne contient qu'un seul fichier XML, ce fichier doit être fourni dans une archive ZIP en respectant les critères ci-dessus.
- Pour tout échange de fichier en dehors d'un dépôt sur le [Point d'Accès National](https://transport.data.gouv.fr/), les parties sont libres d'éventuellement s'accorder sur un autre format d'archive et/ou de noms de fichiers.

## Échange sous forme de web service

NeTEx permet également l'échange de données sous forme de web services. Cette forme d'échange n'est pas retenue dans le profil France, 
le dispositif est décrit dans l'annexe associée.


## CODESPACE et codification des identifiants

NeTEx propose un mécanisme de CODESPACE (à mettre en parallèle avec les
Namespace XML) qui permet de qualifier les identifiants et d’en assurer
ainsi l’unicité même si plusieurs sources de données non coordonnées
sont mises à contributions. En général, un CODESPACE est associé à un
fournisseur de données.

Un CODESPACE est défini comme une expression de chemin d’accès conforme
à la description d’un domaine internet, suivant la recommandation du
IANA (Internet Assigned Numbers Authority) qui permet d’assurer un
enregistrement de domaine garantissant l’unicité. À titre d’exemple, on
peut citer: *tfl.gov.uk*, *bahn.de*, *ratp.fr*, *foo.com*, ou *sbb.de*.

À chaque CODESPACE est attribué un identifiant qui sera utilisé dans le
document XML après avoir été déclaré dans les CODESPACEs du CADRE DE
VERSION.

EXEMPLE de définition de CODESPACE

```xml
<CompositeFrame version="any" id="mybus:CompositeFrame:CF1">
    <!-- Début du contenu de la Frame -->
    <codespaces>
        <Codespace id="era">
        <Xmlns>era</Xmlns>
        <XmlnsUrl>http://era.org.eu/</XmlnsUrl>
        <Description>European Rail AUthority</Description>
        </Codespace>
    </codespaces>
    <!-- Suite du contenu de la Frame -->
</CompositeFrame>  
```

EXEMPLE d’utilisation de CODESPACE pour les identifiants `id=napt:4701234567` (hors codification décrite plus bas)

```
ref=napt:4701234567
id=era:4501234345
```

<div class="table-title">Codespace – Element (objet inclus)</div>

| **Classification** | **Nom**           | **Type**      | **Cardinalité** | **Description**   |
|--------------------|-------------------|---------------|-----------------|-------------------|
| ::\>               | ::\>              | *Entity*      | ::\>            | CODESPACE hérite de ENTITY.      |
| «AK»               | ***Xmlns***       | *xsd:NMTOKEN* | 1:1             | Préfixe du CODESPACE, unique au sein du document XML (exemple : ‘ratp’, ‘transilien’, ‘tisseo’, etc.) |
|                    | ***XmlnsUrl***    | *xsd:anyURI*  | 0:1             | URI du CODESPACE.<br>Par exemple : `http://naptan.org.uk/naptan` ou `http://vdv.de/vdv/haltstelle/`   |
|                    | ***Description*** | *xsd:string*  | 0:1             | Description du CODESPACE.  |


Le CODESPACE peut également permettre de référencer un jeu de données, par exemple en
décrivant un jeu de données OSM comme ci-dessous

```
<Codespace id="*osm*">
<Xmlns>*osm*</Xmlns>
<XmlnsUrl>*http://planet.openstreetmap.org/planet/2014/*</XmlnsUrl>
<Description>Open Street Map through Planet OSM</Description>
</Codespace>
```

Une référence à un objet OSM pourra alors avoir la forme `ref=osm:4701234567`.

### Codification des identifiants

<span class="hl">L’objectif d’une codification étant de s’assurer de
l’unicité (</span>**<span class="hl">au niveau
national</span>**<span class="hl">) et de la pérennité de
l’identifiant. </span>**<span class="hl">Toute solution autre,
permettant d’assurer une unicité et une pérennité de l’identifiant est
valable</span>**<span class="hl">. En particulier, si un référentiel de
données (arrêts, lignes, etc.) propose des identifiants uniques et
pérennes, mais avec une structure très différente, cela est tout à fait
acceptable ! </span>**<span class="hl">Il est par contre impératif que
l’identifiant d’un objet soit strictement le même quel que soit le flux
de données utilisé</span>**<span class="hl"> (SIRI, NeTEx, tous
profils confondus, et même GTFS ou tout autre format qui pourrait être
utilisé pour l’échange de données).</span>

**NOTE IMPORTANTE** : la technique de construction proposée ici a pour
vocation d’assurer l’unicité de l’identifiant, mais en aucun cas
l’identifiant ne peut être considéré comme porteur de sémantique. En
conséquence **toute analyse (segmentation, parsing, extraction
d’information, etc.) de l’identifiant est à proscrire** !

Pour mémoire, le profil **SIRI Ile-de-France** propose la codification
suivante pour tous les identifiants :

`[Fournisseur]:[type d'objet]:[typeObjetDétaillé]:[identifiantTechnique]:LOC`

<span class="hl">
Si un objet a déjà été identifié dans le cadre d’un
échange SIRI, on conservera naturellement son identifiant.
</span>

<span class="hl">Si l’objet n’a encore jamais été échangé, dans le
contexte des profils NeTEx, en dehors des arrêt (présenté ci-dessous) la
codification suivante est proposée :</span>

-   <span class="hl">`[Fournisseur]`</span> : <span class="hl"> est remplacé par le CODESPACE (et peut être complété
    par le </span><span class="hl">`DataSourceRef`</span><span class="hl"> de </span><span class="hl">`EntityInVersion`</span><span class="hl">)</span>

-   <span class="hl">`[type d'objet]`</span> : <span class="hl">
    classe de l'objet sous la forme du nom du tag XML qui le porte</span>

-   <span class="hl">`[identifiantTechnique]`</span><span class="hl"> : est naturellement conservé</span>

-   <span class="hl">`LOC` : est conservé
    pour permettre de préciser que l'identifiant a été défini de façon
    locale entre les parties engagées dans l'échange, et qu'il ne fait
    donc pas partie du référentiel partagé (régional, national, etc.)
    L'utilisation de ce qualificatif est obligatoire quand
    l'identifiant est local. Pour les objets faisant partie de
    référentiels partagés on peut le remplacer par un
    `[NomAttributaire]` qui le nom (ou code) du système référentiel utilisé
    pour attribuer l’identifiant.</span>

<span class="hl">La codification retenue est donc: </span>

<span class="hl">`[CODESPACE]:[type d'objet]:[identifiantTechnique]:[LOC ou Nom attributaire]`</span>

<span class="hl">Exemple `RATP-I2V:JourneyPattern:2354345:LOC` ou `IDFM:Line:345:CODIFLIGNE` ou `STIF-CODIFLIGNE:Line:C00001:`</span>

<span class="hl">Note : par convention, on conserve les
"</span>**<span class="hl">:</span>**<span class="hl">" de fin même
s’il n’y a pas de valeur \[NomAttributaire\] ou LOC (même si, encore une
fois, l’analyse du contenu d’un identifiant est plus que fortement
déconseillée, et d’autres structures peuvent être utilisées, en fonction
des systèmes attributaires, pour peu que l’unicité soit conservée au
niveau national.</span>

### Codification des identifiants d'arrêt

<span class="hl">Les arrêts sont un cas particulier et donneront lieu à
une codification spécifique. La forme actuellement envisagée étant
</span>**<span class="hl">\[Code PAYS\]:\[Code commune INSEE\]:\[Type
d’objet\]:\[Code arrêt spécifique\]:\[Code émetteur du code technique ou
LOC\]</span>**<span class="hl">, on aura donc :</span>

-   **<span class="hl">\[Code PAYS\]</span>**<span class="hl">:
    Identifiant du Pays en respectant la norme ISO 3166-1 (voir:
    </span>[<span
    class="hl">www.iso.org/iso-3166-country-codes.html</span>](https://www.iso.org/iso-3166-country-codes.html)<span
    class="hl">, </span>**<span class="hl">FR</span>**<span
    class="hl"> pour la France ).</span>

-   **<span class="hl">\[Code commune INSEE\]</span>**<span
    class="hl">: 5 caractères (exemple : 78297 pour Guyancourt), 2
    caractères pour le département et 3 pour la commune elle-même en
    France métropolitaine et 3 caractères pour le département et 2
    pour la commune elle-même pour l’outre-mer.</span>  
    <span class="hl">Ce code commune pourra, de façon optionnelle, être
    complété par le numéro d’arrondissement de commune précédé d’un «-»
    (tiret, ASCII code 45) codé sur un ou deux caractères
    numériques.</span>  
    <span class="hl">En cas de mise à jour du code commune par l’INSEE,
    par souci de pérennité de l’identifiant, on conservera le code
    attribué initialement (pas de suivi d’un éventuel changement de
    codification INSEE donc).</span>

-   **<span class="hl">\[Type d’objet\]: ZE</span>**<span class="hl">
    (ZONE D’EMBARQUEMENT), </span>**<span
    class="hl">LMO</span>**<span class="hl"> (LIEU D’ARRET MONOMODAL),
    </span>**<span class="hl">PM</span>**<span class="hl"> (POLE
    MONOMODAL), </span>**<span class="hl">LMU</span>**<span
    class="hl"> (LIEU D’ARRET MUTIMODAL), </span>**<span
    class="hl">AC</span>**<span class="hl"> (ACCES)</span>**<span
    class="hl"> </span>**

-   **<span class="hl">\[Code arrêt spécifique\]: </span>**<span
    class="hl">code technique libre</span>**<span class="hl">
    </span>**

-   **<span class="hl">\[Code émetteur du code technique ou LOC\] :
    </span>**<span class="hl">Identifiant de l’attributeur de code
    technique centralisé s’il y en a un et LOC sinon. Ci-dessous
    quelques pistes pour identifier l’attributaire</span>

    -   <span class="hl">Si c’est une région : code NUTS
        (</span>[<span
        class="hl">https://eur-lex.europa.eu/eli/reg/2003/1059/2018-01-18</span>](https://eur-lex.europa.eu/eli/reg/2003/1059/2018-01-18)<span
        class="hl">) sans le FR, précédé de </span>**<span
        class="hl">NUTS</span>**<span class="hl"> (</span>**<span
        class="hl">NUTS714</span>**<span class="hl"> pour Isère par
        exemple)</span>

    -   <span class="hl">Si c’est une AOT : code </span>**<span
        class="hl">NAO</span>**<span class="hl"> de la norme NF-9950
        précédé de NAO (</span>**<span
        class="hl">NAO17</span>**<span class="hl"> pour Blefort par
        exemple)</span>

    -   <span class="hl">Si un attributeur national est national est
        créé, il prendra le code </span>**<span
        class="hl">FR</span>**

    -   <span class="hl">Si le code technique est attribué par le
        système local</span>**<span class="hl"> : </span>**<span
        class="hl">code </span>**<span class="hl">LOC</span>**<span
        class="hl"> (comme pour le profil SIRI) . Note : un code
        </span>**<span class="hl">LOC</span>**<span class="hl"> est
        à considérer comme à priori temporaire, en attente de la mise en
        place d’un système centralisé d’attribution des identifiants
        </span>

    -   <span class="hl">Pour le mode ferré, le code sera
        </span>**<span class="hl">ERA</span>**<span class="hl">
        (pour European Rail Agency) pour les identifiants issus de la
        STI-TAP (à priori les codes UIC ne seront pas utilisés, mais si
        c’était le cas, le code serait </span>**<span
        class="hl">UIC</span>**<span class="hl">).</span>

<span class="hl">Examples : 

* Gare ferrée "PARIS MONTPARNASSE 1 2" : `FR:75114:LMO:39100:ERA`
* Arrêt de bus sur la commune de Guyancourt, attribué
par un système transporteur : `FR:78297:ZE:110E8400-E29B-11D4-A716-446655440000:LOC`
* Station de métro parisienne, avec identifiant STIF
(REFLEX) : `FR:75105:LMO:43289:NUTS10`
</span>

<span class="hl">Encore une fois, si l’arrêt a déjà été identifié dans
le cadre d’un échange et que l’identifiant utilisé et unique au niveau
national et pérenne, on conservera naturellement son identifiant et la
codification ci-dessus ne s’applique plus.</span>



## Version des objets et références

NeTEx gère des versions d'objets (voir ***EntityInVersion***) et permet de contrôler
l'unicité des identifiants : un jeu de données ne peut pas contenir deux
objets ayant le même identifiant **et** la même version.

<span class="hl">Pour que ce contrôle soit effectif, le profil impose
les règles suivantes :</span>

| **Cas**                                   | **Attribut**     | **Obligation**                                                         |
|-------------------------------------------|------------------|------------------------------------------------------------------------|
| Objet                                     | ***version***    | <span class="hl">Obligatoire</span> (`"any"` si pas de versionnage)    |
| Référence à un objet du même document XML | ***version***    | <span class="hl">Obligatoire</span> (`"any"` possible)                 |
| Référence à un objet externe              | ***versionRef*** | Facultatif (recommandé, `"any"` si la version est inconnue ou inutile) |

Un objet est externe s'il ne figure pas dans le même fichier XML, par exemple
s'il est défini dans un autre fichier du jeu de données NeTEx ou d'un référentiel extèrne. Une référence externe ne doit pas porter
l'attribut ***version***. En effet, le contrôle de cohérence chercherait l'objet
dans le jeu de données et produirait une erreur. On utilise à la place ***versionRef*** :

```
<StopPlaceRef ref="FR:78297:LMO:110E8400:LOC" versionRef="8.3" />
```

<span class="hl">Pour les références externes uniquement, le profil recommande
d'indiquer le nom de l'objet (contenu de son ***Name***, s'il existe) comme
contenu de la balise de référence. L'utilisateur n'a ainsi pas besoin de
charger l'objet référencé.</span>

```
<StopPlaceRef ref="FR:78297:LMO:110E8400:LOC" versionRef="8.3">Le Corbusier</StopPlaceRef>
```

<span class="hl">Une référence sans attribut ***version*** désigne donc toujours un objet externe.</span>

Dans le cas où une référence externe concerne un objet hors de l'export NeTEx (par exemple OSM),
il peut être interessant d'indiquer des propriétés complémentaires de cet objet.

<div class="table-title">Attributs pour les références externes (objet inclus)</div>

| **Classification** | **Nom**              | **Type**              | **Cardinalité** | **Description** |
|--------------------|----------------------|-----------------------|-----------------|-----------------|
|                    | ***NameOfRefClass*** | NameOfClass           | 0:1             | Nom de la classe de l'objet référencé |
|                    | ***created***        | *xsd:dateTime*        | 0:1             | <span class="hl">Date à laquelle la référence a été créée. <br />ATTENTION il ne s'agit pas ici de la date de création de l'objet, mais bien de la **date à laquelle la référence a été créée**. Cela permettra, en cas d'absence de mécanisme de version, de retrouver la version de l'objet considérée (dernière version à la date du…).</span> |
| «FK»               | versionRef           | VersionRef            | 0:1             | Version de l'objet référencé.<br><span class="hl">Si les objets n'ont pas de version, mais que le jeu de donnée en a, on utilisera celle du jeu de données en utilisant le CODESPACE en prefixe (ex. `versionRef='TeleAtlas:MapMarker_USA_v04_Data/USA_TPT_2014_09'`). </span><br><span class="hl">Le référencement de la version de l'objet n'est naturellement pas obligatoire : si elle est absente on considère qu'il s'agit de la version courante.</span> |
| «FK»               | **ref**              | ObjectRefObjectIdType | 1:1             | Identifiant de l'objet référencé <span class="hl">précédé de son CODESPACE.</span> |

## Version du profil

Le profil France est améné à évoluer afin de refléter les évolutions
de NeTEx en tant que tel ou pour faciliter ou compléter la description 
des données. Il est donc important que la version du profil France 
soit indiquée dans les différents exports.

Le principe de gestion de version est simple : il s'appuie sur les
versions du CADRE DE VERSION spécifique utilisé par le profil.

La codification de la version de profil se fait obligatoirement de la façon suivante :
`.x.y:FR-NETEX-a.b-c`. Par exemple :

* `1.0:FR-NETEX-1.0`
* `1.1:FR-NETEX-1.2-4`

1.  **x.y** étant la version de NeTEx (obligatoire): il s'agit ici du
    numero de version XSD (et WSDL) NeTEx
2.  **a.b** est la version du profil (obligatoire). a et b sont des
    chiffres entiers.
3.  **-c** est le numéro de version de l'implémentation locale facultative. **c** est
    constitué de chiffres et de "." uniquement

exemple d'utilisation : 
```xml
    <CompositeFrame id="exemple:CompositeFrame:NETEX_LIGNE_01" version="2.0:FR-NETEX-2.5">
      <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_LIGNE:"/>
      <!-- Contenu de la CompositeFrame -->
    </CompositeFrame>
``` 
