# Entêtes NeTEx

## *PublicationDelivery*

Les données échangées avec NeTEx sont systématiquement accompagnées d’un
entête qui permet de décrire le contenu du jeu de données et précise le
contexte de leur publication (on peut parler de « métadonnées » à ce
niveau).

L’entête lui-même (*PublicationDelivery* présenté ci-dessous) est
directement suivi des données (*payload*), ces données étant
généralement regroupées dans un CADRE DE VERSION (VERSION FRAME). Ce
CADRE DE VERSION permet de grouper un ensemble de versions des données :
on n’échange en effet pas la donnée (ENTITY) elle-même, mais une version
particulière de ces données (ENTITY IN VERSION). Il convient donc, lors
d’un échange, de fournir des données dans des versions cohérentes les
unes avec les autres. Ce CADRE DE VERSION peut naturellement être soumis
à des CONDITIONs de VALIDITÉ. On pourra par la suite effectuer des mises
à jour mineures de versions d’objets individuelles (ne remettant pas en
question la cohérence globale de l’ensemble) ou fournir une nouvelle
version de ce CADRE DE VERSION, en particulier quand les relations entre
les objets sont impactées par les modifications apportées.

NeTEx fournit un certain nombre de CADREs DE VERSION prédéfinis, mais
permet aussi de définir des CADREs DE VERSION spécifiques. C’est cette
seconde option qui est retenue pour le présent profil. Ces CADREs
spécifiques sont décrits dans les lignes ci-dessous.

<div class="table-title">PublicationDelivery</div>

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 16%" />
<col style="width: 24%" />
<col style="width: 7%" />
<col style="width: 42%" />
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
<td></td>
<td><em><strong>version</strong></em></td>
<td><em>xsd:NMTOKEN</em></td>
<td></td>
<td><p>Identifiant de la version de NeTEx utilisée.</p>
<p><em>Voir</em> <em>7.5</em></p></td>
</tr>
<tr class="even">
<td rowspan="5">Public­ation­Header­Group</td>
<td><em><strong>Publication­Timestamp</strong></em></td>
<td><em>xsd:dateTime</em></td>
<td>1:1</td>
<td>Date et heure de publication des données</td>
</tr>
<tr class="odd">
<td><em><strong>ParticipantRef</strong></em></td>
<td><em>ParticipantCodeType</em></td>
<td>1:1</td>
<td>Identifiant du système ayant produit la donnée. De manière générale il sera identique au DATA SOURCE, mais il arrive que plusieurs systèmes soient constitutifs d’une même source de données: il est alors utile de pouvoir les différencier.</td>
</tr>
<tr class="even">
<td><em><strong>Publication­Request</strong></em></td>
<td><em>PublicationRequestStructure</em></td>
<td>0:1</td>
<td>Description de la requête ayant donné lieu à la publication. <span class="hl">Ce champ ne sera utilisé que dans le cadre d’une réponse dans le contexte d’un appel de web service (voir 8.2).</span></td>
</tr>
<tr class="odd">
<td><em><strong>Publication­RefreshInterval</strong></em></td>
<td><em>xsd:duration</em></td>
<td>0:1</td>
<td>Période normale de rafraichissement des données (espace normal entre deux mises à jour) pour les CADREs DE VERSION contenus dans le jeu de données.</td>
</tr>
<tr class="even">
<td><em><strong>Description</strong></em></td>
<td><em>xsd:normalizedString</em></td>
<td>0:1</td>
<td>Texte décrivant les données contenues</td>
</tr>
<tr class="odd">
<td>PayloadGroup</td>
<td><em><strong>dataObjects</strong></em></td>
<td><em>dataObjects_RelStructure</em></td>
<td>0:1</td>
<td>Données échangées dans un contexte de CADRE DE VERSION.</td>
</tr>
</tbody>
</table>

## Frames (CADRE DE VERSION)

Une **VersionFrame** fournit un conteneur versionnable qui permet
d'échanger un ensemble cohérent d'éléments connexes correspondant, par
exemple aux horaires d'une ligne, ou aux gares d'un pays. La
**VersionFrame** garantit notamment la cohérence des versions des objets
en relation les uns avec les autres.

![image](media/image7.svg)
*FRAMEs – Modèle conceptuel*

