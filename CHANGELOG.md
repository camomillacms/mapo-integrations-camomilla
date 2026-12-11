# [2.0.0-beta.8](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.7...v2.0.0-beta.8) (2026-12-11)


### Features

* send the media page size as items ([ad59d56](https://github.com/camomillacms/mapo-integrations-camomilla/commit/ad59d5686d85935f4c4e4f6099abcbcb59b6510c))

# [2.0.0-beta.7](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.6...v2.0.0-beta.7) (2026-10-29)


### Bug Fixes

* prefer the live Django session when syncing cookies ([b072a6d](https://github.com/camomillacms/mapo-integrations-camomilla/commit/b072a6dbe8ba23c638f29669c97b0a8dc5e98dc1))

# [2.0.0-beta.6](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.5...v2.0.0-beta.6) (2026-09-02)


### Features

* add MediaAdapter migrated from main mapo-new ([635daae](https://github.com/camomillacms/mapo-integrations-camomilla/commit/635daaed938ad27ca042bc5bbedb4585e990b583))

# [2.0.0-beta.5](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.4...v2.0.0-beta.5) (2026-09-02)


### Bug Fixes

* fix OPTION methon in proxy ([1069da9](https://github.com/camomillacms/mapo-integrations-camomilla/commit/1069da99e5da2836428793c97cca8ec74d64ce89))

# [2.0.0-beta.4](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.3...v2.0.0-beta.4) (2026-08-26)


### Bug Fixes

* fix baseurl redirects ([5f9916e](https://github.com/camomillacms/mapo-integrations-camomilla/commit/5f9916ed2c0bc4d907c5a9b46f557cdc7cf143ac))

# [2.0.0-beta.3](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.2...v2.0.0-beta.3) (2026-07-29)


### Features

* add support for skipPaths in Camomilla integration and update path rewrites for menus ([b489dee](https://github.com/camomillacms/mapo-integrations-camomilla/commit/b489deeee561240a0bec939de6c28010ac442d0d))

# [2.0.0-beta.2](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v2.0.0-beta.1...v2.0.0-beta.2) (2026-07-16)


### Bug Fixes

* publish real packages not stub ([bee1125](https://github.com/camomillacms/mapo-integrations-camomilla/commit/bee11255513777f0cb255791d784b2cdfe2415c0))

# [2.0.0-beta.1](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0...v2.0.0-beta.1) (2026-07-07)


* feat!: rewrite Camomilla integration as a Nuxt 4 module ([2a93ce0](https://github.com/camomillacms/mapo-integrations-camomilla/commit/2a93ce060d88bdad845bb188b6844f835f2b5ba1))


### Bug Fixes

* update repository URL in package.json ([a7e6d68](https://github.com/camomillacms/mapo-integrations-camomilla/commit/a7e6d68ec6d093c1d26565310440b902c189b4b9))


### BREAKING CHANGES

* drops the Nuxt 2 module and the @mapomodule lerna layout; requires nuxt >= 4.

# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

# [1.0.0-alpha.11](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.10...v1.0.0-alpha.11) (2022-11-07)


### Bug Fixes

* drop not needed cookies ([4858bd4](https://github.com/camomillacms/mapo-integrations-camomilla/commit/4858bd4ff1018ca7cbdc38c9cffa5b5444b69036))





# [1.0.0-alpha.10](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.9...v1.0.0-alpha.10) (2022-11-07)


### Bug Fixes

* update dependencies to fix cookie parsing ([d028ff8](https://github.com/camomillacms/mapo-integrations-camomilla/commit/d028ff8a82c86b16ab895fe16d4f54c08b56d3d0))





# [1.0.0-alpha.9](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.8...v1.0.0-alpha.9) (2022-09-13)


### Bug Fixes

* fix login csrf error in case of dirty coockie state ([60ea51e](https://github.com/camomillacms/mapo-integrations-camomilla/commit/60ea51e1837dd6315dafc735cc74fdc4068cb689))





# [1.0.0-alpha.8](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.7...v1.0.0-alpha.8) (2022-04-20)


### Bug Fixes

* correct cookie filter ([d110d35](https://github.com/camomillacms/mapo-integrations-camomilla/commit/d110d355363120137c53c2ca6072100edbe0c1c7))
* ignore csrf token on login requests ([80ebbf3](https://github.com/camomillacms/mapo-integrations-camomilla/commit/80ebbf3c4e0d0af8654ec3f9378e455f80e79249))
* remove csrftoken from login request ([0773fe0](https://github.com/camomillacms/mapo-integrations-camomilla/commit/0773fe0005599d1ef3bd306157f61fa1949ad5b5))
* typo in media folders url ([6894097](https://github.com/camomillacms/mapo-integrations-camomilla/commit/689409739f4605d12f9e34fa2b453f3e2d680ca0))





# [1.0.0-alpha.7](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.6...v1.0.0-alpha.7) (2022-04-06)


### Bug Fixes

* remove secure flag from cookie to fix unsecured connections ([5d9ddc2](https://github.com/camomillacms/mapo-integrations-camomilla/commit/5d9ddc2040aae891449e15a7b07ac45c67a60cdc))





# [1.0.0-alpha.6](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.5...v1.0.0-alpha.6) (2022-04-06)


### Bug Fixes

* fix forwarded headers when referer is missing ([96b2dbe](https://github.com/camomillacms/mapo-integrations-camomilla/commit/96b2dbe2ecebe2610f9d66832adacaf15ee232e9))


### Features

* maintain referer status between requests to better forward props ([5aeca1e](https://github.com/camomillacms/mapo-integrations-camomilla/commit/5aeca1e50cd89fcae7eefff8bf2028caa0a62325))





# [1.0.0-alpha.5](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.4...v1.0.0-alpha.5) (2022-04-04)


### Features

* added base url prop ([d6f8f55](https://github.com/camomillacms/mapo-integrations-camomilla/commit/d6f8f55de702ef9dec39082d96b1b0a67cee7e54))
* added Forwarded props middleware ([4209411](https://github.com/camomillacms/mapo-integrations-camomilla/commit/4209411d630bbc59756e7fdad293c5b23abc3f8f))





# [1.0.0-alpha.4](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.3...v1.0.0-alpha.4) (2022-04-03)


### Bug Fixes

* fix logout loop ([32dc2d8](https://github.com/camomillacms/mapo-integrations-camomilla/commit/32dc2d8f96f7b6b3f778d876ec544af47a9c4836))





# [1.0.0-alpha.3](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.2...v1.0.0-alpha.3) (2022-04-03)

**Note:** Version bump only for package mapo-integrations-camomilla





# [1.0.0-alpha.2](https://github.com/camomillacms/mapo-integrations-camomilla/compare/v1.0.0-alpha.1...v1.0.0-alpha.2) (2022-04-02)


### Features

* new auth and cookies middleware ([adb26ff](https://github.com/camomillacms/mapo-integrations-camomilla/commit/adb26ff50d34caab00ee1706319ca6d02ec196ba))





# 1.0.0-alpha.1 (2022-03-31)


### Features

* Release first camomilla cms integration package ([654a7fe](https://github.com/camomillacms/mapo-integrations-camomilla/commit/654a7fe1ad8f50c8c5da54e79ca219138cd8bd77))
