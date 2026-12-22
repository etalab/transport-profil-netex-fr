# Exemples

Les exemples présentés dans cette annexe sont également disponibles
dans le répertoire [GitHub du profil France](https://github.com/etalab/transport-profil-netex-fr)
pour en faciliter l'usage.

## Exemple minimal

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<PublicationDelivery xmlns="http://www.netex.org.uk/netex" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.netex.org.uk/netex file:///C:/Data/Clients/Ministere/SIRI/NeTEx/New%20Modes/PT%200303/XSD/1.2.2r/xsd/NeTEx_publication.xsd" version="2.5">
  <!--- =============== ENTETE =========== -->
  <PublicationTimestamp>2019-06-12T09:30:47.0Z</PublicationTimestamp>
  <ParticipantRef>AURIGE001</ParticipantRef>
  <!-- ========== DONNEES =========== -->
  <dataObjects>
    <!-- =========================================== -->
    <!-- CompositeFrame.de type NETEX_FRANCE -->
    <CompositeFrame version="1" created="2019-06-12T09:30:47.0Z" id="FR:CompositeFrame:myFrame01:LOC">
      <frames>
        <!-- =========================================== -->
        <!-- Frame NETEX_TARIF -->
        <GeneralFrame version="001" id="FR:TypeOfFrame:NETEX_PARKING-Example1:LOC">
          <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_PARKING">version="2.01:FR-NETEX_PARKING-1.0"</TypeOfFrameRef>
          <members modificationSet="all">
            <!-- ======================================================================================================== -->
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
              <parkingAreas>
                <ParkingArea id="FR:ParkingArea:76-1:Qpark" version="any">
                  <MaximumHeight>190</MaximumHeight>
                  <TotalCapacity>334</TotalCapacity>
                </ParkingArea>
              </parkingAreas>
              <vehicleEntrances>
                <ParkingEntranceForVehicles id="FR:ParkingEntranceForVehicles:1:Qpark" version="any">
                  <Centroid>
                    <Location>
                      <Longitude>2.3508884</Longitude>
                      <Latitude>48.8403437</Latitude>
                    </Location>
                  </Centroid>
                </ParkingEntranceForVehicles>
              </vehicleEntrances>
            </Parking>
            <!-- ========================================================================== -->
            <GeneralOrganisation version="any" id="FR:Organsation:75:">
              <CompanyNumber>21750001600019</CompanyNumber>
              <!--Ville de Paris-->
            </GeneralOrganisation>
            <GeneralOrganisation id="FR:Organsation:AB74:LOC" version="any">
              <CompanyNumber>50472714000056</CompanyNumber>
              <!--INDIGO -->
            </GeneralOrganisation>
            <ResponsibilitySet id="FR:ResponsibilitySet:0123:LOC" version="any">
              <roles>
                <ResponsibilityRoleAssignment version="any" id="FR:ResponsibilityRoleAssignment:01:LOC">
                  <StakeholderRoleType>EntityLegalOwnership</StakeholderRoleType>
                  <ResponsibleOrganisationRef ref="FR:Organsation:75:"/>
                </ResponsibilityRoleAssignment>
                <ResponsibilityRoleAssignment version="any" id="FR:ResponsibilityRoleAssignment:02:LOC">
                  <StakeholderRoleType>Operation</StakeholderRoleType>
                  <ResponsibleOrganisationRef ref="FR:Organsation:AB74:LOC"/>
                </ResponsibilityRoleAssignment>
              </roles>
            </ResponsibilitySet>
            <!-- ========================================================================== -->
          </members>
        </GeneralFrame>
      </frames>
    </CompositeFrame>
  </dataObjects>
</PublicationDelivery>
```

## Exemple complet

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<PublicationDelivery xmlns="http://www.netex.org.uk/netex" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.netex.org.uk/netex file:///C:/Data/Clients/Ministere/SIRI/NeTEx/New%20Modes/PT%200303/XSD/1.2.2r/xsd/NeTEx_publication.xsd" version="2.5">
  <!--- =============== ENTETE =========== -->
  <PublicationTimestamp>2019-06-12T09:30:47.0Z</PublicationTimestamp>
  <ParticipantRef>AURIGE001</ParticipantRef>
  <!-- ========== DONNEES =========== -->
  <dataObjects>
    <!-- =========================================== -->
    <!-- CompositeFrame.de type NETEX_FRANCE -->
    <CompositeFrame version="1" created="2019-06-12T09:30:47.0Z" id="FR:CompositeFrame:myFrame01:LOC">
      <frames>
        <!-- =========================================== -->
        <!-- Frame NETEX_TARIF -->
        <GeneralFrame version="001" id="FR:TypeOfFrame:NETEX_PARKING-Example1:LOC">
          <TypeOfFrameRef ref="FR:TypeOfFrame:NETEX_PARKING">version="2.01:FR-NETEX_PARKING-1.0"</TypeOfFrameRef>
          <members modificationSet="all">
            <!-- =========================================================================================================== -->
            <Parking id="FR:75105:Parking:076:Qpark" version="2" responsibilitySetRef="FR:ResponsibilitySet:0123:LOC">
              <validityConditions>
                <AvailabilityCondition id="FR:AvailabilityCondition:01:Qpark" version="any">
                  <!-- Ouverture semaine et samedi-->
                  <IsAvailable>true</IsAvailable>
                  <dayTypes>
                    <DayType version="any" id="FR:DayType:01:Qpark">
                      <properties>
                        <PropertyOfDay>
                          <DaysOfWeek>Weekdays</DaysOfWeek>
                        </PropertyOfDay>
                      </properties>
                      <timebands id="FR:timebands:01:Qpark">
                        <Timeband id="FR:Timeband:01:Qpark" version="any">
                          <StartTime>07:00:00</StartTime>
                          <EndTime>20:00:00</EndTime>
                        </Timeband>
                      </timebands>
                    </DayType>
                    <DayType id="FR:DayType:02:Qpark" version="any">
                      <properties>
                        <PropertyOfDay>
                          <DaysOfWeek>Saturday</DaysOfWeek>
                        </PropertyOfDay>
                      </properties>
                      <timebands id="FR:timebands:02:Qpark">
                        <Timeband id="FR:timebands:02:Qpark" version="any">
                          <StartTime>07:00:00</StartTime>
                          <EndTime>13:00:00</EndTime>
                        </Timeband>
                      </timebands>
                    </DayType>
                  </dayTypes>
                </AvailabilityCondition>
                <AvailabilityCondition id="FR:AvailabilityCondition:02:Qpark" version="any">
                  <!-- Fermé dimanche et jours fériés -->
                  <IsAvailable>false</IsAvailable>
                  <dayTypes>
                    <DayType id="FR:DayType:03:Qpark" version="any">
                      <properties>
                        <PropertyOfDay>
                          <DaysOfWeek>Sunday</DaysOfWeek>
                          <HolidayTypes>NationalHoliday</HolidayTypes>
                        </PropertyOfDay>
                      </properties>
                    </DayType>
                  </dayTypes>
                </AvailabilityCondition>
              </validityConditions>
              <BrandingRef ref="FR:Branding:INDI123:LOC"/>
              <Name>PATRIARCHES</Name>
              <Description>Parking INDIGO PATRIARCHES - Gratuit&#xE9; pour le march&#xE9; le samedi matin</Description>
              <infoLinks>
                <InfoLink>https://fr.parkindigo.com/parking/paris-75005/patriarches-75050300</InfoLink>
              </infoLinks>
              <Centroid>
                <Location>
                  <Longitude>2.3508884</Longitude>
                  <Latitude>48.8403437</Latitude>
                </Location>
              </Centroid>
              <PostalAddress version="any" id="FR:PostalAddress:01:Qpark">
                <HouseNumber>42 ter</HouseNumber>
                <!-- NOTE: il serait aussi possible de renseigner une "AddressLine1" au lieu de champs séparé -->
                <Street>rue Daubenton</Street>
                <Town>Paris</Town>
                <PostalRegion>75015</PostalRegion>
              </PostalAddress>
              <entrances>
                <!-- On ne mettra ici que les entrès piétonne (les entrée véhicule on un positionnement particulier pour les Parkings -->
                <ParkingPassengerEntrance id="FR:ParkingPassengerEntrance:1:Qpark" version="any">
                  <!-- Note: une entrée peut aussi etre spécifique à une ParkingArea si nécessaire -->
                  <Name>Entr&#xE9;e pi&#xE9;tone principale</Name>
                  <Centroid>
                    <Location>
                      <Longitude>2.3508884</Longitude>
                      <Latitude>48.8403437</Latitude>
                    </Location>
                  </Centroid>
                </ParkingPassengerEntrance>
              </entrances>
              <ParkingType>urbanParking</ParkingType>
              <ParkingVehicleTypes>car motorcycle pedalCycle</ParkingVehicleTypes>
              <vehicleTypes>
                <VehicleTypeRef ref="FR:VehicleType:GPL:"/>
              </vehicleTypes>
              <ParkingLayout>underground</ParkingLayout>
              <TotalCapacity>334</TotalCapacity>
              <ParkingPaymentProcess>payAtMachineOnFootPriorToExit payAtBay</ParkingPaymentProcess>
              <PaymentMethods>cashAndCard epayDevice contactlessPaymentCard</PaymentMethods>
              <typesOfPaymentMethod>
                <TypeOfPaymentMethodRef ref="VISA"/>
                <TypeOfPaymentMethodRef ref="Mastercard"/>
              </typesOfPaymentMethod>
              <CardsAccepted>VISA MASTERCARD CB</CardsAccepted>
              <ParkingReservation>registrationRequired</ParkingReservation>
              <parkingProperties>
                <ParkingProperties id="FR:ParkingProperties:1:Qpark" version="any">
                  <ParkingUserTypes>allUsers</ParkingUserTypes>
                </ParkingProperties>
              </parkingProperties>
              <parkingAreas>
                <ParkingArea id="FR:ParkingArea:76-1:Qpark" version="any">
                  <!-- Cette première zone est plus complète que les autres, à vocation d'exemple, mais le même niveau de détail peut s'appliquer à toutes les zones -->
                  <Name>Zone PMR</Name>
                  <AccessibilityAssessment version="any" id="FR:AccessibilityAssessment:01:Qpark">
                    <MobilityImpairedAccess>true</MobilityImpairedAccess>
                  </AccessibilityAssessment>
                  <PublicUse>disabledPublicOnly</PublicUse>
                  <Label>Zone VERTE</Label>
                  <MaximumHeight>190</MaximumHeight>
                  <TotalCapacity>7</TotalCapacity>
                </ParkingArea>
                <ParkingArea id="FR:ParkingArea:76-2:Qpark" version="any">
                  <Name>Zone P+R</Name>
                  <placeTypes>
                    <TypeOfPlaceRef ref="parkAndRide"/>
                    <!-- parkAndRide est une valeur conventionnelle définie par le profil... on pourrait peut être l'intégrer à ParkingUserType -->
                  </placeTypes>
                  <PublicUse>all</PublicUse>
                  <TotalCapacity>0</TotalCapacity>
                  <!-- Valeur 0 pour suivre l'exemple: inutile de décrire une ParkingArea si elle n'a pas de places... -->
                </ParkingArea>
                <ParkingArea id="FR:ParkingArea:76-4:Qpark" version="any">
                  <Name>Zone Parking V&#xE9;lo</Name>
                  <Description>4 arceaux permettant une capacit&#xE9; de 8 place de v&#xE9;lo</Description>
                  <PublicUse>all</PublicUse>
                  <TotalCapacity>20</TotalCapacity>
                  <NumberOfBaysWithRecharging>0</NumberOfBaysWithRecharging>
                  <ParkingProperties id="FR:ParkingProperties:12:Qpark" version="any">
                    <ParkingVehicleTypes>pedalCycle moped motorcycle</ParkingVehicleTypes>
                    <!-- peut naturellent être scindé en # espaces -->
                  </ParkingProperties>
                </ParkingArea>
                <VehicleSharingParkingArea id="FR:ParkingArea:76-5:Qpark" version="any">
                  <Name>Zone Autopartage</Name>
                  <TotalCapacity>10</TotalCapacity>
                </VehicleSharingParkingArea>
                <VehiclePoolingParkingArea id="FR:VehiclePoolingParkingArea:76-6:Qpark" version="any">
                  <Name>Zone r&#xE9;serv&#xE9;e aux couvoitureurs</Name>
                  <TotalCapacity>2</TotalCapacity>
                </VehiclePoolingParkingArea>
              </parkingAreas>
              <vehicleEntrances>
                <ParkingEntranceForVehicles id="FR:ParkingEntranceForVehicles:1:Qpark" version="any">
                  <!-- Note: une entrée peut aussi etre spécifique à une ParkingArea si nécessaire -->
                  <Name>Entr&#xE9;e/sortie principale pour les v&#xE9;hicules</Name>
                  <Centroid>
                    <Location>
                      <Longitude>2.3508884</Longitude>
                      <Latitude>48.8403437</Latitude>
                    </Location>
                  </Centroid>
                </ParkingEntranceForVehicles>
              </vehicleEntrances>
            </Parking>
            <!-- ========================================================================== -->
            <GeneralOrganisation version="any" id="FR:Organsation:75:">
              <CompanyNumber>21750001600019</CompanyNumber>
              <Name>Ville de Paris</Name>
            </GeneralOrganisation>
            <GeneralOrganisation id="FR:Organsation:AB74:LOC" version="any">
              <CompanyNumber>50472714000056</CompanyNumber>
              <Name>INDIGO INFRA</Name>
            </GeneralOrganisation>
            <ResponsibilitySet id="FR:ResponsibilitySet:0123:LOC" version="any">
              <roles>
                <ResponsibilityRoleAssignment version="any" id="FR:ResponsibilityRoleAssignment:01:LOC">
                  <StakeholderRoleType>EntityLegalOwnership</StakeholderRoleType>
                  <ResponsibleOrganisationRef ref="FR:Organsation:75:"/>
                </ResponsibilityRoleAssignment>
                <ResponsibilityRoleAssignment version="any" id="FR:ResponsibilityRoleAssignment:02:LOC">
                  <StakeholderRoleType>Operation</StakeholderRoleType>
                  <ResponsibleOrganisationRef ref="FR:Organsation:AB74:LOC"/>
                </ResponsibilityRoleAssignment>
              </roles>
            </ResponsibilitySet>
            <Branding id="FR:Branding:INDI123:LOC" version="any">
              <Name>INDIGO</Name>
              <Image>https://fr.parkindigo.com/assets/img/indigo.svg</Image>
              <Presentation>
                <TextColour>02AEBF</TextColour>
              </Presentation>
            </Branding>
            <VehicleType id="FR:VehicleType:GPL:" version="any">
              <Name>V&#xE9;hicule GPL</Name>
              <Description>V&#xE9;hicule particulier utilisant le GPL</Description>
              <TypeOfFuel>naturalGas</TypeOfFuel>
            </VehicleType>
            <!-- ===================================================================================================== -->
            <!-- STRUCTURE TARIFAIRE ET DROITS DE BASE -->
            <ParkingTariff id="FR:75105:ParkingTariff:076:Qpark" version="any">
              <Name>Tarif principal</Name>
              <noticeAssignments>
                <NoticeAssignmentView>
                  <Text>Gratuit pour les personnes &#xE0; mobilit&#xE9; r&#xE9;duite</Text>
                </NoticeAssignmentView>
              </noticeAssignments>
              <ParkingUserType>allUsers</ParkingUserType>
              <!-- peut prendre des valeurs comme "registeredDisabled" -->
              <appliesTo>
                <ParkingRef ref="FR:75105:Parking:076:Qpark"/>
                <!-- Note: plusieurs Parkings peuvent partager la même tarification -->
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
            <ParkingTariff id="FR:75105:ParkingTariff:077:Qpark" version="any">
              <Name>Tarif abonnement</Name>
              <appliesTo>
                <ParkingRef ref="FR:75105:Parking:076:Qpark"/>
                <!-- Note: plusieurs Parkings peuvent partager la même tarification -->
              </appliesTo>
            </ParkingTariff>
            <UserProfile id="FR-Tarif-Example:UserProfile:001:LOC" version="any">
              <!-- Plein tarif classique -->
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
            <!-- ============================================================================================== -->
          </members>
        </GeneralFrame>
      </frames>
    </CompositeFrame>
  </dataObjects>
</PublicationDelivery>
```