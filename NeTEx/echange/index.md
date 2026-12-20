# Modalités d’échange

Deux grandes typologies d’échange peuvent être envisagées : par échange
de fichier (sous quelque forme que ce soit : FTP, mail, etc.) ou au
travers de web service.

## Règles générales
- **Pas de duplication de ressources NeTEx** : pas de duplication des données “classe - identifiant - version” ce qui signifie que deux versions différentes d’un même objet peuvent coexister
- **Éviter les sur-informations** : Eviter l'ajout d'informations dont l'utilité n'est pas clairement identifiée.  

## Export sous forme de fichier

Un export NeTEx au profil France est une archive ZIP respectant plusieurs contraintes : 
- le nom du fichier est libre, mais il est recommandé de préciser qu'il s'agit d'un fichier NeTEx ;
- l'archive ne contient pas de dossiers, tous les fichiers sont listés à la racine ; 
- les fichiers binaires, exécutables et sous archives sont interdits ;
- d'autres fichiers de type texte ou json peuvent figurer dans l’archive mais seront ignorés à l’import ;
- des mesures de sécurité “propres à chaque consommateur” pourront conduire à des exigences complémentaires.

Les noms des fichiers doivent respecter les contraintes suivantes : 
- pas de majuscule
- le séparateur est “_”
- pas d’accent
- pas d'espace
- une taille maximale de 250 caractères hors extension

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

```
<CompositeFrame version="any" id="mybus:CompositeFrame:CF1">
<!--- ======= CODESPACEs======== -->
<codespaces>
<Codespace id=" *era* ">
<Xmlns>*era*</Xmlns>
<XmlnsUrl>*http://era.org.eu/*</XmlnsUrl>
<Description>European Rail AUthority</Description>
</Codespace>
</codespaces>
```

EXEMPLE d’utilisation de CODESPACE pour les identifiants `id=napt:4701234567`

```
ref=napt:4701234567
id=era:4501234345
```

<div class="table-title">Codespace – Element (objet inclus)</div>

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 18%" />
<col style="width: 17%" />
<col style="width: 10%" />
<col style="width: 44%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Classifi­cation</strong></th>
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>::></td>
<td>::></td>
<td><em>Entity</em></td>
<td><em>::></em></td>
<td>CODESPACE hérite de ENTITY.</td>
</tr>
<tr class="even">
<td>«AK»</td>
<td><em><strong>Xmlns</strong></em></td>
<td>xsd:<em>NMTOKEN</em></td>
<td>1:1</td>
<td>Préfixe du CODESPACE, unique au sein du document XML (exemple : ‘ratp’,’transilien’,’tisseo’, etc.)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>XmlnsUrl</strong></em></td>
<td><em>xsd:anyURI</em></td>
<td>0:1</td>
<td><p>URI du CODESPACE.</p>
<p>Par exemple : http://naptan.org.uk/naptan ou http:/vdv.de/vdv/haltstelle/</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td><em>xsd:string</em></td>
<td>0:1</td>
<td>Description du CODESPACE.</td>
</tr>
</tbody>
</table>

Cette utilisation du CODESPACE est générique pour l'ensemble des objets.
Certains objets comme les arrêts peuvent disposer d'une codification
particulière (utilisée en lieu et place de la partie numérique dans les
exemples ci-dessus).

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
suivante pour tous les identifiants:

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

-   <span class="hl">`[identifiantTechnique]`</span><span class="hl">: est naturellement conservé</span>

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
déconseillée, et d’autres structures peuvent être utilisée, en fonction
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