Formant un ensemble cohérent d'éléments connexes (c'est-à-dire un
ensemble complet d'éléments tous de version compatible), les FRAMEs sont
fortement liés à la gestion des versions. Chaque instance VERSION FRAME
a également une ou plusieurs VALIDITY CONDITION qui lui sont attachées
(puisqu'il s'agit d'un ***DataManagedObject*** à part entière qui est
utilisé pour exprimer la validité du cadre et de son contenu dans son
ensemble).

Notez que ces conditions de validité du VERSION FRAME ne doivent pas
être confondues avec **contentValidityConditions** qui sont des
conditions de validité plus spécifiques qui s'appliquent à plusieurs
éléments dans le cadre (conditions de validité partagées qui seront
référencées par les objets eux même). <span class="hl">Dans le cadre du
profil, les conditions de validité du VERSION FRAME viennent limiter la
validité des objets (un objet n’est plus considéré comme valide avant ou
après la période de la FRAME qui le contient).</span>

***VersionFrame*** lui-même est abstrait : NeTEx fournit un ensemble de
cadres « spécifiques » spécialisés à des fins spécifiques (ServiceFrame,
***SiteFrame,*** etc.) couvrant chacun un sous-ensemble fonctionnel des
éléments de données NeTEx; ainsi qu'un ***GeneralFrame*** qui peut
contenir n'importe quel type d'ENTITY IN VERSION.

Une ***VersionFrame*** peut se voir attribuer une ***TypeOfFrame***; une
classification arbitraire définie par l'utilisateur (et qui est ici
utilisée pour identifier le profil).

La figure ci-dessous présente l’ensemble des CADREs DE VERSION prédéfini
dans NeTEx ainsi que le *GeneralFrame* qui est utilisé ici avec un type
de CADRE spécifique pour chaque partie du profil France (voir plus bas).

**NOTE IMPORTANTE** : Pour chaque export, les identifiants des CADREs de VERSION (FRAME) doivent être uniques.

![image](media/image8.svg)
*predefined Frames– XSD*

<div class="table-title">VersionFrame – Element</div>

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 8%" />
<col style="width: 41%" />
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
<td><em>DataManagedObject</em></td>
<td><em>::></em></td>
<td>VERSION FRAME hérite de DATA MANAGED OBJECT.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Name</strong></em></td>
<td><em>MultilingualString</em></td>
<td>0:1</td>
<td>Nom du VERSION FRAME.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Description</strong></em></td>
<td>MultilingualString</td>
<td>0:1</td>
<td>Description du VERSION FRAME.</td>
</tr>
<tr class="even">
<td>«FK»</td>
<td><em><strong>TypeOfFrameRef</strong></em></td>
<td><em>TypeOfFrameRef</em></td>
<td>0:1</td>
<td><p>Référence au TYPE OF VERSION FRAME utilisé.</p>
<p><span class="hl">Imposé à NETEX_COMMUN, NETEX_ARRET, NETEX_LIGNE, NETEX_RESEAU, NETEX_HORAIRE, NETEX_CALENDRIER, NETEX_TARIF pour les GeneralFrame et pour les CompositeFrame on utilisera NETEX_FRANCE, NETEX_LIGNE ou NETEX_N_LIGNE.</span> </p></td>
</tr>
<tr class="odd">
<td>«FK»</td>
<td><em><strong>BaselineVersion­FrameRef</strong></em></td>
<td><em>VersionRef</em></td>
<td>0:1</td>
<td><p>Identifiant du CADRE DE VERSION précédemment échangé et nécessaire pour utiliser celui-ci.</p>
<p>Cet attribut permet de faire des mises à jour d’un cadre de version sans avoir à l’échanger dans son intégralité.</p></td>
</tr>
<tr class="even">
<td>«cntd»</td>
<td><em><strong>codespaces</strong></em></td>
<td><em>Version</em></td>
<td>0:*</td>
<td><p>CODESPACEs utilisé dans le CADRE DE VERSION. Normalement, il y en a au moins un. Une valeur par défaut peut être précisée par le <em><strong>FrameDefaults</strong>.</em></p>
<p><span class="hl">NOTE </span><span class="hl">Le </span><em><strong><span class="hl">codespace</span></strong></em><span class="hl"> est utilisé par le profil, et il est spécifié par le </span><em><strong><span class="hl">FrameDefaults</span></strong>.</em></p>
<p><span class="hl">Voir ci-dessous</span></p></td>
</tr>
<tr class="odd">
<td>«cntd»</td>
<td><em><strong>FrameDefaults</strong></em></td>
<td><em>FrameDefaults</em></td>
<td>0:1</td>
<td>Ensemble de valeurs par défaut qu’il sera inutile de répéter pour chaque élément (un élément particulier garde toutefois la possibilité de définir ses propres valeurs, qui sont alors prioritaires sur celles du FrameDefaults).</td>
</tr>

