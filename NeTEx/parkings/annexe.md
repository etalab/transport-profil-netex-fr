# Traçabilité avec les éléments d’entrée

Cette annexe fournit une liste des éléments attendus dans le cadre de la réglementation, 
ainsi que leur correspondance dans le profil France de NeTEx.

## Tableau de correspondance

<table class="mapping">
<thead>
<tr class="header">
<th><strong>Nom</strong></th>
<th><strong>Type</strong></th>
<th><strong>Description</strong></th>
<th><strong>Exemple</strong></th>
<th><strong>Propriétés</strong></th>
<th><strong>Profil NeTEx</strong></th>
<th><strong>commentaire</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>id</td>
<td>chaine de caractères</td>
<td>L’identifiant unique du parking, délivré par le Point d’accès
national. INSEE-P-xxx où INSEE est le code INSEE de la commune et xxx
est le numéro d’ordre sur 3 chiffres.</td>
<td class="red">75105-P-076</td>
<td>Valeur obligatoire, Motif : ^([013-9]\d|2[AB1-9])\d{3}-P-\d{3}$</td>
<td>Parking.Id</td>
<td>Codification harmonisée<br />
<strong>FR:75105:Parking:076:Qpark</strong></td>
</tr>
<tr class="even">
<td>nom</td>
<td>chaine de caractères</td>
<td>Nom du parking, ou nom donné dans son utilisation quotidienne en
majuscules et sans accents. Recommandation : inutile de répéter le mot
parking et ne pas dépasser les 64 caractères.</td>
<td class="red">PATRIARCHES</td>
<td>Valeur obligatoire</td>
<td>Parking.Name</td>
<td>Héritage DataManagedObject</td>
</tr>
<tr class="odd">
<td>num_siret_proprietaire</td>
<td>chaine de caractères</td>
<td>Numéro SIRET de la société ou de la collectivité propriétaire de
l’ouvrage (14 chiffres).</td>
<td class="red">21750001600019</td>
<td>Valeur obligatoire, Motif : ^\d{14}$</td>
<td>Organisation.CompanyNumber<br />
+ ResponsibilityRoleAssignment avec
StakeholderRoleType=entityLegalOwnership</td>
<td>Organisation.ResponsibilitySetRef pour pointer l'affectaion de
rôle</td>
</tr>
<tr class="even">
<td class="red">Propriétaire</td>
<td class="red">chaine de caractères</td>
<td class="red">Nom du propriétaire du parc de stationnement</td>
<td class="red">Ville de Paris</td>
<td class="red">Valeur optionnelle</td>
<td>Organisation.Name<br />
+ ResponsibilityRoleAssignment avec
StakeholderRoleType=entityLegalOwnership</td>
<td>Organisation.ResponsibilitySetRef pour pointer l'affectaion de
rôle</td>
</tr>
<tr class="odd">
<td>num_siret_exploitant</td>
<td>chaine de caractères</td>
<td>Numéro SIRET de la société ou de la collectivité chargée de la
gestion de l’ouvrage (14 chiffres).</td>
<td class="red">50472714000056</td>
<td>Valeur obligatoire, Motif : ^\d{14}$</td>
<td>Parking.OrganisationRef +<br />
Organisation.CompanyNumber (+name, description, contact, etc.)</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">Exploitant</td>
<td class="red">chaine de caractères</td>
<td class="red">Nom du gestionnaire qui exploite le parc de
stationnement</td>
<td class="red">INDIGO INFRA</td>
<td class="red">Valeur optionnelle</td>
<td>Parking.OrganisationRef +<br />
Organisation.Name</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">Enseigne</td>
<td class="red">chaine de caractères</td>
<td class="red">Nom de la marque affichée à l'entrée du parc de
stationnement</td>
<td class="red">INDIGO</td>
<td class="red">Valeur optionnelle</td>
<td>Parking.BrandingRef +<br />
Branding.Name</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">Logo</td>
<td class="red">image</td>
<td class="red">Logo de l'enseigne</td>
<td class="red"> </td>
<td class="red">Valeur optionnelle</td>
<td>Parking.BrandingRef +<br />
Branding.Image (URL)</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">Couleur</td>
<td class="red">chaine de caractères</td>
<td class="yellow-cell"></td>
<td class="yellow-cell"></td>
<td>Valeur optionnelle</td>
<td>Parking.BrandingRef +<br />
Branding.TextColour</td>
<td>On peut aussi le rendre spécifique au Parking plutôt qu'à la
marque</td>
</tr>
<tr class="even">
<td>insee</td>
<td>chaine de caractères</td>
<td>Le code INSEE de la commune où le parking est localisé.</td>
<td class="red">75105</td>
<td>Valeur obligatoire, Motif : ^([013-9]\d|2[AB1-9])\d{3}$</td>
<td>Parking.PostalAddress.PostalRegion</td>
<td> </td>
</tr>
<tr class="odd">
<td>adresse</td>
<td>chaine de caractères</td>
<td>L’adresse de l’entrée principale du parking, suivi du code postal et
du nom de la Commune (séparé par des virgules). Nomenclature pour les
lieux proches des sorties d’autoroute ou de nationale : A11 Sortie 7 Le
Mans Nord. Nomenclature pour les zones rurales sans adresse :
“Croisement de route_1 - route_2” ou “Le long de route_X après le
passage à niveau”.</td>
<td class="red">42 ter rue Daubenton, 75005, Paris</td>
<td>Valeur optionnelle</td>
<td>Parking.PostalAddress.*</td>
<td> </td>
</tr>
<tr class="even">
<td>url</td>
<td>chaine de caractères</td>
<td>Une adresse URL (Uniform Resource Locator) pointant vers une
ressource disponible sur Internet où l’on peut obtenir d’autres
informations pertinente relatives aux horaires d’ouverture et fermeture
du parc, tarifs appliquées dans le parc, ressource disponible sur
Internet où l’on peut réserver en ligne la place de parking.</td>
<td
class="red">https://fr.parkindigo.com/parking/paris-75005/patriarches-75050300</td>
<td>Valeur optionnelle</td>
<td>Parking.infoLinks.infoLink</td>
<td> </td>
</tr>
<tr class="odd">
<td>type_usagers</td>
<td><span class="red">Liste</span> chaine de caractères</td>
<td class="red">Liste des types d'usagers autorisés dans le parc</td>
<td class="red">tous</td>
<td>Valeur obligatoire, Valeurs autorisées : tous, abonnés<span
class="red">, amodiataires, clients horaires, parc relais, clients du
magasin…</span></td>
<td>Parking.ParkingType<br />
+TypeOfParkingRef pour ajouter des types hors énumération</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">type_vehicule</td>
<td class="yellow-cell"></td>
<td class="red">Liste des types de véhicules autorisés dans ce parc de
stationnement : voiture, poids lourd, autocar, deux-roues motorisé,
vélo, GPL, engin de déplacement personnel, autre.</td>
<td class="red">Voiture, GPL, Motos, Vélos</td>
<td class="red">Valeur obligatoire</td>
<td>Parking.ParkingVehicleTypes<br />
+vehicleTypes pour ajouter des types hors énumération</td>
<td>GPL est à mettre dans un VehicleType: VehicleType.FuelType (on peut
en prédéfinir une liste par défaut pour les cas déjà identifiés).</td>
</tr>
<tr class="odd">
<td>nb_places_voitures</td>
<td>nombre entier</td>
<td>Nombre total de places pour les voitures tout statut (PMR,
covoiturage, autopartage, voitures électriques).</td>
<td class="red">334</td>
<td>Valeur obligatoire</td>
<td>ParkingArea.TotalCapacity +
ParkingArea.ParkingPropertiesproperties.ParkingVehicleTypes avec le type
qui va bien</td>
<td> </td>
</tr>
<tr class="even">
<td>nb_pr</td>
<td>nombre entier</td>
<td>Nombre de places avec le tarif P+R.</td>
<td class="red">0</td>
<td>Valeur optionnelle</td>
<td>Parking.ParkingType pour l'info P+R Pour l'ensemble du Parking<br />
<br />
ParkingArea.TotalCapacity + ParkingArea.placeTypes (avec valeur
conventionelle « parkAndRide »)</td>
<td> </td>
</tr>
<tr class="odd">
<td>nb_pmr</td>
<td>nombre entier</td>
<td>Nombre total de places réservées aux personnes à mobilité
réduite.</td>
<td class="red">7</td>
<td>Valeur optionnelle</td>
<td>ParkingArea.TotalCapacity + ParkingArea.placeTypes (avec valeur
conventionelle) … complété par un AccessibilityAssesment</td>
<td> </td>
</tr>
<tr class="even">
<td>nb_voitures_electriques</td>
<td>nombre entier</td>
<td>Nombre total de places réservées aux voitures électriques, disposant
d’une infrastructure de recharge opérationnelle.</td>
<td class="red">3</td>
<td>Valeur optionnelle</td>
<td>ParkingArea.NumberOfBaysWithRecharging</td>
<td>Est-ce que cela veut bien dire : "place équipée d'une borne de recharge" ?</td>
</tr>
<tr class="odd">
<td>nb_velo</td>
<td>nombre entier</td>
<td>Le nombre de vélos maximum pouvant y être rangés. Pour les
appuis-vélos qui permettent d’attacher deux vélos (e.g arceau) :
multiplier le nombre d’appuis par 2 (e.g. pour 5 arceaux = une capacité
de 10 places). Les râteliers permettent d’attacher 1 vélo.</td>
<td class="red">8</td>
<td>Valeur optionnelle</td>
<td>ParkingArea.TotalCapacity + ParkingArea.ParkingVehicleType
(pedalCycle, moped, etc.)</td>
<td> </td>
</tr>
<tr class="even">
<td>nb_2r_el</td>
<td>nombre entier</td>
<td>Nombre d’emplacements vélos ou deux roues motorisés disposant d’une
prise <span class="red">électrique</span> dédiée.</td>
<td class="red">0</td>
<td>Valeur optionnelle</td>
<td>ParkingArea.TotalCapacity + ParkingArea.ParkingVehicleType
(pedalCycle, moped, etc.) +
ParkingArea.NumberOfBaysWithRecharging</td>
<td> </td>
</tr>
<tr class="odd">
<td>nb_autopartage</td>
<td>nombre entier</td>
<td>Nombre total de places réservées aux voitures en autopartage.</td>
<td class="red">0</td>
<td>Valeur optionnelle</td>
<td>VehiclesharingParkingArea (spécialisation de ParkingArea)</td>
<td><p> </p>
<p>Peut aussi être exprimé au niveu de la place (Bay)</p></td>
</tr>
<tr class="even">
<td>nb_2_rm</td>
<td>nombre entier</td>
<td>Nombre total de places réservées aux motos et scooters.</td>
<td class="red">20</td>
<td>Valeur optionnelle</td>
<td>ParkingArea.TotalCapacity + ParkingArea.ParkingVehicleType
(pedalCycle, moped, etc.) …</td>
<td> </td>
</tr>
<tr class="odd">
<td>nb_covoit</td>
<td>nombre entier</td>
<td>Nombre total de places réservées au covoiturage.</td>
<td class="red">0</td>
<td>Valeur optionnelle</td>
<td>VehiclePoolingParkingArea (spécialisation de ParkingArea)</td>
<td><p> </p>
<p>Peut aussi être exprimé au niveu de la place (Bay)</p></td>
</tr>
<tr class="even">
<td class="red">nb_pl</td>
<td class="red">nombre entier</td>
<td class="red">Nombre total de places réservés aux poids lourds</td>
<td class="red">0</td>
<td class="red">Valeur optionnelle</td>
<td>ParkingArea.ParkingVehicleType = truk + TotalCapacity</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">nb_campingcar</td>
<td class="red">nombre entier</td>
<td class="red">Nombre total de places réservés aux autocaravanes
(camping cars)</td>
<td class="red">0</td>
<td class="red">Valeur optionnelle</td>
<td>ParkingArea.ParkingVehicleType = camperCar + TotalCapacity</td>
<td> </td>
</tr>
<tr class="even">
<td>hauteur_max</td>
<td>chaine de caractères</td>
<td>Hauteur maximale autorisée à la fois pour l’accès au parking et pour
le stationnement du véhicule, en centimètres. S’il n’y a pas de hauteur
maximale, il est possible de renseigner ce champs avec la valeur
N/A.</td>
<td class="red">190</td>
<td>Valeur obligatoire, Motif : ^(\d+|N/A)$</td>
<td>ParkingArea,MaximumHeight</td>
<td> </td>
</tr>
<tr class="odd">
<td>Xlong</td>
<td>nombre réel</td>
<td>La longitude en degrés décimaux (point comme séparateur décimal,
avec au moins 4 chiffres après le point décimal) de la localisation de
l’entrée <span class="red">principale véhicules</span> du lieu exprimée
dans le système de coordonnées WGS84.</td>
<td class="red">2.3508884</td>
<td>Valeur obligatoire, Valeur minimale : -180, Valeur maximale :
180</td>
<td>Parking, ParkingArea and Bay .location.longitude et +</td>
<td> </td>
</tr>
<tr class="even">
<td>Ylat</td>
<td>nombre réel</td>
<td>La latitude en degrés décimaux (point comme séparateur décimal, avec
au moins 4 chiffres après le point décimal) de la localisation de
l’entrée <span class="red">principale véhicules</span> du lieu exprimée
dans le système de coordonnées WGS84.</td>
<td class="red">48.8403437</td>
<td>Valeur obligatoire, Valeur minimale : -90, Valeur maximale : 90</td>
<td>Parking, ParkingArea and Bay .location.latitude et +</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">Xlong Ylat autres entrées véhicules</td>
<td class="red">nombre réel</td>
<td class="yellow-cell"></td>
<td class="red"> </td>
<td class="red">Valeur optionnelle</td>
<td>xxxEntrance.location …</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">Xlong Ylat sorties véhicules</td>
<td class="red">nombre réel</td>
<td class="yellow-cell"></td>
<td class="red"> </td>
<td class="red">Valeur optionnelle</td>
<td>xxxEntrance.location …</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">Xlong Ylat accès piétons</td>
<td class="red">nombre réel</td>
<td class="yellow-cell"></td>
<td class="red"> </td>
<td class="red">Valeur optionnelle</td>
<td>xxxEntrance.location …</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">horair_ouverture_visit</td>
<td class="red">Tableau</td>
<td class="red">Horaires durant lesquels les visiteurs (clients
horaires) peuvent entrer avec leurs véhicules</td>
<td class="red">Du lundi au vendredi : 07:00-20:00<br />
Samedi : 07:00-13:00<br />
Dimanche et jours fériés : Fermé</td>
<td class="red">Valeur obligatoire</td>
<td>Parking.AvaliabilityCondition</td>
<td>Fonctionne aussi sur les Parking area</td>
</tr>
<tr class="odd">
<td class="red">canaux_paiement</td>
<td class="red"><span class="red">Liste</span> chaine de caractères</td>
<td class="red">Liste des matériels permettant de payer le stationnement
effectué dans ce parc : caisse_manuelle/borne de
sortie/automate/internet/mobile/autre</td>
<td class="red">caisse_manuelle/borne de sortie/automate</td>
<td class="red">Valeur obligatoire</td>
<td>Parking.ParkingPaymentProcess</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">moyens_paiement</td>
<td class="red"><span class="red">Liste</span> chaine de caractères</td>
<td class="red">pièces/billets/CB/Visa/MasterCard/chèque/chèques
parking/carte à décompte (à débit)/cartes privatives/badge de
télépéage/autre</td>
<td class="red">pièces/CB/Visa/MasterCard/cartes privatives/badge de
télépéage</td>
<td class="red">Valeur obligatoire</td>
<td>Parking.PaymentMethods</td>
<td> </td>
</tr>
<tr class="odd">
<td class="red">réservation</td>
<td class="red">booléen</td>
<td class="red">Possibilité de réserver une place de stationnement à
l'avance</td>
<td class="red">oui</td>
<td class="red">Valeur optionnelle<br />
Oui / Non</td>
<td>Parking.ParkingReservations</td>
<td>reservationRequired<br />
reservationAllowed<br />
noReservations<br />
registrationRequired</td>
</tr>
<tr class="even">
<td class="red yellow-cell"><del>abonnement</del></td>
<td class="red yellow-cell"><del> </del></td>
<td class="red yellow-cell"><del>non obligatoire, comment s'abonner
?</del></td>
<td class="red yellow-cell"> </td>
<td class="red yellow-cell">Supprimé (redondant)</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td>gratuit</td>
<td>booléen</td>
<td class="red">Indique si le parc est toujours gratuit pour tous les
usagers</td>
<td class="red">Non</td>
<td>Valeur obligatoire</td>
<td><p>"Parking.ParkingPaymentProcess=""free""</p>
<p>ou encore</p>
<p>Parking.FreeParkingOutOfHours ou
Parking.ParkingPaymentProcess=free"</p></td>
<td><strong> </strong></td>
</tr>
<tr class="even">
<td>tarif_pmr</td>
<td>chaine de caractères</td>
<td>Type de tarif horaire pour les PMR.</td>
<td>-</td>
<td>Valeur optionnelle, Valeurs autorisées : gratuit, normal_payant,
tarif_special</td>
<td>ParkingTariff.ParkingUserType="registeredDisabled"<br />
<br />
Le type (colonne B) etant "chaine de caractère" on peut préciser les
choses dans une simple Notice associée au ParkingTariff</td>
<td>ParkingTariff doit référencer le ou les Parkings concernés</td>
</tr>
<tr class="odd">
<td>tarif_1h</td>
<td>nombre réel</td>
<td>Tarif à payer pour 1h de stationnement, en euros TTC (durée gratuite
comprise, le cas échéant).</td>
<td class="red">4,4</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td
class="salmon-cell">ParkingTariff.parkingChargeBands.ParkingChargeBand.MaximumStay
= 60 (PT60M ou PT1H en XML)<br />
et<br />
ParkingTariff.parkingChargeBands.ParkingChargeBand.prices.TimeIntervalPrice.Amount
= 4,4</td>
<td class="salmon-cell">Ensemble de ParkingChargeBand dans un
ParkingTariff<br />
<br />
<br />
Unité monétaire par défaut = Euro</td>
</tr>
<tr class="even">
<td>tarif_2h</td>
<td>nombre réel</td>
<td>Tarif à payer pour 2h de stationnement, en euros TTC (durée gratuite
comprise, le cas échéant).</td>
<td class="red">7,7</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td class="salmon-cell">idem avec MaximumStay = 2h et Amount = 7,7</td>
<td> </td>
</tr>
<tr class="odd">
<td>tarif_3h</td>
<td>nombre réel</td>
<td>Tarif à payer pour 3h de stationnement, en euros TTC (durée gratuite
comprise, le cas échéant).</td>
<td class="red">12,1</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td class="salmon-cell">idem avec MaximumStay = 3h et Amount = 12,1</td>
<td> </td>
</tr>
<tr class="even">
<td>tarif_4h</td>
<td>nombre réel</td>
<td>Tarif à payer pour 4h de stationnement, en euros TTC (durée gratuite
comprise, le cas échéant).</td>
<td class="red">16,5</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td class="salmon-cell">idem avec MaximumStay = 4h et Amount = 16,5</td>
<td> </td>
</tr>
<tr class="odd">
<td>tarif_24h</td>
<td>nombre réel</td>
<td>Tarif à payer pour 24h de stationnement, en euros TTC (durée
gratuite comprise, le cas échéant).</td>
<td class="red">39,6</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td class="salmon-cell">idem avec MaximumStay = 1j (P1D en XML) et
Amount = 39,6</td>
<td> </td>
</tr>
<tr class="even">
<td>abo_resident</td>
<td>nombre réel</td>
<td>Abonnement mensuel-type pour un résident de la zone, en euros TTC.
<del>En cas de changement de tarif, préciser le tarif moyen sur l’année
(prorata temporis).</del></td>
<td class="red">232</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td>Structure générique profil FR avec Fare table<br />
(voir exemple)<br />
<br />
UsageValidityPeriod. ValidityPeriodType =SeasonTiket<br />
UsageValidityPeriod.standardDuration =P1M<br />
<br />
et UserProfile .LocalResident= true</td>
<td> </td>
</tr>
<tr class="odd">
<td>abo_non_resident</td>
<td>nombre réel</td>
<td>Abonnement mensuel-type pour un non-résident de la zone, en euros
TTC. <del>En cas de changement de tarif, préciser le tarif moyen sur
l’année (prorata temporis).</del></td>
<td class="red">290</td>
<td>Valeur optionnelle, Valeur minimale : 0</td>
<td>idem</td>
<td> </td>
</tr>
<tr class="even">
<td>type_ouvrage</td>
<td>chaine de caractères</td>
<td>Précision sur le type de construction de l’équipement.</td>
<td class="red">souterrain</td>
<td>Valeur <span class="red">obligatoire</span>, Valeurs autorisées :
enclos_en_surface, <span class="red">souterrain seul, silo seul,
autre</span> ouvrage</td>
<td>Parking.ParkingLayout</td>
<td> </td>
</tr>
<tr class="odd">
<td>info</td>
<td>chaine de caractères</td>
<td>Faire remonter des informations ou commentaires, utiles pour un
usager du parking, si les champs précédents ne correspondent pas. Si
plusieurs informations sont renseignées, le séparateur est le
point-virgule. Par exemple : gratuité le samedi matin de 9h à 12h,
informations relatives aux services mis à disposition des usagers
(présence d’agents de sécurité 24h…).</td>
<td>Gratuité pour le marché le samedi matin</td>
<td>Valeur optionnelle</td>
<td>Parking.Description</td>
<td> </td>
</tr>
<tr class="even">
<td class="red">tarif-complet</td>
<td> </td>
<td class="red yellow-cell">Fournit le descriptif complet des
tarifs</td>
<td> </td>
<td class="red">Valeur optionnelle</td>
<td>FareTable … voir partie Tarif</td>
<td> </td>
</tr>
</tbody>
</table>