NeTEx propose naturellement une possibilité de gestion des versions des
objets (voir ***EntityInVersion*** et tous les attributs associés) et
met aussi met en place un mécanisme de contrôle d'unicité des
identifiants relativement sophistiqué. Il est basé sur l'utilisation de
la contrainte ***xsd:key***
(<https://www.w3schools.com/xml/el_key.asp>) qui permettra aussi, par
la suite, de gérer les contraintes de référence vers les objets.

La contrainte d'unicité des identifiants permet de vérifier qu'au sein
d'un jeu de données, on n'a pas deux objets portant le même identifiant
ET la même version (pour deux objets de même type ou de types
différents). Cette vérification d'unicité impose qu'un attribut
***version*** soit présent (dans le cas contraire une erreur sera
signalée): si l'on ne dispose pas de versionnage des objets, il suffira
d'indiquer ***version="any***"(par convention).

Rappelons que la codification des identifiants est imposée par le
profil.

<span class="hl">De façon à systématiquement activer ce contrôle de
cohérence, le profil rend obligatoire de toujours mettre une version
associée aux identifiants, en offrant toutefois la convention
d'utilisation du "</span>***<span class="hl">any</span>***<span
class="hl">" si la version est indéfinie ou indifférente. De même, dans
un souci de qualité des données, il est obligatoire de faire figurer
l'indication de version dans toutes les références (éventuellement
positionné à "</span>***<span class="hl">any</span>***<span
class="hl">") et ce pour tous les objets figurant dans le même document
XML.</span>

Pour les objets externes (c’est-à-dire ne figurant pas dans le même
document XML, ou étant définis dans un référentiel), il reste utile de
préciser le numéro de ***version***. Si l'on précise un attribut de
**version**, la vérification produit une erreur car, par définition, un
objet externe ne sera pas présent dans le jeu de données. <span
class="hl">Pour pallier cette difficulté, NeTEx permet de précise le
numéro de version en utilisant l’attribut </span>**<span
class="hl">versionRef</span>**<span class="hl"> (et non plus
</span>**<span class="hl">version</span>**<span class="hl">) comme
indiqué dans l'exemple ci-dessous:</span>

```
<TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_COMMUN" versionRef="1.01:FR-NETEX_COMMUN-1.0"/>
```
<span class="hl">Toutefois, contrairement aux références internes, la
précision du numéro de </span>***<span
class="hl">versionRef</span>***<span class="hl"> n'est pas obligatoire
pour les références externes (on pourra cependant considérer comme une
bonne pratique de systématiquement la fournir en indiquant
"</span>***<span class="hl">any</span>***<span class="hl">" quand
elle n'est pas connue ou pas utile).</span>

<span class="hl">De plus, pour simplifier l’utilisation de données et
ne pas imposer de systématiquement rechercher et charger l’objet
référencé, le profil recommande, pour les objets externes uniquement, de
faire figurer le nom (l’information portée par sa balise
</span>**<span class="hl">name</span>**<span class="hl"> quand il y
en a une) en tant que contenu de la balise référence.</span>

```
<StopPlaceRef ref="FR:78297:LMO:110E8400:LOC" versionRef="8.3">Le Corbusier</StopPlaceRef>
```

<span class="hl">Note : l’une des conclusions des point ci-dessus est
que toute référence ne portant pas l’attribut </span>**<span
class="hl">version</span>**<span class="hl"> correspond forcément à
une référence vers un objet externe.</span>

<div class="table-title">VersionOfObjectRef (abstrait)</div>

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 20%" />
<col style="width: 5%" />
<col style="width: 46%" />
</colgroup>
<tbody>
<tr class="odd">
<td><strong>Classifi­cation</strong></td>
<td><strong>Nom</strong></td>
<td><strong>Type</strong></td>
<td></td>
<td><strong>Description</strong></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>NameOfRefClass</strong></em></td>
<td>NameOfClass</td>
<td>0:1</td>
<td>Nom de la classe d’objet référencée.</td>
</tr>


<tr class="odd">
<td>«FK»</td>
<td><em><strong>ref</strong></em></td>
<td><em>(ObjectIdType)+</em></td>
<td>1:1</td>
<td>Identifiant de l’objet référencé</td>
</tr>
<tr class="even">
<td colspan="5"><strong>CHOIX ENTRE DEUX OPTIONS (choice)</strong></td>
</tr>
<tr class="odd">
<td>«FK»</td>
<td>version</td>
<td><em>VersionIdType</em></td>
<td>0:1</td>
<td><p>Version de l’objet référencé dans le jeu de données courant.</p>
<p><span class="hl">Doit systématiquement être instancié pour un objet présent dans le jeu de donnée (mettre « any » si la version n’est pas connue)</span>.</p></td>
</tr>
<tr class="even">
<td>«FK»</td>
<td><em><strong>versionRef</strong></em></td>
<td>VersionRef</td>
<td>0:1</td>
<td><p>Version de l’objet référencé dans un jeu de données externe.</p>
<p><span class="hl">Mettre « any » si la version n’est pas connue</span>.</p></td>
</tr>
</tbody>
</table>

## Version du profil

Dans le temps, il pourra exister plusieurs versions des profils qui
s'appuieront éventuellement sur différentes versions de NeTEx (en
fonction des évolutions à venir).

Une compatibilité ascendante est assurée entre les versions de NeTEx et
devra aussi l’être entre les versions de profils.

Il n'y a par contre aucune garantie de compatibilité "descendante" : on
peut assurer qu'un client de version antérieure puisse toujours
s'adresser à un serveur de version postérieure, mais l'inverse ne peut
être réalisé. En effet, un producteur de donnée compatible avec la
version 1.0 (par exemple) du profil ne peut pas avoir été développé en
prenant en compte les évolutions d’une future version 2.0 (ou plus),
puisque chaque nouvelle version s'accompagne généralement de
fonctionnalités additionnelles. Si un producteur peut tenir compte des
versions passées, il ne peut anticiper les versions à venir.

Afin d’assurer cette compatibilité ascendante, le profil NeTEx intègre
un mécanisme de gestion de version qui a plusieurs objectifs:

-   Permettre à un producteur de données de savoir suivant quel profil
    il doit répondre à une requête client (cas d’appel par Web service)
    en supportant plusieurs versions ou en redirigeant les requêtes et
    donc sans contraindre tous les clients à changer de version en même
    temps que lui ;
-   Permettre à un producteur de données de signaler à un client qu'il
    ne supporte pas la version demandée (plutôt que de lui répondre avec
    une erreur) ;
-   Permettre à un client de gérer les réponses d'un serveur d'une
    version antérieure.
Le principe de gestion de version est simple : il s'appuie sur les
identifiants de version du CADRE DE VERSION spécifique utilisé par le
profil.

La codification de la version de profil se fait de la façon suivante :
`.x.y:FR-NETEX_nnnn-a.b-c`. Par exemple :

* `1.0:FR-NETEX_ARRET-1.0`
* `1.1:FR-NETEX_ARRET-1.2-4`

1.  **x.y** étant la version de NeTEx (obligatoire): il s'agit ici du
    numero de version XSD (et WSDL) NeTEx

2.  **:** est un délimiteur obligatoire

3.  **FR** le digramme de la France (ISO 3166-1 alpha-2) (obligatoire)

4.  **NETEX\_*nnnnn*** permet d'identifier le profil (obligatoire), nnnn
    valant "**FRANCE**", "**COMMUN**", "**ARRET**", "**LIGNE**",
    "**RESEAU**", "**HORAIRE**", "**CALENDRIER**" ou "**TARIF**".

5.  **-** est un délimiteur obligatoire

6.  **a.b** est la version du profil (obligatoire). a et b sont des
    chiffres entiers.

7.  **-** est un délimiteur facultatif (doit être omis si c n'est pas
    présents, obligatoire sinon)

8.  **c** est le numéro de version de l'implémentation locale. **c** est
    constitué de chiffres et de "." uniquement

Les principales règles d'utilisation des versions sont les suivantes.
Soit deux versions de profil N et N+ (N+ étant une version postérieure à
N).

-   Un client en version N ne peut recevoir des données que d’un
    producteur version N+ (N ou supérieur). Le serveur N+ peut alors :

    -   (solution non recommandée) Indiquer qu'il ne supporte pas cette
        version en utilisant le code d'erreur
        CapabilityNotSupportedError (voir 8.2) en précisant dans le
        champ CapabilityRef le numéro de version qui a été demandé (donc
        N ici)
    -   adapter sa réponse pour la rendre conforme à la version N
    -   Transférer la requête à un serveur en version N (le "transfert"
        peut, techniquement, être réalisé de différentes façons, comme
        l'URL Forwarding, mais ceci relève du choix d'implémentation
        technique).
-   Un client N+ ne peut pas s'adresser à un producteur version N en
    demandant la version N+ (le serveur ne supportant pas cette version
    N+). Si toutefois cela se produisait et que le serveur soit en
    mesure de décoder la requête sans générer d'erreur, il est
    recommandé de répondre qu'il ne supporte pas cette version en
    utilisant le code d'erreur CapabilityNotSupportedError en précisant
    dans le champ CapabilityRef le numéro de version qui a été demandé
    (donc N+ ici)



-   Un client N+ peut s'adresser à un serveur N en demandant la
    version N. La réponse lui est alors retournée en version N.

**NOTE** : Cette gestion de version n'est en rien incompatible avec
l'insertion d'un numéro de version dans l'URL d'accès au service (avec
éventuellement plusieurs URL si plusieurs versions sont disponibles). Ce
type de gestion des versions à travers les URL est à négocier entre les
partenaires impliqués dans l'échange.

