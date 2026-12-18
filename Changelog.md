# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## unreleased

### Added
* Added support for Alfresco Enterprise v23.7 (23.7.3)
* Added support for Alfresco Enterprise v25.5 (25.5.2) — enterprise-only, like 25.4

### Changed
* Bumped Testcontainers (integration tests) from 1.21.0 to 1.21.4 for compatibility with Docker Engine 29+

### Fixed
* DOCKER-481 Fixed eMudhra Intermediate CA Compromise: distrust emSign ECC Root CA - G3 and AAA Certificate Services, and as a precaution emSign Root CA - G1, C1 and ECC Root CA - C3, in both the OS and JVM truststores

## released

## 2026-10.13 (2026-10-13)

### Added
* Add opt-in additional Tomcat connector with separate thread pool

## 2026-07.15 (2026-07-15)

### Fixed
* DOCKER-468 Bump Tomcat 9/10 further to pick up upstream security and stability fixes

### Added
* DOCKER-468 Added TOMCAT_MAX_PART_COUNT and TOMCAT_MAX_PART_HEADER_SIZE environment variables to configure multipart upload limits, since the underlying limits were newly introduced in Tomcat itself (9.0.106/9.0.107 and 10.1.42/10.1.43)
* Added support for Alfresco Enterprise v25.4 (25.4.1) — enterprise-only, since Community skipped straight from 25.3 to 26.1 with no 25.4 release
* DOCKER-478 Added support for Alfresco 26.2 using Tomcat 11 & Java 21. However, without solr support, since solr is no longer supported by Alfresco.
* Added OpenSearch connection defaults for ACS 26.2 Community and Enterprise; older ACS versions retain Solr. OpenSearch companion services are not included in builds or integration tests.

### Changed
* **Possible breaking change**: the Tomcat bump above means multipart requests are now bounded by `maxPartCount` (default **100**) and `maxPartHeaderSize` (default **1024 bytes**), where previously there was no such limit (only the much larger `maxParameterCount`, default 10000, applied). Deployments that upload forms with more than 100 parts or with larger part headers will start failing after upgrading, unless `TOMCAT_MAX_PART_COUNT` / `TOMCAT_MAX_PART_HEADER_SIZE` are raised accordingly.

## 2026-06.17 (2026-06-17)

