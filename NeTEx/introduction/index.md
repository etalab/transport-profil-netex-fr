# Avant-propos et introduction

## Avant-propos

L’harmonisation des pratiques dans l’échange des données relatives aux
offres de mobilité est essentielle :

- pour l’usager, aux fins d’une présentation homogène et compréhensible de
l’offre de transport et de l’engagement sous-jacent des organisateurs
(autorités organisatrices et opérateurs de transports) ;

- pour les autorités organisatrices, de manière à fédérer des informations 
homogènes venant de chacun des opérateurs de transport qui travaillent pour elles.
L’harmonisation des échanges, et en particulier le présent profil,
pourra le cas échéant être imposée par voie contractuelle. Cette
homogénéité des formats d’information permet d’envisager la mise en
place de systèmes d’information multimodaux, produisant une information
globale de l’offre de transports sur un secteur donné, et garantir le
fonctionnement des services d’information, en particulier des
calculateurs d’itinéraires, et la cohérence des résultats, que ces
services soient directement intégrés dans ces systèmes d’information
multimodaux ou qu’ils puisent leurs informations sur des bases de
données réparties ;

- pour les opérateurs, qui pourront utiliser ce profil comme format d’échange pour
leurs systèmes de planification, les systèmes d’aide à l’exploitation,
leurs systèmes billettiques et leurs systèmes d’information voyageur
(information planifiée et information temps réel) ;

- pour les industriels et développeurs pour pérenniser et fiabiliser leurs
investissements sur les formats d’échanges implémentés par les systèmes
qu’ils réalisent, tout en limitant fortement l’effort de spécification
lié aux formats d’échange.

Ce profil est le fruit de la collaboration entre les différents
partenaires des autorités organisatrices de transports, opérateurs,
industriels, développeurs de solutions et de systèmes informatiques, et
associations d'usagers ayant pour objet l’aide à l’exploitation du
transport public et l’information des voyageurs. 

Il a pour objet de présenter le profil d’échange français de NeTEx : "format de
référence pour l'échange de données théoriques des réseaux de transport en commun" 
(issu des travaux *NeTEx* et *Transmodel* côté CEN) qui aujourd’hui fait consensus 
dans les groupes de normalisation suivants :
- CN03, Commission Nationale de normalisation pour le transport public ;
- GT7, Groupe de travail dédié à l'information voyageur et à l'exploitation des services de mobilité ; 
- GT9, Groupe de travail dédié aux données de stationnement.

Ce profil a été validé et publié comme suit : 
- travaux de révision : 2025-2026
- date de validation en CN03 : 12 mars 2027
- date de publication : 15 mars 2027

## Introduction

NeTEx (CEN/TS 16614 series) propose un format et des
services d'échange de données de description de l'offre de transport
planifiée, basé sur Transmodel (EN 12896 series) et l’ancienne norme IFOPT (EN
28701). NeTEx permet non seulement d'assurer les échanges pour les
systèmes d'information voyageur mais traite aussi l’ensemble des
concepts nécessaires en entrée et sortie des systèmes de planification
de l'offre (graphiquage, etc.) et des SAE (Systèmes d’Aide à
l’Exploitation).

NeTEx se décompose en six parties:

-   Partie 1 : topologie des réseaux (les réseaux, les lignes, les
    parcours commerciaux les missions commerciales, les arrêts et lieux
    d’arrêts, les correspondances et les éléments géographiques en se
    limitant au strict minimum pour l’information voyageur)

-   Partie 2 : horaires théoriques (les courses commerciales, les heures
    de passage graphiquées, les jours types associés ainsi que les
    versions des horaires)

-   Partie 3 : information tarifaire (uniquement à vocation
    d’information voyageur)

-   Partie 4 : profil européen pour l'information voyageur (EPIP)

-   Partie 5 : modes alternatifs d'opération (les véhicules partagés en libre service, les courses partagées, etc.)

-   Partie 6 : profil européen pour l'information voyageur en lien avec l'accessibilité (EPIAP)

NeTEx a été développé dans le cadre du CEN/TC278/WG3/SG9 piloté par la
France. Les premières publications de NeTEx datent de 2014 et les plus récentes de mars 2026.

