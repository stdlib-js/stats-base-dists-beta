# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-11)

<section class="features">

### Features

-   [`141692a`](https://github.com/stdlib-js/stdlib/commit/141692ab9d3a2009e0386684707206b5c7c2e2f2) - add C implementation for `stats/base/dists/beta/median` [(#15387)](https://github.com/stdlib-js/stdlib/pull/15387)
-   [`fc129b4`](https://github.com/stdlib-js/stdlib/commit/fc129b4a89ae438c8b6f5b3bef0bcf5708ce8298) - add C implementation for `math/base/special/betaincinv` [(#15384)](https://github.com/stdlib-js/stdlib/pull/15384)
-   [`09fa89a`](https://github.com/stdlib-js/stdlib/commit/09fa89aba3362cc58b07b79233413389737d0565) - add C implementation for `stats/base/dists/beta/logcdf` [(#13649)](https://github.com/stdlib-js/stdlib/pull/13649)
-   [`fa5ac3e`](https://github.com/stdlib-js/stdlib/commit/fa5ac3e85a7a4cf1f3ced529eb6285b039718191) - add C implementation for `stats/base/dists/beta/cdf` [(#11450)](https://github.com/stdlib-js/stdlib/pull/11450)

</section>

<!-- /.features -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#3426](https://github.com/stdlib-js/stdlib/issues/3426)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`62568ba`](https://github.com/stdlib-js/stdlib/commit/62568ba841890e1edd254ed68c87712a30346283) - **docs:** update examples [(#17333)](https://github.com/stdlib-js/stdlib/pull/17333) _(by stdlib-bot)_
-   [`5912df8`](https://github.com/stdlib-js/stdlib/commit/5912df8bf62b09496e379dfb505ad3c1ad48fb0c) - **docs:** fix negative zero return annotations in `stats/base/dists/*` [(#17007)](https://github.com/stdlib-js/stdlib/pull/17007) _(by Philipp Burckhardt)_
-   [`619e10f`](https://github.com/stdlib-js/stdlib/commit/619e10f86813acacefc5467d10e3c6be2bb8d521) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`75382b3`](https://github.com/stdlib-js/stdlib/commit/75382b370f012e8d083292e07a4942eb865f6c0d) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`9c3df39`](https://github.com/stdlib-js/stdlib/commit/9c3df39b538b735a156713bf842b66e30c9fc353) - **docs:** update Markdown equation SVGs _(by stdlib-bot)_
-   [`4d61076`](https://github.com/stdlib-js/stdlib/commit/4d610768a05bf0ea858e38e65356e6c713f2a7ab) - **docs:** fix README equations in `stats/base/dists/beta` and `betaprime` [(#16222)](https://github.com/stdlib-js/stdlib/pull/16222) _(by Prashant Kumar Yadav)_
-   [`688dcb7`](https://github.com/stdlib-js/stdlib/commit/688dcb7ea3df980f1960f29911526de91cd5ee2d) - **refactor:** use `constants/float64/nan` in `stats/base/dists/beta/median` [(#17037)](https://github.com/stdlib-js/stdlib/pull/17037) _(by Chirag Anand)_
-   [`07c385e`](https://github.com/stdlib-js/stdlib/commit/07c385eae1590d882248563e1a831a254059d4f4) - **refactor:** use `constants/float64/nan` in `stats/base/dists/beta/mode` [(#16975)](https://github.com/stdlib-js/stdlib/pull/16975) _(by Debojit Dey)_
-   [`a2e9b09`](https://github.com/stdlib-js/stdlib/commit/a2e9b09238a649840b82ee49b4503567a4303ceb) - **refactor:** use `constants/float64/nan` in `stats/base/dists/beta/mean` [(#16357)](https://github.com/stdlib-js/stdlib/pull/16357) _(by RONAK CHAKRAWATI)_
-   [`72cf0ed`](https://github.com/stdlib-js/stdlib/commit/72cf0edb51bfc20fe9b644fb64de03242f01966d) - **docs:** fix incorrect return annotations [(#15830)](https://github.com/stdlib-js/stdlib/pull/15830) _(by anee3)_
-   [`159f303`](https://github.com/stdlib-js/stdlib/commit/159f303296f4735557102a6e9cf7c16d46b81c2c) - **test:** migrate `stats/base/dists/beta/pdf` to ULP-based assertions [(#15848)](https://github.com/stdlib-js/stdlib/pull/15848) _(by Athan Reines)_
-   [`2861fe4`](https://github.com/stdlib-js/stdlib/commit/2861fe430548bb441cce624fcfe35a66059c5fba) - **chore:** clean-up [(#16062)](https://github.com/stdlib-js/stdlib/pull/16062) _(by Philipp Burckhardt)_
-   [`141692a`](https://github.com/stdlib-js/stdlib/commit/141692ab9d3a2009e0386684707206b5c7c2e2f2) - **feat:** add C implementation for `stats/base/dists/beta/median` [(#15387)](https://github.com/stdlib-js/stdlib/pull/15387) _(by Philipp Burckhardt, Karan Anand)_
-   [`fc129b4`](https://github.com/stdlib-js/stdlib/commit/fc129b4a89ae438c8b6f5b3bef0bcf5708ce8298) - **feat:** add C implementation for `math/base/special/betaincinv` [(#15384)](https://github.com/stdlib-js/stdlib/pull/15384) _(by Philipp Burckhardt, Karan Anand)_
-   [`e10fdb6`](https://github.com/stdlib-js/stdlib/commit/e10fdb6b0fdd46f591551e020a93abac67f27978) - **test:** migrate `stats/base/dists/beta/logpdf` to ULP-based assertions [(#15656)](https://github.com/stdlib-js/stdlib/pull/15656) _(by Athan Reines)_
-   [`4166549`](https://github.com/stdlib-js/stdlib/commit/41665490d04c14e0e0f1b8a2a647b8bf4563fdd2) - **test:** migrate `stats/base/dists/beta/mean` to ULP-based assertions [(#15487)](https://github.com/stdlib-js/stdlib/pull/15487) _(by Divyanshu)_
-   [`11a61cd`](https://github.com/stdlib-js/stdlib/commit/11a61cdd51c8fee1af0cf92f65b2bb4ef1b4cce9) - **test:** migrate `stats/base/dists/beta/kurtosis` to ULP-based assertions [(#15180)](https://github.com/stdlib-js/stdlib/pull/15180) _(by Athan Reines)_
-   [`1c770d4`](https://github.com/stdlib-js/stdlib/commit/1c770d4b73e1ac67c5d85f73ee2b21dbc047c1a5) - **test:** migrate `stats/base/dists/beta/stdev` to ULP-based assertions [(#15091)](https://github.com/stdlib-js/stdlib/pull/15091) _(by Athan Reines)_
-   [`56850fb`](https://github.com/stdlib-js/stdlib/commit/56850fb23e4b6d856d83222890060fbcbe433c15) - **test:** migrate `stats/base/dists/beta/mode` to ULP-based assertions [(#14988)](https://github.com/stdlib-js/stdlib/pull/14988) _(by Philipp Burckhardt)_
-   [`e22c23b`](https://github.com/stdlib-js/stdlib/commit/e22c23bcfa67e4c62d6751a26c9945628d6bd22b) - **test:** migrate `stats/base/dists/beta/variance` to ULP-based assertions [(#14837)](https://github.com/stdlib-js/stdlib/pull/14837) _(by Athan Reines)_
-   [`9669982`](https://github.com/stdlib-js/stdlib/commit/96699823b66ebcf9a766310be96e3e524e8e7773) - **test:** migrate `stats/base/dists/beta/quantile` to ULP-based assertions [(#14710)](https://github.com/stdlib-js/stdlib/pull/14710) _(by Athan Reines)_
-   [`09fa89a`](https://github.com/stdlib-js/stdlib/commit/09fa89aba3362cc58b07b79233413389737d0565) - **feat:** add C implementation for `stats/base/dists/beta/logcdf` [(#13649)](https://github.com/stdlib-js/stdlib/pull/13649) _(by Ujjwal Verma, Philipp Burckhardt)_
-   [`f78712c`](https://github.com/stdlib-js/stdlib/commit/f78712caae7da9ab7bc2a8c7221b316307f67e8e) - **test:** migrate `stats/base/dists/beta/skewness` to ULP-based assertions [(#14606)](https://github.com/stdlib-js/stdlib/pull/14606) _(by Athan Reines)_
-   [`093792b`](https://github.com/stdlib-js/stdlib/commit/093792bdd7eae0bd5243f43e2a4777eb8dade9c8) - **test:** migrate `stats/base/dists/beta/entropy` to ULP-based assertions [(#14558)](https://github.com/stdlib-js/stdlib/pull/14558) _(by Athan Reines)_
-   [`66cb6cf`](https://github.com/stdlib-js/stdlib/commit/66cb6cfb61b00baaa2645d4941302a1a43aa8282) - **docs:** update Markdown equation elements [(#14459)](https://github.com/stdlib-js/stdlib/pull/14459) _(by stdlib-bot)_
-   [`0902b03`](https://github.com/stdlib-js/stdlib/commit/0902b03d126d351193fd22733163bf277d4306ee) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`226a7e5`](https://github.com/stdlib-js/stdlib/commit/226a7e5c0ec410f2ac509ffebf39791eaf96114b) - **docs:** update Markdown equation SVGs _(by stdlib-bot)_
-   [`4df94c4`](https://github.com/stdlib-js/stdlib/commit/4df94c400faa6789db335debdc8aa388f508d843) - **docs:** add missing usage notes sections and MGF link [(#14392)](https://github.com/stdlib-js/stdlib/pull/14392) _(by Philipp Burckhardt)_
-   [`a9cfa23`](https://github.com/stdlib-js/stdlib/commit/a9cfa239b23fce770c9bb7a6f35ce073fc807020) - **test:** migrate `stats/base/dists/beta/median` to ULP-based assertions [(#14174)](https://github.com/stdlib-js/stdlib/pull/14174) _(by Athan Reines)_
-   [`4b25135`](https://github.com/stdlib-js/stdlib/commit/4b2513556546cf3dfcc8fb9adb61d5dccaedbcbe) - **chore:** clean-up [(#13626)](https://github.com/stdlib-js/stdlib/pull/13626) _(by Philipp Burckhardt)_
-   [`fa5ac3e`](https://github.com/stdlib-js/stdlib/commit/fa5ac3e85a7a4cf1f3ced529eb6285b039718191) - **feat:** add C implementation for `stats/base/dists/beta/cdf` [(#11450)](https://github.com/stdlib-js/stdlib/pull/11450) _(by Lokesh Ranjan, Neeraj Pathak, Philipp Burckhardt, stdlib-bot)_
-   [`b5b7b4c`](https://github.com/stdlib-js/stdlib/commit/b5b7b4cf9937655b9167cb0145394c787f36faeb) - **refactor:** add `isnan` guards [(#13362)](https://github.com/stdlib-js/stdlib/pull/13362) _(by Philipp Burckhardt)_
-   [`ca49ceb`](https://github.com/stdlib-js/stdlib/commit/ca49ceb1e17979e0ecb77bc50dedd14b7515b46f) - **refactor:** rename internal variable [(#13167)](https://github.com/stdlib-js/stdlib/pull/13167) _(by Philipp Burckhardt)_
-   [`f59b324`](https://github.com/stdlib-js/stdlib/commit/f59b324c3c652580e17c4c4baae8168faab8af8c) - **docs:** fix typos and copy-paste errors in `stats` TypeScript declarations [(#12482)](https://github.com/stdlib-js/stdlib/pull/12482) _(by Philipp Burckhardt, Athan Reines)_
-   [`6a4d961`](https://github.com/stdlib-js/stdlib/commit/6a4d9614841138f791bfad6fc7d694dffff81a6c) - **docs:** propagate recent doc fixes across `stats/base/dists/*` [(#11815)](https://github.com/stdlib-js/stdlib/pull/11815) _(by Philipp Burckhardt)_
-   [`187e141`](https://github.com/stdlib-js/stdlib/commit/187e141098635f0f2edf0f6f1289e06473ae7fcd) - **chore:** add missing `npm` engine constraint to `stats/base/dists/*/ctor` [(#11686)](https://github.com/stdlib-js/stdlib/pull/11686) _(by Philipp Burckhardt)_
-   [`acd1595`](https://github.com/stdlib-js/stdlib/commit/acd1595cd6aad7f256df747f499575c865e30506) - **docs:** correct C example in `stats/base/dists/beta/mgf` [(#11051)](https://github.com/stdlib-js/stdlib/pull/11051) _(by Om Anand)_
-   [`ac2de21`](https://github.com/stdlib-js/stdlib/commit/ac2de219ef2fb87ceb61360e6c267c5ab1e3cdbb) - **style:** replace erroneous tab character with space _(by Philipp Burckhardt)_
-   [`f38e8a7`](https://github.com/stdlib-js/stdlib/commit/f38e8a7b433e0e9888eb57c83f4374073089ad85) - **docs:** clean-up parameters in Julia fixtures scripts _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 13 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Chirag Anand
-   Debojit Dey
-   Divyanshu
-   Karan Anand
-   Lokesh Ranjan
-   Neeraj Pathak
-   Om Anand
-   Philipp Burckhardt
-   Prashant Kumar Yadav
-   RONAK CHAKRAWATI
-   Ujjwal Verma
-   anee3

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2026-02-08)

<section class="commits">

### Commits

<details>

-   [`9d71f4b`](https://github.com/stdlib-js/stdlib/commit/9d71f4b4d116829abcea63c67ffb7b61d798e11c) - **bench:** refactor to use string interpolation in `stats/base/dists/beta` [(#10049)](https://github.com/stdlib-js/stdlib/pull/10049) _(by Harsh Yadav)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Harsh Yadav

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2026-01-31)

<section class="features">

### Features

-   [`59e3497`](https://github.com/stdlib-js/stdlib/commit/59e34970fdb39b1d0fe09d5bda55ced722608a0d) - add C implementation `stats/base/dists/beta/mgf` [(#4779)](https://github.com/stdlib-js/stdlib/pull/4779)
-   [`c49b8f2`](https://github.com/stdlib-js/stdlib/commit/c49b8f28e7fc7f6b8c3b3d6905e92d2ae51168e9) - add C implementation for `stats/base/dists/beta/entropy` [(#4039)](https://github.com/stdlib-js/stdlib/pull/4039)
-   [`b1f7e5c`](https://github.com/stdlib-js/stdlib/commit/b1f7e5c17b39382bd4b5246792ee6caa04449f80) - add C implementation for `stats/base/dists/beta/logpdf` [(#4050)](https://github.com/stdlib-js/stdlib/pull/4050)
-   [`4afe74d`](https://github.com/stdlib-js/stdlib/commit/4afe74de7bc9b46dfabcf18c2af6c00d6636ba1d) - add C implementation for `stats/base/dists/beta/pdf` [(#4055)](https://github.com/stdlib-js/stdlib/pull/4055)
-   [`01d6b11`](https://github.com/stdlib-js/stdlib/commit/01d6b118e38c25ca5be80e842edc64d08deab22b) - add C implementation for `stats/base/dists/beta/kurtosis` [(#4045)](https://github.com/stdlib-js/stdlib/pull/4045)
-   [`f468acc`](https://github.com/stdlib-js/stdlib/commit/f468acc638bd724390c759a0b39ad07ce97b3313) - add C implementation for `stats/base/dists/beta/mean` [(#3895)](https://github.com/stdlib-js/stdlib/pull/3895)
-   [`bb09b18`](https://github.com/stdlib-js/stdlib/commit/bb09b185f74d2fc05254a2f164119ca05054887f) - add C implementation for `stats/base/dists/beta/variance` [(#3919)](https://github.com/stdlib-js/stdlib/pull/3919)
-   [`b018e09`](https://github.com/stdlib-js/stdlib/commit/b018e09b9cdaf0d9cfb06a815b3c3ea0ee2c0067) - add C implementation for `stats/base/dists/beta/mode` [(#3908)](https://github.com/stdlib-js/stdlib/pull/3908)
-   [`9d7f4db`](https://github.com/stdlib-js/stdlib/commit/9d7f4dbd6c71a2a57b2e55a88e5b7ded091cbd67) - add C implementation for `stats/base/dists/beta/skewness` [(#3921)](https://github.com/stdlib-js/stdlib/pull/3921)
-   [`12a3dbf`](https://github.com/stdlib-js/stdlib/commit/12a3dbf094bb89c50ea468b9c75789124940b510) - add C implementation for `@stdlib/stats-base/dists/beta/stdev` [(#3909)](https://github.com/stdlib-js/stdlib/pull/3909)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`e8d53c1`](https://github.com/stdlib-js/stdlib/commit/e8d53c1ed0a84ef82f9cd4fb6c1791d395cec482) - remove unused eps dependency from beta/variance build task
-   [`9671664`](https://github.com/stdlib-js/stdlib/commit/96716646ce67e5a602eb83e6832d25c236c9592c) - remove unused eps dependency from beta/stdev build task
-   [`1f2b51d`](https://github.com/stdlib-js/stdlib/commit/1f2b51d83c64ae987cb959fb55550b1300039ab0) - remove unused eps dependency from beta/skewness build task
-   [`571f40f`](https://github.com/stdlib-js/stdlib/commit/571f40f7a5e214203e091e694adbd91da218c214) - remove unused eps dependency from build task in beta/mode
-   [`cad35db`](https://github.com/stdlib-js/stdlib/commit/cad35dba29ed6e097d9d5955a0db6165398baf78) - remove unused eps dependency from build task in beta/mean

</section>

<!-- /.bug-fixes -->

<section class="issues">

### Closed Issues

A total of 14 issues were closed in this release:

[#3424](https://github.com/stdlib-js/stdlib/issues/3424), [#3425](https://github.com/stdlib-js/stdlib/issues/3425), [#3427](https://github.com/stdlib-js/stdlib/issues/3427), [#3428](https://github.com/stdlib-js/stdlib/issues/3428), [#3430](https://github.com/stdlib-js/stdlib/issues/3430), [#3431](https://github.com/stdlib-js/stdlib/issues/3431), [#3432](https://github.com/stdlib-js/stdlib/issues/3432), [#3434](https://github.com/stdlib-js/stdlib/issues/3434), [#3435](https://github.com/stdlib-js/stdlib/issues/3435), [#3436](https://github.com/stdlib-js/stdlib/issues/3436), [#5090](https://github.com/stdlib-js/stdlib/issues/5090), [#5091](https://github.com/stdlib-js/stdlib/issues/5091), [#5092](https://github.com/stdlib-js/stdlib/issues/5092), [#5093](https://github.com/stdlib-js/stdlib/issues/5093)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`47088cc`](https://github.com/stdlib-js/stdlib/commit/47088cc299d84289a904dd2e7d2cdf0aee9057aa) - **docs:** fix TSDoc comments example code and return annotation values _(by Philipp Burckhardt)_
-   [`2cabe18`](https://github.com/stdlib-js/stdlib/commit/2cabe1887e6a502a306b70580fb5d038da0917f3) - **docs:** fix return values in TSDoc return annotation comments _(by Philipp Burckhardt)_
-   [`97218a1`](https://github.com/stdlib-js/stdlib/commit/97218a12e1d5ec1479a5b39ac4d32318c372e922) - **docs:** fix TSDoc example code return annotations _(by Philipp Burckhardt)_
-   [`e2efe32`](https://github.com/stdlib-js/stdlib/commit/e2efe32914d0d9dae5da34e6f7e7bf7655430710) - **chore:** rename exported variable in d.ts file to match name used in example code _(by Philipp Burckhardt)_
-   [`e678757`](https://github.com/stdlib-js/stdlib/commit/e678757c9a62631a907278ec13a5d7b27c0f1e15) - **docs:** fix return annotation values _(by Philipp Burckhardt)_
-   [`7add020`](https://github.com/stdlib-js/stdlib/commit/7add0201c13e56a0381926ccfd4073c84eaf2ed4) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`11581aa`](https://github.com/stdlib-js/stdlib/commit/11581aaca8c3cb824cbb92c0c0f80e76890bdb20) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`9c21fd2`](https://github.com/stdlib-js/stdlib/commit/9c21fd20ef8b8a6a88abb96d80ea6d8e4c5434eb) - **test:** use .strictEqual() instead of .equal() _(by Philipp Burckhardt)_
-   [`0a23889`](https://github.com/stdlib-js/stdlib/commit/0a23889dd55afcd8f1a85cd208a2397c931637bd) - **test:** increase tolerances for passing tests _(by Philipp Burckhardt)_
-   [`7e24b8b`](https://github.com/stdlib-js/stdlib/commit/7e24b8ba0fff87a56584bb1a2fa106eb88267596) - **test:** slightly increase tolerances for passing tests _(by Philipp Burckhardt)_
-   [`59e3497`](https://github.com/stdlib-js/stdlib/commit/59e34970fdb39b1d0fe09d5bda55ced722608a0d) - **feat:** add C implementation `stats/base/dists/beta/mgf` [(#4779)](https://github.com/stdlib-js/stdlib/pull/4779) _(by Shabareesh Shetty, Philipp Burckhardt, stdlib-bot)_
-   [`f4db760`](https://github.com/stdlib-js/stdlib/commit/f4db760aad4b1c889341eb7d531b13fbd529226f) - **docs:** update `stats/base/dists/beta` examples to use Greek symbols in format strings _(by Philipp Burckhardt)_
-   [`e8d53c1`](https://github.com/stdlib-js/stdlib/commit/e8d53c1ed0a84ef82f9cd4fb6c1791d395cec482) - **fix:** remove unused eps dependency from beta/variance build task _(by Philipp Burckhardt)_
-   [`9671664`](https://github.com/stdlib-js/stdlib/commit/96716646ce67e5a602eb83e6832d25c236c9592c) - **fix:** remove unused eps dependency from beta/stdev build task _(by Philipp Burckhardt)_
-   [`1f2b51d`](https://github.com/stdlib-js/stdlib/commit/1f2b51d83c64ae987cb959fb55550b1300039ab0) - **fix:** remove unused eps dependency from beta/skewness build task _(by Philipp Burckhardt)_
-   [`571f40f`](https://github.com/stdlib-js/stdlib/commit/571f40f7a5e214203e091e694adbd91da218c214) - **fix:** remove unused eps dependency from build task in beta/mode _(by Philipp Burckhardt)_
-   [`cad35db`](https://github.com/stdlib-js/stdlib/commit/cad35dba29ed6e097d9d5955a0db6165398baf78) - **fix:** remove unused eps dependency from build task in beta/mean _(by Philipp Burckhardt)_
-   [`d87dd71`](https://github.com/stdlib-js/stdlib/commit/d87dd71ce7fcfbc3af99acd57d13604b877fbb7b) - **bench:** update random value generation [(#6812)](https://github.com/stdlib-js/stdlib/pull/6812) _(by Harsh Yadav)_
-   [`3ba6db7`](https://github.com/stdlib-js/stdlib/commit/3ba6db72e6cb7e636d62c71e73a283f69beafdca) - **bench:** update random value generation [(#6811)](https://github.com/stdlib-js/stdlib/pull/6811) _(by Harsh Yadav)_
-   [`58636bd`](https://github.com/stdlib-js/stdlib/commit/58636bd810b01e44e6b3f5b987bcfc3da3f53d25) - **bench:** update random value generation [(#6813)](https://github.com/stdlib-js/stdlib/pull/6813) _(by Harsh Yadav)_
-   [`4d16c32`](https://github.com/stdlib-js/stdlib/commit/4d16c32fb0ceb4b18fb2548aa596251d9e8c99f4) - **bench:** update random value generation [(#6794)](https://github.com/stdlib-js/stdlib/pull/6794) _(by Harsh Yadav, Athan Reines)_
-   [`70429b3`](https://github.com/stdlib-js/stdlib/commit/70429b300e75b81b55f1192e0dfc6ab7f5ae9dc1) - **docs:** replace manual `for` loop in examples [(#6792)](https://github.com/stdlib-js/stdlib/pull/6792) _(by Harsh Yadav)_
-   [`b7ca1bd`](https://github.com/stdlib-js/stdlib/commit/b7ca1bd43ab7777ea30f52b4f1392a78f3ad7b1b) - **docs:** replace manual `for` loop in examples [(#6793)](https://github.com/stdlib-js/stdlib/pull/6793) _(by Harsh Yadav)_
-   [`a1e230f`](https://github.com/stdlib-js/stdlib/commit/a1e230f29297caa89880e9c194c615a0400fb7bc) - **chore:** clean up cppcheck-suppress comments _(by Karan Anand)_
-   [`7fc07a2`](https://github.com/stdlib-js/stdlib/commit/7fc07a2122bb9e862ae7e2237dd48096051199dd) - **docs:** fix missing section tags in various READMEs [(#5322)](https://github.com/stdlib-js/stdlib/pull/5322) _(by Saurabh Singh)_
-   [`f7988d3`](https://github.com/stdlib-js/stdlib/commit/f7988d3c02e0eff3bd9bd7523b5dc975bb98dc0e) - **bench:** fix `isnan` checks in `stats/base/dists` [(#5296)](https://github.com/stdlib-js/stdlib/pull/5296) _(by Karan Anand)_
-   [`e61b1de`](https://github.com/stdlib-js/stdlib/commit/e61b1dee3334bacf30d213de5b5f1c7868c0753b) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`f505ed5`](https://github.com/stdlib-js/stdlib/commit/f505ed56b0c0cc20458f9e51760d45d5abd60b36) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`b9a2014`](https://github.com/stdlib-js/stdlib/commit/b9a2014b1181d30f86aa489ba90ad1f892ade8e8) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`cb703c8`](https://github.com/stdlib-js/stdlib/commit/cb703c831f5d3fbfc90231daa401bc317e00a421) - **chore:** address commit comments [(#5100)](https://github.com/stdlib-js/stdlib/pull/5100) _(by Saurabh Singh, Philipp Burckhardt)_
-   [`001d18c`](https://github.com/stdlib-js/stdlib/commit/001d18c5a1d8b378ed9c1be7d19e5823d311ff67) - **chore:** address commit comments [(#5097)](https://github.com/stdlib-js/stdlib/pull/5097) _(by Saurabh Singh, Philipp Burckhardt)_
-   [`556ec54`](https://github.com/stdlib-js/stdlib/commit/556ec541cac82efa3eeec2693b7a8daa44ee8cad) - **chore:** refactor according to commit comments [(#5098)](https://github.com/stdlib-js/stdlib/pull/5098) _(by Saurabh Singh, Philipp Burckhardt)_
-   [`1e15f7f`](https://github.com/stdlib-js/stdlib/commit/1e15f7ff43d3c8eafbff6fc16aff7de1b6837c7d) - **chore:** refactor according to commit comments [(#5099)](https://github.com/stdlib-js/stdlib/pull/5099) _(by Saurabh Singh, Philipp Burckhardt)_
-   [`c49b8f2`](https://github.com/stdlib-js/stdlib/commit/c49b8f28e7fc7f6b8c3b3d6905e92d2ae51168e9) - **feat:** add C implementation for `stats/base/dists/beta/entropy` [(#4039)](https://github.com/stdlib-js/stdlib/pull/4039) _(by Neeraj Pathak, Philipp Burckhardt)_
-   [`b1f7e5c`](https://github.com/stdlib-js/stdlib/commit/b1f7e5c17b39382bd4b5246792ee6caa04449f80) - **feat:** add C implementation for `stats/base/dists/beta/logpdf` [(#4050)](https://github.com/stdlib-js/stdlib/pull/4050) _(by Neeraj Pathak, stdlib-bot)_
-   [`4afe74d`](https://github.com/stdlib-js/stdlib/commit/4afe74de7bc9b46dfabcf18c2af6c00d6636ba1d) - **feat:** add C implementation for `stats/base/dists/beta/pdf` [(#4055)](https://github.com/stdlib-js/stdlib/pull/4055) _(by Neeraj Pathak, stdlib-bot)_
-   [`01d6b11`](https://github.com/stdlib-js/stdlib/commit/01d6b118e38c25ca5be80e842edc64d08deab22b) - **feat:** add C implementation for `stats/base/dists/beta/kurtosis` [(#4045)](https://github.com/stdlib-js/stdlib/pull/4045) _(by Neeraj Pathak)_
-   [`9394549`](https://github.com/stdlib-js/stdlib/commit/939454926b745326a5b14bcd0924a0526baa93da) - **bench:** refactor random number generation in `stats/base/dists/beta` [(#4837)](https://github.com/stdlib-js/stdlib/pull/4837) _(by Karan Anand)_
-   [`cc32a34`](https://github.com/stdlib-js/stdlib/commit/cc32a344ed92962e2168da1f961748f934238cf8) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`998c1be`](https://github.com/stdlib-js/stdlib/commit/998c1be8630c1efcf19beefda88181db820d1dcb) - **chore:** remove EPS addition and directly draw from desired distribution _(by Philipp Burckhardt)_
-   [`c18ebf8`](https://github.com/stdlib-js/stdlib/commit/c18ebf8efafdbc962c2fcedfa41d9a1b3f8797a7) - **chore:** remove EPS addition and directly draw from desired distribution _(by Philipp Burckhardt)_
-   [`fc0ff17`](https://github.com/stdlib-js/stdlib/commit/fc0ff171dab59e73e1748c1bff504166adc826c3) - **chore:** directly draw from the desired distribution instead of adding constants _(by Philipp Burckhardt)_
-   [`1d5aa47`](https://github.com/stdlib-js/stdlib/commit/1d5aa47204c258b674d3db4aec92fbd2475e5ea7) - **chore:** directly draw from the desired distribution instead of adding constants _(by Philipp Burckhardt)_
-   [`f468acc`](https://github.com/stdlib-js/stdlib/commit/f468acc638bd724390c759a0b39ad07ce97b3313) - **feat:** add C implementation for `stats/base/dists/beta/mean` [(#3895)](https://github.com/stdlib-js/stdlib/pull/3895) _(by Vivek Maurya, Philipp Burckhardt)_
-   [`8bf8285`](https://github.com/stdlib-js/stdlib/commit/8bf8285aba0ecbd00ae145c4c5c098cd28135814) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`bb09b18`](https://github.com/stdlib-js/stdlib/commit/bb09b185f74d2fc05254a2f164119ca05054887f) - **feat:** add C implementation for `stats/base/dists/beta/variance` [(#3919)](https://github.com/stdlib-js/stdlib/pull/3919) _(by Vivek Maurya, Philipp Burckhardt)_
-   [`b018e09`](https://github.com/stdlib-js/stdlib/commit/b018e09b9cdaf0d9cfb06a815b3c3ea0ee2c0067) - **feat:** add C implementation for `stats/base/dists/beta/mode` [(#3908)](https://github.com/stdlib-js/stdlib/pull/3908) _(by Vivek Maurya, Philipp Burckhardt)_
-   [`ed99b85`](https://github.com/stdlib-js/stdlib/commit/ed99b8564b5ea451e094ea331eab9df470df96eb) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`ff25e13`](https://github.com/stdlib-js/stdlib/commit/ff25e1324e1507cc076078e82badce7fdf7915f6) - **docs:** remove excess whitespace _(by Philipp Burckhardt)_
-   [`0756fb5`](https://github.com/stdlib-js/stdlib/commit/0756fb583ae0061031335704fdc46805f408f9c9) - **style:** remove empty lines _(by Philipp Burckhardt)_
-   [`cfc0665`](https://github.com/stdlib-js/stdlib/commit/cfc0665435a1f99158d7fed39b8873dea6aa6209) - **docs:** add missing private tag _(by Philipp Burckhardt)_
-   [`e450426`](https://github.com/stdlib-js/stdlib/commit/e450426813957ec4de5e31434edb969741db7c94) - **bench:** add missing native suffix _(by Philipp Burckhardt)_
-   [`9d7f4db`](https://github.com/stdlib-js/stdlib/commit/9d7f4dbd6c71a2a57b2e55a88e5b7ded091cbd67) - **feat:** add C implementation for `stats/base/dists/beta/skewness` [(#3921)](https://github.com/stdlib-js/stdlib/pull/3921) _(by Vivek Maurya, Philipp Burckhardt)_
-   [`12a3dbf`](https://github.com/stdlib-js/stdlib/commit/12a3dbf094bb89c50ea468b9c75789124940b510) - **feat:** add C implementation for `@stdlib/stats-base/dists/beta/stdev` [(#3909)](https://github.com/stdlib-js/stdlib/pull/3909) _(by Vivek Maurya, Vivek Maurya)_
-   [`31fd427`](https://github.com/stdlib-js/stdlib/commit/31fd42744ec5d7073041f97c6f72350b8005c0fc) - **style:** remove unwanted empty lines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 8 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Harsh Yadav
-   Karan Anand
-   Neeraj Pathak
-   Philipp Burckhardt
-   Saurabh Singh
-   Shabareesh Shetty
-   Vivek Maurya

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.2">

## 0.2.2 (2024-07-29)

<section class="commits">

### Commits

<details>

-   [`41d41e9`](https://github.com/stdlib-js/stdlib/commit/41d41e959b4eaad3c631e6898e3144a4015a5458) - **test:** include trailing newlines in Julia-generated JSON fixtures _(by Philipp Burckhardt)_
-   [`9ed7d0e`](https://github.com/stdlib-js/stdlib/commit/9ed7d0e7d57edb5ad0dfb65c944bed87d475cbf3) - **chore:** add missing trailing newlines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-24)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-14)

<section class="commits">

### Commits

<details>

-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-09-24)

<section class="features">

### Features

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - update minimum TypeScript version

</section>

<!-- /.features -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`d5fa8e8`](https://github.com/stdlib-js/stdlib/commit/d5fa8e8a6267a837a25a7027e9fe3e847bc2d1c5) - **test:** use strictEqual checks _(by Philipp Burckhardt)_
-   [`ce7e336`](https://github.com/stdlib-js/stdlib/commit/ce7e3367c0f9477773fe76dd0eca64dc6ad33c02) - **docs:** update equations _(by Philipp Burckhardt)_
-   [`640025b`](https://github.com/stdlib-js/stdlib/commit/640025bb14bd041fbe504ccc89becc0f647bb7cd) - **build:** use supported operators for GitHub rendering _(by Philipp Burckhardt)_
-   [`37f032d`](https://github.com/stdlib-js/stdlib/commit/37f032d4a571f667ea99f6f52f60b5d736c627f3) - **docs:** render equations via math code blocks _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2022-07-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2022-02-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-08-22)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-28)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