### Added
* XENOPS-1395 Added support for Alfresco v25.3 — see [Alfresco Community Edition 25.3 release notes](https://connect.hyland.com/t5/alfresco-blog/alfresco-community-edition-25-3-release-notes/ba-p/494778)

## 2026-05.29 (2026-05-29)

### Fixed
* [PR #237](https://github.com/xenit-eu/docker-alfresco/pull/237) DOCKER-473 Fixed a bug that caused the Docker containers to exit


## 2026-05.28 (2026-05.28)

### Fixed
* [PR #230](https://github.com/xenit-eu/docker-alfresco/pull/230) DOCKER-468 Update Tomcat for CVE-2025-24813
* [PR #220](https://github.com/xenit-eu/docker-alfresco/pull/220) DOCKER-463 Fixed json logging for Alfresco 7.4/23.x
* [PR #213](https://github.com/xenit-eu/docker-alfresco/pull/213) DOCKER-460 update tomcat for CVE-2024-50379
* [PR #118](https://github.com/xenit-eu/docker-alfresco/pull/118) ALFREDOPS-842 upgrade json logging version to 0.0.6
* [PR #112](https://github.com/xenit-eu/docker-alfresco/pull/111) DOCKER-423 SOLR_SSL setting secret does not disable the tomcat ssl connector
* [PR #110](https://github.com/xenit-eu/docker-alfresco/pull/110) XM2C-81 fix alfresco environment and default system properties
* [PR #78](https://github.com/xenit-eu/docker-alfresco/pull/78) DOCKER-408 Add timeout to health check commands

### Added
* [PR #233](https://github.com/xenit-eu/docker-alfresco/pull/233) DOCKER-472 Added support for Enterprise v23.5 + v23.6 
* [PR #231](https://github.com/xenit-eu/docker-alfresco/pull/231) DOCKER-471 Added remote ip valve to Tomcat 10 
* [PR #223](https://github.com/xenit-eu/docker-alfresco/pull/223) DOCKER-466 Added Support for v25.1 
* [PR #222](https://github.com/xenit-eu/docker-alfresco/pull/222) DOCKER-464 Added json logging test
* [PR #219](https://github.com/xenit-eu/docker-alfresco/pull/219) ALFREDAPI-569 Added Alfresco V23.3 & V23.4 support
* [PR #215](https://github.com/xenit-eu/docker-alfresco/pull/215) DOCKER-462
  Added settings for AllowCasualMultipartParsing, AllowMultipleLeadingForwardSlashInPath and CrossContext
* [PR #208](https://github.com/xenit-eu/docker-alfresco/pull/208) DOCKER-450 Add Alfresco V23.1 & V23.2 support
* [PR #98](https://github.com/xenit-eu/docker-alfresco/pull/98) XM2C-43 Merge docker-share into docker-alfresco
* [PR #88](https://github.com/xenit-eu/docker-alfresco/pull/88) DOCKER-415 Add a healthcheck for Alfresco
* [PR #86](https://github.com/xenit-eu/docker-alfresco/pull/86) DOCKER-414 Fix alf_data content store permissions
* [PR #85](https://github.com/xenit-eu/docker-alfresco/pull/85) DOCKER-412 Add default legacy alfrescoConfiguration for solr ssl
* [PR #84](https://github.com/xenit-eu/docker-alfresco/pull/82) XM2C-36: Save alfresco-global.properties to file and add to context.
* [PR #82](https://github.com/xenit-eu/docker-alfresco/pull/82) DOCKER-409: Fix publishing problems, simplify the project structure.
* [PR #79](https://github.com/xenit-eu/docker-alfresco/pull/79) DOCKER-405: Switch to embedded tomcat.
  * Remove dependencies on custom base images
  * Remove Alfresco versions < 6.1
  * Drop legacy images
  * Move to GA for all build, including enterprise
  * Based on eclipse-temurin
  * Support for JSON logging
  * Support for access logging (in JSON)
  * Logging to stdout
* [PR #78](https://github.com/xenit-eu/docker-alfresco/pull/78) DOCKER-408: Add curl timeout to healthcheck commands
* [PR #74](https://github.com/xenit-eu/docker-alfresco/pull/74) DOCKER-406 Added Alfresco 7.2 to subprojects
* [PR #76](https://github.com/xenit-eu/docker-alfresco/pull/76) Allow manual triggers of workflow

### Changed
* [PR #227](https://github.com/xenit-eu/docker-alfresco/pull/227) XENOPS-1325: switch back to JDK to be consistent on image usage 
* [PR #224](https://github.com/xenit-eu/docker-alfresco/pull/224) XENOPS-1313 publish to harbor instead of cloudsmith
* [PR #210](https://github.com/xenit-eu/docker-alfresco/pull/210) DOCKER-457 Adapt default context settings for Tomcat 10 (this includes multipart form data parsing)
* [PR #205](https://github.com/xenit-eu/docker-alfresco/pull/205) DOCKER-446 Instead of webscript org/alfresco/enterprise/repository/person/people-enterprise.get, webscript org/alfresco/repository/person/people.get is now used by default to list the Alfresco users in the admin tools.
* [PR #201](https://github.com/xenit-eu/docker-alfresco/pull/201) XENOPS-1127 Bumped acs packageing version to the latest path version

### Removed

* [PR #226](https://github.com/xenit-eu/docker-alfresco/pull/226) XENOPS-1313 remove cloudsmith host rule


## 2022-02.03 (2022-02-03)

### Added

* [PR #73](https://github.com/xenit-eu/docker-alfresco/pull/73) DOCKER-402 Added Alfresco 7.1 to subprojects

## 2021-04.1 (2021-04-16)

### Fixed

* [PR #69](https://github.com/xenit-eu/docker-alfresco/pull/69) DOCKER-372 Exclude directories left behind when a
  subproject was renamed

### Changed

* [PR #66](https://github.com/xenit-eu/docker-alfresco/pull/66) DOCKER-376 Changed WORKDIR

## 2021-03.1 (2021-03-31)

### Changed

* [PR #65](https://github.com/xenit-eu/docker-alfresco/pull/65) DOCKER-373 Add build for alfresco 7.0.0 images; enhanced
  support for keystore env variables

## 2021-02.1 (2021-02-18)

### Changed

* [PR #62](https://github.com/xenit-eu/docker-alfresco/pull/62) DOCKER-368 Add build for alfresco 6.2.2 images; pull pg
  and solr images from xenit repository public section to avoid dockerhub rate limits

## 2020-09.4 (2020-09-29)

### Changed

* [PR #50](https://github.com/xenit-eu/docker-alfresco/pull/50) DOCKER-311 Change requirements for `chown`
  in `90-init-alfresco.sh` to prevent costly chown operations

## 2020-09.3 (2020-09-21)

### Removed

* [PR #49](https://github.com/xenit-eu/docker-alfresco/pull/49) DOCKER-345 Disabled building of legacy Alfresco
  enterprise 5.0 images

## 2020-09.2 (2020-09-16)

### Fixed

* [PR #48](https://github.com/xenit-eu/docker-alfresco/pull/48) [Issue47](https://github.com/xenit-eu/docker-alfresco/issues/47)
  Fix ambiguity in envvar handling in java initscript

## 2020-09.1 (2020-09-15)

### Added

* [PR #46](https://github.com/xenit-eu/docker-alfresco/pull/46) DOCKER-344 Enabled building of legacy Alfresco
  enterprise 5.0 images

## 2020-09.0 (2020-09-01)

### Added

* [PR #44](https://github.com/xenit-eu/docker-alfresco/pull/44) [Issue43](https://github.com/xenit-eu/docker-alfresco/issues/43)
  DOCKER-341 Added alfrescoConfiguration for custom ssl key- & truststores

## 2020-07.0 (2020-07-03)

### Fixed

* [PR #41](https://github.com/xenit-eu/docker-alfresco/pull/41) DOCKER-339 Init script was installing xmlstarlet and
  required internet connection

## 2020-05.1 (2020-05-29)

### Fixed

* [PR #38](https://github.com/xenit-eu/docker-alfresco/pull/38) DOCKER-335 Fix bug where `SOLR_SSL=none` deleted too
  much from server.xml

## 2020-05.0 (2020-05-26)

### Changed

* [PR #37](https://github.com/xenit-eu/docker-alfresco/pull/37) Update to last 5.2 (5.2.7.3 - added), 6.0 (6.0.1.3),
  6.1 (6.1.1.3) and 6.2 (6.2.1 - added) versions

## 2020-04.0 (2020-04-17)

### Fixed

* [PR #34](https://github.com/xenit-eu/docker-alfresco/pull/34) DOCKER-321 Fix issues that the Tomcat SSL connector no
  longer configured since upgrade to latest version

## 2020-03.0 (2020-03-13)

### Added

* [PR #33](https://github.com/xenit-eu/docker-alfresco/pull/33) DOCKER-312 Start a release procedure: add Xenit version
  to the images tags

## 2020-02.1 (2020-02-24)

### Changed

* [PR #30](https://github.com/xenit-eu/docker-alfresco/pull/30) DOCKER-309 Update Alfresco Enterprise 6.1.0 to 6.1.1

## 2020-02.0 (2020-02-10)

### Added

* [PR #28](https://github.com/xenit-eu/docker-alfresco/pull/28) DOCKER-284 Allow setting log levels through
  docker-compose

## 2019-12.1 (2019-12-05)

### Added

* [PR #25](https://github.com/xenit-eu/docker-alfresco/pull/25) DOCKER-294 Install fontconfig in the skeleton image

## 2019-12.0 (2019-12-02)

### Changed

* [PR #24](https://github.com/xenit-eu/docker-alfresco/pull/24) DOCKER-292 Bump versions transformers. Use transform
  router + queue based transformations.

## 2019-11.2 (2019-11-29)

### Added

* [PR #23](https://github.com/xenit-eu/docker-alfresco/pull/23) DOCKER-291 Added enterprise 6.2.0 and community 6.2.0-ga

## 2019-11.1 (2019-11-28)

### Fixed

* [PR #22](https://github.com/xenit-eu/docker-alfresco/pull/22) DOCKER-288 Make sure java executable points to
  AdoptOpenJDK

## 2019-11.0 (2019-11-05)

### Changed

* [PR #17](https://github.com/xenit-eu/docker-alfresco/pull/17) DOCKER-278 Move java specific variables (jmx, debug,
  memory settings) to java layer

## 2019-09.0 (2019-09-13)

### Added

* [PR #13](https://github.com/xenit-eu/docker-alfresco/pull/13) DOCKER-266 Added enterprise 5.2.6

### Changed

* [PR #11](https://github.com/xenit-eu/docker-alfresco/pull/11) DOCKER-263, DOCKER-259, DOCKER-258, DOCKER-257,
  DOCKER-256 Refactorings, better handling of failures, notifications
    * Increase number of tries in healthcheck
    * Use smartCopy functionality
    * Disable pulling image when using an image id

### Removed

* [PR #14](https://github.com/xenit-eu/docker-alfresco/pull/14) DOCKER-267 Removed enterprise 5.1.1, 5.2.0, 5.2.2 and
  5.2.3

## [v1.0.1] - 2019-08-30

### Changed

* [DOCKER-236] Separate out share: see https://github.com/xenit-eu/docker-share
* [DOCKER-255] Continue to build some legacy images, with both Alfresco and Share inside
* [DOCKER-253] Move handling of properties to Java code instead of shell in the init

### Fixed

* [DOCKER-251] Init script was duplicating JAVA_OPTS_<var> variables

## [v1.0.0] Make it public

### Changed

* [DOCKER-234] Remove dependency on remote jod converter. Separate Dockerfile, init script and docker-compose files for
  Alfresco < 6 (with transformation tools included) and Alfresco >= 6 (using external transformations).
* [DOCKER-240] Use public images.
* [DOCKER-236] Separate out share.
* [DOCKER-242] Build in function of flavor. Registry name configurable.
* [DOCKER-243] Travis file.

## [v0.0.11] - 2019-07-01

### Added

* [DOCKER-225] Make sure there is one community build for each major-minor version

### Changed

* [DOCKER-192] Remove tomcat-specific handling of variables, it is now done in the tomcat image
* [DOCKER-208] Use an environment variable for tomcat port in the healthcheck

### Fixed

* [DOCKER-205] Use DB_ variables in the connector url
* [DOCKER-241] Fix DEBUG setting when running on Java 9+

## [v0.0.10] - 2019-05-10

### Added

* [DOCKER-182] Init script for share, which edits share-config-custom.xml
* [DOCKER-183] Image for Alfresco enterprise 5.1.5
* [DOCKER-156] Image for Alfresco enterprise 6.1
* [DOCKER-186] Image for Alfresco enterprise 5.2.5

### Changed

* [DOCKER-191] Remove gosu from Alfresco images, catalina si started with gosu in the tomcat images

### Fixed

* [DOCKER-195] Replacement in the init script not ok, restarting container breaks it

## [v0.0.9] - 2019-04-29

### Fixed

* [DOCKER-142] JAVA_OPTS are duplicated when starting tomcat
* [DOCKER-175] Backup location for solr6
* [DOCKER-145] Image of Alfresco 4.2 has MaxPermSize set, otherwise Alfresco does not start properly
* [DOCKER-147] Remove client-specific share alfrescoConfiguration
* [DOCKER-178] Always do compose down to avoid dangling containers

### Changed

* [DOCKER-153] Remove gpg verification of the gosu binary
* [DEVEM-136] [DEVEM-360] Update versions of Gradle and docker-alfresco plugin
* [DOCKER-129] Move the init script in /entrypoint.d and use java's ENTRYPOINT and tomcat's CMD

### Added

* [DOCKER-179] Image for 6.0.1.2
* [DOCKER-181] Possibility to run multiple tests, by using nested configurations. Improved readability by using
  overlayed docker-compose files
* [DOCKER-186] Image for 5.2.5

## [v0.0.8] - 2018-11-30

###

* [DOCKER-138] Removed bundled images.

## [v0.0.7] - 2018-10-30

###

* [DOCKER-137] Download artifacts via gradle instead of via dockerfiles. Vault integration is kept as an example for the
  bundled images only.

## [v0.0.6] - 2018-10-26

### Added

* [DOCKER-126] Image for community 6.0.7-ga

### Removed

* [DOCKER-128] Remove community image 6.0.0, is unstable

## [v0.0.5] - 2018-09-24

### Changed

* [DOCKER-115] Move healthchecks to Dockerfiles

### Fixed

* [DOCKER-91] Redirect port was not parametrized in server.xml, therefore it was not possible to change it

## [v0.0.4] - 2018-09-10

### Added

* [DOCKER-76] Smoke tests

### Fixed

* [DOCKER-107] Property solr.port was not set due to wrong check in the init.sh

### Removed

* [DOCKER-120] Removed ALFRESCO_PORT and ALFRESCO_PORT_SSL referring to ports in server.xml.
  Correct way to change those - via TOMCAT_PORT and TOMCAT_PORT_SSL.

## [v0.0.3] - 2018-08-28

### Added

* [DOCKER-93] Image for Alfresco Enterprise 6.0
* [DOCKER-102] Image for Alfresco Enterprise 5.2.4 (last SP)

### Fixed

* [DOCKER-101] Fix tag on Alfresco Community 5.2.g

## [v0.0.2] - 2018-07-25

### Changed

* [DOCKER-98] Refactorings: simplified and deduplicated build.gradle, addition of "local" resources

### Security

* [DOCKER-96] Do not echo properties being replaced, they should not appear in the logs (some are confidential)

## [v0.0.1] - 2018-07-19

### Changed

* [DOCKER-82] Good defaults for properties
* [DOCKER-12] [DOCKER-80] [DOCKER-79] [DOCKER-61] [DOCKER-55] [DOCKER-28] Refactorings: created global resources (for
  dockerfiles - with arguments, keystore, init), enterprise + community specific properties, single build.gradle, better
  namings
* [DOCKER-66] Adapted solr images names
* [DOCKER-31] [DOCKER-38] Tomcat-specific variables implemented as JAVA_OPTS and renamed into TOMCAT_<variable> (e.g.
  TOMCAT_PORT, TOMCAT_MAX_THREADS).
* [DOCKER-37] Adapt bundle images for new structure

### Added

* [DOCKER-92] Image for Alfresco Enterprise 5.2.3
* [DOCKER-87] Image for Alfresco Enterprise 4.2.8
* [DOCKER-67] Include jod converter amp
* [DOCKER-57] Added alfresco pdf renderer executable to Alfresco images >=5.2
* [DOCKER-94] Declare growing folders as volumes
* [DOCKER-35] Support for JAVA_OPTS_<variable> variables, allowing for overrides in different docker-compose files
* [DOCKER-43] First version Changelog

### Removed

* [DOCKER-37] Removed bundled images for versions >=5.0
* [DOCKER-26] Removed the PROXY_<variable> parameters from the init
