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

## Web service

### Partage des principes avec SIRI

L’accès au travers de Web Service est proposé par NeTEx. La structure de
ce Web Service est identique à celle proposée par la norme SIRI. Il
conviendra donc de se référer à la documentation SIRI (partie 2) pour
disposer d’une description détaillée de ce mode d’accès : le présent
chapitre ne traite que des éléments spécifiques à NeTEx et leur
personnalisation dans le cadre des profils de NeTEx.

De plus SIRI dispose déjà d’un profil (élaboré à l’origine par le STIF
et devenu profil national). Sauf précision contraire, l’ensemble des
éléments techniques du profil SIRI sont repris dans les profils NeTEx,
en particulier :

-   la supervision des connexions avec CheckStatus *(chapitre -
    **Vérification de la disponibilité des partenaires** du profil SIRI
    version France)*
-   la gestion des erreurs (*chapitre* - **Gestion des erreurs** *du
    profil SIRI France)*
-   la gestion de la sécurité et des communications *(voir profil SIRI
    France*)

Toutefois l’utilisation du mécanisme d’abonnement n’est pas retenue dans
le cadre des profils NeTEx (ce mécanisme ne prend tout son intérêt que
dans un contexte de forte variabilité de l’information, ce qui n’est pas
le cas pour les arrêts, le réseau et les horaires planifiés).

La figure ci-dessous présente le Web Service SOAP de NeTEx. Seuls les
points d’accès ***GetNetex*** et ***CheckStatus*** sont retenus dans la
cadre des profils NeTEx.

![image](media/image9.svg)
*Web service SOAP de NeTEx*

### Requête

