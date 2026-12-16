## [4.1.1](https://github.com/danielkaldheim/pyairstage/compare/v4.1.0...v4.1.1) (2026-12-16)

### Bug Fixes

* **temperature error:** set_target_temperature can also fail if in off mode, report the actual state ([a45f53b](https://github.com/danielkaldheim/pyairstage/commit/a45f53b607afdd3016726b93cbff0556b78b55c8))

# [4.1.0](https://github.com/danielkaldheim/pyairstage/compare/v4.0.3...v4.1.0) (2026-12-14)

### Bug Fixes

* **swing:** adjusting casting for devices which do not report number of swing options ([4955288](https://github.com/danielkaldheim/pyairstage/commit/4955288731f7b9849d4acc7675325e1ef4499ceb))

### Features

* **paramters:** exposing customizable list of parameters to fetch ([b8cfd93](https://github.com/danielkaldheim/pyairstage/commit/b8cfd93ea816589018e5eb1cf59f55f07baea64f))

## [4.0.3](https://github.com/danielkaldheim/pyairstage/compare/v4.0.2...v4.0.3) (2026-11-06)


### Bug Fixes

* **constants:** pulling back CAPABILITY_NOT_AVAILABLE, that was a mistake ([6dc9609](https://github.com/danielkaldheim/pyairstage/commit/6dc9609cd56098a52f4c84e1515695aaee1ab414))
* **hardening:** more api hardening ([c3004a2](https://github.com/danielkaldheim/pyairstage/commit/c3004a2eab61f0856c259fa0254e56a1ceebe652))

## [4.0.2](https://github.com/danielkaldheim/pyairstage/compare/v4.0.1...v4.0.2) (2026-11-06)


### Bug Fixes

* **fan speed:** adding more hardening to fan speed & operation modes as a just in case ([190f383](https://github.com/danielkaldheim/pyairstage/commit/190f383a06c251b9f4cefefc6082940d279dd620))

## [4.0.1](https://github.com/danielkaldheim/pyairstage/compare/v4.0.0...v4.0.1) (2026-11-05)


### Bug Fixes

* **cache:** exposing TTL for cache for easy configuration ([3ed4b10](https://github.com/danielkaldheim/pyairstage/commit/3ed4b1038f67d0a131a132fa780b4705583b17b4))

# [4.0.0](https://github.com/danielkaldheim/pyairstage/compare/v3.2.2...v4.0.0) (2026-11-05)


### Bug Fixes

* **cache:** getting rid of the base cache entirely, we're only storing known good values now in a 15 minutes ttl ([36aa60e](https://github.com/danielkaldheim/pyairstage/commit/36aa60e9b35d794f2da0f4b4de86f04a34023e52))
* **tests:** now with tests and formatting ([a2635bb](https://github.com/danielkaldheim/pyairstage/commit/a2635bb974b6b0df6aa9565b60f50c9dc019cfb8))
* **typing:** changing fan direction handling api ([ac02a6e](https://github.com/danielkaldheim/pyairstage/commit/ac02a6e8c7611fab6a50416f9ef24d7b6ed1cc88))
* **typing:** trying to harden up our typing for clearer signatures / avoid resolving Nones ([f4cd5c2](https://github.com/danielkaldheim/pyairstage/commit/f4cd5c2c2a79f9b1524152a0f5de83bf016eaf20))


### BREAKING CHANGES

* **typing:** changing signatures to better leverage native types where appropriate

## [3.2.2](https://github.com/danielkaldheim/pyairstage/compare/v3.2.1...v3.2.2) (2026-08-06)


### Bug Fixes

* **vertical swing detection:** Only relying on swing positions is not the case for all devices, apparently. So we'll check both ([3e60515](https://github.com/danielkaldheim/pyairstage/commit/3e6051580dfa86c0d7292fd074ad1eaddf9043e6))

## [3.2.1](https://github.com/danielkaldheim/pyairstage/compare/v3.2.0...v3.2.1) (2026-08-05)


### Bug Fixes

* **vertical swing detection:** af_inc_vrt appears to be the key to determine if vertical swing functionality exists ([bc61c78](https://github.com/danielkaldheim/pyairstage/commit/bc61c785a05178d82b4bc76356f766b6c4f29d60))

# [3.2.0](https://github.com/danielkaldheim/pyairstage/compare/v3.1.2...v3.2.0) (2026-04-20)


### Features

* **timeouts:** Adjusting handling of TimeoutErrors, also upping aiohttp version for more recent HA ([29092ea](https://github.com/danielkaldheim/pyairstage/commit/29092eae7ad34e824c712f9dfb6976ab1d657984))

## [3.1.2](https://github.com/danielkaldheim/pyairstage/compare/v3.1.1...v3.1.2) (2026-03-02)


### Bug Fixes

* **https support:** skipping ssl validation ([1a9f341](https://github.com/danielkaldheim/pyairstage/commit/1a9f341d7499593d9b06032a6cf10bc2e4269bc3))

## [3.1.1](https://github.com/danielkaldheim/pyairstage/compare/v3.1.0...v3.1.1) (2026-03-02)


### Bug Fixes

* **https support:** addressing syntax error ([f358495](https://github.com/danielkaldheim/pyairstage/commit/f3584954b7c29e2f5353a2da1d7b2a23be4ec869))

# [3.1.0](https://github.com/danielkaldheim/pyairstage/compare/v3.0.2...v3.1.0) (2026-03-02)


### Features

* **https support:** Exposing https as a protocol option ([1e6aa7b](https://github.com/danielkaldheim/pyairstage/commit/1e6aa7b4e87b0ac1d44e85a372e152300d300f54))

## [3.0.2](https://github.com/danielkaldheim/pyairstage/compare/v3.0.1...v3.0.2) (2025-12-08)


### Bug Fixes

* **connectivity:** exposing timeout as a user configurable parameter ([57937db](https://github.com/danielkaldheim/pyairstage/commit/57937db0a51eb5eae2c64a348fc0a731c3d4ff7d))

## [3.0.1](https://github.com/danielkaldheim/pyairstage/compare/v3.0.0...v3.0.1) (2025-12-02)


### Bug Fixes

* **pow_cons:** iu_pow_cons does not return on api requests that include iu_hmn_det, so bumping to the second request ([e14e8d6](https://github.com/danielkaldheim/pyairstage/commit/e14e8d673105a90caa14f0b20e801d3218473eb2))

# [3.0.0](https://github.com/danielkaldheim/pyairstage/compare/v2.4.3...v3.0.0) (2025-12-02)


### Features

* **reworking retries:** Remove built in retries (except for disconnects), let HA/upstream libraries handle all of that ([37c9731](https://github.com/danielkaldheim/pyairstage/commit/37c9731778742e4e06e822c7c6961773bc8454e7))


### BREAKING CHANGES

* **reworking retries:** The exceptions stemming from the api are changing, increasing the range of possibilities

## [2.4.3](https://github.com/danielkaldheim/pyairstage/compare/v2.4.2...v2.4.3) (2025-11-13)


### Bug Fixes

* **error handling:** fixing error attribution ([129e84b](https://github.com/danielkaldheim/pyairstage/commit/129e84be022bc8775441d13d09b800c7fad14795))

## [2.4.2](https://github.com/danielkaldheim/pyairstage/compare/v2.4.1...v2.4.2) (2025-11-10)


### Bug Fixes

* **connection:** Upping connection timeout + do not try to convert None to int + Adjusting exception handling to improve connection failure message ([d65312d](https://github.com/danielkaldheim/pyairstage/commit/d65312d84c188b7753efef1fb07e984ecd19bfb3))

## [2.4.1](https://github.com/danielkaldheim/pyairstage/compare/v2.4.0...v2.4.1) (2025-10-16)


### Bug Fixes

* **release:** Attempting to kick semantic-release ([d5338da](https://github.com/danielkaldheim/pyairstage/commit/d5338da260e93ee5b082e789a8766200e4729e39))

# [2.4.0](https://github.com/danielkaldheim/pyairstage/compare/v2.3.0...v2.4.0) (2025-10-16)


### Features

* **hmn detection:** added getter/setter for hmn_detection_auto_save ([4a7947f](https://github.com/danielkaldheim/pyairstage/commit/4a7947f9056c29b41f141dd6dfb52b007ecc77a5))
* **vertical swing:** add support for 8-position vertical swing ([#11](https://github.com/danielkaldheim/pyairstage/issues/11)) ([542b968](https://github.com/danielkaldheim/pyairstage/commit/542b96893940a5eba4f6eb31745c2b9bfa3fe27a))

# [2.4.0](https://github.com/danielkaldheim/pyairstage/compare/v2.3.0...v2.4.0) (2025-10-16)


### Features

* **hmn detection:** added getter/setter for hmn_detection_auto_save ([4a7947f](https://github.com/danielkaldheim/pyairstage/commit/4a7947f9056c29b41f141dd6dfb52b007ecc77a5))
* **vertical swing:** add support for 8-position vertical swing ([#11](https://github.com/danielkaldheim/pyairstage/issues/11)) ([542b968](https://github.com/danielkaldheim/pyairstage/commit/542b96893940a5eba4f6eb31745c2b9bfa3fe27a))

# [2.4.0](https://github.com/danielkaldheim/pyairstage/compare/v2.3.0...v2.4.0) (2025-10-16)


### Features

* **hmn detection:** added getter/setter for hmn_detection_auto_save ([4a7947f](https://github.com/danielkaldheim/pyairstage/commit/4a7947f9056c29b41f141dd6dfb52b007ecc77a5))
* **vertical swing:** add support for 8-position vertical swing ([#11](https://github.com/danielkaldheim/pyairstage/issues/11)) ([542b968](https://github.com/danielkaldheim/pyairstage/commit/542b96893940a5eba4f6eb31745c2b9bfa3fe27a))

# [2.4.0](https://github.com/danielkaldheim/pyairstage/compare/v2.3.0...v2.4.0) (2025-10-16)


### Features

* **hmn detection:** added getter/setter for hmn_detection_auto_save ([4a7947f](https://github.com/danielkaldheim/pyairstage/commit/4a7947f9056c29b41f141dd6dfb52b007ecc77a5))
* **vertical swing:** add support for 8-position vertical swing ([#11](https://github.com/danielkaldheim/pyairstage/issues/11)) ([542b968](https://github.com/danielkaldheim/pyairstage/commit/542b96893940a5eba4f6eb31745c2b9bfa3fe27a))

# [2.3.0](https://github.com/danielkaldheim/pyairstage/compare/v2.2.0...v2.3.0) (2025-08-08)


### Features

* **fan speed:** adding cases for fans with medium-low and medium-high ([d89abe4](https://github.com/danielkaldheim/pyairstage/commit/d89abe48042ef7075b2c0b181da0883578eeb7a6))

# [2.2.0](https://github.com/danielkaldheim/pyairstage/compare/v2.1.0...v2.2.0) (2025-07-28)


### Features

* **power:** start pulling power consumption value ([8b7295a](https://github.com/danielkaldheim/pyairstage/commit/8b7295a78b21c89f4abee8a7ee0fd7b5aa0e10c0))

# [2.1.0](https://github.com/danielkaldheim/pyairstage/compare/v2.0.1...v2.1.0) (2025-05-04)


### Features

* **temperature:** Adding in getters for minimum & maximum temperature ([2f9a4da](https://github.com/danielkaldheim/pyairstage/commit/2f9a4dadd497351d2ed193a5acdbc6cf817dec6c))

## [2.0.1](https://github.com/danielkaldheim/pyairstage/compare/v2.0.0...v2.0.1) (2025-04-13)


### Bug Fixes

* **dependencies:** paring down requirements to direct needs, removing transitive dependencies as requirements ([baca54d](https://github.com/danielkaldheim/pyairstage/commit/baca54d76dffebaa9e848c83e54b331abc76db38))

# [2.0.0](https://github.com/danielkaldheim/pyairstage/compare/v1.1.3...v2.0.0) (2025-04-13)


* feat(swing) Reworking vertical swing for 4 or 6 position devices via enum reworking ([35d9a7b](https://github.com/danielkaldheim/pyairstage/commit/35d9a7b35c594ecc3723bdbd21116a743639cca9))


### BREAKING CHANGES

* get_vertical_direction and set_vertical_direction have had signature changes; VerticalSwingPosition, VerticalPositionDescriptors, and VALUE_TO_VERTICAL_POSITION have been replaced with VerticalSwingPositions, VerticalSwing4PositionsValues, and VerticalSwing6PositionsValues.

## [1.1.3](https://github.com/danielkaldheim/pyairstage/compare/v1.1.2...v1.1.3) (2024-03-20)


### Bug Fixes

* set temp correctly when F instead of C ([862cf11](https://github.com/danielkaldheim/pyairstage/commit/862cf11d767f26f7a4be22f452eac0deb5552c9b))

## [1.1.2](https://github.com/danielkaldheim/pyairstage/compare/v1.1.1...v1.1.2) (2024-03-20)


### Bug Fixes

* **lint:** fixes lint errors ([3e6416e](https://github.com/danielkaldheim/pyairstage/commit/3e6416eec5ac111642fb294a520298827e76e22a))

## [1.1.1](https://github.com/danielkaldheim/pyairstage/compare/v1.1.0...v1.1.1) (2023-10-17)


### Bug Fixes

* **target temperature:** get last good value if value returns error ([abf2cb1](https://github.com/danielkaldheim/pyairstage/commit/abf2cb1994ecee56bc12f0fac125acc5c7795288))

# [1.1.0](https://github.com/danielkaldheim/pyairstage/compare/v1.0.4...v1.1.0) (2023-08-18)


### Features

* **human detection:** added parameter for human detection(?) ([5f30667](https://github.com/danielkaldheim/pyairstage/commit/5f30667736e885e702ca07a82fc8d6afd227a4f1))

## [1.0.4](https://github.com/danielkaldheim/pyairstage/compare/v1.0.3...v1.0.4) (2023-08-16)


### Bug Fixes

* **led:** added missing led option ([0837d3b](https://github.com/danielkaldheim/pyairstage/commit/0837d3bcefe441fa8f6f4ccddd9097a456974ddb))

## [1.0.3](https://github.com/danielkaldheim/pyairstage/compare/v1.0.2...v1.0.3) (2023-08-15)


### Bug Fixes

* **parameters:** check if parameter is available ([614bbd7](https://github.com/danielkaldheim/pyairstage/commit/614bbd7e723759af15b250005b0540630f7b9b19))

## [1.0.2](https://github.com/danielkaldheim/pyairstage/compare/v1.0.1...v1.0.2) (2023-08-08)


### Bug Fixes

* **switches:** added support for controling switches ([5ba824b](https://github.com/danielkaldheim/pyairstage/commit/5ba824bb00f9a5baae4eabfa89a0cc34b8ff3b8c))

## [1.0.1](https://github.com/danielkaldheim/pyairstage/compare/v1.0.0...v1.0.1) (2023-08-08)


### Bug Fixes

* **ci:** bump version ([1609ab8](https://github.com/danielkaldheim/pyairstage/commit/1609ab82d750528611fe84c078fbd9de091b601b))

# 1.0.0 (2023-08-08)


### Bug Fixes

* **ci:** bump version ([103bd58](https://github.com/danielkaldheim/pyairstage/commit/103bd58f162982875e65cfa47f0c2619ac0d3db2))
* **ci:** bump version ([e9ef50a](https://github.com/danielkaldheim/pyairstage/commit/e9ef50acc26e71a99263523be3d860c1e9ce75ff))
* **ci:** bump version ([dd07a5d](https://github.com/danielkaldheim/pyairstage/commit/dd07a5dbc4af8cc63962a722aad35255afdb8653))


### Features

* **local:** refactor for support local connection ([0cddc13](https://github.com/danielkaldheim/pyairstage/commit/0cddc136adab65575693362ba88752c7614f0279))

# 1.0.0 (2023-08-08)


### Bug Fixes

* **ci:** bump version ([103bd58](https://github.com/danielkaldheim/pyairstage/commit/103bd58f162982875e65cfa47f0c2619ac0d3db2))
* **ci:** bump version ([e9ef50a](https://github.com/danielkaldheim/pyairstage/commit/e9ef50acc26e71a99263523be3d860c1e9ce75ff))
* **ci:** bump version ([dd07a5d](https://github.com/danielkaldheim/pyairstage/commit/dd07a5dbc4af8cc63962a722aad35255afdb8653))


### Features

* **local:** refactor for support local connection ([0cddc13](https://github.com/danielkaldheim/pyairstage/commit/0cddc136adab65575693362ba88752c7614f0279))

# 1.0.0 (2023-08-08)


### Bug Fixes

* **ci:** bump version ([e9ef50a](https://github.com/danielkaldheim/pyairstage/commit/e9ef50acc26e71a99263523be3d860c1e9ce75ff))
* **ci:** bump version ([dd07a5d](https://github.com/danielkaldheim/pyairstage/commit/dd07a5dbc4af8cc63962a722aad35255afdb8653))


### Features

* **local:** refactor for support local connection ([0cddc13](https://github.com/danielkaldheim/pyairstage/commit/0cddc136adab65575693362ba88752c7614f0279))

# 1.0.0 (2023-08-08)


### Bug Fixes

* **ci:** bump version ([dd07a5d](https://github.com/danielkaldheim/pyairstage/commit/dd07a5dbc4af8cc63962a722aad35255afdb8653))


### Features

* **local:** refactor for support local connection ([0cddc13](https://github.com/danielkaldheim/pyairstage/commit/0cddc136adab65575693362ba88752c7614f0279))

# 1.0.0 (2023-08-08)


### Features

* **local:** refactor for support local connection ([0cddc13](https://github.com/danielkaldheim/pyairstage/commit/0cddc136adab65575693362ba88752c7614f0279))
