# Changelog

## [2.0.5](https://github.com/gufranco/ip-vulture/compare/v2.0.4...v2.0.5) (2026-12-30)

### Bug Fixes

* **deps:** bump @fastify/rate-limit from 11.3.0 to 11.3.1 in the fastify group ([#55](https://github.com/gufranco/ip-vulture/issues/55)) ([fc8e4c4](https://github.com/gufranco/ip-vulture/commit/fc8e4c4b0600552372328404b186689118c3beb7))
* **deps:** bump the fastify group with 2 updates ([#47](https://github.com/gufranco/ip-vulture/issues/47)) ([77ef5a3](https://github.com/gufranco/ip-vulture/commit/77ef5a35e94f8b7c0a98ad514eb09ce9d7a6f691))

## [2.0.4](https://github.com/gufranco/ip-vulture/compare/v2.0.3...v2.0.4) (2026-12-17)

### Bug Fixes

* **ci:** run semantic-release on current LTS node ([8e4ff76](https://github.com/gufranco/ip-vulture/commit/8e4ff76b9bfb4d2ea7ce67c1c2af30f0fbbc1815))

## [2.0.3](https://github.com/gufranco/ip-vulture/compare/v2.0.2...v2.0.3) (2026-12-16)


### Bug Fixes

* **deps:** remove duplicate lockfile keys ([15f8654](https://github.com/gufranco/ip-vulture/commit/15f8654166797668de01a8f5010c7d48e2df578a))

## [2.0.2](https://github.com/gufranco/ip-vulture/compare/v2.0.1...v2.0.2) (2026-11-11)


### Bug Fixes

* **deps:** bump the fastify group across 1 directory with 2 updates ([#33](https://github.com/gufranco/ip-vulture/issues/33)) ([05df0fe](https://github.com/gufranco/ip-vulture/commit/05df0feffdc17bee4ce99236220a61e8f8285c9a))

## [2.0.1](https://github.com/gufranco/ip-vulture/compare/v2.0.0...v2.0.1) (2026-10-27)


### Bug Fixes

* **deps:** bump the fastify group across 1 directory with 2 updates ([#26](https://github.com/gufranco/ip-vulture/issues/26)) ([917a361](https://github.com/gufranco/ip-vulture/commit/917a36151f3c519e5659769bee9c8084727bd338))

# [2.0.0](https://github.com/gufranco/ip-vulture/compare/v1.1.2...v2.0.0) (2026-08-25)


* fix(config)!: record the TRUST_PROXY removal as a breaking change ([7bcae87](https://github.com/gufranco/ip-vulture/commit/7bcae87a2bbdaaa7073349362bdfc15dced18a0e))


### BREAKING CHANGES

* TRUST_PROXY no longer accepts an integer hop count. Fastify
5.12.1 ignores a numeric trustProxy and trusts no peer at all, so the value
was silently recording the proxy's own address for every caller. Set
TRUST_PROXY to the address or CIDR of the proxy instead, for example
TRUST_PROXY=127.0.0.1 for a local tunnel.

## [1.1.2](https://github.com/gufranco/ip-vulture/compare/v1.1.1...v1.1.2) (2026-08-25)


### Bug Fixes

* **deps:** bump fastify from 5.12.0 to 5.12.1 in the fastify group across 1 directory ([#9](https://github.com/gufranco/ip-vulture/issues/9)) ([7e2f875](https://github.com/gufranco/ip-vulture/commit/7e2f8758e354e8770a2c079079858ec5177e7ff2))

## [1.1.1](https://github.com/gufranco/ip-vulture/compare/v1.1.0...v1.1.1) (2026-08-17)


### Bug Fixes

* **config:** default the simulation disclosure marker to off ([070211f](https://github.com/gufranco/ip-vulture/commit/070211f4810631bdcc74022f491809acac3d800c))

# [1.1.0](https://github.com/gufranco/ip-vulture/compare/v1.0.0...v1.1.0) (2026-08-17)


### Bug Fixes

* **http:** emit responses byte-for-byte like the simulated server ([f77ba22](https://github.com/gufranco/ip-vulture/commit/f77ba220f160be8170f017b3504b2a1c42a54770))


### Features

* **simulations:** give every simulation a measured protocol profile ([accf2aa](https://github.com/gufranco/ip-vulture/commit/accf2aa25861a7bb94d14ccf8007f3746531122b))

# 1.0.0 (2026-08-17)


### Bug Fixes

* **alerts:** clear the deprecation warnings the pipeline surfaced ([49c851e](https://github.com/gufranco/ip-vulture/commit/49c851ec792e31d6781bceb5286fa2009255502c))
* **ci:** add packageManager field for pnpm/action-setup ([325f6a6](https://github.com/gufranco/ip-vulture/commit/325f6a62c7ff377e5950d0973ae3ed7061ef496a))
* correct rate-limit allowList and update stale README references ([3b7c126](https://github.com/gufranco/ip-vulture/commit/3b7c12663a72e528ce08707a1f7367328cac26f3))
* **gitignore:** stop a global vendor rule from hiding source ([dd73586](https://github.com/gufranco/ip-vulture/commit/dd73586638520dde6aba0749f33e618eee298c21))
* **routes:** always return fake 404 page regardless of geolocation result ([8e8ae10](https://github.com/gufranco/ip-vulture/commit/8e8ae10f4c59449bde43c571cece476f1a582e18))
* **scripts:** make a fresh clone runnable without a .env file ([83bff7e](https://github.com/gufranco/ip-vulture/commit/83bff7eaf02b2f4237df49b30f21b6ea0af1f974))
* **templates:** escape HTML in Apache template to prevent reflected XSS ([3e97ace](https://github.com/gufranco/ip-vulture/commit/3e97ace2330a22e7b0a1d75c184a192deec957d8))


### Features

* add ip geolocation route with ngrok support ([1290cb3](https://github.com/gufranco/ip-vulture/commit/1290cb379dd12c047c915a8af542329dca2d846b))
* **monitoring:** add bounded in-memory access log ([e00d9d5](https://github.com/gufranco/ip-vulture/commit/e00d9d541551567b8b756e065c0827e27fa20f03))
* **net:** add address parsing and CIDR range matching ([afd7883](https://github.com/gufranco/ip-vulture/commit/afd7883c8a2e99f9feeb0a5f41829a995098a363))
* **resilience:** add rate limiting to protect upstream API ([1dbfc2b](https://github.com/gufranco/ip-vulture/commit/1dbfc2bccffdec87288f85b48d26f159d88366e8))
* **routes:** add health check endpoint ([f24fefe](https://github.com/gufranco/ip-vulture/commit/f24fefe5ca823e63454673798fa25b26982dd1c4))
* **routes:** replace random number with fake Apache 404 page ([2ff5266](https://github.com/gufranco/ip-vulture/commit/2ff52661c222ae8ce6f2d58ce664398dd88af008))
* **simulator:** replace 404 templates with an era simulation engine ([c0175cf](https://github.com/gufranco/ip-vulture/commit/c0175cfbdce593d5912f60669f8c9e9858031673))
* **templates:** add multi-server 404 template support ([5981f1f](https://github.com/gufranco/ip-vulture/commit/5981f1f836a0c157b5d9f9888b9c9a74ade3d37e))


### BREAKING CHANGES

* **simulator:** SERVER_TEMPLATE values changed and buildApp now takes a
config object. TRUST_PROXY defaults to false, so a deployment behind a
proxy must set it explicitly or every recorded address will be the
proxy's own.
* **templates:** buildApp() now requires a ServerTemplate argument
