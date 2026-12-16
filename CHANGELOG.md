## [9.29.4](https://github.com/IBM/java-sdk-core/compare/9.29.3...9.29.4) (2026-12-16)


### Bug Fixes

* reject '.' and '..' path parameter values ([#269](https://github.com/IBM/java-sdk-core/issues/269)) ([87c5751](https://github.com/IBM/java-sdk-core/commit/87c5751f38955871afcb6ddce5f5fb7d49a3d0db))

## [9.29.3](https://github.com/IBM/java-sdk-core/compare/9.29.2...9.29.3) (2026-11-06)


### Bug Fixes

* **logging:** redact credential headers in debug output ([#268](https://github.com/IBM/java-sdk-core/issues/268)) ([20febf9](https://github.com/IBM/java-sdk-core/commit/20febf905eae52c19f99415166acfd54fd301f9a))

## [9.29.2](https://github.com/IBM/java-sdk-core/compare/9.29.1...9.29.2) (2026-11-03)


### Bug Fixes

* **build:** write javadoc output to target/site/apidocs ([#267](https://github.com/IBM/java-sdk-core/issues/267)) ([d2c2297](https://github.com/IBM/java-sdk-core/commit/d2c2297ed9568bb3ef1d04f6414a1ff4945ab82f)), closes [#pages](https://github.com/IBM/java-sdk-core/issues/pages)

## [9.29.1](https://github.com/IBM/java-sdk-core/compare/9.29.0...9.29.1) (2026-10-29)


### Bug Fixes

* **deps:** update all dependencies ([#264](https://github.com/IBM/java-sdk-core/issues/264)) ([b72bda5](https://github.com/IBM/java-sdk-core/commit/b72bda5628f71e7e3002f1021ae5e23e197cd2d4))

# [9.29.0](https://github.com/IBM/java-sdk-core/compare/9.28.0...9.29.0) (2026-10-08)


### Features

* **auth:** add support for account ID in CP4D authenticator ([#255](https://github.com/IBM/java-sdk-core/issues/255)) ([0ccb640](https://github.com/IBM/java-sdk-core/commit/0ccb640cbbda02e9fd18c9429a557b203409ae90))

# [9.28.0](https://github.com/IBM/java-sdk-core/compare/9.27.2...9.28.0) (2026-10-02)


### Features

* support `aud` with array type in JWT (RFC 7519 §4.1.3) ([#262](https://github.com/IBM/java-sdk-core/issues/262)) ([b8631cb](https://github.com/IBM/java-sdk-core/commit/b8631cb8f8242cebb12c303d25a90e9f5739854e))

## [9.27.2](https://github.com/IBM/java-sdk-core/compare/9.27.1...9.27.2) (2026-09-29)


### Bug Fixes

* add Native Image metadata for sdk-core-version.properties ([#258](https://github.com/IBM/java-sdk-core/issues/258)) ([4d501ea](https://github.com/IBM/java-sdk-core/commit/4d501eab678c08dd221c6cc1c45f3090d5b90344))

## [9.27.1](https://github.com/IBM/java-sdk-core/compare/9.27.0...9.27.1) (2026-09-28)


### Bug Fixes

* prevent secret redaction from bleeding past EOL ([#259](https://github.com/IBM/java-sdk-core/issues/259)) ([237f379](https://github.com/IBM/java-sdk-core/commit/237f379d1078c4cdbc86401574ddf01f285cb581))

# [9.27.0](https://github.com/IBM/java-sdk-core/compare/9.26.0...9.27.0) (2026-07-16)


### Features

* **auth:** add new IAM profile selector to VPC Instance Auth ([#250](https://github.com/IBM/java-sdk-core/issues/250)) ([e9e0d22](https://github.com/IBM/java-sdk-core/commit/e9e0d2278e101bac3d5b285b845ebcc7f02a6c63))

# [9.26.0](https://github.com/IBM/java-sdk-core/compare/9.25.0...9.26.0) (2026-06-19)


### Features

* **auth:** add support for new service version in VPC Instance Auth ([#247](https://github.com/IBM/java-sdk-core/issues/247)) ([ada802f](https://github.com/IBM/java-sdk-core/commit/ada802fbeafed0e2d804c321682e13fa80078e1e))

# [9.25.0](https://github.com/IBM/java-sdk-core/compare/9.24.3...9.25.0) (2026-01-15)


### Features

* **deps:** upgrade okhttp3 to major version 5p3 to 5.3.2 ([#243](https://github.com/IBM/java-sdk-core/issues/243)) ([ed50a99](https://github.com/IBM/java-sdk-core/commit/ed50a99c7066cabcffccb0af672fe90932ea2dbd))

## [9.24.3](https://github.com/IBM/java-sdk-core/compare/9.24.2...9.24.3) (2025-07-18)


### Bug Fixes

* **build:** migrate to the central publishing plugin ([#240](https://github.com/IBM/java-sdk-core/issues/240)) ([d5a861b](https://github.com/IBM/java-sdk-core/commit/d5a861b8175c042b476497f077d29b74750fe232))

## [9.24.2](https://github.com/IBM/java-sdk-core/compare/9.24.1...9.24.2) (2025-07-16)


### Bug Fixes

* **build:** bump dependencies ([#239](https://github.com/IBM/java-sdk-core/issues/239)) ([9088ede](https://github.com/IBM/java-sdk-core/commit/9088ede5651fa67bdcb59e7ee714de37664f33e0))

## [9.24.1](https://github.com/IBM/java-sdk-core/compare/9.24.0...9.24.1) (2025-05-30)


### Bug Fixes

* **build:** mark secret as false positive ([7d57370](https://github.com/IBM/java-sdk-core/commit/7d57370874c85b78791eb0d64b449dc07a4a305a))

# [9.24.0](https://github.com/IBM/java-sdk-core/compare/9.23.1...9.24.0) (2025-05-30)


### Features

* **auth:** add support for MCSP V2 authentication ([d9c0a93](https://github.com/IBM/java-sdk-core/commit/d9c0a93396072dea5bd7ad6a2d91c039b4beebbc))

## [9.23.1](https://github.com/IBM/java-sdk-core/compare/9.23.0...9.23.1) (2025-04-16)


### Bug Fixes

* **build:** bump gson dependency to 2.13.0 ([8530992](https://github.com/IBM/java-sdk-core/commit/8530992d437b9ec613392ec51a4ee5fc0bdcae4d))

# [9.23.0](https://github.com/IBM/java-sdk-core/compare/9.22.2...9.23.0) (2025-03-07)


### Features

* **ContainerAuthenticator:** add support for code engine workload ([#232](https://github.com/IBM/java-sdk-core/issues/232)) ([166d8f6](https://github.com/IBM/java-sdk-core/commit/166d8f61a131e039647ab097996f848a726e0599))

## [9.22.2](https://github.com/IBM/java-sdk-core/compare/9.22.1...9.22.2) (2025-01-08)


### Bug Fixes

* fix workflows ([e9e21cb](https://github.com/IBM/java-sdk-core/commit/e9e21cb1f069046714e622b1483164859019fcf2))

## [9.22.1](https://github.com/IBM/java-sdk-core/compare/9.22.0...9.22.1) (2025-01-08)


### Bug Fixes

* enable github actions ([dcadb9f](https://github.com/IBM/java-sdk-core/commit/dcadb9f281154cfb182029071f469302cf6416c8))

# [9.22.0](https://github.com/IBM/java-sdk-core/compare/9.21.2...9.22.0) (2024-10-15)


### Features

* **IamAssumeAuthenticator:** introduce new authenticator type ([#227](https://github.com/IBM/java-sdk-core/issues/227)) ([35abbf0](https://github.com/IBM/java-sdk-core/commit/35abbf05c9a9e617f6f60d672ed41943872a36a5))

## [9.21.2](https://github.com/IBM/java-sdk-core/compare/9.21.1...9.21.2) (2024-09-06)


### Bug Fixes

* **logging:** improve java core's debug logging ([#226](https://github.com/IBM/java-sdk-core/issues/226)) ([6100e24](https://github.com/IBM/java-sdk-core/commit/6100e24e6310fc275ad51c2d8f2eb70bd7e8231a))

## [9.21.1](https://github.com/IBM/java-sdk-core/compare/9.21.0...9.21.1) (2024-08-13)


### Bug Fixes

* **build:** bump dependency versions ([#225](https://github.com/IBM/java-sdk-core/issues/225)) ([ef5a2ec](https://github.com/IBM/java-sdk-core/commit/ef5a2ecd2712e990dbbba2ba789afe0a77fafa8b))

# [9.21.0](https://github.com/IBM/java-sdk-core/compare/9.20.1...9.21.0) (2024-04-17)


### Features

* send user-agent header with auth token requests ([#222](https://github.com/IBM/java-sdk-core/issues/222)) ([26824f9](https://github.com/IBM/java-sdk-core/commit/26824f9c8525de2161b62232af2deadbd26452c4))

## [9.20.1](https://github.com/IBM/java-sdk-core/compare/9.20.0...9.20.1) (2024-02-28)


### Bug Fixes

* adjust IAM token expiration time ([#221](https://github.com/IBM/java-sdk-core/issues/221)) ([7bd662f](https://github.com/IBM/java-sdk-core/commit/7bd662f3814c209d8c1b9aa57bcbc7f55edd8193))

# [9.20.0](https://github.com/IBM/java-sdk-core/compare/9.19.0...9.20.0) (2024-01-25)


### Features

* **ServiceResponseException:** added getResponseBody() method ([#219](https://github.com/IBM/java-sdk-core/issues/219)) ([6e02344](https://github.com/IBM/java-sdk-core/commit/6e02344d52b8ae0c7a0e98f7eb0856c1c7bfbd9e))

# [9.19.0](https://github.com/IBM/java-sdk-core/compare/9.18.7...9.19.0) (2023-11-15)


### Features

* **MCSPAuthenticator:** add new authenticator for Multi-Cloud Saas Platform ([#217](https://github.com/IBM/java-sdk-core/issues/217)) ([da0b4be](https://github.com/IBM/java-sdk-core/commit/da0b4be6ef5a9281cdcbe00251a55d1ccca5be78))

## [9.18.7](https://github.com/IBM/java-sdk-core/compare/9.18.6...9.18.7) (2023-10-18)


### Bug Fixes

* bump okhttp to 4.12.0 ([#216](https://github.com/IBM/java-sdk-core/issues/216)) ([5644504](https://github.com/IBM/java-sdk-core/commit/56445047940b0f8b6aa284fe84059c499eb77216)), closes [#211](https://github.com/IBM/java-sdk-core/issues/211)

## [9.18.6](https://github.com/IBM/java-sdk-core/compare/9.18.5...9.18.6) (2023-10-02)


### Bug Fixes

* bump dependencies to avoid vulnerabilities ([#215](https://github.com/IBM/java-sdk-core/issues/215)) ([3f5a609](https://github.com/IBM/java-sdk-core/commit/3f5a6098ee70f90d8ea836b8e7bc9e8cd21629ee)), closes [#214](https://github.com/IBM/java-sdk-core/issues/214)

## [9.18.5](https://github.com/IBM/java-sdk-core/compare/9.18.4...9.18.5) (2023-09-06)


### Bug Fixes

* bump okio transitive dependency to avoid CVE ([#211](https://github.com/IBM/java-sdk-core/issues/211)) ([12b367c](https://github.com/IBM/java-sdk-core/commit/12b367cab937bb71260cc41837769d8cc54531f3))

## [9.18.4](https://github.com/IBM/java-sdk-core/compare/9.18.3...9.18.4) (2023-05-24)


### Bug Fixes

* **RequestBuilder:** retain trailing slash on operation path ([#206](https://github.com/IBM/java-sdk-core/issues/206)) ([aa22d28](https://github.com/IBM/java-sdk-core/commit/aa22d28434e12ef9f7be9c8b2a08d1b97c94e628))

## [9.18.3](https://github.com/IBM/java-sdk-core/compare/9.18.2...9.18.3) (2023-05-22)


### Bug Fixes

* **ContainerAuthenticator:** add sa-token as default CR token filename ([#202](https://github.com/IBM/java-sdk-core/issues/202)) ([593244a](https://github.com/IBM/java-sdk-core/commit/593244ad1ef48f2c1df2843233f0df01e439d72c))

## [9.18.2](https://github.com/IBM/java-sdk-core/compare/9.18.1...9.18.2) (2023-05-19)


### Bug Fixes

* **build:** add new signing key ([afc9dd0](https://github.com/IBM/java-sdk-core/commit/afc9dd01628b40e937ac39f49c8e8fdbf9a21bb8))

## [9.18.1](https://github.com/IBM/java-sdk-core/compare/9.18.0...9.18.1) (2023-05-18)


### Bug Fixes

* tweak JSON parsing error message ([#203](https://github.com/IBM/java-sdk-core/issues/203)) ([a28f796](https://github.com/IBM/java-sdk-core/commit/a28f796980c6b14fe9b1a0b74d6ff215c3e6e8a7))

# [9.18.0](https://github.com/IBM/java-sdk-core/compare/9.17.6...9.18.0) (2023-05-02)


### Features

* bump okhttp to 4.11.0 ([#201](https://github.com/IBM/java-sdk-core/issues/201)) ([d4963d4](https://github.com/IBM/java-sdk-core/commit/d4963d4b09c68f7359480004f86889b4308320b8))

## [9.17.6](https://github.com/IBM/java-sdk-core/compare/9.17.5...9.17.6) (2023-02-28)


### Bug Fixes

* recognize content types with whitespace ([#200](https://github.com/IBM/java-sdk-core/issues/200)) ([58a7c7f](https://github.com/IBM/java-sdk-core/commit/58a7c7f2153350cfc2ae32f668f632fd482d9953))

## [9.17.5](https://github.com/IBM/java-sdk-core/compare/9.17.4...9.17.5) (2023-01-09)


### Bug Fixes

* pin build to semantic-release v19 ([680cf72](https://github.com/IBM/java-sdk-core/commit/680cf72782c6509db3c8beb1471762d61f74537d))
* **VpcInstanceAuthenticator:** use correct version string ([d66fdbc](https://github.com/IBM/java-sdk-core/commit/d66fdbca4945fbd94569269fe288e51f3a2127cf))

## [9.17.4](https://github.com/IBM/java-sdk-core/compare/9.17.3...9.17.4) (2022-11-11)


### Bug Fixes

* use gson 'lazily parsed number' for 'object to number' strategy ([#187](https://github.com/IBM/java-sdk-core/issues/187)) ([146da6f](https://github.com/IBM/java-sdk-core/commit/146da6f4e19058a797527a2c56664e6def623a45))

## [9.17.3](https://github.com/IBM/java-sdk-core/compare/9.17.2...9.17.3) (2022-06-13)


### Bug Fixes

* bump okhttp to 4.10.0 to avoid CVE ([#181](https://github.com/IBM/java-sdk-core/issues/181)) ([824ba7f](https://github.com/IBM/java-sdk-core/commit/824ba7ff6285be7e60df8920c8c99b52e2795fe7))

## [9.17.2](https://github.com/IBM/java-sdk-core/compare/9.17.1...9.17.2) (2022-05-29)


### Bug Fixes

* bump okhttp to address CVE-2021-0341 ([#178](https://github.com/IBM/java-sdk-core/issues/178)) ([70d4dec](https://github.com/IBM/java-sdk-core/commit/70d4dec793c4d5ed0cb9e5cf1773d68c8c9c46f6))

## [9.17.1](https://github.com/IBM/java-sdk-core/compare/9.17.0...9.17.1) (2022-04-21)


### Bug Fixes

* bump kotlin-stdlib version to avoid vulnerability ([#176](https://github.com/IBM/java-sdk-core/issues/176)) ([4f186a2](https://github.com/IBM/java-sdk-core/commit/4f186a2d3460ae3df590d13df8384ebff1fbc923))

# [9.17.0](https://github.com/IBM/java-sdk-core/compare/9.16.1...9.17.0) (2022-04-04)


### Features

* allow user-specified default OkHttpClient instance ([#174](https://github.com/IBM/java-sdk-core/issues/174)) ([0205641](https://github.com/IBM/java-sdk-core/commit/020564132014d1ef7c7a8158ddbc79b84fc8d0dd))

## [9.16.1](https://github.com/IBM/java-sdk-core/compare/9.16.0...9.16.1) (2022-03-23)


### Bug Fixes

* allow java16+ as JRE ([#171](https://github.com/IBM/java-sdk-core/issues/171)) ([95ea237](https://github.com/IBM/java-sdk-core/commit/95ea237307cb4ceb7069268ac55f64fb58330742))

# [9.16.0](https://github.com/IBM/java-sdk-core/compare/9.15.5...9.16.0) (2022-03-21)


### Features

* support user-defined retry interceptors ([#169](https://github.com/IBM/java-sdk-core/issues/169)) ([f3dcd4b](https://github.com/IBM/java-sdk-core/commit/f3dcd4b3af0ba69fa1e597e738e93dedf2dbe307))

## [9.15.5](https://github.com/IBM/java-sdk-core/compare/9.15.4...9.15.5) (2022-03-16)


### Bug Fixes

* bump gson to 2.9.0 ([#170](https://github.com/IBM/java-sdk-core/issues/170)) ([84af366](https://github.com/IBM/java-sdk-core/commit/84af366208827b6ccde9ede9704b106113a25fdc))

## [9.15.4](https://github.com/IBM/java-sdk-core/compare/9.15.3...9.15.4) (2022-02-21)


### Bug Fixes

* set visibility of ConfigBasedAuthenticatorFactory.createAuthenticator to protected ([#165](https://github.com/IBM/java-sdk-core/issues/165)) ([ef1ef9a](https://github.com/IBM/java-sdk-core/commit/ef1ef9affb8c2f118a15a29dc1c0c532ffa5a235))

## [9.15.3](https://github.com/IBM/java-sdk-core/compare/9.15.2...9.15.3) (2022-02-03)


### Bug Fixes

* change 'removing interceptor' message to 'FINE' ([#163](https://github.com/IBM/java-sdk-core/issues/163)) ([247dc40](https://github.com/IBM/java-sdk-core/commit/247dc400b84066e401fff115a04458e6821e6a74))

## [9.15.2](https://github.com/IBM/java-sdk-core/compare/9.15.1...9.15.2) (2021-12-16)


### Bug Fixes

* remove unnecessary logback dependency ([#160](https://github.com/IBM/java-sdk-core/issues/160)) ([2e02a0e](https://github.com/IBM/java-sdk-core/commit/2e02a0e0cfd7d5258911bf98ebe5b5820b9fe432))

## [9.15.1](https://github.com/IBM/java-sdk-core/compare/9.15.0...9.15.1) (2021-12-01)


### Bug Fixes

* update logback version to fix vulnerability ([#158](https://github.com/IBM/java-sdk-core/issues/158)) ([b9f3cb3](https://github.com/IBM/java-sdk-core/commit/b9f3cb3a6c115bc8da87f67618ef913eee9a0b95))

# [9.15.0](https://github.com/IBM/java-sdk-core/compare/9.14.1...9.15.0) (2021-11-17)


### Features

* **CloudPakForDataServiceInstanceAuthenticator:** add new cp4d service instance authenticator ([#156](https://github.com/IBM/java-sdk-core/issues/156)) ([9913071](https://github.com/IBM/java-sdk-core/commit/99130718933d618c9fb0236a9f35ff1f041e8779))

## [9.14.1](https://github.com/IBM/java-sdk-core/compare/9.14.0...9.14.1) (2021-11-09)


### Bug Fixes

* set gson's objectToNumber policy to DOUBLE ([#155](https://github.com/IBM/java-sdk-core/issues/155)) ([3b5d8b4](https://github.com/IBM/java-sdk-core/commit/3b5d8b42b1806ba63149785ab56e96e4bf37de2a))

# [9.14.0](https://github.com/IBM/java-sdk-core/compare/9.13.4...9.14.0) (2021-11-08)


### Features

* **VpcInstanceAuthenticator:** add support for new VPC authentication flow ([#153](https://github.com/IBM/java-sdk-core/issues/153)) ([815031d](https://github.com/IBM/java-sdk-core/commit/815031dec92691025462feb6da52a1c10c24b765))

## [9.13.4](https://github.com/IBM/java-sdk-core/compare/9.13.3...9.13.4) (2021-11-05)


### Bug Fixes

* bump gson dependency to 2.8.9 ([#154](https://github.com/IBM/java-sdk-core/issues/154)) ([58cf5a7](https://github.com/IBM/java-sdk-core/commit/58cf5a74e6a510bfb98da5196adfa0755e1070ae))

## [9.13.3](https://github.com/IBM/java-sdk-core/compare/9.13.2...9.13.3) (2021-10-05)


### Bug Fixes

* ensure single-valued Authorization header ([#150](https://github.com/IBM/java-sdk-core/issues/150)) ([88601fa](https://github.com/IBM/java-sdk-core/commit/88601fa4d17ca2e9b199d1fed7b37d5bc4ebf34e))

## [9.13.2](https://github.com/IBM/java-sdk-core/compare/9.13.1...9.13.2) (2021-10-02)


### Bug Fixes

* **build:** fix gpg signing step on travis bionic image ([#149](https://github.com/IBM/java-sdk-core/issues/149)) ([9f19ff8](https://github.com/IBM/java-sdk-core/commit/9f19ff8a051933159a040a7292328c862dc1a735))

## [9.13.1](https://github.com/IBM/java-sdk-core/compare/9.13.0...9.13.1) (2021-09-30)


### Bug Fixes

* **ContainerAuthenticator:** fix some javadoc comments ([#145](https://github.com/IBM/java-sdk-core/issues/145)) ([ac8aecb](https://github.com/IBM/java-sdk-core/commit/ac8aecb417470e7b5929976bbfd4182d8537c8be))

# [9.13.0](https://github.com/IBM/java-sdk-core/compare/9.12.1...9.13.0) (2021-08-30)


### Features

* improve retry functionality ([#143](https://github.com/IBM/java-sdk-core/issues/143)) ([7bd64be](https://github.com/IBM/java-sdk-core/commit/7bd64be2e2da010f3561a426b0baef6d30ddeac9))

## [9.12.1](https://github.com/IBM/java-sdk-core/compare/9.12.0...9.12.1) (2021-08-13)


### Bug Fixes

* support 'AUTHTYPE' as alias for 'AUTH_TYPE' config property ([#141](https://github.com/IBM/java-sdk-core/issues/141)) ([c64b6e6](https://github.com/IBM/java-sdk-core/commit/c64b6e63f0333215587b0175ba9d7d1aa167d5e4))

# [9.12.0](https://github.com/IBM/java-sdk-core/compare/9.11.1...9.12.0) (2021-08-10)


### Features

* introduce new container authenticator ([#140](https://github.com/IBM/java-sdk-core/issues/140)) ([d6b455b](https://github.com/IBM/java-sdk-core/commit/d6b455b94c8d8059fce7a843889872b9f5a854b3))

## [9.11.1](https://github.com/IBM/java-sdk-core/compare/9.11.0...9.11.1) (2021-08-02)


### Bug Fixes

* **http:** avoid gzipping zero length content ([4c86252](https://github.com/IBM/java-sdk-core/commit/4c862522f1a3f9fdab6be82c0e18935129c9c130))

# [9.11.0](https://github.com/IBM/java-sdk-core/compare/9.10.4...9.11.0) (2021-07-12)


### Features

* **BaseService:** remove final modifier from createServiceCall ([#132](https://github.com/IBM/java-sdk-core/issues/132)) ([2e35d1f](https://github.com/IBM/java-sdk-core/commit/2e35d1f5c0056fcef1e01ec7eaf8b8bc6448cc4b))

## [9.10.4](https://github.com/IBM/java-sdk-core/compare/9.10.3...9.10.4) (2021-07-08)


### Bug Fixes

* bump maven-compiler-plugin source and target version to 1.8 ([#131](https://github.com/IBM/java-sdk-core/issues/131)) ([e8e8a40](https://github.com/IBM/java-sdk-core/commit/e8e8a401940aec7c25883e0e5be08ad2626462f2))

## [9.10.3](https://github.com/IBM/java-sdk-core/compare/9.10.2...9.10.3) (2021-06-08)


### Bug Fixes

* change method name to `constructServiceUrl` ([#126](https://github.com/IBM/java-sdk-core/issues/126)) ([4a5eae9](https://github.com/IBM/java-sdk-core/commit/4a5eae97caabdae6014f28e7929960268329f9b7))

## [9.10.2](https://github.com/IBM/java-sdk-core/compare/9.10.1...9.10.2) (2021-05-27)


### Bug Fixes

* upgrade okhttp3 dependency to v4.9.1 ([#124](https://github.com/IBM/java-sdk-core/issues/124)) ([5ae3c3a](https://github.com/IBM/java-sdk-core/commit/5ae3c3a0d0ad210003076351c29e3930adbf9dbd))

## [9.10.1](https://github.com/IBM/java-sdk-core/compare/9.10.0...9.10.1) (2021-05-19)


### Bug Fixes

* **http:** enable TLSv1.3; disable TLSv1.0 TLSv1.1 ([#123](https://github.com/IBM/java-sdk-core/issues/123)) ([3b05fd5](https://github.com/IBM/java-sdk-core/commit/3b05fd5919c41ae471b4bc343d1739867d97f9bc))

# [9.10.0](https://github.com/IBM/java-sdk-core/compare/9.9.1...9.10.0) (2021-05-18)


### Features

* add `BaseService.constructServiceURL` method ([#122](https://github.com/IBM/java-sdk-core/issues/122)) ([76eda02](https://github.com/IBM/java-sdk-core/commit/76eda02db45387993d413ac9a926e106a7c556f1))

## [9.9.1](https://github.com/IBM/java-sdk-core/compare/9.9.0...9.9.1) (2021-04-01)


### Bug Fixes

* **deps:** update dependencies to avoid vulnerabilities ([775a4d9](https://github.com/IBM/java-sdk-core/commit/775a4d906994f4a0534f485e96c416f16f9b58fb))

# [9.9.0](https://github.com/IBM/java-sdk-core/compare/9.8.1...9.9.0) (2021-03-11)


### Features

* add getQueryParam utility method to support pagination ([082e62d](https://github.com/IBM/java-sdk-core/commit/082e62ddf3739e5249371a2e41c1102908d59360))

## [9.8.1](https://github.com/IBM/java-sdk-core/compare/9.8.0...9.8.1) (2021-02-10)


### Bug Fixes

* **build:** main migration ([#111](https://github.com/IBM/java-sdk-core/issues/111)) ([cfc2bd3](https://github.com/IBM/java-sdk-core/commit/cfc2bd31b885aa422ea6dfb45313747af6093211))
* **build:** main migration release ([#112](https://github.com/IBM/java-sdk-core/issues/112)) ([b164c01](https://github.com/IBM/java-sdk-core/commit/b164c0189f1d537eacb21136b648a069cf247c34))

# [9.8.0](https://github.com/IBM/java-sdk-core/compare/9.7.1...9.8.0) (2021-02-08)


### Features

* **authenticator:** add new cp4d service authenticator ([5d5197b](https://github.com/IBM/java-sdk-core/commit/5d5197b1d2c1dbe0ff7a23c292070f2e6f12be43))

## [9.7.1](https://github.com/IBM/java-sdk-core/compare/9.7.0...9.7.1) (2021-02-08)


### Bug Fixes

* **build:** publish artifacts directly to maven central repository ([ecadef4](https://github.com/IBM/java-sdk-core/commit/ecadef407c6f1f8f435c05ef4cb93fcba64afb22))

# [9.7.0](https://github.com/IBM/java-sdk-core/compare/9.6.0...9.7.0) (2021-02-02)


### Features

* **authentication:** support cp4d /v1/authorize operation ([1144d88](https://github.com/IBM/java-sdk-core/commit/1144d88ccc108287ca3434d1244b5e9b2767b1af))

# [9.6.0](https://github.com/IBM/java-sdk-core/compare/9.5.4...9.6.0) (2021-01-28)


### Features

* wrap exceptions during client-side response processing ([8702482](https://github.com/IBM/java-sdk-core/commit/8702482a290429b64c8d2103d8a050b19c8926ef))

## [9.5.4](https://github.com/IBM/java-sdk-core/compare/9.5.3...9.5.4) (2020-11-16)


### Bug Fixes

* support additional date-time format ([771d948](https://github.com/IBM/java-sdk-core/commit/771d948b9ce11033e878b9d11f32089d691b8a2c))

## [9.5.3](https://github.com/IBM/java-sdk-core/compare/9.5.2...9.5.3) (2020-11-12)


### Bug Fixes

* handle null or empty strings as date/datetime values ([47aa1ac](https://github.com/IBM/java-sdk-core/commit/47aa1acdcf4182acb926e4b276cf8dcd1e570be1))

## [9.5.2](https://github.com/IBM/java-sdk-core/compare/9.5.1...9.5.2) (2020-11-11)


### Bug Fixes

* support up to nanosecond precision in date-time values ([b5b3b1c](https://github.com/IBM/java-sdk-core/commit/b5b3b1c6e286ed28beb75b204f82101cef12545b))

## [9.5.1](https://github.com/IBM/java-sdk-core/compare/9.5.0...9.5.1) (2020-11-10)


### Bug Fixes

* improve date and date-time serialization/deserialization ([c89cb03](https://github.com/IBM/java-sdk-core/commit/c89cb032c269f8f31c6f8b85c098e52c6ce93588)), closes [arf/planning-sdk-squad#2291](https://github.com/arf/planning-sdk-squad/issues/2291)

# [9.5.0](https://github.com/IBM/java-sdk-core/compare/9.4.1...9.5.0) (2020-11-05)


### Features

* add new DateUtils utility class ([f3e8e93](https://github.com/IBM/java-sdk-core/commit/f3e8e93f089e0754abe832a0c5d2b6a135a8a3cc)), closes [arf/planning-sdk-squad#2289](https://github.com/arf/planning-sdk-squad/issues/2289)

## [9.4.1](https://github.com/IBM/java-sdk-core/compare/9.4.0...9.4.1) (2020-10-20)


### Bug Fixes

* set correct default message in ConflictException ([2625e62](https://github.com/IBM/java-sdk-core/commit/2625e62356b33dd613ce32c2e94bed80f8efcfe2))

# [9.4.0](https://github.com/IBM/java-sdk-core/compare/9.3.0...9.4.0) (2020-09-30)


### Features

* add support for gzip request body compression and upgrade okhttp version ([#94](https://github.com/IBM/java-sdk-core/issues/94)) ([ac1f7fd](https://github.com/IBM/java-sdk-core/commit/ac1f7fd5f122188f891a7b7d8c343b8f52c45916))

# [9.3.0](https://github.com/IBM/java-sdk-core/compare/9.2.1...9.3.0) (2020-09-18)


### Features

* **IAM Authenticator:** add support for optional 'scope' property ([#93](https://github.com/IBM/java-sdk-core/issues/93)) ([46d6615](https://github.com/IBM/java-sdk-core/commit/46d6615b5cb5f67f00455bd5981194e557fcfbba))

## [9.2.1](https://github.com/IBM/java-sdk-core/compare/9.2.0...9.2.1) (2020-09-14)


### Bug Fixes

* iam/cp4d token refresh logic ([#91](https://github.com/IBM/java-sdk-core/issues/91)) ([f0484a5](https://github.com/IBM/java-sdk-core/commit/f0484a59e86b2931a29b4369c296d1ecdcf5db24))

# [9.2.0](https://github.com/IBM/java-sdk-core/compare/9.1.1...9.2.0) (2020-09-11)


### Features

* add method RequestBuilder.resolveRequestUrl ([fdbd861](https://github.com/IBM/java-sdk-core/commit/fdbd8615f1f9edb94a05a8746bfb58345d80974f))

## [9.1.1](https://github.com/IBM/java-sdk-core/compare/9.1.0...9.1.1) (2020-09-02)


### Bug Fixes

* improve serialize-nulls in additional properties ([7ac15ea](https://github.com/IBM/java-sdk-core/commit/7ac15ea9104c4100adcdaa27be451a4fea9113f5))

# [9.1.0](https://github.com/IBM/java-sdk-core/compare/9.0.1...9.1.0) (2020-08-12)


### Features

* add ratelimiter to allow transparent retry of 429 ([#89](https://github.com/IBM/java-sdk-core/issues/89)) ([5732544](https://github.com/IBM/java-sdk-core/commit/5732544d404eb34c1b9ca1114b4830043da46824))

## [9.0.1](https://github.com/IBM/java-sdk-core/compare/9.0.0...9.0.1) (2020-08-07)


### Bug Fixes

* avoid NPE when constructing dynamic model ([3241b9b](https://github.com/IBM/java-sdk-core/commit/3241b9ba4cd954eb95ccf22430c9abe0af5c2ffd))

# [9.0.0](https://github.com/IBM/java-sdk-core/compare/8.4.3...9.0.0) (2020-07-31)


### Features

* upgrade okhttp3 dependency to 3.14.9 ([71f2bbe](https://github.com/IBM/java-sdk-core/commit/71f2bbee563df9e811006c59ca595127bf2fc7b5))


### Reverts

* Revert previous commit to amend commit message ([ee86f76](https://github.com/IBM/java-sdk-core/commit/ee86f76254e0324fc63b054ef7b2c8b4b52a5a8b))


### BREAKING CHANGES

* With this change, we're removing support for Java 7.

Note: this commit is a re-introduction of commit
f4c97b09cdfdcc2cd0273d6041a23e61579892ca with a new commit message

## [8.4.3](https://github.com/IBM/java-sdk-core/compare/8.4.2...8.4.3) (2020-07-29)


### Bug Fixes

* surface ServiceResponseError outside of RuntimeError ([#83](https://github.com/IBM/java-sdk-core/issues/83)) ([349ca1a](https://github.com/IBM/java-sdk-core/commit/349ca1ad5bb8b59dfb3fbccf309be90e93740663))

## [8.4.2](https://github.com/IBM/java-sdk-core/compare/8.4.1...8.4.2) (2020-07-23)


### Bug Fixes

* support serialization of models w/lists of discriminated subclasses ([467d635](https://github.com/IBM/java-sdk-core/commit/467d63572c64a57e9eb8c5a2ecddb90aea731484)), closes [arf/planning-sdk-squad#2011](https://github.com/arf/planning-sdk-squad/issues/2011)

## [8.4.1](https://github.com/IBM/java-sdk-core/compare/8.4.0...8.4.1) (2020-07-13)


### Bug Fixes

* explicitly serialize null values found in dynamic properties ([4c6598e](https://github.com/IBM/java-sdk-core/commit/4c6598e388e6b4fd56c89d7081782cab7208b6b5))

# [8.4.0](https://github.com/IBM/java-sdk-core/compare/8.3.0...8.4.0) (2020-06-14)


### Features

* RequestBuilder changes to support JSON streaming feature ([e349979](https://github.com/IBM/java-sdk-core/commit/e34997962a7da54d3554a37bce336db221a57fb4)), closes [arf/planning-sdk-squad#901](https://github.com/arf/planning-sdk-squad/issues/901)

# [8.3.0](https://github.com/IBM/java-sdk-core/compare/8.2.0...8.3.0) (2020-05-15)


### Features

* Add setter for properties of DynamicModel ([51e50af](https://github.com/IBM/java-sdk-core/commit/51e50afc088880da3d24083aed12a1da0c0335a9))

# [8.2.0](https://github.com/IBM/java-sdk-core/compare/8.1.5...8.2.0) (2020-05-11)


### Features

* support service config via system properties ([#79](https://github.com/IBM/java-sdk-core/issues/79)) ([d5e7a27](https://github.com/IBM/java-sdk-core/commit/d5e7a27cc2b9a52f630ebd95fc0e082dd0382a43))

## [8.1.5](https://github.com/IBM/java-sdk-core/compare/8.1.4...8.1.5) (2020-05-08)


### Bug Fixes

* allow '=' character in environment config values ([afadad5](https://github.com/IBM/java-sdk-core/commit/afadad55fd2ec35419669929e6e2334580cdc7d8))

## [8.1.4](https://github.com/IBM/java-sdk-core/compare/8.1.3...8.1.4) (2020-05-01)


### Bug Fixes

* trailing slash when building request urls, remove whitespace when parsing external config properties ([#77](https://github.com/IBM/java-sdk-core/issues/77)) ([57382f1](https://github.com/IBM/java-sdk-core/commit/57382f199e7c57b94d2e8c5f467921278e733743))

## [8.1.3](https://github.com/IBM/java-sdk-core/compare/8.1.2...8.1.3) (2020-03-10)


### Bug Fixes

* **docs:** update example commit messages in CONTRIBUTING to force patch release ([a871690](https://github.com/IBM/java-sdk-core/commit/a871690848dc74ae21306bb9dacb659a97c12189))
