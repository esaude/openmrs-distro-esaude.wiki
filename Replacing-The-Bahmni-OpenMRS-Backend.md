# Replacing The Bahmni OpenMRS Backend

The eSaude distribution makes use of the [AngularJS frontend](https://github.com/Bhamni/openmrs-module-bahmniapps) developed by [Bahmni](http://www.bahmni.org/). The first step towards developing eSaude was to replace the OpenMRS backend. This page describes that process.

Some of the changes below were required because the version of OpenMRS eSaude is using (1.11.3) is newer than the Bahmni version (1.??.?), while others were due to Bahmni metadata metadata dependencies.

The documentation I used to get the Bahmni system up and running initially can be found [here](https://bahmni.atlassian.net/wiki/display/BAH/Setting+up+a+Bahmni+Dev+Environment+for+OpenMRS+Developers).

## Database Changes

liquibase changeset in the module to explicitly specify the java_class_name.

get rid of all references to add_concept_word

Renaming start_date in order to date_activated (because https://github.com/openmrs/openmrs-core/pull/1005)

## Metadata Changes

install bahmniapps module to get registration metadata

### Concepts

figure out duplicate days concept (bahmni-core-201409041530::Rohan)

figure out duplicate laboratory concept (bahmni-9::tw)



### Privileges

add GET USERS to anon

add GET PROVIDERS to anon

Give anon user GET LOCATIONS (instead of VIEW LOCATIONS).

### Locations

Add a LOGIN LOCATION tag to at least one location

### User

Make user a provider

add patient privilege to see the +patient link in the reg app

## Module Requirements

https://talk.openmrs.org/t/instructions-for-a-bahmni-dev-environment-targeted-at-openmrs-devs/2108/10

Added:
appframework-2.1.omod
bahmniapps-0.74-SNAPSHOT.omod
bahmnicore-omod-0.74-SNAPSHOT.omod
emrapi-1.7-SNAPSHOT.omod
event-2.1.omod

## Troubleshooting

Daniels answer to event module hang: https://wiki.openmrs.org/questions/66814449/answers/66814460

