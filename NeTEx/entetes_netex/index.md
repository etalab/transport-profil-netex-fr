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

 
