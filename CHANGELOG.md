# Changelog

## Unreleased


### Features

* metrics for the SQL Server instance in the service's metrics view: CPU, connections, free storage, freeable memory, read and write IOPS and latency
* the requirements module grants the agent role `cloudwatch:GetMetricStatistics` so metrics show
* the install module subscribes the agent channel to `telemetry` notifications

## [0.5.3](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.5.2...v0.5.3) (2026-12-16)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.7 to 2.0.9 ([#44](https://github.com/nullplatform/services-sqlserver-rds/issues/44)) ([336ed83](https://github.com/nullplatform/services-sqlserver-rds/commit/336ed831ce275839e7dff7df9b5d4cb7dfeea0ef))

## [0.5.2](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.5.1...v0.5.2) (2026-12-09)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.11 ([#43](https://github.com/nullplatform/services-sqlserver-rds/issues/43)) ([1ff9906](https://github.com/nullplatform/services-sqlserver-rds/commit/1ff9906bd6f7fd591808310e4415e419602bde0d))

## [0.5.1](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.5.0...v0.5.1) (2026-11-23)


### Bug Fixes

* **package:** the server publishes no link specification ([f1d2815](https://github.com/nullplatform/services-sqlserver-rds/commit/f1d2815516c422747f5889947852b7e1f8de165a))
* **package:** the server publishes no link specification ([487a958](https://github.com/nullplatform/services-sqlserver-rds/commit/487a9582644377824d7b598eddfdd1f6026a9a39))

## [0.5.0](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.6...v0.5.0) (2026-11-23)


### Features

* **package:** publish both services as global packages ([7646033](https://github.com/nullplatform/services-sqlserver-rds/commit/7646033823e87d122825fca5a82eaa34a791f921))
* **package:** publish both services as global packages ([be29061](https://github.com/nullplatform/services-sqlserver-rds/commit/be29061c55cf43f07e8984df8ce36841385c8b82))

## [0.4.6](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.5...v0.4.6) (2026-11-16)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.9 ([#37](https://github.com/nullplatform/services-sqlserver-rds/issues/37)) ([887ce83](https://github.com/nullplatform/services-sqlserver-rds/commit/887ce835fa64324c23b212c7b0613eb384df1131))

## [0.4.5](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.4...v0.4.5) (2026-11-03)


### Bug Fixes

* **ci:** take the extra image's digest from the build, not the registry ([#35](https://github.com/nullplatform/services-sqlserver-rds/issues/35)) ([82e93dd](https://github.com/nullplatform/services-sqlserver-rds/commit/82e93ddcc65da7adbdf780d8dec0c3b181bcdd53))

## [0.4.4](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.3...v0.4.4) (2026-11-02)


### Bug Fixes

* **ci:** publish release images under agent-plugins/services/ ([#32](https://github.com/nullplatform/services-sqlserver-rds/issues/32)) ([32d09c2](https://github.com/nullplatform/services-sqlserver-rds/commit/32d09c2e5631bc146170371e4629e37b2e18c143))

## [0.4.3](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.2...v0.4.3) (2026-11-02)


### Bug Fixes

* **deps:** bump actions/checkout from 4 to 7 ([#23](https://github.com/nullplatform/services-sqlserver-rds/issues/23)) ([20879b4](https://github.com/nullplatform/services-sqlserver-rds/commit/20879b4e1c5c124e6357b875f8d5faac5bb66ef5))
* **deps:** bump aws-actions/configure-aws-credentials from 4 to 6 ([#24](https://github.com/nullplatform/services-sqlserver-rds/issues/24)) ([d1ba0ef](https://github.com/nullplatform/services-sqlserver-rds/commit/d1ba0efbb14610a666ba608e3305e48e21611350))
* **deps:** bump docker/setup-buildx-action from 3 to 4 ([#25](https://github.com/nullplatform/services-sqlserver-rds/issues/25)) ([36349ea](https://github.com/nullplatform/services-sqlserver-rds/commit/36349ea19504a600683c3ca7ce466a97c30a2ffd))
* **deps:** bump docker/setup-qemu-action from 3 to 4 ([#26](https://github.com/nullplatform/services-sqlserver-rds/issues/26)) ([e57cd8f](https://github.com/nullplatform/services-sqlserver-rds/commit/e57cd8fa34f54441e73d2c234a66b0777c53de26))
* **deps:** update dependency opentofu/opentofu to v1.13.2 ([#29](https://github.com/nullplatform/services-sqlserver-rds/issues/29)) ([1e372c8](https://github.com/nullplatform/services-sqlserver-rds/commit/1e372c8e43e1714d10c66125504321369dba5210))

## [0.4.2](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.1...v0.4.2) (2026-11-02)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.6 to 2.0.7 ([#28](https://github.com/nullplatform/services-sqlserver-rds/issues/28)) ([48ec623](https://github.com/nullplatform/services-sqlserver-rds/commit/48ec623f769a6e793efba60bda357ba7afb0457b))

## [0.4.1](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.4.0...v0.4.1) (2026-10-26)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.1 to 2.0.6 ([3de9848](https://github.com/nullplatform/services-sqlserver-rds/commit/3de9848707816b2fa47f866c7f88b3551c2723dd))
* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.1 to 2.0.6 ([4aa30ce](https://github.com/nullplatform/services-sqlserver-rds/commit/4aa30cef0d3dffdd51dcef1b1861171e61c89ede))

## [0.4.0](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.3.0...v0.4.0) (2026-10-26)


### Features

* cloudwatch metrics for rds-sqlserver-server ([#14](https://github.com/nullplatform/services-sqlserver-rds/issues/14)) ([58fae19](https://github.com/nullplatform/services-sqlserver-rds/commit/58fae1926a3b35548819ff11fdeb4dd2bdb5d6dd))

## [0.3.0](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.2.1...v0.3.0) (2026-10-06)


### Features

* run the worker images as a non-root user ([ef9a9ca](https://github.com/nullplatform/services-sqlserver-rds/commit/ef9a9cafc345f0043f31f4d6a935ec403f0fc1fa))
* run the worker images as a non-root user ([20762e1](https://github.com/nullplatform/services-sqlserver-rds/commit/20762e14e139e9f18b0ca2d4ea03393cf4f8b545))


### Bug Fixes

* hand HOME to the runtime user ([9743c8d](https://github.com/nullplatform/services-sqlserver-rds/commit/9743c8d3fc65c7e7155ddfec431e88c20d0e7844))
* keep an existing instance's vpc, subnets and region from its state ([dc3c290](https://github.com/nullplatform/services-sqlserver-rds/commit/dc3c290557fde3425c55578b1c1ebc2ee65896ae))

## [0.2.1](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.2.0...v0.2.1) (2026-10-02)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.1 ([#12](https://github.com/nullplatform/services-sqlserver-rds/issues/12)) ([cbf4798](https://github.com/nullplatform/services-sqlserver-rds/commit/cbf4798351dff0b5a9682ccea9e547f1ed1a5fce))

## [0.2.0](https://github.com/nullplatform/services-sqlserver-rds/compare/v0.1.0...v0.2.0) (2026-09-28)


### Features

* output the agent association id from the db install ([591b067](https://github.com/nullplatform/services-sqlserver-rds/commit/591b0676cee919f0f0123b518e4c04ca59d442ef))

## [0.1.0](https://github.com/nullplatform/services-sqlserver-rds/compare/v1.0.1...v0.1.0) (2026-09-28)


### Features

* ask developers for a workload instead of an instance class ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* ask developers for a workload instead of an instance class ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* ask developers for a workload instead of an instance class ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* ask developers for a workload instead of an instance class ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* ask developers for a workload instead of an instance class ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* ask developers for a workload instead of an instance class ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* ask developers for a workload instead of an instance class ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* ask developers for a workload instead of an instance class ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* ask developers for a workload instead of an instance class ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* ask developers for a workload instead of an instance class ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* ask developers for a workload instead of an instance class ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* ask developers for a workload instead of an instance class ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* encrypt new instances with an existing kms key from RDS_SQL_SERVER_KMS_KEY_ARN ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* name aws resources after the service slug and id ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* name aws resources after the service slug and id ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* name aws resources after the service slug and id ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* name aws resources after the service slug and id ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* name aws resources after the service slug and id ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* name aws resources after the service slug and id ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* name aws resources after the service slug and id ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* name aws resources after the service slug and id ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* name aws resources after the service slug and id ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* name aws resources after the service slug and id ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* name aws resources after the service slug and id ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* name aws resources after the service slug and id ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* output the agent association id from the server install ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* output the agent association id from the server install ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* output the agent association id from the server install ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* output the agent association id from the server install ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* output the agent association id from the server install ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* output the agent association id from the server install ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* output the agent association id from the server install ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* output the agent association id from the server install ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* output the agent association id from the server install ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* output the agent association id from the server install ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* output the agent association id from the server install ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* output the agent association id from the server install ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* RDS SQL Server server and database service definitions ([fe52246](https://github.com/nullplatform/services-sqlserver-rds/commit/fe5224606cf5103c887328fc808a191b07030330))
* RDS SQL Server server and database service definitions ([01eb128](https://github.com/nullplatform/services-sqlserver-rds/commit/01eb12858110bf0916a90ad384f2d61cb1365af5))
* RDS SQL Server server and database service definitions ([95ad24b](https://github.com/nullplatform/services-sqlserver-rds/commit/95ad24bbcdc9320b792735b0087c681cc0e840ff))
* RDS SQL Server server and database service definitions ([0fe2cb0](https://github.com/nullplatform/services-sqlserver-rds/commit/0fe2cb0e47c26d896252fceef8e4e8f06c802b92))


### Bug Fixes

* drop the connect link from rds-sqlserver-server install ([cbc490e](https://github.com/nullplatform/services-sqlserver-rds/commit/cbc490ed912729f630b0df2d7d22cf5caff3f7e5))
* drop the connect link from rds-sqlserver-server install ([e6bf79d](https://github.com/nullplatform/services-sqlserver-rds/commit/e6bf79dba7e764b24234360ffed59418953f124b))
* get rds-sqlserver-db create and delete working on the base agent ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* get rds-sqlserver-db create and delete working on the base agent ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* get rds-sqlserver-db create and delete working on the base agent ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* get rds-sqlserver-db create and delete working on the base agent ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* get rds-sqlserver-db create and delete working on the base agent ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* get rds-sqlserver-db create and delete working on the base agent ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* get rds-sqlserver-db create and delete working on the base agent ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* get rds-sqlserver-db create and delete working on the base agent ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* get rds-sqlserver-db create and delete working on the base agent ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* get rds-sqlserver-db create and delete working on the base agent ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* get rds-sqlserver-db create and delete working on the base agent ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* get rds-sqlserver-db create and delete working on the base agent ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* look up every provider by entity nrn and service dimensions ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* look up every provider by entity nrn and service dimensions ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* look up every provider by entity nrn and service dimensions ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* look up every provider by entity nrn and service dimensions ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* look up every provider by entity nrn and service dimensions ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* look up every provider by entity nrn and service dimensions ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* look up every provider by entity nrn and service dimensions ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* look up every provider by entity nrn and service dimensions ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* look up every provider by entity nrn and service dimensions ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* look up every provider by entity nrn and service dimensions ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* look up every provider by entity nrn and service dimensions ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* look up every provider by entity nrn and service dimensions ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* resolve the rds-sqlserver-db region from the service providers ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* resolve the rds-sqlserver-db region from the service providers ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* resolve the rds-sqlserver-db region from the service providers ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* resolve the rds-sqlserver-db region from the service providers ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* resolve the rds-sqlserver-db region from the service providers ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* resolve the rds-sqlserver-db region from the service providers ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* resolve the rds-sqlserver-db region from the service providers ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* resolve the rds-sqlserver-db region from the service providers ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* resolve the rds-sqlserver-db region from the service providers ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* resolve the rds-sqlserver-db region from the service providers ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* resolve the rds-sqlserver-db region from the service providers ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* resolve the rds-sqlserver-db region from the service providers ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))
* take db subnets from the vpc provider instead of a subnet tag ([69a793e](https://github.com/nullplatform/services-sqlserver-rds/commit/69a793e1e3948fb5363d6ded1946813bc978378b))
* take db subnets from the vpc provider instead of a subnet tag ([120d5cf](https://github.com/nullplatform/services-sqlserver-rds/commit/120d5cfce54e3719710f69d5d2982b5c8c4c2835))
* take db subnets from the vpc provider instead of a subnet tag ([a95c360](https://github.com/nullplatform/services-sqlserver-rds/commit/a95c360609ac4757bca6ded0c9a5606cef15fc31))
* take db subnets from the vpc provider instead of a subnet tag ([457529c](https://github.com/nullplatform/services-sqlserver-rds/commit/457529c6b3678f4b62e8478f667775b45a738919))
* take db subnets from the vpc provider instead of a subnet tag ([d581e2f](https://github.com/nullplatform/services-sqlserver-rds/commit/d581e2f209f01956f5107936b8954951a44f295b))
* take db subnets from the vpc provider instead of a subnet tag ([667daa5](https://github.com/nullplatform/services-sqlserver-rds/commit/667daa52ec97f2d3d6ddc0643868dc6bdac8df0b))
* take db subnets from the vpc provider instead of a subnet tag ([7cbc1b8](https://github.com/nullplatform/services-sqlserver-rds/commit/7cbc1b841e937e02ca16a30567e878fbcc8bc58c))
* take db subnets from the vpc provider instead of a subnet tag ([bf3dd0e](https://github.com/nullplatform/services-sqlserver-rds/commit/bf3dd0ea2dd466dea261ff78542a4e06ab576164))
* take db subnets from the vpc provider instead of a subnet tag ([28c661f](https://github.com/nullplatform/services-sqlserver-rds/commit/28c661f5f3d0c4ef667c25ebdea21831f29a37f9))
* take db subnets from the vpc provider instead of a subnet tag ([1d0f9f1](https://github.com/nullplatform/services-sqlserver-rds/commit/1d0f9f1fe7cddcde4af2a5101b71d6756f506be3))
* take db subnets from the vpc provider instead of a subnet tag ([c68656e](https://github.com/nullplatform/services-sqlserver-rds/commit/c68656e677081dcc30a762049f15c5ba9172d7de))
* take db subnets from the vpc provider instead of a subnet tag ([0f5e4f4](https://github.com/nullplatform/services-sqlserver-rds/commit/0f5e4f4464592a7ba4f23063c9cc060c1c9aa068))

## Changelog