Il faut noter que NeTEx a été l'occasion de renforcer les liens du
CEN/TC278/WG3 avec le secteur ferroviaire, en particulier grâce à la
participation de l'ERA (Agence Européen du Rail, qui a intégré NeTEx
dans la directive Européenne 454/2011 TAP-TSI) et de l'UIC (Union
Internationale des Chemins de fer).

Les normes, dans leur définition même, sont des « documents établis par
consensus ». Celles du CEN/TC278 sont, de plus, établies à un niveau
européen, en prenant donc en compte des exigences qui dépassent souvent
le périmètre national.

Il en résulte des normes qui sont relativement volumineuses et dont le
périmètre dépasse souvent largement les besoins d'une utilisation
donnée. Ainsi, à titre d'exemple, SIRI propose toute une série d'options
ou de mécanismes dont la vocation est d'assurer la compatibilité avec
les systèmes développés en Allemagne dans le contexte des VDV 453/454.
De même, SIRI propose des services dédiés à la gestion des
correspondances garanties, services qui, s'ils sont dès aujourd'hui
pertinents en Suisse ou en Allemagne, sont pratiquement inexistants en
France.

De plus, un certain nombre de spécificités locales ou nationales peuvent
amener à préciser l'usage ou la codification qui sera utilisée pour
certaines informations. Par exemple, les Britanniques disposant d'un
référentiel national d'identification des points d'arrêts (NaPTAN), ils
imposeront naturellement que cette codification soit utilisée dans les
échanges SIRI, ce que ne feront pas les autres pays européens.

Enfin, certains éléments proposés par ces normes sont facultatifs et il
convient, lors d'une implémentation, de décider si ces éléments seront
ou non implémentés.

L'utilisation des normes liées à l'implémentation de l'interopérabilité
pour le transport en commun passe donc systématiquement par la
définition d'un profil (local agreement, en anglais). Concrètement, le
profil est un document complémentaire à la norme et qui en précise les
règles de mise en œuvre dans un contexte donné. Le profil contient donc
des informations comme :

-   détail des services utilisés,

-   détails des objets utilisés dans un échange,

-   précisions sur les options proposées par la norme,

-   précision sur les éléments facultatifs,

-   précision sur les codifications à utiliser,

-   etc.

Ce document présente le profil France de NeTEx, tel que défini par le 
Groupe de Travail dédié à l'information voyageur et à l'exploitation 
des services de mobilité (GT7) au sein de la Commission Nationale 
de normalisation pour le transport public (CN03).
La partie sectorielle dédiée aux Parkings est pilotée par le Groupe de 
Travail dédié aux données de stationnement (GT9) au sein de la même 
Commission Nationale de normalisation pour le transport public (CN03), 
avec le soutien du GT7 pour les articulations avec les autres 
parties du profil France de NeTEx.

Le profil France de NeTEx s'articule en plusieurs parties métiers, 
qui sont toutes complémentaires les unes aux autres.
Ces parties doivent être donc considérées comme un tout uniforme
pour l'échange de données théoriques de transport au profil France de NeTEx.
Les parties métiers du profil France sont : 

- Éléments communs,
- Topologie,
- Offre,
- Horaires
- Accessibilité,
- Tarifs,
- Modes alternatifs d'opération,
- Parkings.

Le profil France a pour objectif de décrire et de structurer
précisément les éléments nécessaires à une bonne information voyageur
de façon à :

-   à pouvoir les présenter d’une manière homogène et compréhensible à
    l’usager des transports publics sur des supports différents (papier
    ou Internet),

-   à pouvoir les échanger entre systèmes d’information (systèmes
    d’information voyageurs et systèmes d’information multimodale,
    systèmes d’aide à l’exploitation, systèmes de planification,
    systèmes billettiques, etc.),

-   faciliter l'ouverture des données de mobilité et leur publication homogène
    sur le Point d'Accès National (transport.data.gouv.fr).

**NOTE IMPORTANTE** Ce document étant un profil d'échange de NeTEx, il
ne se substitue en aucun cas à NeTEx, et un minimum de connaissance de
NeTEx sera nécessaire à sa bonne compréhension.

**NOTE IMPORTANTE** : Le profil France est un sous-ensemble de la norme NeTEx 
et ne possède pas de schéma XML (XSD) dédié. Pour toute validation de fichiers, 
se référer à la XSD de NeTEx dans sa version v2.0 disponible sur [GitHub](https://github.com/NeTEx-CEN/NeTEx/releases/tag/v2.0).