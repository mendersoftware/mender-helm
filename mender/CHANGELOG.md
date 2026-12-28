---
## mender-8.7.0 - 2026-12-28


### New features

- Add preStop sleep to inventory ([MC-9151](https://northerntech.atlassian.net/browse/MC-9151)) ([363776d](https://github.com/mendersoftware/mender-helm/commit/363776da8075279638efe467f23d792198adbf1d)) by @oldgiova

### Dependency updates

- *(deps)* Update docker.io/traefik docker tag to v3.8.3 ([eb30cf3](https://github.com/mendersoftware/mender-helm/commit/eb30cf349ca8a55605d3f2cfb2df7b95a872c7c2)) by @renovate-ring-mendersoftware[bot]
- *(deps)* Update infrastructure-deps ([c195d5e](https://github.com/mendersoftware/mender-helm/commit/c195d5ef3238c0a3def4ef928b20beb1d724b3e4)) by @renovate-ring-mendersoftware[bot]

---
### All tickets resolved in this release

| Ticket |
|---|
| [MC-9151](https://northerntech.atlassian.net/browse/MC-9151) |


## mender-8.6.0 - 2026-11-30


### New features

- Add useradm.insecure_disable_email_verification ([8008866](https://github.com/mendersoftware/mender-helm/commit/8008866f100f6b6ee3d2119c4f4985fb476dac4e)) by @oldgiova
- Enable iot-manager audit logging ([ME-743](https://northerntech.atlassian.net/browse/ME-743)) ([93f1631](https://github.com/mendersoftware/mender-helm/commit/93f16319e6a9bbddd1b0cc675a2cea875e422d81)) by @frodeha

### Bug fixes

- Keep generated useradm and device-auth keys on upgrade ([f1641e8](https://github.com/mendersoftware/mender-helm/commit/f1641e86c46296510616ea087a17cb38d078bc01)) by @oldgiova
- Bump built-in MongoDB to 8.0.38 ([5f58f4d](https://github.com/mendersoftware/mender-helm/commit/5f58f4d43ea504a030ecfeda6618e101e159dc4e)) by @oldgiova

### Dependency updates

- *(deps)* Update docker.io/traefik docker tag to v3.8.0 ([3115d69](https://github.com/mendersoftware/mender-helm/commit/3115d69910db5f8898378131146eb9c2f84339b7)) by @renovate-ring-mendersoftware[bot]

---
### All tickets resolved in this release

| Ticket |
|---|
| [ME-743](https://northerntech.atlassian.net/browse/ME-743) |


## mender-8.5.3 - 2026-11-11


### Bug fixes

- *(deps)* Update docker.io/traefik docker tag to v3.7.18 ([d4eb3d1](https://github.com/mendersoftware/mender-helm/commit/d4eb3d1bb5f4d364750f2a94f89bc531666ae5ab)) by @renovate-ring-mendersoftware[bot]

## mender-8.5.2 - 2026-11-09


### Bug fixes

- *(deps)* Update redis docker tag to v8.10.3 ([4345653](https://github.com/mendersoftware/mender-helm/commit/43456532399544f8c71f9b6f522d6a8cc5e0dc61)) by @renovate-ring-mendersoftware[bot]
- *(deps)* Update docker.io/traefik docker tag to v3.7.17 ([0d0f09c](https://github.com/mendersoftware/mender-helm/commit/0d0f09c3a4a91f1b846175e814df93fe4c541660)) by @renovate-ring-mendersoftware[bot]

## mender-8.5.0 - 2026-10-19


### New features

- *(api-gateway)* Forward the tenant info headers ([MEN-10274](https://northerntech.atlassian.net/browse/MEN-10274)) ([ea91017](https://github.com/mendersoftware/mender-helm/commit/ea91017e496037f47447ae3b9d1405e529e69a86)) by @kjaskiewiczz

### Bug fixes

- Fix spelling in README.md ([db97082](https://github.com/mendersoftware/mender-helm/commit/db970820d697c84d19d0901151b4a70909f38b15)) by @sarakthon
- *(deps)* Update docker.io/traefik docker tag to v3.7.15 ([12e7797](https://github.com/mendersoftware/mender-helm/commit/12e7797f873e28bc32d0eaedb2ca4ca9c0b36f58)) by @renovate-ring-mendersoftware[bot]

---
### All tickets resolved in this release

| Ticket |
|---|
| [MEN-10274](https://northerntech.atlassian.net/browse/MEN-10274) |


## mender-8.4.2 - 2026-10-14


### Bug fixes

- Render storage daemon nodeSelector inside the CronJob pod spec ([1f3b5cd](https://github.com/mendersoftware/mender-helm/commit/1f3b5cddf3966d39814863d964b76e7c3572cd69)) by @oldgiova

## mender-8.4.1 - 2026-10-08


### Bug fixes

- Read generate-delta-worker service annotations from its own values ([e878eb4](https://github.com/mendersoftware/mender-helm/commit/e878eb486c109a68ee0dc5c42eef7ac3ac19069e)) by @oldgiova

## mender-8.4.0 - 2026-10-07


### New features

- Support topologySpreadConstraints on mender services ([MC-8871](https://northerntech.atlassian.net/browse/MC-8871)) ([e9d1b74](https://github.com/mendersoftware/mender-helm/commit/e9d1b742fb6251eac1c4be283620624d70d4412d)) by @oldgiova

### Bug fixes

- *(deps)* Update docker.io/traefik docker tag to v3.7.14 ([28669d3](https://github.com/mendersoftware/mender-helm/commit/28669d300e853c168f82473010d5afbdf616e69e)) by @renovate-ring-mendersoftware[bot]

---
### All tickets resolved in this release

| Ticket |
|---|
| [MC-8871](https://northerntech.atlassian.net/browse/MC-8871) |


## mender-8.2.3 - 2026-08-28


### Bug fixes

- *(deps)* Update docker.io/traefik docker tag to v3.7.12

## mender-8.2.0 - 2026-08-10


### New features

- Allow traefik to accept alpha versioned inventory endpoints
- Default USERADM_JWT_ISSUER to global.url FQDN

### Dependency updates

- *(deps)* Update docker.io/traefik docker tag to v3.7.10

## mender-8.1.0 - 2026-07-28


### New features

- Update NoAuth rule to include users/me/email-change/complete

### Bug fixes

- Configmaps not created for resources created by helm hooks
- Configmap for deviceconnect migration job
- Bump mongo from 8.0.26 to 8.0.28 in /mender
- Bump redis from 8.8.0-alpine to 8.8.1-alpine in /mender
- Bump traefik from v3.7.8 to v3.7.9 in /mender
- Mender-server release 4.1.3

## mender-7.9.2 - 2026-07-10


### Bug fixes


- Set AppVersion to latest version of Mender Server Enterprise (v4.1.2)
 ([7cd322b](https://github.com/mendersoftware/mender-helm/commit/7cd322b67efd56c337d3114bcee1f219079e1916))  by @frodeha








## mender-7.9.0 - 2026-07-06


### Bug fixes


- Bump traefik from v3.7.1 to v3.7.4 in /mender
 ([0e30b20](https://github.com/mendersoftware/mender-helm/commit/0e30b203fd82807e980963b25a50e8097b928ef3))  by @dependabot[bot]




  Bumps traefik from v3.7.1 to v3.7.4.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: v3.7.4
    dependency-type: direct:production
  ...
- Bump traefik from v3.7.4 to v3.7.5 in /mender
 ([a8c0f45](https://github.com/mendersoftware/mender-helm/commit/a8c0f45b1930e278f8311a09d0b7fdbfd4a339e8))  by @dependabot[bot]




  Bumps traefik from v3.7.4 to v3.7.5.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: v3.7.5
    dependency-type: direct:production
  ...
- Bump mongo from 8.0.23 to 8.0.26 in /mender
 ([843119d](https://github.com/mendersoftware/mender-helm/commit/843119d9663996d4411755d286ceb4712e46b253))  by @dependabot[bot]




  Bumps mongo from 8.0.23 to 8.0.26.
  
  ---
  updated-dependencies:
  - dependency-name: mongo
    dependency-version: 8.0.26
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...




### Documentation


- Remove reporting section from readme
 ([ee15aaf](https://github.com/mendersoftware/mender-helm/commit/ee15aaf8ad10da31809eb38dd26a10a2994c3581))  by @alfrunes




  The service was removed several years ago.




### Features


- *(deviceconnect)* Add ConfigMap for mounting file configuration
 ([c06a39c](https://github.com/mendersoftware/mender-helm/commit/c06a39cb21fd7a783c0f1a3bd1002c532fef2ae8))  by @alfrunes



- *(devicemonitor)* Add base url for devicemonitor, needed for security email sending
([QA-1646](https://northerntech.atlassian.net/browse/QA-1646)) ([4a8faef](https://github.com/mendersoftware/mender-helm/commit/4a8faef0105ea1c0960a98fbca9724a72967f366))  by @merlin-northern





  Devicemonitor now uses the general email notification template
  and this setting is needed, see QA-1646 and
  mender-server-enterprise/ed22c191630e06e9410e9c29ad214639027118c4





## mender-7.8.0 - 2026-06-05


### Features


- Add cronjobs template to useradm
([MEN-8860](https://northerntech.atlassian.net/browse/MEN-8860)) ([86d269a](https://github.com/mendersoftware/mender-helm/commit/86d269a658fd315c33814b26336f20980a5d5766))  by @kjaskiewiczz









## mender-7.7.2 - 2026-05-19


### Bug fixes


- Bump mongo from 8.0.21 to 8.0.23 in /mender
 ([48095bd](https://github.com/mendersoftware/mender-helm/commit/48095bda18034c96e0cc0f4be351f9445278ad35))  by @dependabot[bot]




  Bumps mongo from 8.0.21 to 8.0.23.
  
  ---
  updated-dependencies:
  - dependency-name: mongo
    dependency-version: 8.0.23
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.6.2 - 2026-04-28


### Bug fixes


- Bump traefik from v3.6.13 to v3.6.14 in /mender
 ([d947754](https://github.com/mendersoftware/mender-helm/commit/d947754b30e3c846b0352533bebe718913460d4c))  by @dependabot[bot]




  Bumps traefik from v3.6.13 to v3.6.14.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: v3.6.14
    dependency-type: direct:production
  ...






## mender-7.5.9 - 2026-04-08


### Bug fixes


- Update AppVersion to the latest version of Mender Server Enterprise (v4.1.1)
 ([f349b4c](https://github.com/mendersoftware/mender-helm/commit/f349b4cd2db22ca7a59d5960c2ebda627be652d5))  by @kjaskiewiczz








## mender-7.5.8 - 2026-03-31


### Bug fixes


- Bump redis from 8.6.1-alpine to 8.6.2-alpine in /mender
 ([a0b73d1](https://github.com/mendersoftware/mender-helm/commit/a0b73d15679243eb572a341c902c389a1c5190f3))  by @dependabot[bot]




  Bumps redis from 8.6.1-alpine to 8.6.2-alpine.
  
  ---
  updated-dependencies:
  - dependency-name: redis
    dependency-version: 8.6.2-alpine
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump traefik from v3.6.11 to v3.6.12 in /mender
 ([72426af](https://github.com/mendersoftware/mender-helm/commit/72426af4372adad5451ebae067b8c566f95f1221))  by @dependabot[bot]




  Bumps traefik from v3.6.11 to v3.6.12.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: v3.6.12
    dependency-type: direct:production
  ...






## mender-7.5.7 - 2026-03-23


### Bug fixes


- Bump traefik from v3.6.10 to v3.6.11 in /mender
 ([2a01e2a](https://github.com/mendersoftware/mender-helm/commit/2a01e2a7af8551f77c2f584c6638e5d8903c73c7))  by @dependabot[bot]




  Bumps traefik from v3.6.10 to v3.6.11.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: v3.6.11
    dependency-type: direct:production
  ...
- Bump mongo from 8.0.16 to 8.0.20 in /mender
 ([c9071f3](https://github.com/mendersoftware/mender-helm/commit/c9071f35a463bef599fb778365718ae83601b8c3))  by @alfrunes








## mender-7.5.5 - 2026-03-03


### Bug fixes


- Bump redis from 8.6.0-alpine to 8.6.1-alpine in /mender
 ([bc91fa3](https://github.com/mendersoftware/mender-helm/commit/bc91fa3b6a20e33c786a03c6bd33baa03c9d8173))  by @dependabot[bot]




  Bumps redis from 8.6.0-alpine to 8.6.1-alpine.
  
  ---
  updated-dependencies:
  - dependency-name: redis
    dependency-version: 8.6.1-alpine
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.5.3 - 2026-02-17


### Bug fixes


- Bump traefik from 3.6.7 to 3.6.8 in /mender
 ([e1085ae](https://github.com/mendersoftware/mender-helm/commit/e1085ae412a041d3f676f872b1f733facebc304e))  by @dependabot[bot]




  Bumps traefik from 3.6.7 to 3.6.8.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.6.8
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.5.1 - 2026-01-20


### Bug fixes


- Bump traefik from v3.6.6 to 3.6.7 in /mender
 ([4fe12e3](https://github.com/mendersoftware/mender-helm/commit/4fe12e371a2d79330b369462b7022546fd42ffb8))  by @dependabot[bot]




  Bumps traefik from v3.6.6 to 3.6.7.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.6.7
    dependency-type: direct:production
  ...






## mender-7.5.0 - 2026-01-13


### Features


- Mender server update to 4.1.0
 ([86e9c84](https://github.com/mendersoftware/mender-helm/commit/86e9c8437d3051650c5c530d1c73dc9c2e2d4e08))  by @kjaskiewiczz








## mender-7.3.6 - 2025-12-31


### Bug fixes


- Bump traefik from 3.6.4 to 3.6.5 in /mender
 ([653b8b5](https://github.com/mendersoftware/mender-helm/commit/653b8b5fd4b3eb0abb1ad2964cc30cb6b273fa38))  by @dependabot[bot]




  Bumps traefik from 3.6.4 to 3.6.5.
  
  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.6.5
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.3.5 - 2025-12-10


### Bug fixes


- *(deployments)* Reload when configmap changes
([MEN-8964](https://northerntech.atlassian.net/browse/MEN-8964)) ([82686f8](https://github.com/mendersoftware/mender-helm/commit/82686f81eba4392834ab99d1c7eb4f641bc5e66c))  by @oldgiova





  Automatically reload the deployment service deployment resource when the
  configmap changes







## mender-7.2.1 - 2025-11-25


### Bug fixes


- Bump traefik from 3.6.0 to 3.6.2 in /mender
 ([fb0f52f](https://github.com/mendersoftware/mender-helm/commit/fb0f52f087f69104dceb696f436504256e9db297))  by @dependabot[bot]


  Bumps traefik from 3.6.0 to 3.6.2.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.6.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump redis from 8.2.3-alpine to 8.4.0-alpine in /mender
 ([6969656](https://github.com/mendersoftware/mender-helm/commit/6969656e00dae57020932891d52e073f79a3aec5))  by @dependabot[bot]


  Bumps redis from 8.2.3-alpine to 8.4.0-alpine.

  ---
  updated-dependencies:
  - dependency-name: redis
    dependency-version: 8.4.0-alpine
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...






## mender-7.1.1 - 2025-11-13


### Bug fixes


- Right PodDisruptionBudget selector
 ([4ad0b5d](https://github.com/mendersoftware/mender-helm/commit/4ad0b5d08892139465cef69c0cf61e941e7c4d74))  by @oldgiova


  The selector label `run` was replaced by app.kubernetes.io/name






## mender-7.1.0 - 2025-11-12


### Bug fixes


- *(tenantadm)* Remove duplicate devicemonitor alert rate limit rule
([MEN-8984](https://northerntech.atlassian.net/browse/MEN-8984)) ([457ac3a](https://github.com/mendersoftware/mender-helm/commit/457ac3a37c2b7e774c95575d314459b43e6d6390))  by @frodeha


  Remove a duplicated devicemonitor alert rate limit burst rule from the
  default rate limit rules configured in tenantadm. The duplicated rule
  caused the rate limiter to always limit requests to the endpoint unless the
  default rules were overridden.





### Features


- Added value `api_gateway.customEnv`
 ([19eac9a](https://github.com/mendersoftware/mender-helm/commit/19eac9a2f28e53b98cadc5cede199c04c8d9815b))  by @alfrunes


  The value follows the same convention for setting custom environment
  variables as all other helm values with the same name.






## mender-7.0.4 - 2025-11-11


### Bug fixes


- Bump redis from 8.2.2-alpine to 8.2.3-alpine in /mender
 ([73d360a](https://github.com/mendersoftware/mender-helm/commit/73d360a22d6885c3e4a848022041232d6e464012))  by @dependabot[bot]


  Bumps redis from 8.2.2-alpine to 8.2.3-alpine.

  ---
  updated-dependencies:
  - dependency-name: redis
    dependency-version: 8.2.3-alpine
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump traefik from 3.5.4 to 3.6.0 in /mender
 ([55c62f6](https://github.com/mendersoftware/mender-helm/commit/55c62f6545cc7a10e0a978aef1f7160b061f1da7))  by @dependabot[bot]


  Bumps traefik from 3.5.4 to 3.6.0.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.6.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...






## mender-7.0.3 - 2025-11-04


### Bug fixes


- Bump traefik from 3.5.3 to 3.5.4 in /mender
 ([2432f56](https://github.com/mendersoftware/mender-helm/commit/2432f56f87a0c65cba4d53a1a12f13277a47d780))  by @dependabot[bot]


  Bumps traefik from 3.5.3 to 3.5.4.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.5.4
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.0.2 - 2025-11-01


### Bug fixes


- Add missing podAnnotations for gui deployment
 ([5c531a6](https://github.com/mendersoftware/mender-helm/commit/5c531a6941700177059e473f8a978ea80e194115))  by @whiite






## mender-7.0.1 - 2025-10-07


### Bug fixes


- Bump redis from 8.2.1-alpine to 8.2.2-alpine in /mender
 ([97e70ec](https://github.com/mendersoftware/mender-helm/commit/97e70ecc547fa347fad902f6bfe958474bcd58b4))  by @dependabot[bot]


  Bumps redis from 8.2.1-alpine to 8.2.2-alpine.

  ---
  updated-dependencies:
  - dependency-name: redis
    dependency-version: 8.2.2-alpine
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump mongo from 8.0.14 to 8.0.15 in /mender
 ([4982e24](https://github.com/mendersoftware/mender-helm/commit/4982e24908b222c2405f6991e9fcc64b20ed2df3))  by @dependabot[bot]


  Bumps mongo from 8.0.14 to 8.0.15.

  ---
  updated-dependencies:
  - dependency-name: mongo
    dependency-version: 8.0.15
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...






## mender-7.0.0 - 2025-09-30


### Bug fixes


- Bump mongo from 8.0.13 to 8.0.14 in /mender
 ([00c53a4](https://github.com/mendersoftware/mender-helm/commit/00c53a4187793c6a3262cad222c910d6f9018e2e))  by @dependabot[bot]


  Bumps mongo from 8.0.13 to 8.0.14.

  ---
  updated-dependencies:
  - dependency-name: mongo
    dependency-version: 8.0.14
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump traefik from 3.5.2 to 3.5.3 in /mender
 ([0e9c6c4](https://github.com/mendersoftware/mender-helm/commit/0e9c6c4d42111b4f3d5eef4fd01f94d0692b3521))  by @dependabot[bot]


  Bumps traefik from 3.5.2 to 3.5.3.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.5.3
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Increase default limits for delta generator
([MEN-8765](https://northerntech.atlassian.net/browse/MEN-8765)) ([9d45e66](https://github.com/mendersoftware/mender-helm/commit/9d45e6655aed8b87793a64a3816965e6bd69e8f6))  by @merlin-northern




### Features


- Bitnami alternatives
 ([7a035bf](https://github.com/mendersoftware/mender-helm/commit/7a035bfa8fd6aae49a49b6cc088d8bd9bd291fb5))  by @oldgiova
  - **BREAKING**: bitnami alternatives


  Includes sample MongoDB and Redis instances for convenient testing
  and development use. These are not suitable for production environments.

  UPGRADE INSTRUCTIONS from 6.x to 7.x:
  If you are using an external MongoDB cluster, you are not affected by this upgrade.
  If you are using the MongoDB Bitnami subchart from the Mender Helm Chart v6.x, you must:

  1. Back up your MongoDB data before the upgrade
  2. Run the upgrade to 7.x
  3. Restore your MongoDB data after the upgrade

  Please note: The MongoDB setup provided with the Mender Helm Chart is
  intended for testing and development purposes only, not for production use.






## mender-6.9.0 - 2025-09-23


### Bug fixes


- *(generate-delta-worker)* Set automigrate to false by default
 ([3f3ded6](https://github.com/mendersoftware/mender-helm/commit/3f3ded61730edef52b4fe2e2074108ee9f6031be))  by @alfrunes

- Bump traefik from 3.5.0 to 3.5.1 in /mender
 ([c71511e](https://github.com/mendersoftware/mender-helm/commit/c71511ecc0fd890afa30d764cc7849b61b2dc0c5))  by @dependabot[bot]


  Bumps traefik from 3.5.0 to 3.5.1.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.5.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Bump traefik from 3.5.1 to 3.5.2 in /mender
 ([f773856](https://github.com/mendersoftware/mender-helm/commit/f7738569507109cee76926b740f5d989392afbda))  by @dependabot[bot]


  Bumps traefik from 3.5.1 to 3.5.2.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.5.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Reload api_gateway when configmap changes
 ([2a0c051](https://github.com/mendersoftware/mender-helm/commit/2a0c051863ab5494cd3ec5066618688fc2440667))  by @oldgiova




### Features


- *(deviceauth)* Add value `device_auth.mountSecrets`
 ([5a83683](https://github.com/mendersoftware/mender-helm/commit/5a83683269cd259c4d59a67bd3fdf367f11bc3e8))  by @alfrunes

- *(tenantadm)* Add value `tenantadm.mountSecrets`
 ([25077d0](https://github.com/mendersoftware/mender-helm/commit/25077d032fd64d798af2e63481138e3e3b62bdae))  by @alfrunes

- *(useradm)* Add value `useradm.mountSecrets`
 ([154336c](https://github.com/mendersoftware/mender-helm/commit/154336cedd7cfb8faf722313e967ee81f070fe9c))  by @alfrunes

- *(workflows)* Set HAVE_DEVICEMONITOR env variable
 ([264482e](https://github.com/mendersoftware/mender-helm/commit/264482e2057c38b6d992457ba1fbb7120a71f5c3))  by @frodeha







## mender-6.8.3 - 2025-08-20


### Bug fixes


- X-mender headers to customResponseHeaders
 ([eea61cf](https://github.com/mendersoftware/mender-helm/commit/eea61cfdb0207417cae9f88f175326503baffb13))  by @oldgiova


  To correctly expose the custom x-mender headers, we have to set them in
  the customResponseHeaders, instead of in the customRequestHeaders, which
  is for client to server communication only.






## mender-6.8.2 - 2025-08-19


### Bug fixes


- Correctly display x-mender headers
 ([9f6fe3a](https://github.com/mendersoftware/mender-helm/commit/9f6fe3a9451021bd91281a30fa8e7e6c43fe29db))  by @oldgiova






## mender-6.8.1 - 2025-08-14


### Bug fixes


- *(api-gateway)* Relax routing version regex to allow experimental
 ([939ce06](https://github.com/mendersoftware/mender-helm/commit/939ce06453cd228a57b192bcd16bbfcdc0ae3a4a))  by @alfrunes


  This commit does not provide any visible change to the application, but
  allows routing to future experimental API endpoints.







## mender-6.8.0 - 2025-08-05


### Bug fixes


- Bump traefik from 3.4.3 to 3.4.4 in /mender
 ([819130c](https://github.com/mendersoftware/mender-helm/commit/819130ca4e9742c02caaf2229bd5b9e1fc09dea5))  by @dependabot[bot]


  Bumps traefik from 3.4.3 to 3.4.4.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.4.4
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Mongodb poddistruptionbudget
 ([c3636cc](https://github.com/mendersoftware/mender-helm/commit/c3636ccade33013588a4a3991338fd0488902bf8))  by @oldgiova


  Don't specify both maxUnavailable and minAvailable which collide in a
  PodDisruptionBudget resource. By default only minAvailable: 1 is kept
  within the internal MongoDB.
- Bump traefik from 3.4.4 to 3.5.0 in /mender
 ([4018692](https://github.com/mendersoftware/mender-helm/commit/4018692ab0d342eaba29c9310d0863e5844d3e76))  by @dependabot[bot]


  Bumps traefik from 3.4.4 to 3.5.0.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.5.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...




### Features


- Update dependency bitnami/mongodb to 16.5.32 (AppVersion: 8.0.11)
([MEN-8594](https://northerntech.atlassian.net/browse/MEN-8594)) ([26854df](https://github.com/mendersoftware/mender-helm/commit/26854df6bf00beff29f7e3fac20195cac8d7d76b))  by @alfrunes


  Upgraded MongoDB to version 8.0. Please refer to MongoDB documentation
  before upgrading https://www.mongodb.com/docs/manual/release-notes/8.0/
  Review the "Upgrade from 7.0 to 8.0" before proceeding with the upgrade.






## mender-6.7.0 - 2025-07-02


### Bug fixes


- Device license count active by default
 ([76d2bb6](https://github.com/mendersoftware/mender-helm/commit/76d2bb66881b6f583705f0e2246f7a7170ce0cc7))  by @oldgiova
- Bump traefik from 3.4.1 to 3.4.3 in /mender
 ([8b20307](https://github.com/mendersoftware/mender-helm/commit/8b20307ebbc6a06a5f50db943ba078ce0663c07e))  by @dependabot[bot]


  Bumps traefik from 3.4.1 to 3.4.3.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.4.3
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...




### Features


- *(api-gateway)* Add deployment annotations to template
 ([15b5998](https://github.com/mendersoftware/mender-helm/commit/15b5998bd110744b631165b117f1305a0abcdf56))  by @chriswiggins







## mender-6.6.1 - 2025-06-18


### Bug Fixes


- Removed duplicated PeriodSeconds
 ([8c2ad46](https://github.com/mendersoftware/mender-helm/commit/8c2ad46d2f5d2459c867fc89bd7329ae4c745ec9))  by @oldgiova






## mender-6.6.0 - 2025-06-18


### Bug Fixes


- Some migration jobs don't run for open source
 ([c9dec92](https://github.com/mendersoftware/mender-helm/commit/c9dec9298954fcc356fe7dd37f1c47e1a1e3cc6e))  by @oldgiova


  The migration jobs for the Workflows and Useradm service are not running
  for the Open Source helm chart by default. This fix enables them.
- Avoid useless gui wait start
 ([0bee899](https://github.com/mendersoftware/mender-helm/commit/0bee899f32b026b7e569761017ba96d38513ac40))  by @oldgiova


  The gui container used to have a js minify build which has been
  refactored long ago and this waiting time is a leftover. Removing it.




### Features


- Automigrate false by default
 ([5ebb642](https://github.com/mendersoftware/mender-helm/commit/5ebb642507e4b35c9ff64ea74b6c7ab1275c5bec))  by @oldgiova


  Switching off the automigrate feature from the services when they start:
  the migration is completely delegated to the jobs invoked by Helm
  Install/Upgrade hooks
- Add value ingress.extraPaths.backend.servicePortNumber
 ([3a4856a](https://github.com/mendersoftware/mender-helm/commit/3a4856aa63110362d664814659d13a8ca0241af0))  by @alfrunes


  The new parameter allows specifying a numeric port number instead of
  name to configure additional ingress routes.






## mender-6.5.0 - 2025-06-06


### Bug Fixes


- Bump traefik from 3.4.0 to 3.4.1 in /mender
 ([a4fd9a3](https://github.com/mendersoftware/mender-helm/commit/a4fd9a302950a93b9f445c7e167e34d19249ebf2))  by @dependabot[bot]


  Bumps traefik from 3.4.0 to 3.4.1.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.4.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Display Mender Version
 ([41a0d0d](https://github.com/mendersoftware/mender-helm/commit/41a0d0d7bcc245a4404ca50a076f7b86ae151799))  by @oldgiova


  Avoid nil pointer exception when default.image.tag is not set




### Features


- Add configurable artifacts upload size
 ([bae5288](https://github.com/mendersoftware/mender-helm/commit/bae5288c8a9c6ee25ae053b8544d207e8c9c6e58))  by @oldgiova
- Add configurable requests data size
 ([da4bc9a](https://github.com/mendersoftware/mender-helm/commit/da4bc9a96762abe98ddf481e0d9d455bfaa16df4))  by @oldgiova






## mender-6.4.2 - 2025-05-27


### Bug Fixes


- Mender server update to 4.0.1
 ([2949f8a](https://github.com/mendersoftware/mender-helm/commit/2949f8a76bde79ed852e859624939e9476481e70))  by @kjaskiewiczz
- Display Mender Version
 ([ef9463d](https://github.com/mendersoftware/mender-helm/commit/ef9463d63092ddb79199e941d53c943b43f64f9e))  by @oldgiova


  Display the actual Mender version based on the computed Tag, not just on
  Chart.Appversion






## mender-6.4.1 - 2025-05-20


### Bug Fixes


- Bump traefik from 3.3.6 to 3.4.0 in /mender
 ([0b970c2](https://github.com/mendersoftware/mender-helm/commit/0b970c2e10332ca232e2329da4fa69cd383a3a52))  by @dependabot[bot]


  Bumps traefik from 3.3.6 to 3.4.0.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.4.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...






## mender-6.4.0 - 2025-05-09


### Bug Fixes


- Bump traefik from 3.3.5 to 3.3.6 in /mender
 ([34da58e](https://github.com/mendersoftware/mender-helm/commit/34da58ed75c81e91c29fe5725b298ab59cf3a36a))  by @dependabot[bot]


  Bumps traefik from 3.3.5 to 3.3.6.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-version: 3.3.6
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...




### Documentation


- Update yaml customize links
 ([3492bef](https://github.com/mendersoftware/mender-helm/commit/3492bef1a84a2b27811d19e778ce7ddaf1d34421))  by @guspan-tanadi




### Features


- Added Mender HTTP headers to display the chart version + name
 ([f513a45](https://github.com/mendersoftware/mender-helm/commit/f513a450651328a158a6b4ac63ca5684be5e83af))  by @mzedel
- Add minReadySeconds
 ([fa14a2d](https://github.com/mendersoftware/mender-helm/commit/fa14a2db7387691b8222c1236ddbd315259dd9a1))  by @oldgiova


  minReadySeconds could be useful when a new deployment came, and you
  have to coinsider the pod ready some time after the readinessProbe
- Slow gui start to startupProbe
 ([f19bdd1](https://github.com/mendersoftware/mender-helm/commit/f19bdd10f7bf5c3306f4e63b2e632ed2685566eb))  by @oldgiova


  The gui container is slow starting because of js minify at container
  startup. Previously, the slow start was managed by minReadySeconds, this
  commit moves it to the startupProbe instead, with an initialDelaySeconds
  of 120s






## mender-6.3.2 - 2025-04-08


### Bug Fixes


- Set ingress namespace explicit
 ([64dba39](https://github.com/mendersoftware/mender-helm/commit/64dba399d3cf7761a159a69179b25f4be36035e9))  by @oldgiova


  When templating the helm chart, the ingress doesn't came with a named
  namespace. This could be an issue when you apply the manifests generated
  from the helm template
- Bump traefik from 3.3.4 to 3.3.5 in /mender
 ([38621a7](https://github.com/mendersoftware/mender-helm/commit/38621a7460bc3aedf58d51dce77f8c0793fa25d3))  by @dependabot[bot]


  Bumps traefik from 3.3.4 to 3.3.5.





### Documentation


- Fixed documented default for redis state
 ([b3c6ecd](https://github.com/mendersoftware/mender-helm/commit/b3c6ecd97dd21a346a6a907e72011f0bc4a93ab6))  by @nickanderson






## mender-6.3.1 - 2025-03-12


### Bug Fixes


- Bump traefik from 3.3.3 to 3.3.4 in /mender
 ([ee48fe1](https://github.com/mendersoftware/mender-helm/commit/ee48fe19502662a28cac58a1ef1ed4d6ebab3b1a))  by @dependabot[bot]


  Bumps traefik from 3.3.3 to 3.3.4.

  ---
  updated-dependencies:
  - dependency-name: traefik
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
- Use mongodb secret variable if present
 ([1c5e091](https://github.com/mendersoftware/mender-helm/commit/1c5e091e3f702f079bbe5157904f9b6db6fccd6a))  by @thall


  If mongodb secret is configured, cronjob will fail to start with error
  message `secret "mongodb-common" not found: CreateContainerConfigError`,
  since the hardcoded secret will be used instead of the configured one.

  This should probably have been updated when this PR was submitted:
  https://github.com/mendersoftware/mender-helm/pull/392






## mender-6.3.0 - 2025-02-27


### Features


- *(api-gateway)* Switch tls certificate to k8s tls type
 ([58687a0](https://github.com/mendersoftware/mender-helm/commit/58687a0a22b809c8c6229f255a981165f8acb4bf))  by @chriswiggins

- Enable featureGates parameter for the k8sTlsSecrets
 ([3c907b6](https://github.com/mendersoftware/mender-helm/commit/3c907b6be200296f9f3cc80028cc9b04de5f3a11))  by @oldgiova


  Commit 58687a0a22b809c8c6229f255a981165f8acb4bf introduces a breaking
  change when using api_gateway.certs.existingSecrets; by introducing the
  featureGates.k8sTlsSecrets option, the new feature is optional.






## mender-6.2.1 - 2025-02-26


### Revert


- "Merge pull request #443 from chriswiggins/feat/apigateway-tls-secret"
 ([3b831be](https://github.com/mendersoftware/mender-helm/commit/3b831be9b25e72f45626ca592cc19ec9fc04a85c))  by @alfrunes


  Retracting breaking change from mender-helm v6.2

  This reverts commit d6979f7529c5a779a1af7a37b64c8811cdd84f29, reversing
  changes made to 7a61679d5b70e0f070a665fd499f4b99e3beb260.






## mender-6.2.0 - 2025-02-26


### Features


- *(api-gateway)* Switch tls certificate to k8s tls type
 ([2117620](https://github.com/mendersoftware/mender-helm/commit/21176200d44d5ab2a4dcad3b5dad45f34f832f63))  by @chriswiggins







## mender-6.1.0 - 2025-02-19


### Features


- Optionals deviceauth cronjobs
 ([a170750](https://github.com/mendersoftware/mender-helm/commit/a17075072d55d5ca7fa2f76d6c40d744357344a5))  by @oldgiova


  You can create custom cronjobs based on the deviceauth service.
  This feature is going to deprecate the device_license_count feature,
  that could be installed as a custom cronjob, with the provided example
  in the Values file.
  The device_license_count key will be removed in the future.






## mender-6.0.1 - 2025-02-12


### Bug Fixes


- Bump traefik from v3.3.1 to 3.3.3 in /mender
 ([c70fe05](https://github.com/mendersoftware/mender-helm/commit/c70fe0504df3a8cf7939a7ad5e5f8e5621b368ac))  by @dependabot[bot]






# Changelog

## [8.7.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.6.3...mender-8.7.0) (2026-12-28)


### Features

* add preStop sleep to inventory ([363776d](https://github.com/mendersoftware/mender-helm/commit/363776da8075279638efe467f23d792198adbf1d))


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.8.3 ([a03bed6](https://github.com/mendersoftware/mender-helm/commit/a03bed6f842fff3bdaf33f5805820e3f2090a39e))
* **deps:** update docker.io/traefik docker tag to v3.8.3 ([eb30cf3](https://github.com/mendersoftware/mender-helm/commit/eb30cf349ca8a55605d3f2cfb2df7b95a872c7c2))
* **deps:** update infrastructure-deps ([c195d5e](https://github.com/mendersoftware/mender-helm/commit/c195d5ef3238c0a3def4ef928b20beb1d724b3e4))
* **deps:** update infrastructure-deps (patch) ([6499d76](https://github.com/mendersoftware/mender-helm/commit/6499d766be072e4d194ec4bace255303182f3c0f))

## [8.6.3](https://github.com/mendersoftware/mender-helm/compare/mender-8.6.2...mender-8.6.3) (2026-12-18)


### Bug Fixes

* remove unused tenantadm signing key ([261b985](https://github.com/mendersoftware/mender-helm/commit/261b9852046ace77fa468a94b1c1db692e33ab9c))
* remove unused tenantadm signing key ([aac301d](https://github.com/mendersoftware/mender-helm/commit/aac301d5f5896b10ef24d3000ea89b933f4569af))

## [8.6.2](https://github.com/mendersoftware/mender-helm/compare/mender-8.6.1...mender-8.6.2) (2026-12-17)


### Bug Fixes

* make useradm and device-auth signing key path configurable ([fbc1f34](https://github.com/mendersoftware/mender-helm/commit/fbc1f34b3369c45f20bac7b7f121cc148df52a5e))
* make useradm and device-auth signing key path configurable ([a23e975](https://github.com/mendersoftware/mender-helm/commit/a23e975de8bdea236076f5c70e0832aa258cb015))

## [8.6.1](https://github.com/mendersoftware/mender-helm/compare/mender-8.6.0...mender-8.6.1) (2026-12-07)


### Bug Fixes

* **deps:** update redis docker tag to v8.10.4 ([b3d55a5](https://github.com/mendersoftware/mender-helm/commit/b3d55a5ce09c5c78744fec111f4ee8f4ba9c0699))
* **deps:** update redis docker tag to v8.10.4 ([a186f14](https://github.com/mendersoftware/mender-helm/commit/a186f14095758a573653a06ea31e77efc8a9aec3))

## [8.6.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.5.4...mender-8.6.0) (2026-11-30)


### Features

* add useradm.insecure_disable_email_verification ([b484dd9](https://github.com/mendersoftware/mender-helm/commit/b484dd967ac15348e9465d2ab7e53c344badf3bf))
* add useradm.insecure_disable_email_verification ([8008866](https://github.com/mendersoftware/mender-helm/commit/8008866f100f6b6ee3d2119c4f4985fb476dac4e))
* enable iot-manager audit logging ([929e96b](https://github.com/mendersoftware/mender-helm/commit/929e96bc32b4cf49f093e5bfa357ffc470d00adc))
* enable iot-manager audit logging ([93f1631](https://github.com/mendersoftware/mender-helm/commit/93f16319e6a9bbddd1b0cc675a2cea875e422d81))


### Bug Fixes

* bump built-in MongoDB to 8.0.38 ([c8f59df](https://github.com/mendersoftware/mender-helm/commit/c8f59df86dc0c466d2f5ed4879d4f5afff649fee))
* bump built-in MongoDB to 8.0.38 ([5f58f4d](https://github.com/mendersoftware/mender-helm/commit/5f58f4d43ea504a030ecfeda6618e101e159dc4e))
* **deps:** update docker.io/traefik docker tag to v3.8.0 ([d19e526](https://github.com/mendersoftware/mender-helm/commit/d19e5262b3f82e615d9967162a73ec31eaaef806))
* **deps:** update docker.io/traefik docker tag to v3.8.0 ([3115d69](https://github.com/mendersoftware/mender-helm/commit/3115d69910db5f8898378131146eb9c2f84339b7))
* keep generated useradm and device-auth keys on upgrade ([f1641e8](https://github.com/mendersoftware/mender-helm/commit/f1641e86c46296510616ea087a17cb38d078bc01))

## [8.5.4](https://github.com/mendersoftware/mender-helm/compare/mender-8.5.3...mender-8.5.4) (2026-11-16)


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.19 ([0524071](https://github.com/mendersoftware/mender-helm/commit/05240718c411221b9faf642a36bc49cf5733ef7c))
* **deps:** update docker.io/traefik docker tag to v3.7.19 ([ba09954](https://github.com/mendersoftware/mender-helm/commit/ba099548340b27394d7639d4b1edbc87d511eb59))

## [8.5.3](https://github.com/mendersoftware/mender-helm/compare/mender-8.5.2...mender-8.5.3) (2026-11-11)


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.18 ([186d4bc](https://github.com/mendersoftware/mender-helm/commit/186d4bca5c5a7d35c527564f72ff1a34459b80a3))
* **deps:** update docker.io/traefik docker tag to v3.7.18 ([d4eb3d1](https://github.com/mendersoftware/mender-helm/commit/d4eb3d1bb5f4d364750f2a94f89bc531666ae5ab))

## [8.5.2](https://github.com/mendersoftware/mender-helm/compare/mender-8.5.1...mender-8.5.2) (2026-11-09)


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.17 ([0d2a14f](https://github.com/mendersoftware/mender-helm/commit/0d2a14f2c4890432396159e52a463291dd283e2d))
* **deps:** update docker.io/traefik docker tag to v3.7.17 ([0d0f09c](https://github.com/mendersoftware/mender-helm/commit/0d0f09c3a4a91f1b846175e814df93fe4c541660))
* **deps:** update redis docker tag to v8.10.3 ([dbb1c50](https://github.com/mendersoftware/mender-helm/commit/dbb1c506f7640ef1d7fad3ead08531cb412b29f9))
* **deps:** update redis docker tag to v8.10.3 ([4345653](https://github.com/mendersoftware/mender-helm/commit/43456532399544f8c71f9b6f522d6a8cc5e0dc61))

## [8.5.1](https://github.com/mendersoftware/mender-helm/compare/mender-8.5.0...mender-8.5.1) (2026-10-26)


### Bug Fixes

* bump appVersion to v4.1.5 ([1a009eb](https://github.com/mendersoftware/mender-helm/commit/1a009ebafc6dd4750c886de9b07bed5d0a534fb3))
* bump appVersion to v4.1.5 ([a96e028](https://github.com/mendersoftware/mender-helm/commit/a96e028a814833b187fc9c4e28cccca7d2c6d28d))
* **deps:** update docker.io/traefik docker tag to v3.7.16 ([16de6bc](https://github.com/mendersoftware/mender-helm/commit/16de6bcd0aaa092d1d2ca20b883997aa2d58954c))
* **deps:** update docker.io/traefik docker tag to v3.7.16 ([edaadf2](https://github.com/mendersoftware/mender-helm/commit/edaadf276c5a033ea4e05ce83778368b9ede35b1))

## [8.5.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.4.2...mender-8.5.0) (2026-10-19)


### Features

* **api-gateway:** forward the tenant info headers ([4d46f8e](https://github.com/mendersoftware/mender-helm/commit/4d46f8e9cb3bdc3356e173acd657856e3fa1a9fa))
* **api-gateway:** forward the tenant info headers ([ea91017](https://github.com/mendersoftware/mender-helm/commit/ea91017e496037f47447ae3b9d1405e529e69a86))


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.15 ([ee7340b](https://github.com/mendersoftware/mender-helm/commit/ee7340bc6fac6be436ae7fd0c888af17a8d0757d))
* **deps:** update docker.io/traefik docker tag to v3.7.15 ([12e7797](https://github.com/mendersoftware/mender-helm/commit/12e7797f873e28bc32d0eaedb2ca4ca9c0b36f58))

## [8.4.2](https://github.com/mendersoftware/mender-helm/compare/mender-8.4.1...mender-8.4.2) (2026-10-14)


### Bug Fixes

* render storage daemon nodeSelector inside the CronJob pod spec ([86d3381](https://github.com/mendersoftware/mender-helm/commit/86d3381fdfe990720c447bd04bb41d1ee48cb0c6))
* render storage daemon nodeSelector inside the CronJob pod spec ([1f3b5cd](https://github.com/mendersoftware/mender-helm/commit/1f3b5cddf3966d39814863d964b76e7c3572cd69))

## [8.4.1](https://github.com/mendersoftware/mender-helm/compare/mender-8.4.0...mender-8.4.1) (2026-10-08)


### Bug Fixes

* read generate-delta-worker service annotations from its own values ([b77146d](https://github.com/mendersoftware/mender-helm/commit/b77146db4ceeae39cb9f73a3d09c96167f6547e7))
* read generate-delta-worker service annotations from its own values ([e878eb4](https://github.com/mendersoftware/mender-helm/commit/e878eb486c109a68ee0dc5c42eef7ac3ac19069e))

## [8.4.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.3.3...mender-8.4.0) (2026-10-07)


### Features

* support topologySpreadConstraints on mender services ([1e80a3f](https://github.com/mendersoftware/mender-helm/commit/1e80a3f4bcb7391f081493692fb2c30ff723b58a))
* support topologySpreadConstraints on mender services ([e9d1b74](https://github.com/mendersoftware/mender-helm/commit/e9d1b742fb6251eac1c4be283620624d70d4412d))


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.14 ([ff08016](https://github.com/mendersoftware/mender-helm/commit/ff08016687c00962a5ee1c5d91bda12b34a8f7b9))
* **deps:** update docker.io/traefik docker tag to v3.7.14 ([28669d3](https://github.com/mendersoftware/mender-helm/commit/28669d300e853c168f82473010d5afbdf616e69e))

## [8.3.3](https://github.com/mendersoftware/mender-helm/compare/mender-8.3.2...mender-8.3.3) (2026-10-05)


### Bug Fixes

* **deps:** update redis docker tag to v8.10.2 ([84bfb98](https://github.com/mendersoftware/mender-helm/commit/84bfb98dc645a10b57c05c347cf674458a0da5f1))
* **deps:** update redis docker tag to v8.10.2 ([9b57c79](https://github.com/mendersoftware/mender-helm/commit/9b57c7989d4b6bad35928a6660e12d817248c31a))

## [8.3.2](https://github.com/mendersoftware/mender-helm/compare/mender-8.3.1...mender-8.3.2) (2026-09-30)


### Bug Fixes

* bump redis from 8.8.1-alpine to 8.10.0-alpine in /mender ([19c7fc0](https://github.com/mendersoftware/mender-helm/commit/19c7fc0f0136e5c9744ae849f21c5b7525dc953b))

## [8.3.1](https://github.com/mendersoftware/mender-helm/compare/mender-8.3.0...mender-8.3.1) (2026-09-25)


### Bug Fixes

* mender-server release 4.1.4 ([2218dd6](https://github.com/mendersoftware/mender-helm/commit/2218dd629fe227528ccb63775185d06ae13f69a3))
* mender-server release 4.1.4 ([e5e7265](https://github.com/mendersoftware/mender-helm/commit/e5e7265138b252899cdc8df00cdb593d486bc5a6))

## [8.3.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.2.3...mender-8.3.0) (2026-09-07)


### Features

* added the rewritten admin panel to the chart ([b26a61d](https://github.com/mendersoftware/mender-helm/commit/b26a61dccb4cb27fc0e08803a024376a1438fffd))
* added the rewritten admin panel to the chart ([f885cc2](https://github.com/mendersoftware/mender-helm/commit/f885cc2c0d587ebf754cddaa61d7506dbef63450))


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.13 ([e9e4cc1](https://github.com/mendersoftware/mender-helm/commit/e9e4cc1c6bb7169d522f20abdf69b86cc849d938))
* **deps:** update docker.io/traefik docker tag to v3.7.13 ([eb1daa0](https://github.com/mendersoftware/mender-helm/commit/eb1daa0425a90427c9e6ffaedc12e3353c5cd3be))

## [8.2.3](https://github.com/mendersoftware/mender-helm/compare/mender-8.2.2...mender-8.2.3) (2026-08-28)


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.12 ([10f6384](https://github.com/mendersoftware/mender-helm/commit/10f6384c8eba10ffcd5fa9dfc7e96121f4416603))
* **deps:** update docker.io/traefik docker tag to v3.7.12 ([31755af](https://github.com/mendersoftware/mender-helm/commit/31755af6a7f195f9e14b14843038f48804edec53))

## [8.2.2](https://github.com/mendersoftware/mender-helm/compare/mender-8.2.1...mender-8.2.2) (2026-08-24)


### Bug Fixes

* **deps:** update docker.io/traefik docker tag to v3.7.11 ([dbe62f5](https://github.com/mendersoftware/mender-helm/commit/dbe62f59d6cae8e708d4d7083f12fc91f8406776))
* **deps:** update docker.io/traefik docker tag to v3.7.11 ([d50d845](https://github.com/mendersoftware/mender-helm/commit/d50d845d87134019d74c7d4ed8eec0bbffd85dc4))

## [8.2.1](https://github.com/mendersoftware/mender-helm/compare/mender-8.2.0...mender-8.2.1) (2026-08-13)


### Bug Fixes

* stop HPA and PDB overrides leaking between services ([a536281](https://github.com/mendersoftware/mender-helm/commit/a5362813b28be108401a21ae4a8cd0c34487d2fe))

## [8.2.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.1.0...mender-8.2.0) (2026-08-10)


### Features

* allow traefik to accept alpha versioned inventory endpoints ([22227cc](https://github.com/mendersoftware/mender-helm/commit/22227cc12a65e8028daf0ce30f4ec6196d6c91c9))
* allow traefik to accept alpha versioned inventory endpoints ([8cc70a3](https://github.com/mendersoftware/mender-helm/commit/8cc70a3695cb06e2bdb9322979e18f2ee9075024))
* default USERADM_JWT_ISSUER to global.url FQDN ([f298fd1](https://github.com/mendersoftware/mender-helm/commit/f298fd12aa62e82fbf7bb326e10874fd762846f5))
* default USERADM_JWT_ISSUER to global.url FQDN ([4555093](https://github.com/mendersoftware/mender-helm/commit/4555093e41972ce0be428e95951fadfed5d20b60))

## [8.1.0](https://github.com/mendersoftware/mender-helm/compare/mender-8.0.0...mender-8.1.0) (2026-07-28)


### Features

* update NoAuth rule to include users/me/email-change/complete ([669f02e](https://github.com/mendersoftware/mender-helm/commit/669f02e9187dc842ecf3aa5219e8afda24a5eea1))
* update NoAuth rule to include users/me/email-change/complete ([39b79ee](https://github.com/mendersoftware/mender-helm/commit/39b79ee8784743c5cc170df91fb7f31abc8c65c3))


### Bug Fixes

* bump mongo from 8.0.26 to 8.0.28 in /mender ([eb68ede](https://github.com/mendersoftware/mender-helm/commit/eb68ede69ed964204761f79ffbdc3e0065c33ce6))
* bump mongo from 8.0.26 to 8.0.28 in /mender ([26a96f7](https://github.com/mendersoftware/mender-helm/commit/26a96f765b3adc08323e5bb1f0bd1cf19589f526))
* bump redis from 8.8.0-alpine to 8.8.1-alpine in /mender ([922ca2c](https://github.com/mendersoftware/mender-helm/commit/922ca2c443795497ad754b406a91b89bd38c8016))
* bump redis from 8.8.0-alpine to 8.8.1-alpine in /mender ([e0aa74e](https://github.com/mendersoftware/mender-helm/commit/e0aa74e5b3e522fb82c3a460e2568fdace54c986))
* bump traefik from v3.7.8 to v3.7.9 in /mender ([962e8e6](https://github.com/mendersoftware/mender-helm/commit/962e8e68097b2e2a880bae640bccb80a5ae6f24f))
* bump traefik from v3.7.8 to v3.7.9 in /mender ([36f0e3e](https://github.com/mendersoftware/mender-helm/commit/36f0e3e66b3e2cb5cfa2b7514f30177234a4e2e3))
* configmap for deviceconnect migration job ([fd2a45f](https://github.com/mendersoftware/mender-helm/commit/fd2a45fc38811b5cc0ba221e4ed188bacd0c67bb))
* configmaps not created for resources created by helm hooks ([d606d5e](https://github.com/mendersoftware/mender-helm/commit/d606d5eb1611655ffdfc75dd59c8e341c3902088))
* configmaps not created for resources created by helm hooks ([2324b41](https://github.com/mendersoftware/mender-helm/commit/2324b412e9f6b231cf28fc862a2d69966eb1c44f))
* mender-server release 4.1.3 ([d13b738](https://github.com/mendersoftware/mender-helm/commit/d13b738c07e53d2d3b3429be15432eb864b04a24))
* mender-server release 4.1.3 ([a4628f0](https://github.com/mendersoftware/mender-helm/commit/a4628f06563ec6e2a7c30effca9f56e6a30acc41))


### Reverts

* "fix: configmaps not created for resources created by helm hooks" ([5043e45](https://github.com/mendersoftware/mender-helm/commit/5043e456e941ab8b970e293bf4a07432e53ed6d8))

## [8.0.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.9.4...mender-8.0.0) (2026-07-20)


### ⚠ BREAKING CHANGES

* featureGates.k8sTlsSecrets is removed. The kubernetes.io/tls Secret type is now unconditional. Existing installs with SSL enabled must delete the api-gateway Secret before upgrading
* device_license_count is removed. The replacement device_auth.cronjobs is now enabled by default with the device-auth-license-count job pre-configured. Existing installs must delete the old CronJob before upgrading to avoid a name conflict.
* NATS subchart

### Features

* move api gateway secrets to kubernetes standard ([1d5c63b](https://github.com/mendersoftware/mender-helm/commit/1d5c63b2e809500576d19c9b9545f253bb9d97ca))
* remove deprecated device_license_count ([827be71](https://github.com/mendersoftware/mender-helm/commit/827be717e3a87ecc82e44dba4bbf64c7acb81145))
* upgrade NATS subchart to 2.14 ([9db3d31](https://github.com/mendersoftware/mender-helm/commit/9db3d311a20f6427cd556b85d93141ad41b0ae56))


### Bug Fixes

* enforce redis_conf_validation in deployments pod template ([4104d63](https://github.com/mendersoftware/mender-helm/commit/4104d63f6718ce9189ef5cdfdb1fd59cb3aa3697))
* guard secret-mongodb-common-prerelease.yaml on existingSecret ([d568a94](https://github.com/mendersoftware/mender-helm/commit/d568a9491066a83e6d2c46bded6360ca9b264b9d))
* reject global.mongodb.existingSecret/URL when internal mongodb is enabled ([2400ba4](https://github.com/mendersoftware/mender-helm/commit/2400ba413c3e192ff024abaf349624ee02854dc7))
* reject nats.existingSecret when internal NATS is enabled ([9900128](https://github.com/mendersoftware/mender-helm/commit/9900128f352878dc24bcd5f668a1d2f9890cb9d3))

## [7.9.4](https://github.com/mendersoftware/mender-helm/compare/mender-7.9.3...mender-7.9.4) (2026-07-20)


### Bug Fixes

* bump traefik from v3.7.7 to v3.7.8 in /mender ([a1352ed](https://github.com/mendersoftware/mender-helm/commit/a1352edd46c6a585349c3019bc05974d6ccb9b4c))
* bump traefik from v3.7.7 to v3.7.8 in /mender ([5511f1e](https://github.com/mendersoftware/mender-helm/commit/5511f1e5df1a42ce69736d828e52e4fba2ea1304))

## [7.9.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.9.2...mender-7.9.3) (2026-07-15)


### Bug Fixes

* bump traefik from v3.7.6 to v3.7.7 in /mender ([446a991](https://github.com/mendersoftware/mender-helm/commit/446a9915c5ed58ada1b12507be0f2c762b7caea2))
* bump traefik from v3.7.6 to v3.7.7 in /mender ([eb05bbe](https://github.com/mendersoftware/mender-helm/commit/eb05bbedba6f9c240281562f3b1bf243c02c545b))

## [7.9.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.9.1...mender-7.9.2) (2026-07-10)


### Bug Fixes

* set AppVersion to latest version of Mender Server Enterprise (v4.1.2) ([c3453e4](https://github.com/mendersoftware/mender-helm/commit/c3453e4728608b4bde35826a743a0e0e0c2cf6bd))
* set AppVersion to latest version of Mender Server Enterprise (v4.1.2) ([7cd322b](https://github.com/mendersoftware/mender-helm/commit/7cd322b67efd56c337d3114bcee1f219079e1916))

## [7.9.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.9.0...mender-7.9.1) (2026-07-07)


### Bug Fixes

* bump traefik from v3.7.5 to v3.7.6 in /mender ([3fe8be6](https://github.com/mendersoftware/mender-helm/commit/3fe8be6d4a58ab93904086b70a876d126bdcdf2e))
* bump traefik from v3.7.5 to v3.7.6 in /mender ([b593832](https://github.com/mendersoftware/mender-helm/commit/b5938328b1555c5667739b406a7925faa961a2e6))

## [7.9.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.8.1...mender-7.9.0) (2026-07-06)


### Features

* **deviceconnect:** add ConfigMap for mounting file configuration ([729faf9](https://github.com/mendersoftware/mender-helm/commit/729faf9db0ceee60bc861935b2ca0a95aeb7bb8f))
* **deviceconnect:** add ConfigMap for mounting file configuration ([c06a39c](https://github.com/mendersoftware/mender-helm/commit/c06a39cb21fd7a783c0f1a3bd1002c532fef2ae8))
* **devicemonitor:** add base url for devicemonitor, needed for security email sending ([4a8faef](https://github.com/mendersoftware/mender-helm/commit/4a8faef0105ea1c0960a98fbca9724a72967f366))


### Bug Fixes

* bump mongo from 8.0.23 to 8.0.26 in /mender ([f3a2bbe](https://github.com/mendersoftware/mender-helm/commit/f3a2bbe1bce660e8646e2dbda0d732a47517d036))
* bump mongo from 8.0.23 to 8.0.26 in /mender ([843119d](https://github.com/mendersoftware/mender-helm/commit/843119d9663996d4411755d286ceb4712e46b253))
* bump traefik from v3.7.1 to v3.7.4 in /mender ([fdc8528](https://github.com/mendersoftware/mender-helm/commit/fdc8528f407fa6040ac048d9cbbbaaca52d875bb))
* bump traefik from v3.7.1 to v3.7.4 in /mender ([0e30b20](https://github.com/mendersoftware/mender-helm/commit/0e30b203fd82807e980963b25a50e8097b928ef3))
* bump traefik from v3.7.4 to v3.7.5 in /mender ([e4a137d](https://github.com/mendersoftware/mender-helm/commit/e4a137d54415d6be790e7cbebad5811ad12b65d9))
* bump traefik from v3.7.4 to v3.7.5 in /mender ([a8c0f45](https://github.com/mendersoftware/mender-helm/commit/a8c0f45b1930e278f8311a09d0b7fdbfd4a339e8))

## [7.8.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.8.0...mender-7.8.1) (2026-06-05)


### Bug Fixes

* bump redis from 8.6.3-alpine to 8.8.0-alpine in /mender ([999faba](https://github.com/mendersoftware/mender-helm/commit/999faba45634a645f7027af884f0e1a94a1d2a7b))
* bump redis from 8.6.3-alpine to 8.8.0-alpine in /mender ([84c4f5d](https://github.com/mendersoftware/mender-helm/commit/84c4f5dbea8e7b3245ffc660ee8e4364f427ceb4))

## [7.8.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.7.4...mender-7.8.0) (2026-06-05)


### Features

* add cronjobs template to useradm ([ad289b4](https://github.com/mendersoftware/mender-helm/commit/ad289b441062c80ed8f2be9399ea060102369f67))
* add cronjobs template to useradm ([86d269a](https://github.com/mendersoftware/mender-helm/commit/86d269a658fd315c33814b26336f20980a5d5766))

## [7.7.4](https://github.com/mendersoftware/mender-helm/compare/mender-7.7.3...mender-7.7.4) (2026-05-28)


### Bug Fixes

* **generate-delta-worker:** removed wrong maxSurge option ([7db25b2](https://github.com/mendersoftware/mender-helm/commit/7db25b2d2e65bcc22dbcaba66dca87b1ee0f49af))
* **generate-delta-worker:** removed wrong maxSurge option ([c7bc9bf](https://github.com/mendersoftware/mender-helm/commit/c7bc9bfe30a7c57d1751c92481c41267fdf86ba8))

## [7.7.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.7.2...mender-7.7.3) (2026-05-26)


### Bug Fixes

* remove invalid progressDeadlineSeconds from statefulset ([48a5a60](https://github.com/mendersoftware/mender-helm/commit/48a5a60ac913493ee0f03ed966e8a1d2605538e1))
* remove invalid progressDeadlineSeconds from statefulset ([1f814bb](https://github.com/mendersoftware/mender-helm/commit/1f814bbdf782132c7e427ca3652aa53f2d7ee5b5))

## [7.7.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.7.1...mender-7.7.2) (2026-05-19)


### Bug Fixes

* bump mongo from 8.0.21 to 8.0.23 in /mender ([e978e70](https://github.com/mendersoftware/mender-helm/commit/e978e7081c025d851d93843f5e4b2cd292dbd0a7))
* bump mongo from 8.0.21 to 8.0.23 in /mender ([48095bd](https://github.com/mendersoftware/mender-helm/commit/48095bda18034c96e0cc0f4be351f9445278ad35))

## [7.7.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.7.0...mender-7.7.1) (2026-05-15)


### Bug Fixes

* bump traefik from v3.6.15 to v3.7.1 in /mender ([e584364](https://github.com/mendersoftware/mender-helm/commit/e584364b557e49746a301f67fef093fe0f5ff486))
* bump traefik from v3.6.15 to v3.7.1 in /mender ([aa2be2d](https://github.com/mendersoftware/mender-helm/commit/aa2be2d6ed66395ae3417dac9b43d652f46b2c01))

## [7.7.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.6.3...mender-7.7.0) (2026-05-08)


### Features

* **api-gateway:** add preStop sleep and terminationGracePeriodSeconds ([718a7a9](https://github.com/mendersoftware/mender-helm/commit/718a7a90666d24a079b5949738cdbb574aef7c15))

## [7.6.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.6.2...mender-7.6.3) (2026-05-05)


### Bug Fixes

* bump mongo from 8.0.20 to 8.0.21 in /mender ([e5da926](https://github.com/mendersoftware/mender-helm/commit/e5da9265c9e59142c21fcc877e264a11c511c995))
* bump mongo from 8.0.20 to 8.0.21 in /mender ([6b80d9d](https://github.com/mendersoftware/mender-helm/commit/6b80d9d1d9f13319343a8d6faef47d8eb5613ef7))
* bump traefik from v3.6.14 to v3.6.15 in /mender ([0231252](https://github.com/mendersoftware/mender-helm/commit/0231252451e4c970ebaf65ac5c4618a5a1ba387e))
* bump traefik from v3.6.14 to v3.6.15 in /mender ([a7a0705](https://github.com/mendersoftware/mender-helm/commit/a7a0705b9592d96803aaaa2d768b8e9f3c1eca83))

## [7.6.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.6.1...mender-7.6.2) (2026-04-28)


### Bug Fixes

* bump traefik from v3.6.13 to v3.6.14 in /mender ([78bf0b4](https://github.com/mendersoftware/mender-helm/commit/78bf0b4cf732008f37462e567f622c75f49a162b))
* bump traefik from v3.6.13 to v3.6.14 in /mender ([d947754](https://github.com/mendersoftware/mender-helm/commit/d947754b30e3c846b0352533bebe718913460d4c))

## [7.6.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.6.0...mender-7.6.1) (2026-04-14)


### Bug Fixes

* bump traefik from v3.6.12 to v3.6.13 in /mender ([9dd41e5](https://github.com/mendersoftware/mender-helm/commit/9dd41e56cc58b91ebfdd6a2c3d550b71485c4ef7))
* bump traefik from v3.6.12 to v3.6.13 in /mender ([3ae14bb](https://github.com/mendersoftware/mender-helm/commit/3ae14bbe0d41092d24dd17ce74994ce6cd888294))

## [7.6.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.9...mender-7.6.0) (2026-04-13)


### Features

* added inventory addr to tenantadm pod template ([627b745](https://github.com/mendersoftware/mender-helm/commit/627b745c0d3a0e35caf2ceb22b9f0c17f5970511))

## [7.5.9](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.8...mender-7.5.9) (2026-04-08)


### Features

* update AppVersion to the latest version of Mender Server Enterprise (v4.1.1) ([ce4834a](https://github.com/mendersoftware/mender-helm/commit/ce4834a67869d997ce51c9b5d0fe0cf1be40f84a))


### Bug Fixes

* update AppVersion to the latest version of Mender Server Enterprise (v4.1.1) ([f349b4c](https://github.com/mendersoftware/mender-helm/commit/f349b4cd2db22ca7a59d5960c2ebda627be652d5))

## [7.5.8](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.7...mender-7.5.8) (2026-03-31)


### Bug Fixes

* bump redis from 8.6.1-alpine to 8.6.2-alpine in /mender ([cafcbcc](https://github.com/mendersoftware/mender-helm/commit/cafcbcce1879386a206b93de32bcd3479ad39912))
* bump redis from 8.6.1-alpine to 8.6.2-alpine in /mender ([a0b73d1](https://github.com/mendersoftware/mender-helm/commit/a0b73d15679243eb572a341c902c389a1c5190f3))
* bump traefik from v3.6.11 to v3.6.12 in /mender ([15deed1](https://github.com/mendersoftware/mender-helm/commit/15deed1a79a52143832535aa03c777e31f68583a))
* bump traefik from v3.6.11 to v3.6.12 in /mender ([72426af](https://github.com/mendersoftware/mender-helm/commit/72426af4372adad5451ebae067b8c566f95f1221))

## [7.5.7](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.6...mender-7.5.7) (2026-03-23)


### Bug Fixes

* bump mongo from 8.0.16 to 8.0.20 in /mender ([0d2062c](https://github.com/mendersoftware/mender-helm/commit/0d2062cb8ed79f1fb29403be692ed1c1e15fc7ed))
* bump mongo from 8.0.16 to 8.0.20 in /mender ([c9071f3](https://github.com/mendersoftware/mender-helm/commit/c9071f35a463bef599fb778365718ae83601b8c3))
* bump traefik from v3.6.10 to v3.6.11 in /mender ([2eecd35](https://github.com/mendersoftware/mender-helm/commit/2eecd3558a73a395bee1daa9b4d0ef4b6ea2a216))
* bump traefik from v3.6.10 to v3.6.11 in /mender ([2a01e2a](https://github.com/mendersoftware/mender-helm/commit/2a01e2a7af8551f77c2f584c6638e5d8903c73c7))

## [7.5.6](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.5...mender-7.5.6) (2026-03-09)


### Bug Fixes

* bump traefik from v3.6.9 to v3.6.10 in /mender ([6271965](https://github.com/mendersoftware/mender-helm/commit/6271965a3e8d2e806b61f95823c680b1f62428b4))
* bump traefik from v3.6.9 to v3.6.10 in /mender ([2649c9b](https://github.com/mendersoftware/mender-helm/commit/2649c9bad89cce25e275e11b4b1d17f840686542))

## [7.5.5](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.4...mender-7.5.5) (2026-03-03)


### Bug Fixes

* bump redis from 8.6.0-alpine to 8.6.1-alpine in /mender ([303c542](https://github.com/mendersoftware/mender-helm/commit/303c542dfe6785431eaa00ac401b728ea6b5b222))
* bump redis from 8.6.0-alpine to 8.6.1-alpine in /mender ([bc91fa3](https://github.com/mendersoftware/mender-helm/commit/bc91fa3b6a20e33c786a03c6bd33baa03c9d8173))

## [7.5.4](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.3...mender-7.5.4) (2026-02-26)


### Bug Fixes

* bump redis from 8.4.0-alpine to 8.6.0-alpine in /mender ([4ae7e56](https://github.com/mendersoftware/mender-helm/commit/4ae7e5672445b4d75f6faa38b0ae977044ef9564))

## [7.5.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.2...mender-7.5.3) (2026-02-17)


### Bug Fixes

* bump traefik from 3.6.7 to 3.6.8 in /mender ([933b503](https://github.com/mendersoftware/mender-helm/commit/933b5039827de97af95464849faebf1545531eea))
* bump traefik from 3.6.7 to 3.6.8 in /mender ([e1085ae](https://github.com/mendersoftware/mender-helm/commit/e1085ae412a041d3f676f872b1f733facebc304e))

## [7.5.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.1...mender-7.5.2) (2026-01-26)


### Bug Fixes

* resolve CORS issue by adding port support ([f7940ec](https://github.com/mendersoftware/mender-helm/commit/f7940eca738375f94215d08151a06542794c0896))
* resolve CORS issue by adding port support ([264bc08](https://github.com/mendersoftware/mender-helm/commit/264bc082355b1d050028cb7f0d9a85f0ae1a86d4))

## [7.5.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.5.0...mender-7.5.1) (2026-01-20)


### Bug Fixes

* bump traefik from v3.6.6 to 3.6.7 in /mender ([5ddd725](https://github.com/mendersoftware/mender-helm/commit/5ddd7258e5238ef97ef098cd33f36e67e322f05a))
* bump traefik from v3.6.6 to 3.6.7 in /mender ([4fe12e3](https://github.com/mendersoftware/mender-helm/commit/4fe12e371a2d79330b369462b7022546fd42ffb8))

## [7.5.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.4.0...mender-7.5.0) (2026-01-13)


### Features

* mender server update to 4.1.0 ([50543f4](https://github.com/mendersoftware/mender-helm/commit/50543f444dd6c5abab90cc9378c8e78e137c8866))
* mender server update to 4.1.0 ([86e9c84](https://github.com/mendersoftware/mender-helm/commit/86e9c8437d3051650c5c530d1c73dc9c2e2d4e08))

## [7.4.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.6...mender-7.4.0) (2026-01-07)


### Features

* **workflows:** add optional hpa ([f06ec51](https://github.com/mendersoftware/mender-helm/commit/f06ec51c515177e0d31c61f2ed4ffa9c623c8402))

## [7.3.6](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.5...mender-7.3.6) (2025-12-31)


### Bug Fixes

* bump traefik from 3.6.4 to 3.6.5 in /mender ([eefb6df](https://github.com/mendersoftware/mender-helm/commit/eefb6df1ae3f6740b599231a4bcb2f41b9480229))
* bump traefik from 3.6.4 to 3.6.5 in /mender ([653b8b5](https://github.com/mendersoftware/mender-helm/commit/653b8b5fd4b3eb0abb1ad2964cc30cb6b273fa38))

## [7.3.5](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.4...mender-7.3.5) (2025-12-10)


### Bug Fixes

* **deployments:** reload when configmap changes ([82686f8](https://github.com/mendersoftware/mender-helm/commit/82686f81eba4392834ab99d1c7eb4f641bc5e66c))

## [7.3.4](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.3...mender-7.3.4) (2025-12-09)


### Bug Fixes

* **deployments:** fix correct naming for prerelease cm ([e1ac409](https://github.com/mendersoftware/mender-helm/commit/e1ac4092a498b5a5f8e34e605d63ced3a4558247))

## [7.3.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.2...mender-7.3.3) (2025-12-09)


### Bug Fixes

* **deployments:** handle prerelease configmap ([2305452](https://github.com/mendersoftware/mender-helm/commit/230545231eb171f73da102e875e916947ffd0251))

## [7.3.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.1...mender-7.3.2) (2025-12-09)


### Bug Fixes

* bump traefik from 3.6.2 to 3.6.4 in /mender ([28b1fcd](https://github.com/mendersoftware/mender-helm/commit/28b1fcd95c23fb8c8bb87a0828dc77bab63d7438))

## [7.3.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.3.0...mender-7.3.1) (2025-12-05)


### Bug Fixes

* bump mongo from 8.0.15 to 8.0.16 in /mender ([9ae6278](https://github.com/mendersoftware/mender-helm/commit/9ae627837a0dbf661853983ebc6dba37b86ea402))

## [7.3.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.2.1...mender-7.3.0) (2025-12-04)


### Features

* **workflows:** add value `workflows.nats.replicas` ([c49f804](https://github.com/mendersoftware/mender-helm/commit/c49f8048e37b13717a7782553714144ff7135ae9))
* **workflows:** add value `workflows.nats.replicas` ([9c2b114](https://github.com/mendersoftware/mender-helm/commit/9c2b114e73a7f1b1fe6bcb77158c69248b0eb077))

## [7.2.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.2.0...mender-7.2.1) (2025-11-25)


### Bug Fixes

* bump redis from 8.2.3-alpine to 8.4.0-alpine in /mender ([31f5eee](https://github.com/mendersoftware/mender-helm/commit/31f5eeeece12ac208b7f1cc49957567184528adc))
* bump redis from 8.2.3-alpine to 8.4.0-alpine in /mender ([6969656](https://github.com/mendersoftware/mender-helm/commit/6969656e00dae57020932891d52e073f79a3aec5))
* bump traefik from 3.6.0 to 3.6.2 in /mender ([6b65893](https://github.com/mendersoftware/mender-helm/commit/6b6589357b8eef003dcc0d4529c6c98dcafba068))
* bump traefik from 3.6.0 to 3.6.2 in /mender ([fb0f52f](https://github.com/mendersoftware/mender-helm/commit/fb0f52f087f69104dceb696f436504256e9db297))

## [7.2.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.1.1...mender-7.2.0) (2025-11-24)


### Features

* Added value deployments.config for overwriting config.yaml ([c38e181](https://github.com/mendersoftware/mender-helm/commit/c38e181b07350f9d0be109257139e041fab5354f))

## [7.1.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.1.0...mender-7.1.1) (2025-11-13)


### Bug Fixes

* right PodDisruptionBudget selector ([d4acbd9](https://github.com/mendersoftware/mender-helm/commit/d4acbd92ebb000a7513fb392a8c171900a187b8a))
* right PodDisruptionBudget selector ([4ad0b5d](https://github.com/mendersoftware/mender-helm/commit/4ad0b5d08892139465cef69c0cf61e941e7c4d74))

## [7.1.0](https://github.com/mendersoftware/mender-helm/compare/mender-7.0.4...mender-7.1.0) (2025-11-12)


### Features

* Added value `api_gateway.customEnv` ([7ec2f1a](https://github.com/mendersoftware/mender-helm/commit/7ec2f1a115e5455e58986f94b943b5acd4fd94a0))
* Added value `api_gateway.customEnv` ([19eac9a](https://github.com/mendersoftware/mender-helm/commit/19eac9a2f28e53b98cadc5cede199c04c8d9815b))


### Bug Fixes

* **tenantadm:** remove duplicate devicemonitor alert rate limit rule ([457ac3a](https://github.com/mendersoftware/mender-helm/commit/457ac3a37c2b7e774c95575d314459b43e6d6390))

## [7.0.4](https://github.com/mendersoftware/mender-helm/compare/mender-7.0.3...mender-7.0.4) (2025-11-11)


### Bug Fixes

* bump redis from 8.2.2-alpine to 8.2.3-alpine in /mender ([278e2f8](https://github.com/mendersoftware/mender-helm/commit/278e2f8c84baa63f2d0c0f4149b0b34867fa20e1))
* bump redis from 8.2.2-alpine to 8.2.3-alpine in /mender ([73d360a](https://github.com/mendersoftware/mender-helm/commit/73d360a22d6885c3e4a848022041232d6e464012))
* bump traefik from 3.5.4 to 3.6.0 in /mender ([e1ef882](https://github.com/mendersoftware/mender-helm/commit/e1ef882338b385c2c041cdea56fce9288c8eecb6))
* bump traefik from 3.5.4 to 3.6.0 in /mender ([55c62f6](https://github.com/mendersoftware/mender-helm/commit/55c62f6545cc7a10e0a978aef1f7160b061f1da7))

## [7.0.3](https://github.com/mendersoftware/mender-helm/compare/mender-7.0.2...mender-7.0.3) (2025-11-04)


### Bug Fixes

* bump traefik from 3.5.3 to 3.5.4 in /mender ([9e72bfa](https://github.com/mendersoftware/mender-helm/commit/9e72bfa74702a7cfce261d3115f1337774d510ee))
* bump traefik from 3.5.3 to 3.5.4 in /mender ([2432f56](https://github.com/mendersoftware/mender-helm/commit/2432f56f87a0c65cba4d53a1a12f13277a47d780))

## [7.0.2](https://github.com/mendersoftware/mender-helm/compare/mender-7.0.1...mender-7.0.2) (2025-11-01)


### Bug Fixes

* add missing podAnnotations for gui deployment ([3f08462](https://github.com/mendersoftware/mender-helm/commit/3f08462d526510aed6d9bb0d614e012e2b280b74))
* add missing podAnnotations for gui deployment ([5c531a6](https://github.com/mendersoftware/mender-helm/commit/5c531a6941700177059e473f8a978ea80e194115))

## [7.0.1](https://github.com/mendersoftware/mender-helm/compare/mender-7.0.0...mender-7.0.1) (2025-10-07)


### Bug Fixes

* bump mongo from 8.0.14 to 8.0.15 in /mender ([9940f36](https://github.com/mendersoftware/mender-helm/commit/9940f3660a04ddd245ff5cf04fb34492088ea622))
* bump mongo from 8.0.14 to 8.0.15 in /mender ([4982e24](https://github.com/mendersoftware/mender-helm/commit/4982e24908b222c2405f6991e9fcc64b20ed2df3))
* bump redis from 8.2.1-alpine to 8.2.2-alpine in /mender ([42aa4bf](https://github.com/mendersoftware/mender-helm/commit/42aa4bf6fb4ccb20039bc9f6f1d138ef2bfd0215))
* bump redis from 8.2.1-alpine to 8.2.2-alpine in /mender ([97e70ec](https://github.com/mendersoftware/mender-helm/commit/97e70ecc547fa347fad902f6bfe958474bcd58b4))

## [7.0.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.9.0...mender-7.0.0) (2025-09-30)

### Features
* bitnami alternatives ([7a035bf](https://github.com/mendersoftware/mender-helm/commit/7a035bfa8fd6aae49a49b6cc088d8bd9bd291fb5))

### Bug Fixes

* bump mongo from 8.0.13 to 8.0.14 in /mender ([809c3ea](https://github.com/mendersoftware/mender-helm/commit/809c3ea92f1c9ef91b3af2c45e6e2c025307f1f7))
* bump mongo from 8.0.13 to 8.0.14 in /mender ([00c53a4](https://github.com/mendersoftware/mender-helm/commit/00c53a4187793c6a3262cad222c910d6f9018e2e))
* bump traefik from 3.5.2 to 3.5.3 in /mender ([255ee65](https://github.com/mendersoftware/mender-helm/commit/255ee65a9356fecb30e50dd7299a7b10aa888b5c))
* bump traefik from 3.5.2 to 3.5.3 in /mender ([0e9c6c4](https://github.com/mendersoftware/mender-helm/commit/0e9c6c4d42111b4f3d5eef4fd01f94d0692b3521))
* increase default limits for delta generator ([b6430d2](https://github.com/mendersoftware/mender-helm/commit/b6430d26d8e0cc4381df41ae01b4bf8e6bae2e1b))
* increase default limits for delta generator ([9d45e66](https://github.com/mendersoftware/mender-helm/commit/9d45e6655aed8b87793a64a3816965e6bd69e8f6))


## [6.9.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.8.3...mender-6.9.0) (2025-09-23)


### Features

* **deviceauth:** Add value `device_auth.mountSecrets` ([5a83683](https://github.com/mendersoftware/mender-helm/commit/5a83683269cd259c4d59a67bd3fdf367f11bc3e8))
* **tenantadm:** Add value `tenantadm.mountSecrets` ([25077d0](https://github.com/mendersoftware/mender-helm/commit/25077d032fd64d798af2e63481138e3e3b62bdae))
* **useradm:** Add value `useradm.mountSecrets` ([154336c](https://github.com/mendersoftware/mender-helm/commit/154336cedd7cfb8faf722313e967ee81f070fe9c))
* **workflows:** set HAVE_DEVICEMONITOR env variable ([264482e](https://github.com/mendersoftware/mender-helm/commit/264482e2057c38b6d992457ba1fbb7120a71f5c3))


### Bug Fixes

* bump traefik from 3.5.0 to 3.5.1 in /mender ([accc7e1](https://github.com/mendersoftware/mender-helm/commit/accc7e1f143a4e0d1d267e1754c8c57e372232c1))
* bump traefik from 3.5.0 to 3.5.1 in /mender ([c71511e](https://github.com/mendersoftware/mender-helm/commit/c71511ecc0fd890afa30d764cc7849b61b2dc0c5))
* bump traefik from 3.5.1 to 3.5.2 in /mender ([a31203d](https://github.com/mendersoftware/mender-helm/commit/a31203d79cf2dd3f0dc3f1731a068511b3c9c112))
* bump traefik from 3.5.1 to 3.5.2 in /mender ([f773856](https://github.com/mendersoftware/mender-helm/commit/f7738569507109cee76926b740f5d989392afbda))
* **generate-delta-worker:** Set automigrate to false by default ([82242b6](https://github.com/mendersoftware/mender-helm/commit/82242b6477d2cc3176a757f25730ccdf7221cf99))
* **generate-delta-worker:** Set automigrate to false by default ([3f3ded6](https://github.com/mendersoftware/mender-helm/commit/3f3ded61730edef52b4fe2e2074108ee9f6031be))
* reload api_gateway when configmap changes ([6efda3f](https://github.com/mendersoftware/mender-helm/commit/6efda3f2f84234ecb99e3593e9fcf10759843dc6))
* reload api_gateway when configmap changes ([2a0c051](https://github.com/mendersoftware/mender-helm/commit/2a0c051863ab5494cd3ec5066618688fc2440667))

## [6.8.3](https://github.com/mendersoftware/mender-helm/compare/mender-6.8.2...mender-6.8.3) (2025-08-20)


### Bug Fixes

* x-mender headers to customResponseHeaders ([f697f83](https://github.com/mendersoftware/mender-helm/commit/f697f8310bb46a4d4f03e531eadc616f22b4f59d))
* x-mender headers to customResponseHeaders ([eea61cf](https://github.com/mendersoftware/mender-helm/commit/eea61cfdb0207417cae9f88f175326503baffb13))

## [6.8.2](https://github.com/mendersoftware/mender-helm/compare/mender-6.8.1...mender-6.8.2) (2025-08-19)


### Bug Fixes

* correctly display x-mender headers ([13f0bb0](https://github.com/mendersoftware/mender-helm/commit/13f0bb0a204fa081fa7b04a7a81c41152268267d))
* correctly display x-mender headers ([9f6fe3a](https://github.com/mendersoftware/mender-helm/commit/9f6fe3a9451021bd91281a30fa8e7e6c43fe29db))

## [6.8.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.8.0...mender-6.8.1) (2025-08-14)


### Bug Fixes

* **api-gateway:** Relax routing version regex to allow experimental ([e6c381a](https://github.com/mendersoftware/mender-helm/commit/e6c381a5ec0a6d68f2698f41dd61a409a4796ef0))
* **api-gateway:** Relax routing version regex to allow experimental ([939ce06](https://github.com/mendersoftware/mender-helm/commit/939ce06453cd228a57b192bcd16bbfcdc0ae3a4a))

## [6.8.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.7.0...mender-6.8.0) (2025-08-05)


### Features

* Update dependency bitnami/mongodb to 16.5.32 (AppVersion: 8.0.11) ([de817b5](https://github.com/mendersoftware/mender-helm/commit/de817b563c186f33fbbff5c86cb27b9bb7ce0bcc))
* Update dependency bitnami/mongodb to 16.5.32 (AppVersion: 8.0.11) ([26854df](https://github.com/mendersoftware/mender-helm/commit/26854df6bf00beff29f7e3fac20195cac8d7d76b))


### Bug Fixes

* bump traefik from 3.4.3 to 3.4.4 in /mender ([44bca94](https://github.com/mendersoftware/mender-helm/commit/44bca94c15f2d6d610fc995abf1d661b3e0c00f6))
* bump traefik from 3.4.3 to 3.4.4 in /mender ([819130c](https://github.com/mendersoftware/mender-helm/commit/819130ca4e9742c02caaf2229bd5b9e1fc09dea5))
* bump traefik from 3.4.4 to 3.5.0 in /mender ([ae29c3d](https://github.com/mendersoftware/mender-helm/commit/ae29c3df2280da5fafa64a76d89eaaed5152a1f5))
* bump traefik from 3.4.4 to 3.5.0 in /mender ([4018692](https://github.com/mendersoftware/mender-helm/commit/4018692ab0d342eaba29c9310d0863e5844d3e76))
* mongodb poddistruptionbudget ([968b474](https://github.com/mendersoftware/mender-helm/commit/968b4744b0d996d068f5b6a6cb7f3dc635499d73))
* mongodb poddistruptionbudget ([c3636cc](https://github.com/mendersoftware/mender-helm/commit/c3636ccade33013588a4a3991338fd0488902bf8))

## [6.7.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.6.1...mender-6.7.0) (2025-07-02)


### Features

* **api-gateway:** add deployment annotations to template ([15b5998](https://github.com/mendersoftware/mender-helm/commit/15b5998bd110744b631165b117f1305a0abcdf56))


### Bug Fixes

* bump traefik from 3.4.1 to 3.4.3 in /mender ([b2ad3da](https://github.com/mendersoftware/mender-helm/commit/b2ad3da54f6f5f622865d34758137946c5a3a831))
* bump traefik from 3.4.1 to 3.4.3 in /mender ([8b20307](https://github.com/mendersoftware/mender-helm/commit/8b20307ebbc6a06a5f50db943ba078ce0663c07e))

## [6.6.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.6.0...mender-6.6.1) (2025-06-18)


### Bug Fixes

* removed duplicated PeriodSeconds ([f0a313c](https://github.com/mendersoftware/mender-helm/commit/f0a313c373de4e0f6d452a2e0c00a31adb75ca1d))
* removed duplicated PeriodSeconds ([8c2ad46](https://github.com/mendersoftware/mender-helm/commit/8c2ad46d2f5d2459c867fc89bd7329ae4c745ec9))

## [6.6.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.5.0...mender-6.6.0) (2025-06-18)


### Features

* Add value ingress.extraPaths.backend.servicePortNumber ([c11e7b0](https://github.com/mendersoftware/mender-helm/commit/c11e7b0ca5b8725f22d270a650428a8e00ed9a99))
* Add value ingress.extraPaths.backend.servicePortNumber ([3a4856a](https://github.com/mendersoftware/mender-helm/commit/3a4856aa63110362d664814659d13a8ca0241af0))
* automigrate false by default ([63ace82](https://github.com/mendersoftware/mender-helm/commit/63ace820be478c6a51e0664b9d8e087f84df2cb1))
* automigrate false by default ([5ebb642](https://github.com/mendersoftware/mender-helm/commit/5ebb642507e4b35c9ff64ea74b6c7ab1275c5bec))


### Bug Fixes

* avoid useless gui wait start ([46e148d](https://github.com/mendersoftware/mender-helm/commit/46e148d17ab125001ecf0ab47895086b84a2b76d))
* avoid useless gui wait start ([0bee899](https://github.com/mendersoftware/mender-helm/commit/0bee899f32b026b7e569761017ba96d38513ac40))
* some migration jobs don't run for open source ([4601995](https://github.com/mendersoftware/mender-helm/commit/4601995e5b91036244f2ed5ab8ed2bed85e9dcf5))
* some migration jobs don't run for open source ([c9dec92](https://github.com/mendersoftware/mender-helm/commit/c9dec9298954fcc356fe7dd37f1c47e1a1e3cc6e))

## [6.5.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.4.2...mender-6.5.0) (2025-06-06)


### Features

* add configurable artifacts upload size ([4b919ce](https://github.com/mendersoftware/mender-helm/commit/4b919ce09a49809fc67c00df5d754a1d408ffa3a))
* add configurable artifacts upload size ([bae5288](https://github.com/mendersoftware/mender-helm/commit/bae5288c8a9c6ee25ae053b8544d207e8c9c6e58))
* add configurable requests data size ([da4bc9a](https://github.com/mendersoftware/mender-helm/commit/da4bc9a96762abe98ddf481e0d9d455bfaa16df4))


### Bug Fixes

* bump traefik from 3.4.0 to 3.4.1 in /mender ([f796911](https://github.com/mendersoftware/mender-helm/commit/f7969118dff2b103006078fa62a3471c110e47c0))
* bump traefik from 3.4.0 to 3.4.1 in /mender ([a4fd9a3](https://github.com/mendersoftware/mender-helm/commit/a4fd9a302950a93b9f445c7e167e34d19249ebf2))
* display Mender Version ([1c30c47](https://github.com/mendersoftware/mender-helm/commit/1c30c472b38302f76e3f50f78da5a9220256cef2))
* display Mender Version ([41a0d0d](https://github.com/mendersoftware/mender-helm/commit/41a0d0d7bcc245a4404ca50a076f7b86ae151799))

## [6.4.2](https://github.com/mendersoftware/mender-helm/compare/mender-6.4.1...mender-6.4.2) (2025-05-27)


### Bug Fixes

* display Mender Version ([1c04381](https://github.com/mendersoftware/mender-helm/commit/1c04381a20f8c4a0f65b4b1d1051b2b30a492175))
* display Mender Version ([ef9463d](https://github.com/mendersoftware/mender-helm/commit/ef9463d63092ddb79199e941d53c943b43f64f9e))
* mender server update to 4.0.1 ([e7eebad](https://github.com/mendersoftware/mender-helm/commit/e7eebad013e35461e5aff1499d909bc1b50c54a9))
* mender server update to 4.0.1 ([2949f8a](https://github.com/mendersoftware/mender-helm/commit/2949f8a76bde79ed852e859624939e9476481e70))

## [6.4.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.4.0...mender-6.4.1) (2025-05-20)


### Bug Fixes

* bump traefik from 3.3.6 to 3.4.0 in /mender ([32bb851](https://github.com/mendersoftware/mender-helm/commit/32bb851fb406c9814d0c8ee7198f6c6853e29ade))
* bump traefik from 3.3.6 to 3.4.0 in /mender ([0b970c2](https://github.com/mendersoftware/mender-helm/commit/0b970c2e10332ca232e2329da4fa69cd383a3a52))

## [6.4.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.3.2...mender-6.4.0) (2025-05-09)


### Features

* add minReadySeconds ([c752189](https://github.com/mendersoftware/mender-helm/commit/c752189084afd4daa06a2c8eeca3eb08b64fe712))
* add minReadySeconds ([fa14a2d](https://github.com/mendersoftware/mender-helm/commit/fa14a2db7387691b8222c1236ddbd315259dd9a1))
* added Mender HTTP headers to display the chart version + name ([f513a45](https://github.com/mendersoftware/mender-helm/commit/f513a450651328a158a6b4ac63ca5684be5e83af))
* slow gui start to startupProbe ([f19bdd1](https://github.com/mendersoftware/mender-helm/commit/f19bdd10f7bf5c3306f4e63b2e632ed2685566eb))


### Bug Fixes

* bump traefik from 3.3.5 to 3.3.6 in /mender ([801926b](https://github.com/mendersoftware/mender-helm/commit/801926b598743470b2d91013ed2b5c2a8ac803c6))
* bump traefik from 3.3.5 to 3.3.6 in /mender ([34da58e](https://github.com/mendersoftware/mender-helm/commit/34da58ed75c81e91c29fe5725b298ab59cf3a36a))

## [6.3.2](https://github.com/mendersoftware/mender-helm/compare/mender-6.3.1...mender-6.3.2) (2025-04-08)


### Bug Fixes

* bump traefik from 3.3.4 to 3.3.5 in /mender ([7aa788c](https://github.com/mendersoftware/mender-helm/commit/7aa788c331823f92526e7982c3d593c37f237900))
* bump traefik from 3.3.4 to 3.3.5 in /mender ([38621a7](https://github.com/mendersoftware/mender-helm/commit/38621a7460bc3aedf58d51dce77f8c0793fa25d3))
* set ingress namespace explicit ([3604252](https://github.com/mendersoftware/mender-helm/commit/3604252e21fbe9c83790377810bdbf12e2669dc1))
* set ingress namespace explicit ([64dba39](https://github.com/mendersoftware/mender-helm/commit/64dba399d3cf7761a159a69179b25f4be36035e9))

## [6.3.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.3.0...mender-6.3.1) (2025-03-12)


### Bug Fixes

* bump traefik from 3.3.3 to 3.3.4 in /mender ([55b8e3c](https://github.com/mendersoftware/mender-helm/commit/55b8e3c01f317c10426273de23b6e3c67b0d799f))
* bump traefik from 3.3.3 to 3.3.4 in /mender ([ee48fe1](https://github.com/mendersoftware/mender-helm/commit/ee48fe19502662a28cac58a1ef1ed4d6ebab3b1a))
* **deployments:** use mongodb secret variable if present ([884ca84](https://github.com/mendersoftware/mender-helm/commit/884ca840c494372c1b2122b12f86318309767b7c))
* use mongodb secret variable if present ([1c5e091](https://github.com/mendersoftware/mender-helm/commit/1c5e091e3f702f079bbe5157904f9b6db6fccd6a))

## [6.3.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.2.1...mender-6.3.0) (2025-02-27)


### Features

* **api-gateway:** switch tls certificate to k8s tls type ([58687a0](https://github.com/mendersoftware/mender-helm/commit/58687a0a22b809c8c6229f255a981165f8acb4bf))
* enable featureGates parameter for the k8sTlsSecrets ([3c907b6](https://github.com/mendersoftware/mender-helm/commit/3c907b6be200296f9f3cc80028cc9b04de5f3a11))

## [6.2.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.2.0...mender-6.2.1) (2025-02-26)


### Reverts

* "Merge pull request [#443](https://github.com/mendersoftware/mender-helm/issues/443) from chriswiggins/feat/apigateway-tl… ([f22031c](https://github.com/mendersoftware/mender-helm/commit/f22031ce7e5a537956b59c2a932ddfe7311d87c4))
* "Merge pull request [#443](https://github.com/mendersoftware/mender-helm/issues/443) from chriswiggins/feat/apigateway-tls-secret" ([3b831be](https://github.com/mendersoftware/mender-helm/commit/3b831be9b25e72f45626ca592cc19ec9fc04a85c))

## [6.2.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.1.0...mender-6.2.0) (2025-02-26)


### Features

* **api-gateway:** switch tls certificate to k8s tls type ([2117620](https://github.com/mendersoftware/mender-helm/commit/21176200d44d5ab2a4dcad3b5dad45f34f832f63))

## [6.1.0](https://github.com/mendersoftware/mender-helm/compare/mender-6.0.1...mender-6.1.0) (2025-02-19)


### Features

* optionals deviceauth cronjobs ([a170750](https://github.com/mendersoftware/mender-helm/commit/a17075072d55d5ca7fa2f76d6c40d744357344a5))

## [6.0.1](https://github.com/mendersoftware/mender-helm/compare/mender-6.0.0...mender-6.0.1) (2025-02-12)


### Bug Fixes

* bump traefik from v3.3.1 to 3.3.3 in /mender ([c70fe05](https://github.com/mendersoftware/mender-helm/commit/c70fe0504df3a8cf7939a7ad5e5f8e5621b368ac))


## mender-6.0.0 - 2025-02-11


### Bug Fixes


- Passing string to object value `nats.image`
 ([31faa8a](https://github.com/mendersoftware/mender-helm/commit/31faa8ae5025b8be378b480cbef6b180754583fb))  by @alfrunes
- `tenantadm.certs` are no longer required
 ([d74b41c](https://github.com/mendersoftware/mender-helm/commit/d74b41c975529024f5a80ebe391fd8df0ded0dc2))  by @alfrunes
  - **BREAKING**: `tenantadm.certs` are no longer required


  Starting with Mender server v4.0.0 the secret is no longer in used.
  The secret is not created/mounted to the service unless explicitly
  specified.
- Change gui default targetPort to 8090
 ([9f42928](https://github.com/mendersoftware/mender-helm/commit/9f42928daebc7d377db6f074a0e9be1cd099962e))  by @alfrunes
  - **BREAKING**: Change gui default targetPort to 8090
- Changed default `global.enterprise` to false
 ([fd7676d](https://github.com/mendersoftware/mender-helm/commit/fd7676d78d483daa73e8661776e10f06fc5df77c))  by @alfrunes
- Remove deprecated redis values
 ([356a3eb](https://github.com/mendersoftware/mender-helm/commit/356a3eb4eb624f82e7442ae9ff7380c7b8d1e0a2))  by @alfrunes
- Traefik container ports optionals
([MEN-7595](https://northerntech.atlassian.net/browse/MEN-7595)) ([9654235](https://github.com/mendersoftware/mender-helm/commit/9654235292dfeeeb0d1f9d203e5faffc5b9ed230))  by @oldgiova


  You can choose to not to set either httpPort or httpsPort in the
  api_gateway, to prevent upload timeout with the Mender Cli, as reported
  by customers.
- Add http timeouts, only apply https timeouts when https is enabled
 ([9ead1c8](https://github.com/mendersoftware/mender-helm/commit/9ead1c8e3b7942b80e1d238a0b535c7ff1b58087))  by @chriswiggins
- Tenantadm endpoint fix
 ([14f15a1](https://github.com/mendersoftware/mender-helm/commit/14f15a16faf3ede3b49eefb5a820be8695a69f10))  by @oldgiova
- Consistency between nats_uri declaration
 ([e904956](https://github.com/mendersoftware/mender-helm/commit/e904956f1ad3ef1915aade0844582ac7b9dedcbc))  by @oldgiova


  Aligned the nats_uri of the deviceconnect and the workflows definitions to the other services.
  Commit: 98d383249b909ae1920a0aba5c97f36c49f307ac
- Remove errorPort from gui
 ([88f0a43](https://github.com/mendersoftware/mender-helm/commit/88f0a4355bae41b3ebe1fd316f791eb22b3a22ce))  by @oldgiova
  - **BREAKING**: remove errorPort from gui


  Follow up removing the error reponder middleware from Traefik
- Bump Traefik to v3.3.1
 ([8fff88e](https://github.com/mendersoftware/mender-helm/commit/8fff88ea6734ef16315ab8d0847f0974f2a96dd8))  by @alfrunes
- Use more sensible defaults when storage proxy is enabled
 ([fdfa432](https://github.com/mendersoftware/mender-helm/commit/fdfa43231bc7cfec35cc8572fc7142cb057c7bdd))  by @alfrunes


  Set storage.proxy_uri setting in deployments to the public URL
  {{.Values.global.url}}.
- Use sample global.url to avoid confusion
 ([99ab65e](https://github.com/mendersoftware/mender-helm/commit/99ab65ebfe0258b2f9d6688c05662ffeffaa91c7))  by @oldgiova


  Set default .Values.global.url to the sample public URL to avoid
  confusion.
- Remove tenantadm.env.TENANTADM_ORCHESTRATOR_ADDR value
 ([c4f6f2d](https://github.com/mendersoftware/mender-helm/commit/c4f6f2dfbdcefa4c20287cd80e50addd339652ed))  by @alfrunes


  The value should be inferred from the workflows service name and port.
- Add and replace configuration values for internal addresses
 ([aae4180](https://github.com/mendersoftware/mender-helm/commit/aae4180cc2a919b8f01f7eebd38d15644e36b2d2))  by @alfrunes


  The internal addresses are uniquely determined from the name and port of
  the respective service. They should not be configurable. The following
  values have been removed and will be ineffectual:
  - `device_auth.env.DEVICEAUTH_INVENTORY_ADDR`
  - `device_auth.env.DEVICEAUTH_ORCHESTRATOR_ADDR`
  - `device_auth.env.DEVICEAUTH_TENANTADM_ADDR`
  - `useradm.env.USERADM_TENANTADM_ADDR`
  - `devicemonitor.env.DEVICEMONITOR_USERADM_URL`
  - `devicemonitor.env.DEVICEMONITOR_WORKFLOWS_URL`
- Use correct device_auth key
 ([a138560](https://github.com/mendersoftware/mender-helm/commit/a138560c3cd46c2061ea0c8dbc3ea9686d3e7969))  by @oldgiova




### Documentation


- Added remark about global.image.username/password to changelog
 ([360ed7a](https://github.com/mendersoftware/mender-helm/commit/360ed7aac1e024fb9655f5e5bb9e9a7b241a23d6))  by @alfrunes
- New v6.x setup
 ([df07622](https://github.com/mendersoftware/mender-helm/commit/df076223f8c5c6fb60714eeb26cef101098b1b1a))  by @oldgiova


  With Seaweedfs, v6 breaking changes, and a dedicated upgrade document
- Fix typo in default value for IoT Manager service name
 ([178e89d](https://github.com/mendersoftware/mender-helm/commit/178e89deaf25e040a21ef6db83ed6d28724e2785))  by @alfrunes




### Features


- Update docker image references to follow new repository scheme
 ([cd1a87a](https://github.com/mendersoftware/mender-helm/commit/cd1a87aafd1e539a618b8417b83537d5c2c72bcb))  by @alfrunes
  - **BREAKING**: See UPGRADE_from_v5_to_v6.md
- Autogenerate required useradm/deviceauth secrets
 ([501dfaf](https://github.com/mendersoftware/mender-helm/commit/501dfaf6988b41ec7b918e7f62ffc55be4c63c0c))  by @alfrunes
- Add gui hpa
 ([44a693a](https://github.com/mendersoftware/mender-helm/commit/44a693ab6d83a6b488df45409121e7df9704e066))  by @oldgiova


  Added Horizontal Pod Autoscaler resource to the gui container, to scale
  it automatically when the service experiences more load.
- Mongodb sub-chart enabled by default
 ([7d21622](https://github.com/mendersoftware/mender-helm/commit/7d216224eada725facf37405d9b4456b0970e92c))  by @oldgiova
  - **BREAKING**: mongodb sub-chart enabled by default


  To ease the Mender Server onboarding for Open source users.
  If you want to use an external provided MongoDB, make sure to disable
  it.
- NATS sub-chart enabled by default
 ([9218f04](https://github.com/mendersoftware/mender-helm/commit/9218f047f8968aa16549132f6f536b7c6f7ba97b))  by @oldgiova
  - **BREAKING**: NATS sub-chart enabled by default


  To ease the Mender Server onboarding for Open source users.
  If you want to use an external provided NATS, make sure to disable
  it.
- Redis subchart disabled by default
 ([2a7790a](https://github.com/mendersoftware/mender-helm/commit/2a7790ae5f60a77290aafc9aa67aa861cfe0f2ba))  by @oldgiova
  - **BREAKING**: redis subchart disabled by default


  Redis is not used by default in the Open source version. Letting it
  enabled generates confusion, so let's disable it.
- Storage proxy enabled by default
 ([3b9cfd2](https://github.com/mendersoftware/mender-helm/commit/3b9cfd23f2fa7e31fc8f59769d78c8cf63e7fc17))  by @oldgiova
  - **BREAKING**: storage proxy enabled by default


  The default install proposes the storage proxy feature enabled by
  default to a simplify onboarding experience
- Added mongodb secret override
([MEN-6493](https://northerntech.atlassian.net/browse/MEN-6493)) ([e7e4326](https://github.com/mendersoftware/mender-helm/commit/e7e4326cfdb24840154312e13077f692be74f377))  by @oldgiova


  With this override, you can choose a different secret for the
  deployments service, for example a secondary connection or a admin
  connection
- Maintenance cronjobs
 ([78e5ff3](https://github.com/mendersoftware/mender-helm/commit/78e5ff366ac23a6d1a10f4fd78983167c4f90f76))  by @oldgiova


  Added optional cronjobs for tenantadm and iot-manager services. A
  possible use case is to periodically delete suspended tenants that has
  been created for testing purposes.
- Upgrade dependency MongoDB to 7.0
 ([5a2fb43](https://github.com/mendersoftware/mender-helm/commit/5a2fb43ed0b8201ce4cbbf99096182126076a7ed))  by @alfrunes
  - **BREAKING**: Upgrade MongoDB dependency from 6.0 to 7.0


  In this release we have upgraded mongodb to the next major version.
  Please ensure you have a recent backup of the database before proceeding
  with the upgrade.
  Please consult with the official MongoDB documentation before proceeding
  https://www.mongodb.com/docs/manual/release-notes/7.0-upgrade-replica-set/




### Refactor


- *(workflows)* Made workflows template arguments easier to read
 ([87c10ff](https://github.com/mendersoftware/mender-helm/commit/87c10ff848583eb3a982eb5c2565436d5fad6224))  by @alfrunes

- Consistency between nats_uri declaration
 ([5cd5841](https://github.com/mendersoftware/mender-helm/commit/5cd5841a9a95f125442dd84827ef69157148f87e))  by @oldgiova


  Aligned the nats_uri of the deviceconnect and the workflows definitions to the other services.
  Commit: 98d383249b909ae1920a0aba5c97f36c49f307ac


- Consistency between nats_uri declaration
 ([98d3832](https://github.com/mendersoftware/mender-helm/commit/98d383249b909ae1920a0aba5c97f36c49f307ac))  by @oldgiova


  Aligned the nats_uri of the deviceconnect and the workflows definitions to the other services




### Typo


- Update UPGRADE_from_v5_to_v6.md
 ([f4256fc](https://github.com/mendersoftware/mender-helm/commit/f4256fcc4d4d876a827fa60510ddb51df31857a2))  by @LinAnt


  Fixes typo in the header





---