La figure ci-dessous présente le point d’accès ***GetNetexService*** qui
permet de solliciter n’importe quel service NeTEx (à ce titre il permet
aussi la sollicitation du ***CheckStatus***, mais dans le cadre des
profils NeTEx et afin d’être cohérent avec le profil SIRI, le
***CheckStatus*** sera sollicité à partir de l’accès direct proposé dans
la WSDL. Seule la partie ***ServiceRequest*** est donc retenue pour le
profil.

![image](media/image10.svg)
*GetNeTexService - XSD*

<div class="table-title">SIRI/NeTEx ServiceRequest — Attributes</div>

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 28%" />
<col style="width: 7%" />
<col style="width: 14%" />
<col style="width: 39%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Classifi­cation</strong></th>
<th><em><strong>Nom</strong></em></th>
<th></th>
<th><strong>Type</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>ServiceRequestContext</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Propriétés générales de la requête.</td>
</tr>
<tr class="even">
<td><em>log</em></td>
<td><em><strong>RequestTimestamp</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>Datation de la requête</td>
</tr>
<tr class="odd">
<td rowspan="3"><em>End­point Prop­erties</em></td>
<td><em><strong>Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse à laquelle la réponse doit être retournée (retour à <em><strong>RequestorRef</strong></em> si non précisé).</td>
</tr>
<tr class="even">
<td><em><strong>RequestorRef</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>Participant­Code</em></td>
<td>Identifiant du demandeur</td>
</tr>
<tr class="odd">
<td><em><strong>MessageIdentifier</strong></em></td>
<td><p>0:1</p>
<p><strong><span class="hl">1 :1</span></strong></p></td>
<td><em>Message­Qualifier</em></td>
<td><p>Identifiant unique de la requête de souscription (utilisé dans la réponse).</p>
<p><span class="hl">Comme pour le profil SIRI, ce champ est obligatoire dans le cadre du profil NeTEx </span></p></td>
</tr>
<tr class="even">
<td><em>Payl­oad</em></td>
<td><em><strong>AbstractFunctionalServiceRequest</strong></em></td>
<td><strong>1:*</strong></td>
<td><em>+Structure</em></td>
<td>La ou les requête(s) elles-même</td>
</tr>
</tbody>
</table>

La partie ***Payload*** est de type
***AbstractFunctionalServiceRequest*** : dans le cas de NeTEx et du
présent profil, un mécanisme XML de “substitution group” permettra
d’utiliser un ***DataObjectRequestStructure*** (décrit plus bas) en tant
que ***Payload.***

La structure ***ServiceRequestContext*** est strictement compatible avec
celle du profil SIRI (la seule différence étant que le mode abonnement
n'est pas pris en charge).

<div class="table-title">ServiceRequestContext (issu du profil SIRI)</div>

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 2%" />
<col style="width: 24%" />
<col style="width: 6%" />
<col style="width: 16%" />
<col style="width: 37%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="4"><em><strong>ServiceRequestContext</strong></em></td>
<td><em>+Structure</em></td>
<td>Propriétés générales des requêtes.</td>
</tr>
<tr class="even">
<td><em>Server Endpoint Address</em></td>
<td colspan="2"><em><strong>CheckStatusAddress</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination du <em><strong>CheckStatus.</strong></em></td>
</tr>
<tr class="even">
<td><em>Client End­point Address</em></td>
<td colspan="2"><em><strong>StatusResponseAddress</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des réponses aux <em><strong>CheckStatus.</strong></em></td>
</tr>
<tr class="odd">
<td></td>
<td colspan="2"><em><strong>ConsumerAddress</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des données.</td>
</tr>
<tr class="even">
<td><em>Location</em></td>
<td><em>a</em></td>
<td><em><strong>WgsDecimalDegrees</strong></em></td>
<td>0:1</td>
<td><em>EmptyType</em></td>
<td>Les coordonnées géospatiales sont exprimées en latitude et longitude WGS84, en degrés décimaux d'arc.</td>
</tr>
<tr class="odd">
<td></td>
<td><em>b</em></td>
<td><em><strong>GmlCoordinateFormat</strong></em></td>
<td></td>
<td><em>srsNameType</em></td>
<td><p>Nom du référentiel (GML) de localisation utilisé</p>
<p><span class="hl">Les deux formats (WGS 84 systèmatique et générique GML) sont autorisés. (</span><em><u><span class="hl">note</span></u></em><span class="hl"> : il existe de nombreux outils libres permettant de convertir les coordonnées d’un référentiel à l’autre).</span></p></td>
</tr>
<tr class="even">
<td rowspan="2"><em>Temporal Span</em></td>
<td colspan="2"><em><strong>DataHorizon</strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Durée maximale de l’horizon de données des requêtes.</td>
</tr>
<tr class="odd">
<td colspan="2"><em><strong>RequestTimeout</strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Délai à partir duquel on peut considérer qu’une requête ne sera plus traitée (par défaut 1 minute).</td>
</tr>
<tr class="even">
<td rowspan="3"><em>Delivery Method</em></td>
<td colspan="2"><em><strong>DeliveryMethod</strong></em></td>
<td>0:1</td>
<td><em>fetch | direct</em></td>
<td><p>Delivery pattern</p>
<p><span class="hl">Abonnement à une phase (voir en début de document) uniquement : donc </span><em><span class="hl">direct</span>.</em></p></td>
</tr>
<tr class="odd">
<td colspan="2"><em><strong>MultipartDespatch</strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><span class="hl">Autorisation de segmentation des messages : </span><strong><span class="hl">Non</span></strong><span class="hl"> dans le profil</span>.</td>
</tr>
<tr class="even">
<td colspan="2"><em><strong>ConfirmReceipt</strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><span class="hl">Confirmation des réceptions: </span><strong><span class="hl">Non</span></strong> <span class="hl">dans le profil</span>.</td>
</tr>
</tbody>
</table>

La requête à proprement parler est décrite ci-dessous. Elle est
essentiellement constituée d’un ***NetworkFrameTopic*** (la requête) et
d’une ***Policy*** (règles à appliquer pour la contraction de la
réponse).

![image](media/image11.svg)
*DataObjectRequest- XSD*

<div class="table-title">NetworkFrameTopic – Element</div>

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 18%" />
<col style="width: 14%" />
<col style="width: 11%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="2"><strong>Classifi­cation</strong></td>
<td><strong>Nom</strong></td>
<td><strong>Type</strong></td>
<td></td>
<td><strong>Description</strong></td>
</tr>
<tr class="odd">
<td colspan="2"><em>TopicGroup</em></td>
<td><em><strong>sources</strong></em></td>
<td><em>DataSource</em></td>
<td>0:*</td>
<td>Ce filtre permet de limiter la réponse à des données produites par une ou plusieurs sources de données spécifiées.</td>
</tr>
<tr class="even">
<td><em>Object Request Topic</em></td>
<td><em>Topic Temporal Scope (choice)</em></td>
<td><em><strong>Current</strong></em></td>
<td><em>EmptyType</em></td>
<td>1:1 (inside a choice)</td>
<td>Ce filtre permet de ne demander que la version courante des données (excluant donc les anciennes ou futures versions).</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td><em><strong>ChangedSince</strong></em></td>
<td><em>dateTime</em></td>
<td>1:1 (inside a choice)</td>
<td>Permet de demander l’ensemble des données qui ont été modifiées depuis une date donnée.</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><em><strong>CurrentAt</strong></em></td>
<td><em>dateTime</em></td>
<td>1:1 (inside a choice)</td>
<td>Ce filtre permet de ne demander que la version des données dans l’état où elles étaient à une date donnée.</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td><em><strong>TypeOfFrameRef</strong></em></td>
<td><em>TypeOfFrame­RefStructure</em></td>
<td>0:1</td>
<td><p>Permet de ne consulter que les données d’un type de cadre de version spécifique.</p>
<p><span class="hl">S’il est utilisé, ce champ ne peut valoir que </span><strong><span class="hl">NETEX_COMMUN, NETEX_ARRET, NETEX_RESEAU, NETEX_HORAIRE, NETEX_CALENDRIER, NETEX_TARIF, NETEX_FRANCE </span></strong><em><span class="hl">(correspondant à tous les types de CADRE définis par les profils)</span></em></p></td>
</tr>
<tr class="even">
<td rowspan="2"><em>Topic Frame Scope</em></td>
<td rowspan="2"><em>Choice</em></td>
<td><em><strong>VersionFrameRef</strong></em></td>
<td><em>VersionFrame­RefStructure</em></td>
<td>1:* (inside a choice)</td>
<td>Permets de ne consulter que les données d’un cadre de version spécifique.</td>
</tr>
<tr class="odd">
<td><em><strong>NetworkFilter­ByValue</strong></em></td>
<td><em>NetworkFilter­ByValueStructure</em></td>
<td>1:1 (inside a choice)</td>
<td>Filtres additionnels pour la sélection (voir plus bas).</td>
</tr>
</tbody>
</table>

<div class="table-title">NetworkFilterByValue – Element</div>

| **Classifi­cation**       | **Nom**                 | **Type**               |      | **Description**                                                                                                                                         |
|---------------------------|-------------------------|------------------------|------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Object By Value           | ***BoundingBox***       | *BoundingBoxStructure* | 0:\* | Ce filtre permet de ne demander que les données à l’intérieur d’un périmètre géographique spécifié.                                                     |
|                           | ***object­References*** | *VersionOfObjectRef*   | 0:\* | Permet de spécifier l’identifiant de l’objet recherché. Si l’identifiant n’est pas précisé, tous les objets de la classe correspondante sont retournés. |
| *Network Filter By Value* | ***NetworkRef***        | *NetworkRefStructure*  | 0:1  | Permets de n’obtenir que les objets d’un réseau (NETWORK) <span class="hl">ou d’un groupe de lignes (GROUP OF LINES)</span> spécifique.                |

<div class="table-title">FrameRequestPolicy – Element</div>

| **Classifi­cation**          | **Nom**                       | **Type**      |     | **Description**                                                                                                               |
|------------------------------|-------------------------------|---------------|-----|-------------------------------------------------------------------------------------------------------------------------------|
| *AbstractRequestPolicyGroup* | ***MaximumNumberOfElements*** | *xsd:integer* | 0:1 | Nombre maximal d’objets à retourner dans la réponse.                                                                          |
|                              | ***IncludeDeleted***          | *xsd:boolean* | 0:1 | Indique qu’il faut aussi transmettre les indications d’objets supprimés (arrêt qui n’est plus utilisé, etc.) dans la réponse. |

### Réponse

La réponse retournée est très simple : naturellement, en cohérence avec
la requête, seul le ***ServiceDelivery*** de la réponse sera utilisé.

![image](media/image12.svg)
*GetNeTexServiceResponse - XSD*

<div class="table-title">ServiceDelivery (issu du profil SIRI) — Attributes</div>

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 3%" />
<col style="width: 18%" />
<col style="width: 6%" />
<col style="width: 12%" />
<col style="width: 47%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="3"><em><strong>ServiceDelivery</strong></em></th>
<th></th>
<th><em>+Structure</em></th>
<th>Réponse du producteur au consommateur pour fournir les données utiles. Répond à une requête directe ou à un abonnement de manière asynchrone.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td colspan="2"><em><strong>Response­Timestamp</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>Date et heure de production de la réponse.</td>
</tr>
<tr class="even">
<td><em>End­­poi­nt prop­ert­ies</em></td>
<td colspan="2"><em><strong>ResponseMessage­Identifier</strong></em></td>
<td>0:1</td>
<td><em>Message­Qualifier</em></td>
<td>Identifiant du message de réponse</td>
</tr>
<tr class="odd">
<td></td>
<td colspan="2"><em><strong>RequestMessageRef</strong></em></td>
<td><p>0:1</p>
<p><strong><span class="hl">1:1</span></strong></p></td>
<td><em>->Message­Qualifier</em></td>
<td><p>Référence de la requête.</p>
<p><span class="hl">Obligatoire, en cohérence avec le profil SIRI</span></p></td>
</tr>
<tr class="even">
<td rowspan="2"><em>Stat­us</em></td>
<td colspan="2"><em><strong>Status</strong></em></td>
<td><p>0:1</p>
<p><strong><span class="hl">1:1</span></strong></p></td>
<td><em>xsd:boolean</em></td>
<td>Indique si la requête a pu être traitée avec succès ou non.</td>
</tr>
<tr class="odd">
<td colspan="2"><em><strong>ErrorCondition</strong></em></td>
<td>0:1</td>
<td><em>See below</em></td>
<td><p>Signalement d’erreur (voir le paragraphe sur la gestion des erreurs).</p>
<p><span class="hl">Voir le profil SIRI pour le détail de la gestion des erreurs. Le détail des erreurs est porté par le DataObjectDelivery décrit plus bas (voir profil SIRI chapitre </span><em><strong><span class="hl">Gestion des Erreurs</span></strong></em><span class="hl">)</span>.</p></td>
</tr>
<tr class="odd">
<td><em>Payload</em></td>
<td colspan="2"><em>Concrete SIRI Service:</em></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><em>a</em></td>
<td><em><strong>DataObject­Delivery</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Corps de la réponse (voir DataObjectDelivery ci-dessous).</td>
</tr>
</tbody>
</table>

![image](media/image13.svg)
*ServiceDelivery - XSD*

<div class="table-title">DataObjectDelivery (issu du profil SIRI) — Attributes</div>

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 11%" />
<col style="width: 11%" />
<col style="width: 8%" />
<col style="width: 15%" />
<col style="width: 42%" />
</colgroup>
<tbody>
<tr class="odd">
<td colspan="4"><em><strong>DataObjectDelivery</strong></em></td>
<td><em>+Structure</em></td>
<td>Qualificateur des réponses.</td>
</tr>
<tr class="even">
<td><em>Log</em></td>
<td colspan="2"><em><strong>ResponseTimestamp</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date de création de ce statut de réponse.</td>
</tr>
<tr class="odd">
<td><em>Choice</em></td>
<td colspan="2"><em><strong>RequestMessageRef</strong></em></td>
<td><p>0:1</p>
<p><strong><span class="hl">1:1</span></strong></p></td>
<td><em>Message­Qualifier</em></td>
<td>Référence de la requête.</td>
</tr>
<tr class="odd">
<td><em>Pay­load</em></td>
<td colspan="2"><em><strong>Status</strong></em></td>
<td><p>0:1</p>
<p><strong><span class="hl">1:1</span></strong></p></td>
<td><em>xsd:boolean</em></td>
<td>Indique si la requête a été traitée normalement ou pas.</td>
</tr>
<tr class="even">
<td></td>
<td colspan="2"><em><strong>Error</strong></em>­<em><strong>Condition</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Signalement d’erreur <span class="hl">(voir profil SIRI, chapitre </span><em><strong><span class="hl">Gestion des Erreurs</span></strong></em>).</td>
</tr>
<tr class="odd">
<td><em>Info</em></td>
<td colspan="2"><em><strong>ValidUntil</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date de validité maximale de la réponse.</td>
</tr>
<tr class="even">
<td></td>
<td colspan="2"><em><strong>ShortestPossibleCycle</strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration</em>­<em>Type</em></td>
<td>Intervalle minimal de mise à jour de la donnée.</td>
</tr>
<tr class="odd">
<td></td>
<td colspan="2"><em><strong>dataObjects</strong></em></td>
<td>0:*</td>
<td><em>VersionFrame</em></td>
<td>Données échangées dans un contexte de CADRE DE VERSION (voir 7.1).</td>
</tr>

</tbody>
</table>

![image](media/image14.svg)
*GetNeTexServiceResponse - XSD*


## Description des Frames