<tr class="odd">
<td>«cntd»</td>
<td>prerequisites</td>
<td>VersionFrameRef</td>
<td>0:*</td>
<td>Références à d’autre VERSION FRAME dont dépend celle-ci (typiquement contenant des objets référencés par cette FRAME).</td>
</tr>

<tr class="odd">
<td>«cntd»</td>
<td><em><strong>content­ValidityConditions</strong></em></td>
<td><em>ValidityCondition</em></td>
<td>0:*</td>
<td>CONDITIONS DE VALIDITE partagées par les différents éléments contenus dans le CADRE.<span class="hl"> On utilisera uniquement le </span><em><strong><span class="hl">ValidBetween</span></strong></em><span class="hl"> comme indiqué en 6.9)</span></td>
</tr>
</tbody>
</table>

<div class="table-title">GeneralFrame</div>

| **Classifi­cation** | **Nom**       | **Type**        | **Cardinalité** | **Description**                       |
|---------------------|---------------|-----------------|-----------------|---------------------------------------|
| ::>                 | ::>           | *VersionFrame*  | ::>             | GENERAL FRAME hérite de VERSION FRAME |
|                     | ***members*** | *EntityInFrame* | 0:\*            | Contenu du GENERAL FRAME              |

<div class="table-title">VersionFrameDefaults – Element (objet inclus)</div>

| **Classifi­cation** | **Nom**                            | **Type**               |     | **Description**                                                                                  |
|---------------------|------------------------------------|------------------------|-----|--------------------------------------------------------------------------------------------------|
| «FK»                | ***Default­CodeSpaceRef***         | *CodeSpaceRef*         | 0:1 | Codespace par défaut (voir 7.3) qui sera utilisé pour tous les éléments qui ne le précisent pas. |
| «FK»                | ***Default­DataSourceRef***        | *DataSourceRef*        | 0:1 | Source de données par défaut (pour tous les éléments qui ne le précisent pas)                    |
| «FK»                | ***Default­ResponsibilitySetRef*** | *ResponsibilitySetRef* | 0:1 | RESPONSIBILITY SET par défaut (pour tous les éléments qui ne le précisent pas)                   |
|                     | ***DefaultLocale***                | *Locale*               | 0:1 | Valeur de LOCALE par défaut (pour tous les éléments qui ne le précisent pas)                     |
|                     | ***Default­LocationSystem***       | *xsd:normalizedString* | 0:1 | Système de localisation par défaut (pour tous les éléments qui ne le précisent pas)              |

<span class="hl">Dans le cadre du profil les distances et les longueurs sont par défaut
exprimées en mètres (*SystemOfUnits* ayant une valeur *SiMetres*) et les sommes d’argent en Euros.</span>

<div class="table-title">TypeOfFrame – Élément</div>

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 19%" />
<col style="width: 12%" />
<col style="width: 41%" />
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
<td><em>TypeOfValueDataManagedObject</em></td>
<td><em>::>::></em></td>
<td><p>TYPE OF FRAME hérite de TYPE OF VALUE.</p>
<p><span class="hl">L'Id est imposé à NETEX_</span><span class="hl"> </span><span class="hl">RESEAU</span></p></td>
</tr>


<tr class="even">
<td>«cntd»</td>
<td><em><strong>classes</strong></em></td>
<td><em>ClassInContextRef</em></td>
<td>0:*</td>
<td><p>Liste des classes pouvant être contenues dans ce TYPE OF FRAME.</p>
</td>
</tr>
</tbody>
</table>

Chaque partie du profil France décrit les frames associées et la valeur spécifique du type de Frame à utiliser, et 
le chapitre 7.4 du présent document rappelle les différentes valeurs.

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

## TypeOfFrame : types spécifiques 


Le présent profil utilise des valeurs précises de *TypeOfFrame* pour spécifier le contenu de chaque fichier : 
- accessibility.xml : TypeOfFrame NETEX_ACCESSIBILITY, décrit dans la partie accessibilité du profil
- network.xml : TypeOfFrame NETEX_RESEAU décrit dans la partie "Description du réseau" du profil
- stop.xml : TypeOfFrame NETEX_ARRET, décrit dans la partie "Description des arrêts" du profil
- line_xyz.xml : TypeOfFrame NETEX_LIGNE et NETEX_LIGNE_STRUCTURE dans la partie "Description des réseaux" et NETEX_HORAIRE dans la partie Horaires du profil
- fare.xml : TypeOfFrame NETEX_TARIF dans la partie Tarifs du profil
- parking.xml : À venir dans la partie Parking du profil
- poi.xml : TypeOfFrame NETEX_POI, décrit dans la partie Éléments Communs du profil
- resource.xml : TypeOfFrame NETEX_FRANCE, NETEX_COMMUN et NETEX_CALENDRIER décrits dans la partie Éléments Communs du profil

Attention : les identifiants sont construits selon les recommandations du présent profil. Par exemple, `NETEX_LIGNE` sera présent dans un fichier
avec la valeur complète `FR:TypeOfFrame:NETEX_LIGNE:`.

Le fichier `resource.xml` contient une CompositeFrame de type `NETEX_FRANCE`, elle-même composée de :
- Une GeneralFrame de type `NETEX_COMMUN`
- Une GeneralFrame de type `NETEX_CALENDRIER`
Les objets de premiers niveaux possibles dans ces frames sont indiqués dans les exemples XML ci-dessous sous forme de commentaires.

Le fichier `poi.xml` contient une GeneralFrame de type `NETEX_POI`.

Voici un exemple de cadre du fichier `resource.xml` :

```xml
<?xml version="1.0" encoding="utf-8"?>
<PublicationDelivery xmlns="http://www.netex.org.uk/netex" version="2.0:FR-NETEX-2.4">
  <PublicationTimestamp>2023-01-01T00:00:00.0Z</PublicationTimestamp>
  <ParticipantRef>Exemple</ParticipantRef>
  <dataObjects>
    <CompositeFrame id="exemple:CompositeFrame:NETEX_FRANCE-1:LOC" version="2.0:FR-NETEX-2.4">
      <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_FRANCE:" />
      <frames>
        <GeneralFrame id="exemple:GeneralFrame:NETEX_COMMUN-1:LOC" version="2.0:FR-NETEX-2.4">
          <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_COMMUN:" />
          <members>
            <!--
              VALIDITY CONDITION (AVAILABILITY CONDITION et VALIDITY TRIGGER)
              ALTERNATIVE NAME
              NOTICE
              NOTICE ASSIGNMENT
              RESPONSIBILITY ROLE ASSIGNMENT
              ORGANISATION
              POINT PROJECTION
              ZONE PROJECTION
              TYPE OF VALUE spécifiques
              DATA SOURCE
              SITE CONNECTION
              VEHICLE TYPE
              CONNECTION 
              JOURNEY INTERCHANGE
              DEFAULT CONNECTION
              BOOKING ARRANGEMENT
              SERVICE FACILITY SET
              -->
          </members>
        </GeneralFrame>
        <GeneralFrame id="exemple:GeneralFrame:NETEX_CALENDRIER-1:LOC" version="2.0:FR-NETEX-2.4">
          <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_CALENDRIER:" />
          <members>
            <!--
              DAY TYPE
              OPERATING PERIOD
              SERVICE CALENDAR
              DAY TYPE ASSIGNMENT
              -->
          </members>
        </GeneralFrame>
      </frames>
    </CompositeFrame>
  </dataObjects>
</PublicationDelivery>
```

Voici un exemple de cadre du fichier `poi.xml` :

```xml
<?xml version="1.0" encoding="utf-8"?>
<PublicationDelivery xmlns="http://www.netex.org.uk/netex" version="2.0:FR-NETEX-2.4">
  <PublicationTimestamp>2023-01-01T00:00:00.0Z</PublicationTimestamp>
  <ParticipantRef>Exemple</ParticipantRef>
  <dataObjects>
    <GeneralFrame id="exemple:GeneralFrame:NETEX_POI-1:LOC" version="2.0:FR-NETEX-2.4">
      <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_POI:" />
      <members>
        <!--
          POINT OF INTEREST
          POINT OF INTEREST CLASSIFICATION
          POINT OF INTEREST ENTRANCE
          -->
      </members>
    </GeneralFrame>
  </dataObjects>
</PublicationDelivery>
```

 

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

