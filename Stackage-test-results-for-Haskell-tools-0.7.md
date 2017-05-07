The testing is done on all packages in the stackage snapshot **lts-8.13**. This test is performed to evaluate the **0.7** version of Haskell-tools. The packages were built before refactoring to ensure that they can be compiled. For refactoring we used a variant of the OrganizeImports refactoring that organizes all of the modules. The result is re-built to ensure that the resulting source code at least still compiles.

For each package, the result is displayed:
  - `OK` means that the refactoring was successful and the result was correct.
  - `BuildFailure` means that the package could not be built. The reason is probably some external artifact needed.
  - `RefactError` means that the package could not be refactored. The problems could range from too much preprocessor usage or unallowed extensions to interternal errors. The corresponding issue is referenced.
  - `WrongCodeError` means thet the code resulting from the compilation does not compile. This is mostly caused by preprocessor usage. The problem is mostly with the tested refactoring, in this case, organize imports. Other refactorings are likely to produce correct results. The corresponding issue is referenced.

Results totals (without build failures)
--------------

Type of result | Amount | Percentage
------------ | ------------- | -----------
OK | 1727 | 83.9%
Loading error | 297 | 14.4%
Wrong code | 35 | 1.7%

All results (with issue codes)
-----------

```
abstract-deque-0.3;OK ; 
abstract-par-0.3.3;OK ; 
AC-Vector-2.3.2;OK ; 
accelerate-0.15.1.0;RefactError ; #299
accuerr-0.2.0.2;OK ; 
ace-0.6;OK ; 
acid-state-0.14.2;OK ; 
action-permutations-0.0.0.1;OK ; 
active-0.2.0.12;OK ; 
ad-4.3.3;RefactError ; #281
adjunctions-4.3;OK ; 
adler32-0.1.1.0;OK ; 
aeson-1.0.2.1;RefactError ; #281
aeson-better-errors-0.9.1.0;OK ; 
aeson-casing-0.1.0.5;OK ; 
aeson-compat-0.3.6;OK ; 
aeson-diff-1.1.0.2;RefactError ; #396
aeson-extra-0.4.0.0;OK ; 
aeson-generic-compat-0.0.1.0;OK ; 
aeson-injector-1.0.7.0;OK ; 
aeson-pretty-0.8.2;OK ; 
aeson-qq-0.8.1;OK ; 
aeson-utils-0.3.0.2;OK ; 
Agda-2.5.2;RefactError ; #281
airship-0.6.0;BuildFailure ; 
alarmclock-0.4.0.2;OK ; 
alex-3.2.1;RefactError ; #300
algebraic-graphs-0.0.4;OK ; 
alternators-0.1.1.1;OK ; 
ALUT-2.4.0.2;BuildFailure ; 
amazonka-1.4.5;BuildFailure ; 
amazonka-apigateway-1.4.5;RefactError ; #277
amazonka-application-autoscaling-1.4.5;OK ; 
amazonka-appstream-1.4.5;OK ; 
amazonka-autoscaling-1.4.5;OK ; 
amazonka-budgets-1.4.5;OK ; 
amazonka-certificatemanager-1.4.5;OK ; 
amazonka-cloudformation-1.4.5;OK ; 
amazonka-cloudfront-1.4.5;OK ; 
amazonka-cloudhsm-1.4.5;OK ; 
amazonka-cloudsearch-1.4.5;OK ; 
amazonka-cloudsearch-domains-1.4.5;OK ; 
amazonka-cloudtrail-1.4.5;OK ; 
amazonka-cloudwatch-1.4.5;OK ; 
amazonka-cloudwatch-events-1.4.5;OK ; 
amazonka-cloudwatch-logs-1.4.5;OK ; 
amazonka-codebuild-1.4.5;OK ; 
amazonka-codecommit-1.4.5;OK ; 
amazonka-codedeploy-1.4.5;OK ; 
amazonka-codepipeline-1.4.5;OK ; 
amazonka-cognito-identity-1.4.5;OK ; 
amazonka-cognito-idp-1.4.5;OK ; 
amazonka-cognito-sync-1.4.5;OK ; 
amazonka-config-1.4.5;OK ; 
amazonka-core-1.4.5;OK ; 
amazonka-datapipeline-1.4.5;OK ; 
amazonka-devicefarm-1.4.5;OK ; 
amazonka-directconnect-1.4.5;OK ; 
amazonka-discovery-1.4.5;OK ; 
amazonka-dms-1.4.5;OK ; 
amazonka-ds-1.4.5;OK ; 
amazonka-dynamodb-1.4.5;OK ; 
amazonka-dynamodb-streams-1.4.5;OK ; 
amazonka-ec2-1.4.5;RefactError ; #299
amazonka-ecr-1.4.5;OK ; 
amazonka-ecs-1.4.5;OK ; 
amazonka-efs-1.4.5;OK ; 
amazonka-elasticache-1.4.5;OK ; 
amazonka-elasticbeanstalk-1.4.5;OK ; 
amazonka-elasticsearch-1.4.5;OK ; 
amazonka-elastictranscoder-1.4.5;OK ; 
amazonka-elb-1.4.5;OK ; 
amazonka-elbv2-1.4.5;OK ; 
amazonka-emr-1.4.5;OK ; 
amazonka-gamelift-1.4.5;OK ; 
amazonka-glacier-1.4.5;OK ; 
amazonka-health-1.4.5;OK ; 
amazonka-iam-1.4.5;OK ; 
amazonka-importexport-1.4.5;OK ; 
amazonka-inspector-1.4.5;OK ; 
amazonka-iot-1.4.5;OK ; 
amazonka-iot-dataplane-1.4.5;OK ; 
amazonka-kinesis-1.4.5;OK ; 
amazonka-kinesis-analytics-1.4.5;OK ; 
amazonka-kinesis-firehose-1.4.5;OK ; 
amazonka-kms-1.4.5;OK ; 
amazonka-lambda-1.4.5;OK ; 
amazonka-lightsail-1.4.5;OK ; 
amazonka-marketplace-analytics-1.4.5;OK ; 
amazonka-marketplace-metering-1.4.5;OK ; 
amazonka-ml-1.4.5;OK ; 
amazonka-opsworks-1.4.5;OK ; 
amazonka-opsworks-cm-1.4.5;OK ; 
amazonka-pinpoint-1.4.5;OK ; 
amazonka-polly-1.4.5;OK ; 
amazonka-rds-1.4.5;RefactError ; #277
amazonka-redshift-1.4.5;OK ; 
amazonka-rekognition-1.4.5;OK ; 
amazonka-route53-1.4.5;WrongCodeError ; #314
amazonka-route53-domains-1.4.5;OK ; 
amazonka-s3-1.4.5;RefactError ; #277
amazonka-s3-streaming-0.1.0.4;RefactError ; #396
amazonka-sdb-1.4.5;OK ; 
amazonka-servicecatalog-1.4.5;OK ; 
amazonka-ses-1.4.5;OK ; 
amazonka-shield-1.4.5;OK ; 
amazonka-sms-1.4.5;OK ; 
amazonka-snowball-1.4.5;OK ; 
amazonka-sns-1.4.5;OK ; 
amazonka-sqs-1.4.5;OK ; 
amazonka-ssm-1.4.5;OK ; 
amazonka-stepfunctions-1.4.5;OK ; 
amazonka-storagegateway-1.4.5;OK ; 
amazonka-sts-1.4.5;OK ; 
amazonka-support-1.4.5;OK ; 
amazonka-swf-1.4.5;RefactError ; #277
amazonka-test-1.4.5;OK ; 
amazonka-waf-1.4.5;OK ; 
amazonka-workspaces-1.4.5;OK ; 
amazonka-xray-1.4.5;OK ; 
amqp-0.14.1;OK ; 
annotated-wl-pprint-0.7.0;OK ; 
anonymous-sums-0.6.0.0;OK ; 
ansi-terminal-0.6.2.3;RefactError ; #302
ansi-wl-pprint-0.6.7.3;OK ; 
ansigraph-0.3.0.2;OK ; 
app-settings-0.2.0.11;OK ; 
appar-0.1.4;OK ; 
apportionment-0.0.0.2;OK ; 
arbtt-0.9.0.13;BuildFailure ; 
arithmoi-0.4.3.0;OK ; 
array-0.5.1.1;OK ; 
array-memoize-0.6.0;OK ; 
arrow-extras-0.1.0.1;OK ; 
arrow-list-0.7;OK ; 
ascii-progress-0.3.3.0;OK ; 
asciidiagram-1.3.3;OK ; 
asn1-encoding-0.9.5;OK ; 
asn1-parse-0.9.4;OK ; 
asn1-types-0.3.2;OK ; 
async-2.1.1.1;OK ; 
async-dejafu-0.1.3.0;OK ; 
async-extra-0.1.0.0;OK ; 
async-refresh-0.2.0;OK ; 
async-refresh-tokens-0.1.0;RefactError ; #396 
atom-basic-0.2.4;OK ; 
atom-conduit-0.4.0.1;OK ; 
atomic-primops-0.8.0.4;OK ; 
atomic-write-0.2.0.5;OK ; 
attoparsec-0.13.1.0;OK ; 
attoparsec-binary-0.2;OK ; 
attoparsec-expr-0.1.1.2;OK ; 
attoparsec-iso8601-1.0.0.0;OK ; 
audacity-0.0.1.1;BuildFailure ; 
authenticate-1.3.3.2;OK ; 
authenticate-oauth-1.6;OK ; 
auto-0.4.3.1;OK ; 
auto-update-0.1.4;OK ; 
autoexporter-1.0.0;OK ; 
avers-0.0.17.1;RefactError ; #301
avers-api-0.0.18.0;OK ; 
avers-api-docs-0.0.18.0;RefactError ; #396
avers-server-0.0.18.0;OK ; 
avwx-0.3.0.2;OK ; 
b9-0.5.31;OK ; 
backprop-0.0.3.0;BuildFailure ; 
bake-0.5;OK ; 
bank-holidays-england-0.1.0.5;OK ; 
base-4.9.1.0;RefactError ; #358
base-compat-0.9.3;OK ; 
base-noprelude-4.9.1.0;OK ; 
base-orphans-0.5.4;OK ; 
base-prelude-1.0.1.1;OK ; 
base-unicode-symbols-0.2.2.4;OK ; 
base16-bytestring-0.1.1.6;OK ; 
base32string-0.9.1;OK ; 
base58string-0.10.0;OK ; 
base64-bytestring-1.0.0.1;OK ; 
base64-string-0.2;OK ; 
basic-prelude-0.6.1.1;OK ; 
bcrypt-0.0.10;OK ; 
bench-1.0.3;OK ; 
benchpress-0.2.2.9;OK ; 
bencode-0.6.0.0;OK ; 
bento-0.1.0;BuildFailure ; 
between-0.11.0.0;OK ; 
bibtex-0.1.0.6;RefactError ; #396
bifunctors-5.4.2;RefactError ; #304
bimap-0.3.3;OK ; 
bimap-server-0.1.0.1;BuildFailure ; 
binary-0.8.3.0;BuildFailure ; 
binary-bits-0.5;OK ; 
binary-conduit-1.2.4.1;OK ; 
binary-ieee754-0.1.0.0;OK ; 
binary-list-1.1.1.2;OK ; 
binary-orphans-0.1.6.0;WrongCodeError ; #395
binary-parser-0.5.2;OK ; 
binary-parsers-0.2.3.0;RefactError ; #313
binary-search-1.0.0.3;OK ; 
binary-tagged-0.1.4.2;OK ; 
binary-typed-1.0;OK ; 
bindings-DSL-1.0.23;OK ; 
bindings-GLFW-3.1.2.2;BuildFailure ; 
bindings-libzip-1.0.1;BuildFailure ; 
bioace-0.0.1;OK ; 
bioalign-0.0.5;OK ; 
biocore-0.3.1;OK ; 
biofasta-0.0.3;OK ; 
biofastq-0.1;OK ; 
biopsl-0.4;OK ; 
bitarray-0.0.1.1;OK ; 
bitcoin-api-0.12.1;BuildFailure ; 
bitcoin-api-extra-0.9.1;RefactError ; #396
bitcoin-block-0.13.1;OK ; 
bitcoin-script-0.11.1;OK ; 
bitcoin-tx-0.13.1;OK ; 
bitcoin-types-0.9.2;OK ; 
bits-0.5.1;OK ; 
bitx-bitcoin-0.11.0.1;RefactError ; #301
blake2-0.2.0;RefactError ; #300
blank-canvas-0.6;BuildFailure ; 
BlastHTTP-1.2.1;OK ; 
blastxml-0.3.2;OK ; 
blaze-bootstrap-0.1.0.1;OK ; 
blaze-builder-0.4.0.2;OK ; 
blaze-html-0.8.1.3;RefactError ; #304
blaze-markup-0.7.1.1;OK ; 
blaze-svg-0.3.6.1;OK ; 
blaze-textual-0.2.1.0;OK ; 
BlogLiterately-0.8.4.3;BuildFailure ; 
BlogLiterately-diagrams-0.2.0.5;BuildFailure ; 
bloodhound-0.12.1.0;BuildFailure ; 
blosum-0.1.1.4;OK ; 
bmp-1.2.6.3;OK ; 
board-games-0.1.0.6;RefactError ; #396
boltzmann-samplers-0.1.0.0;BuildFailure ; 
bookkeeping-0.2.1.1;OK ; 
bool-extras-0.4.0;OK ; 
Boolean-0.2.4;OK ; 
boolean-like-0.1.1.0;OK ; 
boolsimplifier-0.1.8;OK ; 
boomerang-1.4.5.2;OK ; 
both-0.1.1.0;OK ; 
BoundedChan-1.0.3.0;OK ; 
boundingboxes-0.2.3;OK ; 
bower-json-1.0.0.1;OK ; 
boxes-0.1.4;OK ; 
brick-0.17.2;BuildFailure ; 
broadcast-chan-0.1.1;OK ; 
bson-0.3.2.3;OK ; 
bson-lens-0.1.1;OK ; 
btrfs-0.1.2.3;BuildFailure ; 
buffer-builder-0.2.4.4;OK ; 
buffer-pipe-0.0;OK ; 
bumper-0.6.0.3;OK ; 
bv-0.4.1;OK ; 
byteable-0.1.1;OK ; 
bytedump-1.0;OK ; 
byteorder-1.0.4;OK ; 
bytes-0.15.3;OK ; 
byteset-0.1.1.0;OK ; 
bytestring-0.10.8.1;BuildFailure ; 
bytestring-builder-0.10.8.1.0;OK ; 
bytestring-conversion-0.3.1;OK ; 
bytestring-handle-0.1.0.5;OK ; 
bytestring-lexing-0.5.0.2;OK ; 
bytestring-progress-1.0.7;OK ; 
bytestring-tree-builder-0.2.7.1;OK ; 
bytestring-trie-0.2.4.1;OK ; 
bzlib-0.5.0.5;RefactError ; #300
bzlib-conduit-0.2.1.4;RefactError ; #300
c2hs-0.28.1;OK ; 
Cabal-1.24.2.0;RefactError ; #304
cabal-dependency-licenses-0.2.0.0;OK ; 
cabal-doctest-1;OK ; 
cabal-file-th-0.2.4;OK ; 
cabal-helper-0.7.3.0;BuildFailure ; 
cabal-install-1.24.0.2;WrongCodeError ; #397
cabal-rpm-0.11.1;BuildFailure ; 
cabal2nix-2.0.4;RefactError ; #299
cache-0.1.0.0;OK ; 
cacophony-0.9.2;OK ; 
cairo-0.13.3.1;BuildFailure ; 
calendar-recycling-0.0;OK ; 
call-stack-0.1.0;OK ; 
camfort-0.901;BuildFailure ; 
carray-0.1.6.6;OK ; 
cartel-0.18.0.2;OK ; 
case-insensitive-1.2.0.9;OK ; 
cased-0.1.0.0;OK ; 
cases-0.1.3.2;RefactError ; #303
casing-0.1.2.1;OK ; 
cassava-0.4.5.1;OK ; 
cassava-conduit-0.3.5.1;OK ; 
cassava-megaparsec-0.1.0;OK ; 
cassette-0.1.0;OK ; 
cayley-client-0.4.1;RefactError ; #396
cereal-0.5.4.0;OK ; 
cereal-conduit-0.7.3;OK ; 
cereal-text-0.1.0.2;OK ; 
cereal-vector-0.2.0.1;OK ; 
cgi-3001.3.0.2;OK ; 
ChannelT-0.0.0.2;OK ; 
charset-0.3.7.1;OK ; 
charsetdetect-ae-1.1.0.2;OK ; 
Chart-1.8.2;OK ; 
Chart-cairo-1.8.2;BuildFailure ; 
Chart-diagrams-1.8.2;OK ; 
chart-unit-0.1.0.0;BuildFailure ; 
ChasingBottoms-1.3.1.2;OK ; 
cheapskate-0.1.0.5;OK ; 
cheapskate-highlight-0.1.0.0;OK ; 
cheapskate-lucid-0.1.0.0;OK ; 
check-email-1.0.2;BuildFailure ; 
checkers-0.4.6;OK ; 
chell-0.4.0.1;OK ; 
choice-0.2.0;OK ; 
chunked-data-0.3.0;OK ; 
cipher-aes-0.2.11;BuildFailure ; 
cipher-aes128-0.7.0.3;OK ; 
cipher-blowfish-0.0.3;BuildFailure ; 
cipher-camellia-0.0.2;BuildFailure ; 
cipher-des-0.0.6;BuildFailure ; 
cipher-rc4-0.1.4;BuildFailure ; 
circle-packing-0.1.0.5;OK ; 
clang-pure-0.2.0.2;BuildFailure ; 
clash-ghc-0.7.2;RefactError ; #302
clash-lib-0.7.1;RefactError ; #339
clash-prelude-0.11.2;WrongCodeError ; #309
clash-systemverilog-0.7.2;RefactError ; #339
clash-verilog-0.7.2;RefactError ; #339
clash-vhdl-0.7.2;RefactError ; #339
classy-prelude-1.2.0.1;OK ; 
classy-prelude-conduit-1.2.0;OK ; 
classy-prelude-yesod-1.2.0;OK ; 
clay-0.12.1;BuildFailure ; 
clckwrks-0.24.0.3;BuildFailure ; 
clckwrks-cli-0.2.17.1;BuildFailure ; 
clckwrks-plugin-media-0.6.16.3;BuildFailure ; 
clckwrks-plugin-page-0.4.3.9;BuildFailure ; 
clckwrks-theme-bootstrap-0.4.2.1;BuildFailure ; 
cli-0.1.2;BuildFailure ; 
clientsession-0.9.1.2;OK ; 
Clipboard-2.3.1.0;OK ; 
clock-0.7.2;RefactError ; #300
clock-extras-0.1.0.2;OK ; 
clumpiness-0.17.0.0;OK ; 
ClustalParser-1.2.1;OK ; 
clustering-0.3.1;BuildFailure ; 
cmark-0.5.5.1;BuildFailure ; 
cmark-highlight-0.2.0.0;RefactError ; #396
cmark-lucid-0.1.0.0;RefactError ; #396
cmdargs-0.10.17;OK ; 
code-builder-0.1.3;OK ; 
code-page-0.1.3;RefactError ; #300
codo-notation-0.5.2;RefactError ; #301
colorful-monoids-0.2.1.0;OK ; 
colour-2.3.3;OK ; 
comfort-graph-0.0.2;OK ; 
commutative-0.0.1.4;BuildFailure ; 
comonad-5.0.1;OK ; 
comonad-transformers-4.0;OK ; 
comonads-fd-4.0;OK ; 
compactmap-0.1.4.2;OK ; 
composition-1.0.2.1;OK ; 
composition-extra-2.0.0;OK ; 
concise-0.1.0.0;OK ; 
concurrency-1.0.0.0;OK ; 
concurrent-output-1.7.9;OK ; 
concurrent-split-0.0.1;OK ; 
concurrent-supply-0.1.8;OK ; 
conduit-1.2.10;RefactError ; #302
conduit-combinators-1.1.1;RefactError ; #281
conduit-connection-0.1.0.3;OK ; 
conduit-extra-1.1.15;OK ; 
conduit-iconv-0.1.1.1;BuildFailure ; 
conduit-parse-0.1.2.0;OK ; 
ConfigFile-1.1.4;OK ; 
configuration-tools-0.2.15;OK ; 
configurator-0.3.0.0;OK ; 
configurator-export-0.1.0.1;OK ; 
connection-0.2.8;OK ; 
connection-pool-0.2.1;BuildFailure ; 
console-style-0.0.2.1;OK ; 
constraints-0.9.1;OK ; 
consul-haskell-0.4.2;OK ; 
containers-0.5.7.1;RefactError ; #302
containers-unicode-symbols-0.3.1.1;OK ; 
contravariant-1.4;OK ; 
contravariant-extras-0.3.3.1;RefactError ; #312
control-bool-0.2.1;OK ; 
control-monad-free-0.6.1;OK ; 
control-monad-loop-0.1;OK ; 
control-monad-omega-0.3.1;OK ; 
conversion-1.2.1;OK ; 
conversion-bytestring-1.0.1;OK ; 
conversion-case-insensitive-1.0.0.0;OK ; 
conversion-text-1.0.1;OK ; 
convert-annotation-0.5.0.1;BuildFailure ; 
convertible-1.1.1.0;OK ; 
cookie-0.4.2.1;OK ; 
countable-1.0;OK ; 
courier-0.1.1.4;OK ; 
cpphs-1.20.5;OK ; 
cprng-aes-0.6.1;OK ; 
cpu-0.1.2;OK ; 
cpuinfo-0.1.0.1;OK ; 
cql-3.1.1;OK ; 
cql-io-0.16.0;BuildFailure ; 
crackNum-1.9;OK ; 
criterion-1.1.4.0;OK ; 
cron-0.5.0;OK ; 
crypto-api-0.13.2;OK ; 
crypto-api-tests-0.3;OK ; 
crypto-cipher-tests-0.0.11;OK ; 
crypto-cipher-types-0.0.9;OK ; 
crypto-enigma-0.0.2.8;OK ; 
crypto-numbers-0.2.7;OK ; 
crypto-pubkey-0.2.8;OK ; 
crypto-pubkey-types-0.4.3;OK ; 
crypto-random-0.0.9;OK ; 
crypto-random-api-0.2.0;OK ; 
cryptocipher-0.6.2;OK ; 
cryptohash-0.11.9;BuildFailure ; 
cryptohash-conduit-0.1.1;OK ; 
cryptohash-cryptoapi-0.1.4;OK ; 
cryptohash-md5-0.11.100.1;OK ; 
cryptohash-sha1-0.11.100.1;OK ; 
cryptohash-sha256-0.11.100.1;OK ; 
cryptol-2.4.0;RefactError ; #300
cryptonite-0.21;OK ; 
cryptonite-conduit-0.2.0;OK ; 
cryptonite-openssl-0.5;BuildFailure ; 
csp-1.3.1;OK ; 
css-syntax-0.0.5;OK ; 
css-text-0.1.2.2;OK ; 
csv-0.1.2;OK ; 
csv-conduit-0.6.7;OK ; 
ctrie-0.1.1.0;OK ; 
cubicbezier-0.5.0.0;WrongCodeError ; #305
cubicspline-0.1.2;BuildFailure ; 
cue-sheet-0.1.0;OK ; 
curl-1.3.8;BuildFailure ; 
cutter-0.0;RefactError ; #396
darcs-2.12.5;BuildFailure ; 
data-accessor-0.2.2.7;OK ; 
data-accessor-mtl-0.2.0.4;OK ; 
data-accessor-template-0.2.1.13;RefactError ; #301
data-accessor-transformers-0.2.1.7;OK ; 
data-binary-ieee754-0.4.4;OK ; 
data-bword-0.1.0.1;OK ; 
data-check-0.1.0;OK ; 
data-checked-0.3;OK ; 
data-default-0.7.1.1;OK ; 
data-default-class-0.1.2.0;OK ; 
data-default-instances-containers-0.0.1;OK ; 
data-default-instances-dlist-0.0.1;OK ; 
data-default-instances-old-locale-0.0.1;OK ; 
data-dword-0.3.1;RefactError ; #396
data-endian-0.1.1;OK ; 
data-fix-0.0.4;OK ; 
data-has-0.2.1.0;OK ; 
data-hash-0.2.0.1;OK ; 
data-inttrie-0.1.2;OK ; 
data-lens-light-0.1.2.2;RefactError ; #301
data-memocombinators-0.5.1;OK ; 
data-msgpack-0.0.9;OK ; 
data-or-1.0.0.5;OK ; 
data-ordlist-0.4.7.0;OK ; 
data-ref-0.0.1.1;OK ; 
data-reify-0.6.1;OK ; 
data-serializer-0.3;RefactError ; #396
data-textual-0.3.0.2;RefactError ; #396
datasets-0.2.1;RefactError ; #306
dataurl-0.1.0.0;RefactError ; #302
DAV-1.3.1;OK ; 
dawg-ord-0.5.1.0;OK ; 
debian-build-0.10.1.0;OK ; 
Decimal-0.4.2;OK ; 
declarative-0.5.1;OK ; 
deepseq-1.4.2.0;BuildFailure ; 
deepseq-generics-0.2.0.0;OK ; 
dejafu-0.4.0.0;OK ; 
dependent-map-0.2.4.0;OK ; 
dependent-sum-0.4;OK ; 
derive-2.6.2;OK ; 
deriving-compat-0.3.6;RefactError ; #304
descriptive-0.9.4;OK ; 
diagrams-1.4;OK ; 
diagrams-builder-0.8.0.1;OK ; 
diagrams-cairo-1.4;BuildFailure ; 
diagrams-canvas-1.4;OK ; 
diagrams-contrib-1.4.0.1;OK ; 
diagrams-core-1.4;OK ; 
diagrams-gtk-1.4;BuildFailure ; 
diagrams-html5-1.4;OK ; 
diagrams-lib-1.4.0.1;OK ; 
diagrams-postscript-1.4;OK ; 
diagrams-rasterific-1.4;RefactError ; #306
diagrams-solve-0.1.0.1;OK ; 
diagrams-svg-1.4.1;OK ; 
dice-0.1;BuildFailure ; 
dictionaries-0.1.0.1;OK ; 
Diff-0.3.4;OK ; 
diff3-0.3.0;OK ; 
digest-0.0.1.2;RefactError ; #300
digits-0.3.1;OK ; 
dimensional-1.0.1.3;OK ; 
direct-sqlite-2.3.19;RefactError ; #300
directory-1.3.0.0;RefactError ; #302
directory-tree-0.12.1;OK ; 
discount-0.1.1;BuildFailure ; 
disk-free-space-0.1.0.1;RefactError ; #300
disposable-0.2.0.4;OK ; 
distance-0.1.0.0;OK ; 
distributed-closure-0.3.4.0;WrongCodeError ; #397
distributed-process-0.6.6;OK ; 
distributed-process-simplelocalnet-0.2.3.3;OK ; 
distributed-static-0.3.5.0;OK ; 
distribution-1.1.0.0;OK ; 
distribution-nixpkgs-1.0.0.1;OK ; 
distributive-0.5.2;WrongCodeError ; #398
diversity-0.8.0.2;OK ; 
djinn-ghc-0.0.2.3;OK ; 
djinn-lib-0.0.1.2;OK ; 
dlist-0.8.0.2;OK ; 
dlist-instances-0.1.1.1;OK ; 
dmenu-0.3.1.1;OK ; 
dmenu-pkill-0.1.0.1;RefactError ; #396
dmenu-pmount-0.1.0.1;RefactError ; #396
dmenu-search-0.1.0.1;RefactError ; #396
dns-2.0.10;BuildFailure ; 
do-list-1.0.1;OK ; 
dockerfile-0.1.0.1;OK ; 
docopt-0.7.0.5;OK ; 
doctemplates-0.1.0.2;OK ; 
doctest-0.11.2;OK ; 
doctest-discover-0.1.0.7;BuildFailure ; 
dotenv-0.3.1.0;OK ; 
dotnet-timespan-0.0.1.0;OK ; 
double-conversion-2.0.2.0;OK ; 
download-0.3.2.5;BuildFailure ; 
dpor-0.2.0.0;OK ; 
drawille-0.1.2.0;BuildFailure ; 
DRBG-0.5.5;OK ; 
drifter-0.2.2;OK ; 
drifter-postgresql-0.1.0;BuildFailure ; 
dsp-0.2.3.1;WrongCodeError ; #305
dual-tree-0.2.0.9;OK ; 
dvorak-0.1.0.0;OK ; 
dynamic-state-0.2.2.0;OK ; 
dyre-0.8.12;OK ; 
Earley-0.11.0.1;OK ; 
easy-file-0.2.1;OK ; 
Ebnf2ps-1.0.15;BuildFailure ; 
echo-0.1.3;RefactError ; #396
ed25519-0.0.5.0;BuildFailure ; 
ede-0.2.8.7;RefactError ; #396
EdisonAPI-1.3.1;OK ; 
EdisonCore-1.3.1.1;WrongCodeError ; #397
edit-distance-0.2.2.1;BuildFailure ; 
edit-distance-vector-1.0.0.4;OK ; 
editor-open-0.6.0.0;BuildFailure ; 
effect-handlers-0.1.0.8;OK ; 
effin-0.3.0.2;OK ; 
either-4.4.1.1;OK ; 
either-unwrap-1.1;OK ; 
ekg-0.4.0.13;RefactError ; #396
ekg-core-0.1.1.1;RefactError ; #300
ekg-json-0.1.0.5;RefactError ; #396
ekg-statsd-0.2.1.0;RefactError ; #396
ekg-wai-0.1.0.1;RefactError ; #396
elerea-2.9.0;OK ; 
elm-bridge-0.4.0;RefactError ; #301
elm-core-sources-1.0.0;RefactError ; #306
elm-export-0.6.0.1;OK ; 
elm-export-persistent-0.1.2;OK ; 
email-validate-2.2.0;OK ; 
emailaddress-0.2.0.0;BuildFailure ; 
enclosed-exceptions-1.0.2;OK ; 
encoding-io-0.0.1;OK ; 
engine-io-1.2.15;OK ; 
engine-io-wai-1.0.6;OK ; 
EntrezHTTP-1.0.3;OK ; 
entropy-0.3.7;WrongCodeError ; #301
enummapset-0.5.2.1;OK ; 
enummapset-th-0.6.1.1;RefactError ; #302
enumset-0.0.4;OK ; 
envelope-0.2.2.0;OK ; 
envparse-0.4;OK ; 
envy-1.3.0.2;OK ; 
epub-metadata-4.5;OK ; 
eq-4.0.4;OK ; 
equal-files-0.0.5.3;RefactError ; #396
equivalence-0.3.2;OK ; 
erf-2.0.0.0;OK ; 
errors-2.1.3;OK ; 
ersatz-0.3.1;OK ; 
esqueleto-2.5.1;OK ; 
etc-0.0.0.2;RefactError ; #396 
etcd-1.0.5;OK ; 
ether-0.4.2.0;WrongCodeError ; #336
euphoria-0.8.0.0;OK ; 
event-0.1.4;OK ; 
event-list-0.1.1.3;RefactError ; #396 
eventstore-0.14.0.2;BuildFailure ; 
exact-combinatorics-0.2.0.8;OK ; 
exact-pi-0.4.1.2;OK ; 
exception-mtl-0.4.0.1;OK ; 
exception-transformers-0.4.0.5;OK ; 
exceptional-0.3.0.0;OK ; 
exceptions-0.8.3;OK ; 
executable-hash-0.2.0.4;OK ; 
executable-path-0.0.3.1;OK ; 
exhaustive-1.1.3;OK ; 
exp-pairs-0.1.5.2;OK ; 
expiring-cache-map-0.0.6.1;OK ; 
explicit-exception-0.1.8;OK ; 
extensible-0.3.7;WrongCodeError ; #336
extensible-effects-1.11.0.4;BuildFailure ; 
extensible-exceptions-0.1.1.4;OK ; 
extra-1.5.2;OK ; 
extract-dependencies-0.2.0.1;RefactError ; #396
fail-4.9.0.0;OK ; 
farmhash-0.1.0.5;BuildFailure ; 
fast-builder-0.0.0.6;RefactError ; C#308
fast-digits-0.2.1.0;OK ; 
fast-logger-2.4.10;OK ; 
fast-math-1.0.2;OK ; 
fasta-0.10.4.2;OK ; 
fay-0.23.1.16;RefactError ; #307
fay-base-0.20.0.1;RefactError ; #396
fay-builder-0.2.0.5;RefactError ; #396
fay-dom-0.5.0.1;RefactError ; #396
fay-jquery-0.6.1.0;RefactError ; #396
fay-text-0.3.2.2;RefactError ; #396
fay-uri-0.2.0.0;RefactError ; #396 
fclabels-2.0.3.2;OK ; 
feature-flags-0.1.0.1;OK ; 
feed-0.3.12.0;OK ; 
FenwickTree-0.1.2.1;OK ; 
fft-0.1.8.5;BuildFailure ; 
fgl-5.5.3.1;OK ; 
fgl-arbitrary-0.2.0.3;OK ; 
file-embed-0.0.10;OK ; 
file-modules-0.1.2.4;BuildFailure ; 
filecache-0.2.9;BuildFailure ; 
filelock-0.1.0.1;RefactError ; #300
filemanip-0.3.6.3;OK ; 
filepath-1.4.1.1;RefactError ; #302
fingertree-0.1.1.0;OK ; 
fingertree-psqueue-0.3;OK ; 
finite-typelits-0.1.2.0;OK ; 
fixed-0.2.1.1;OK ; 
fixed-length-0.2;RefactError ; #396
fixed-vector-0.9.0.0;OK ; 
fixed-vector-hetero-0.3.1.1;OK ; 
flac-0.1.1;BuildFailure ; 
flac-picture-0.1.0;BuildFailure ; 
flat-mcmc-1.5.0;OK ; 
flexible-defaults-0.0.1.2;OK ; 
FloatingHex-0.4;OK ; 
flock-0.3.1.8;BuildFailure ; 
flow-1.0.7;OK ; 
fmlist-0.9;OK ; 
fn-0.3.0.1;OK ; 
focus-0.1.5;OK ; 
fold-debounce-0.2.0.5;OK ; 
fold-debounce-conduit-0.1.0.5;OK ; 
foldl-1.2.4;OK ; 
foldl-statistics-0.1.4.2;OK ; 
folds-0.7.3;OK ; 
FontyFruity-0.5.3.2;OK ; 
force-layout-0.4.0.6;OK ; 
foreign-store-0.2;OK ; 
format-numbers-0.1.0.0;OK ; 
formatting-6.2.4;OK ; 
fortran-src-0.1.0.4;RefactError ; #300
foundation-0.0.8;RefactError ; #300
Frames-0.1.9;BuildFailure ; 
free-4.12.4;OK ; 
free-vl-0.1.4;OK ; 
freenect-1.2.1;BuildFailure ; 
freer-0.2.4.1;OK ; 
freer-effects-0.3.0.1;RefactError ; #359
friendly-time-0.4;OK ; 
frisby-0.2;OK ; 
from-sum-0.2.1.0;OK ; 
frontmatter-0.1.0.2;OK ; 
fsnotify-0.2.1;OK ; 
fsnotify-conduit-0.1.0.0;OK ; 
funcmp-1.8;OK ; 
fuzzcheck-0.1.1;OK ; 
fuzzy-0.1.0.0;OK ; 
gd-3000.7.3;BuildFailure ; 
Genbank-1.0.3;OK ; 
general-games-1.0.5;OK ; 
generic-aeson-0.2.0.9;OK ; 
generic-deriving-1.11.2;RefactError ; #301
generic-random-0.4.1.0;BuildFailure ; 
generic-xmlpickler-0.1.0.5;OK ; 
GenericPretty-1.2.1;OK ; 
generics-eot-0.2.1.1;RefactError ; #305
generics-sop-0.2.5.0;OK ; 
generics-sop-lens-0.1.2.1;OK ; 
geniplate-mirror-0.7.5;OK ; 
getopt-generics-0.13.0.1;OK ; 
ghc-8.0.2;GetFailure ; 
ghc-boot-8.0.2;OK ; 
ghc-boot-th-8.0.2;OK ; 
ghc-events-0.4.4.0;OK ; 
ghc-exactprint-0.5.3.0;OK ; 
ghc-heap-view-0.5.9;BuildFailure ; 
ghc-mod-5.7.0.0;RefactError ; #396
ghc-paths-0.1.0.9;RefactError ; #310
ghc-prim-0.5.0.0;RefactError ; #358
ghc-prof-1.3.0.2;OK ; 
ghc-syb-utils-0.2.3;OK ; 
ghc-tcplugins-extra-0.2;OK ; 
ghc-typelits-extra-0.2.2;OK ; 
ghc-typelits-knownnat-0.2.4;OK ; 
ghc-typelits-natnormalise-0.5.2;WrongCodeError ; #302
ghci-8.0.2;RefactError ; #300
ghcid-0.6.6;RefactError ; #304
ghcjs-base-stub-0.1.0.2;OK ; 
ghcjs-codemirror-0.0.0.1;OK ; 
ghcjs-hplay-0.3.4.2;OK ; 
ghcjs-perch-0.3.3.2;OK ; 
gi-atk-2.0.12;BuildFailure ; 
gi-cairo-1.0.12;BuildFailure ; 
gi-gdk-3.0.12;BuildFailure ; 
gi-gdkpixbuf-2.0.12;BuildFailure ; 
gi-gio-2.0.12;BuildFailure ; 
gi-glib-2.0.12;BuildFailure ; 
gi-gobject-2.0.12;BuildFailure ; 
gi-gtk-3.0.14;BuildFailure ; 
gi-javascriptcore-3.0.12;BuildFailure ; 
gi-pango-1.0.13;BuildFailure ; 
gi-soup-2.4.12;BuildFailure ; 
gi-webkit-3.0.12;BuildFailure ; 
ginger-0.3.9.1;OK ; 
gio-0.13.3.1;BuildFailure ; 
gipeda-0.3.3.2;BuildFailure ; 
giphy-api-0.5.2.0;OK ; 
git-0.2.0;OK ; 
github-0.15.0;RefactError ; #306
github-release-1.0.2;RefactError ; #396
github-types-0.2.1;OK ; 
github-webhook-handler-0.0.8;OK ; 
github-webhook-handler-snap-0.0.7;OK ; 
gitlib-3.1.1;BuildFailure ; 
gitlib-libgit2-3.1.1;BuildFailure ; 
gitlib-test-3.1.0.3;BuildFailure ; 
gitrev-1.2.0;OK ; 
gitson-0.5.2;BuildFailure ; 
gl-0.8.0;RefactError ; #299
glabrous-0.3.2;OK ; 
glaze-0.2.0.2;OK ; 
glazier-0.7.0.0;OK ; 
glazier-pipes-0.1.4.0;OK ; 
GLFW-b-1.4.8.1;BuildFailure ; 
glib-0.13.4.1;BuildFailure ; 
Glob-0.7.14;OK ; 
glob-posix-0.1.0.1;BuildFailure ; 
gloss-1.10.2.5;OK ; 
gloss-rendering-1.10.3.5;OK ; 
GLURaw-2.0.0.3;OK ; 
GLUT-2.7.0.12;OK ; 
gnuplot-0.5.4.1;RefactError ; #396
gogol-0.1.1;OK ; 
gogol-adexchange-buyer-0.1.1;OK ; 
gogol-adexchange-seller-0.1.1;OK ; 
gogol-admin-datatransfer-0.1.1;OK ; 
gogol-admin-directory-0.1.1;OK ; 
gogol-admin-emailmigration-0.1.1;OK ; 
gogol-admin-reports-0.1.1;OK ; 
gogol-adsense-0.1.1;OK ; 
gogol-adsense-host-0.1.1;OK ; 
gogol-affiliates-0.1.1;OK ; 
gogol-analytics-0.1.1;OK ; 
gogol-android-enterprise-0.1.1;BuildFailure ; 
gogol-android-publisher-0.1.1;OK ; 
gogol-appengine-0.1.1;OK ; 
gogol-apps-activity-0.1.1;OK ; 
gogol-apps-calendar-0.1.1;OK ; 
gogol-apps-licensing-0.1.1;OK ; 
gogol-apps-reseller-0.1.1;OK ; 
gogol-apps-tasks-0.1.1;OK ; 
gogol-appstate-0.1.1;OK ; 
gogol-autoscaler-0.1.1;OK ; 
gogol-bigquery-0.1.1;OK ; 
gogol-billing-0.1.1;OK ; 
gogol-blogger-0.1.1;OK ; 
gogol-books-0.1.1;OK ; 
gogol-civicinfo-0.1.1;OK ; 
gogol-classroom-0.1.1;OK ; 
gogol-cloudmonitoring-0.1.1;OK ; 
gogol-cloudtrace-0.1.1;OK ; 
gogol-compute-0.1.1;RefactError ; #299
gogol-container-0.1.1;OK ; 
gogol-core-0.1.1;OK ; 
gogol-customsearch-0.1.1;OK ; 
gogol-dataflow-0.1.1;OK ; 
gogol-dataproc-0.1.1;OK ; 
gogol-datastore-0.1.1;OK ; 
gogol-debugger-0.1.1;OK ; 
gogol-deploymentmanager-0.1.1;OK ; 
gogol-dfareporting-0.1.1;RefactError ; #299
gogol-discovery-0.1.1;OK ; 
gogol-dns-0.1.1;OK ; 
gogol-doubleclick-bids-0.1.1;OK ; 
gogol-doubleclick-search-0.1.1;OK ; 
gogol-drive-0.1.1;OK ; 
gogol-firebase-rules-0.1.1;OK ; 
gogol-fitness-0.1.1;OK ; 
gogol-fonts-0.1.1;OK ; 
gogol-freebasesearch-0.1.1;OK ; 
gogol-fusiontables-0.1.1;OK ; 
gogol-games-0.1.1;OK ; 
gogol-games-configuration-0.1.1;OK ; 
gogol-games-management-0.1.1;OK ; 
gogol-genomics-0.1.1;OK ; 
gogol-gmail-0.1.1;OK ; 
gogol-groups-migration-0.1.1;OK ; 
gogol-groups-settings-0.1.1;OK ; 
gogol-identity-toolkit-0.1.1;OK ; 
gogol-kgsearch-0.1.1;OK ; 
gogol-latencytest-0.1.1;OK ; 
gogol-logging-0.1.1;OK ; 
gogol-maps-coordinate-0.1.1;OK ; 
gogol-maps-engine-0.1.1;OK ; 
gogol-mirror-0.1.1;OK ; 
gogol-monitoring-0.1.1;OK ; 
gogol-oauth2-0.1.1;OK ; 
gogol-pagespeed-0.1.1;OK ; 
gogol-partners-0.1.1;OK ; 
gogol-people-0.1.1;OK ; 
gogol-play-moviespartner-0.1.1;OK ; 
gogol-plus-0.1.1;OK ; 
gogol-plus-domains-0.1.1;OK ; 
gogol-prediction-0.1.1;OK ; 
gogol-proximitybeacon-0.1.1;OK ; 
gogol-pubsub-0.1.1;OK ; 
gogol-qpxexpress-0.1.1;OK ; 
gogol-replicapool-0.1.1;OK ; 
gogol-replicapool-updater-0.1.1;OK ; 
gogol-resourcemanager-0.1.1;OK ; 
gogol-resourceviews-0.1.1;OK ; 
gogol-script-0.1.1;OK ; 
gogol-sheets-0.1.1;OK ; 
gogol-shopping-content-0.1.1;OK ; 
gogol-siteverification-0.1.1;OK ; 
gogol-spectrum-0.1.1;OK ; 
gogol-sqladmin-0.1.1;OK ; 
gogol-storage-0.1.1;OK ; 
gogol-storage-transfer-0.1.1;OK ; 
gogol-tagmanager-0.1.1;OK ; 
gogol-taskqueue-0.1.1;OK ; 
gogol-translate-0.1.1;OK ; 
gogol-urlshortener-0.1.1;OK ; 
gogol-useraccounts-0.1.1;OK ; 
gogol-vision-0.1.1;OK ; 
gogol-webmaster-tools-0.1.1;OK ; 
gogol-youtube-0.1.1;RefactError ; #299
gogol-youtube-analytics-0.1.1;OK ; 
gogol-youtube-reporting-0.1.1;OK ; 
google-cloud-0.0.4;OK ; 
google-oauth2-jwt-0.1.3;BuildFailure ; 
google-translate-0.3;OK ; 
gpolyline-0.1.0.1;OK ; 
graph-core-0.3.0.0;RefactError ; #302
graph-wrapper-0.2.5.1;OK ; 
graphs-0.7;OK ; 
GraphSCC-1.0.4;OK ; 
graphviz-2999.18.1.2;OK ; 
gravatar-0.8.0;OK ; 
graylog-0.1.0.1;BuildFailure ; 
groom-0.1.2.1;OK ; 
groundhog-0.8;RefactError ; #302
groundhog-inspector-0.8;OK ; 
groundhog-mysql-0.8;BuildFailure ; 
groundhog-postgresql-0.8.0.1;BuildFailure ; 
groundhog-sqlite-0.8;RefactError ; #363
groundhog-th-0.8;RefactError ; #360
grouped-list-0.2.1.2;OK ; 
groupoids-4.0;OK ; 
groups-0.4.0.0;OK ; 
gtk-0.14.6;BuildFailure ; 
gtk2hs-buildtools-0.13.2.2;RefactError ; #300
gtk3-0.14.6;BuildFailure ; 
gtksourceview3-0.13.3.1;BuildFailure ; 
H-0.9.0.1;BuildFailure ; 
hackage-db-1.22;OK ; 
hackage-security-0.5.2.2;OK ; 
hackernews-1.1.1.0;OK ; 
haddock-library-1.4.3;OK ; 
hailgun-0.4.1.3;OK ; 
hailgun-simple-0.1.0.0;OK ; 
hakyll-4.9.5.1;RefactError ; #396
half-0.2.2.3;OK ; 
hamilton-0.1.0.0;BuildFailure ; 
hamlet-1.2.0;OK ; 
HandsomeSoup-0.4.2;OK ; 
handwriting-0.1.0.3;RefactError ; #396
hapistrano-0.2.1.2;OK ; 
happstack-authenticate-2.3.4.7;RefactError ; #306
happstack-clientsession-7.3.1;OK ; 
happstack-hsp-7.3.7.2;OK ; 
happstack-jmacro-7.0.11;RefactError ; #277
happstack-server-7.4.6.4;RefactError ; #301
happstack-server-tls-7.1.6.2;BuildFailure ; 
happy-1.19.5;RefactError ; #300
HaRe-0.8.4.0;BuildFailure ; 
harp-0.4.2;OK ; 
hasbolt-0.1.1.2;OK ; 
hashable-1.2.6.0;BuildFailure ; 
hashable-time-0.2.0.1;OK ; 
hashmap-1.3.2;RefactError ; #281
hashtables-1.2.1.1;OK ; 
haskeline-0.7.4.0;RefactError ; #300
haskell-gi-0.20.1;BuildFailure ; 
haskell-gi-base-0.20.2;BuildFailure ; 
haskell-import-graph-1.0.1;OK ; 
haskell-lexer-1.0.1;OK ; 
haskell-names-0.8.0;RefactError ; #307
haskell-neo4j-client-0.3.2.4;OK ; 
haskell-packages-0.5;OK ; 
haskell-spacegoo-0.2.0.1;OK ; 
haskell-src-1.0.2.0;RefactError ; #300
haskell-src-exts-1.18.2;RefactError ; #300
haskell-src-exts-simple-1.19.0.0;OK ; 
haskell-src-meta-0.7.0.1;OK ; 
haskell-tools-ast-0.5.0.0;OK ; 
haskell-tools-backend-ghc-0.5.0.0;OK
haskell-tools-cli-0.5.0.0;OK
haskell-tools-daemon-0.5.0.0;OK
haskell-tools-debug-0.5.0.0;OK
haskell-tools-demo-0.5.0.0;OK
haskell-tools-prettyprint-0.5.0.0;OK
haskell-tools-refactor-0.5.0.0;OK
haskell-tools-rewrite-0.5.0.0;OK
HaskellNet-0.5.1;OK ; 
HaskellNet-SSL-0.3.3.0;OK ; 
haskintex-0.7.0.1;WrongCodeError ; #395
hasql-0.19.16;BuildFailure ; 
hasql-migration-0.1.3;BuildFailure ; 
hasql-transaction-0.5;BuildFailure ; 
hastache-0.6.1;BuildFailure ; 
hasty-hamiltonian-1.3.0;RefactError ; #396
HaTeX-3.17.2.0;OK ; 
hatex-guide-1.3.1.6;OK ; 
haxl-0.5.0.0;RefactError ; #311
haxl-amazonka-0.1.1;OK ; 
HaXml-1.25.3;BuildFailure ; 
haxr-3000.11.2;BuildFailure ; 
hbeanstalk-0.2.4;OK ; 
Hclip-3.0.0.4;WrongCodeError ; #397
HCodecs-0.5;OK ; 
hdaemonize-0.5.2;BuildFailure ; 
HDBC-2.4.0.1;OK ; 
HDBC-mysql-0.7.1.0;BuildFailure ; 
HDBC-session-0.1.1.0;OK ; 
hdevtools-0.1.5.0;BuildFailure ; 
heap-1.0.3;OK ; 
heaps-0.3.4.1;OK ; 
hebrew-time-0.1.1;OK ; 
hedis-0.9.8;OK ; 
here-1.2.9;OK ; 
heredoc-0.2.0.0;OK ; 
heterocephalus-1.0.4.0;OK ; 
hex-0.1.2;OK ; 
hexml-0.3.1;OK ; 
hexpat-0.20.10;OK ; 
hexstring-0.11.1;OK ; 
hflags-0.4.2;OK ; 
hformat-0.1.0.1;OK ; 
hfsevents-0.1.6;BuildFailure ; 
hgal-2.0.0.2;OK ; 
hid-0.2.2;BuildFailure ; 
hidapi-0.1.4;RefactError ; #300
hidden-char-0.1.0.0;OK ; 
hierarchical-clustering-0.4.6;OK ; 
highjson-0.4.0.0;OK ; 
highjson-swagger-0.4.0.0;OK ; 
highjson-th-0.4.0.0;OK ; 
highlighting-kate-0.6.4;OK ; 
hindent-5.2.2;OK ; 
hinotify-0.3.9;BuildFailure ; 
hint-0.6.0;OK ; 
hip-1.5.3.0;OK ; 
histogram-fill-0.8.5.0;OK ; 
hit-0.6.3;OK ; 
hjpath-3.0.1;OK ; 
hjsmin-0.2.0.2;OK ; 
hjson-1.3.2;OK ; 
hjsonpointer-1.1.1;OK ; 
hjsonschema-1.5.0.1;BuildFailure ; 
hledger-1.1;RefactError ; #396
hledger-api-1.1;RefactError ; #396
hledger-iadd-1.2.1;BuildFailure ; 
hledger-interest-1.5.1;RefactError ; #396
hledger-lib-1.1;RefactError ; #396
hledger-ui-1.1.2;BuildFailure ; 
hledger-web-1.1;RefactError ; #396
hlibgit2-0.18.0.16;BuildFailure ; 
hlibsass-0.1.6.0;BuildFailure ; 
hlint-1.9.41;OK ; 
hmatrix-0.18.0.0;BuildFailure ; 
hmatrix-gsl-0.18.0.1;BuildFailure ; 
hmatrix-gsl-stats-0.4.1.6;BuildFailure ; 
hmatrix-repa-0.1.2.2;BuildFailure ; 
hmatrix-special-0.4.0.1;BuildFailure ; 
hmpfr-0.4.2.1;RefactError ; #300
hmt-0.15;OK ; 
hoauth2-0.5.7;OK ; 
hocilib-0.2.0;BuildFailure ; 
holy-project-0.2.0.1;BuildFailure ; 
hoogle-5.0.10;RefactError ; #306
hoopl-3.10.2.1;BuildFailure ; 
hOpenPGP-2.5.5;BuildFailure ; 
hopenpgp-tools-0.19.4;BuildFailure ; 
hopenssl-1.7;BuildFailure ; 
hopfli-0.2.1.1;RefactError ; #300
hosc-0.15;OK ; 
hostname-1.0;OK ; 
hostname-validate-1.0.0;OK ; 
hourglass-0.2.10;OK ; 
hpack-0.17.0;OK ; 
hpc-0.6.0.3;BuildFailure ; 
hpc-coveralls-1.0.9;BuildFailure ; 
hPDB-1.2.0.9;OK ; 
hPDB-examples-1.2.0.7;OK ; 
HPDF-1.4.10;OK ; 
hpio-0.8.0.7;BuildFailure ; 
hpp-0.4.0;OK ; 
hpqtypes-1.5.1.1;BuildFailure ; 
hquantlib-0.0.3.3;BuildFailure ; 
hreader-1.1.0;OK ; 
hruby-0.3.4.3;RefactError ; #300
hs-bibutils-5.5;RefactError ; #300
hs-GeoIP-0.3;BuildFailure ; 
hsass-0.4.1;BuildFailure ; 
hsb2hs-0.3.1;OK ; 
hscolour-1.24.1;OK ; 
hscurses-1.4.2.0;BuildFailure ; 
hsdns-1.7;BuildFailure ; 
hse-cpp-0.2;OK ; 
hsebaysdk-0.4.0.0;OK ; 
hsemail-1.7.7;OK ; 
HSet-0.0.0;OK ; 
hset-2.2.0;OK ; 
hsexif-0.6.1.1;BuildFailure ; 
hsignal-0.2.7.5;BuildFailure ; 
hsinstall-1.5;OK ; 
hslogger-1.2.10;OK ; 
hslua-0.4.1;RefactError ; #300
hslua-aeson-0.1.0.4;OK ; 
hsndfile-0.8.0;BuildFailure ; 
hsndfile-vector-0.5.2;BuildFailure ; 
HsOpenSSL-0.11.4.8;BuildFailure ; 
HsOpenSSL-x509-system-0.1.0.3;BuildFailure ; 
hsp-0.10.0;OK ; 
hspec-2.4.3;OK ; 
hspec-attoparsec-0.1.0.2;OK ; 
hspec-checkers-0.1.0.2;OK ; 
hspec-contrib-0.4.0;OK ; 
hspec-core-2.4.3;OK ; 
hspec-discover-2.4.3;OK ; 
hspec-expectations-0.8.2;OK ; 
hspec-expectations-pretty-diff-0.7.2.4;BuildFailure ; 
hspec-golden-aeson-0.2.0.3;OK ; 
hspec-megaparsec-0.3.1;OK ; 
hspec-meta-2.3.2;OK ; 
hspec-setup-0.2.1.0;BuildFailure ; 
hspec-smallcheck-0.4.2;OK ; 
hspec-wai-0.8.0;OK ; 
hspec-wai-json-0.8.0;OK ; 
hspec-webdriver-1.2.0;OK ; 
hsshellscript-3.4.1;BuildFailure ; 
hstatistics-0.3;BuildFailure ; 
hstatsd-0.1;OK ; 
HStringTemplate-0.8.5;OK ; 
hsx-jmacro-7.3.8;OK ; 
hsx2hs-0.14.0;OK ; 
hsyslog-4;BuildFailure ; 
htaglib-1.0.4;BuildFailure ; 
HTF-0.13.1.0;BuildFailure ; 
html-1.0.1.2;OK ; 
html-conduit-1.2.1.1;OK ; 
html-email-validate-0.2.0.0;OK ; 
htoml-1.0.0.3;OK ; 
HTTP-4000.3.6;RefactError ; #396
http-api-data-0.3.7;RefactError ; #396
http-client-0.5.6.1;OK ; 
http-client-openssl-0.2.0.5;BuildFailure ; 
http-client-tls-0.3.4.1;OK ; 
http-common-0.8.2.0;OK ; 
http-conduit-2.2.3.1;OK ; 
http-date-0.0.6.1;OK ; 
http-link-header-1.0.3;OK ; 
http-media-0.6.4;OK ; 
http-reverse-proxy-0.4.4;OK ; 
http-streams-0.8.4.0;BuildFailure ; 
http-types-0.9.1;OK ; 
http2-1.6.3;BuildFailure ; 
httpd-shed-0.4.0.3;OK ; 
human-readable-duration-0.2.0.3;OK ; 
HUnit-1.5.0.0;OK ; 
HUnit-approx-1.1;OK ; 
hunit-dejafu-0.3.0.3;OK ; 
hvect-0.4.0.0;OK ; 
hw-balancedparens-0.1.0.0;OK ; 
hw-bits-0.5.0.0;OK ; 
hw-conduit-0.1.0.0;OK ; 
hw-diagnostics-0.0.0.5;OK ; 
hw-excess-0.1.0.0;OK ; 
hw-int-0.0.0.1;OK ; 
hw-json-0.4.0.0;OK ; 
hw-mquery-0.1.0.1;OK ; 
hw-parser-0.0.0.1;OK ; 
hw-prim-0.4.0.2;OK ; 
hw-rankselect-0.8.0.0;OK ; 
hw-rankselect-base-0.2.0.0;OK ; 
hw-string-parse-0.0.0.3;OK ; 
hw-succinct-0.1.0.1;OK ; 
hweblib-0.6.3;OK ; 
hworker-0.1.0.1;OK ; 
hxt-9.3.1.16;WrongCodeError ; #292
hxt-charproperties-9.2.0.1;OK ; 
hxt-css-0.1.0.3;OK ; 
hxt-http-9.1.5.2;OK ; 
hxt-pickle-utils-0.1.0.3;OK ; 
hxt-regex-xmlschema-9.2.0.3;OK ; 
hxt-unicode-9.0.2.4;OK ; 
hybrid-vectors-0.2.1;OK ; 
hyphenation-0.6;BuildFailure ; 
ical-0.0.1;OK ; 
iconv-0.4.1.3;OK ; 
identicon-0.2.1;OK ; 
idris-1.0;BuildFailure ; 
ieee754-0.8.0;OK ; 
if-0.1.0.0;OK ; 
IfElse-0.85;OK ; 
iff-0.0.6;OK ; 
ignore-0.1.1.0;BuildFailure ; 
ilist-0.2.0.0;OK ; 
imagesize-conduit-1.1;OK ; 
imm-1.1.0.0;OK ; 
immortal-0.2.2;OK ; 
include-file-0.1.0.3;OK ; 
incremental-parser-0.2.5;OK ; 
indentation-core-0.0;OK ; 
indentation-parsec-0.0;OK ; 
indents-0.4.0.0;OK ; 
inflections-0.3.0.0;OK ; 
ini-0.3.5;OK ; 
inline-c-0.5.6.1;RefactError ; #301
inline-c-cpp-0.1.0.0;OK ; 
inline-java-0.6.1;BuildFailure ; 
inline-r-0.9.0.1;BuildFailure ; 
insert-ordered-containers-0.2.1.0;OK ; 
instance-control-0.1.1.1;OK ; 
integer-gmp-1.0.0.1;RefactError ; #358
integer-logarithms-1.0.1;OK ; 
integration-0.2.1;OK ; 
intero-0.1.20;RefactError ; #281
interpolate-0.1.0;OK ; 
interpolatedstring-perl6-1.0.0;OK ; 
interpolation-0.1.0.1;OK ; 
IntervalMap-0.5.2.0;OK ; 
intervals-0.7.2;OK ; 
intro-0.1.0.10;OK ; 
invariant-0.4.2;RefactError ; #339
invertible-0.2.0.2;OK ; 
io-choice-0.0.6;OK ; 
io-machine-0.2.0.0;OK ; 
io-manager-0.1.0.2;OK ; 
io-memoize-1.1.1.0;OK ; 
io-region-0.1.1;OK ; 
io-storage-0.3;OK ; 
io-streams-1.3.6.1;OK ; 
io-streams-haproxy-1.0.0.1;OK ; 
ip6addr-0.5.3;OK ; 
iproute-1.7.1;WrongCodeError ; #340
IPv6Addr-0.6.3;OK ; 
irc-0.6.1.0;OK ; 
irc-client-0.4.4.1;OK ; 
irc-conduit-0.2.2.1;OK ; 
irc-ctcp-0.1.3.0;OK ; 
irc-dcc-2.0.1;BuildFailure ; 
islink-0.1.0.0;OK ; 
iso3166-country-codes-0.20140203.8;OK ; 
iso639-0.1.0.3;OK ; 
iso8601-time-0.1.4;OK ; 
isotope-0.4.0.0;RefactError ; #360
iterable-3.0;OK ; 
ix-shapable-0.1.0;OK ; 
ixset-1.0.7;OK ; 
ixset-typed-0.3.1;OK ; 
jailbreak-cabal-1.3.2;OK ; 
javascript-extras-0.3.1.0;OK ; 
jmacro-0.6.14;OK ; 
jmacro-rpc-0.3.2;OK ; 
jmacro-rpc-happstack-0.3.2;OK ; 
jmacro-rpc-snap-0.3;OK ; 
jni-0.2.3;BuildFailure ; 
jose-0.5.0.3;RefactError ; #301
jose-jwt-0.7.6;OK ; 
js-flot-0.8.3;OK ; 
js-jquery-3.1.1;OK ; 
json-0.9.1;OK ; 
json-ast-0.3.1;OK ; 
json-builder-0.3;OK ; 
json-rpc-generic-0.2.1.2;OK ; 
json-schema-0.7.4.1;OK ; 
json-stream-0.4.1.3;RefactError ; #300
JuicyPixels-3.2.8.1;OK ; 
JuicyPixels-extra-0.1.1;OK ; 
JuicyPixels-scale-dct-0.1.1.2;BuildFailure ; 
jvm-0.1.2;BuildFailure ; 
jvm-streaming-0.1;BuildFailure ; 
jwt-0.7.2;RefactError ; #396
kan-extensions-5.0.1;OK ; 
kansas-comet-0.4;OK ; 
katip-0.3.1.4;BuildFailure ; 
katip-elasticsearch-0.3.0.2;RefactError ; #396
kawhi-0.2.3;OK ; 
kdt-0.2.4;OK ; 
keter-1.4.3.2;BuildFailure ; 
keycode-0.2.2;OK ; 
keys-3.11;OK ; 
kmeans-0.1.3;OK ; 
knob-0.1.1;OK ; 
koofr-client-1.0.0.3;RefactError ; #341
kraken-0.0.3;OK ; 
l10n-0.1.0.1;OK ; 
labels-0.3.2;RefactError ; #301
lackey-0.4.2;OK ; 
language-c-0.5.0;RefactError ; #300
language-c-quote-0.11.7.3;RefactError ; #281
language-dockerfile-0.3.5.0;RefactError ; #396
language-ecmascript-0.17.1.0;BuildFailure ; 
language-fortran-0.5.1;RefactError ; #300
language-glsl-0.2.0;OK ; 
language-haskell-extract-0.2.4;OK ; 
language-java-0.2.8;RefactError ; #300
language-javascript-0.6.0.9;RefactError ; #300
language-lua2-0.1.0.5;BuildFailure ; 
language-nix-2.1.0.1;RefactError ; #299
language-puppet-1.3.7;BuildFailure ; 
language-python-0.5.4;RefactError ; #300
language-thrift-0.10.0.0;OK ; 
large-hashable-0.1.0.4;RefactError ; #302
largeword-1.2.5;OK ; 
latex-0.1.0.3;OK ; 
lattices-1.5.0;OK ; 
lazy-csv-0.5.1;OK ; 
lazyio-0.1.0.4;RefactError ; #396
lca-0.3;OK ; 
leapseconds-announced-2017;OK ; 
lens-4.15.1;BuildFailure ; 
lens-action-0.2.1;OK ; 
lens-aeson-1.0.1;OK ; 
lens-datetime-0.3;OK ; 
lens-family-1.2.1;OK ; 
lens-family-core-1.2.1;OK ; 
lens-family-th-0.5.0.0;RefactError ; #301
lens-labels-0.1.0.1;OK ; 
lens-regex-0.1.0;OK ; 
lens-simple-0.1.0.9;OK ; 
lentil-1.0.9.0;OK ; 
leveldb-haskell-0.6.4;BuildFailure ; 
lexer-applicative-2.1.0.1;OK ; 
lhs2tex-1.19;WrongCodeError ; #305
libffi-0.1;BuildFailure ; 
libgit-0.3.1;OK ; 
libinfluxdb-0.0.4;OK ; 
libmpd-0.9.0.6;BuildFailure ; 
libnotify-0.2;BuildFailure ; 
librato-0.2.0.1;RefactError ; #396
libsystemd-journal-1.4.1;BuildFailure ; 
LibZip-1.0.1;BuildFailure ; 
licensor-0.2.0;OK ; 
lift-generics-0.1.1;OK ; 
lifted-async-0.9.1.1;OK ; 
lifted-base-0.2.3.10;BuildFailure ; 
line-2.2.0;OK ; 
linear-1.20.6;OK ; 
linear-accelerate-0.2;OK ; 
linked-list-with-iterator-0.1.1.0;OK ; 
linux-file-extents-0.2.0.0;BuildFailure ; 
linux-namespaces-0.1.2.0;BuildFailure ; 
List-0.6.0;OK ; 
list-fusion-probe-0.1.0.6;OK ; 
list-prompt-0.1.1.0;BuildFailure ; 
list-t-1;OK ; 
ListLike-4.5.1;OK ; 
llvm-hs-pure-4.0.0.0;OK ; 
lmdb-0.2.5;BuildFailure ; 
loch-th-0.2.1;OK ; 
log-0.7;BuildFailure ; 
log-base-0.7.1;OK ; 
log-domain-0.11;OK ; 
log-elasticsearch-0.7;OK ; 
log-postgres-0.7;BuildFailure ; 
logfloat-0.13.3.3;OK ; 
logger-thread-0.1.0.2;OK ; 
logging-effect-1.1.3;OK ; 
logging-facade-0.1.1;OK ; 
logict-0.6.0.2;OK ; 
loop-0.3.0;OK ; 
lrucache-1.2.0.0;OK ; 
lrucaching-0.3.1;OK ; 
lucid-2.9.8.1;OK ; 
lucid-svg-0.7.0.0;OK ; 
lzma-conduit-1.1.3.1;BuildFailure ; 
machines-0.6.2;OK ; 
machines-binary-0.3.0.3;RefactError ; #396
machines-directory-0.2.1.0;RefactError ; #396 
machines-io-0.2.0.13;RefactError ; #396
machines-process-0.2.0.8;RefactError ; #396
magic-1.1;BuildFailure ; 
magicbane-0.1.1;BuildFailure ; 
mainland-pretty-0.4.1.4;OK ; 
makefile-0.1.1.0;OK ; 
managed-1.0.5;OK ; 
mandrill-0.5.3.2;RefactError ; #301
markdown-0.1.16;OK ; 
markdown-unlit-0.4.0;OK ; 
markov-chain-0.0.3.4;OK ; 
markup-3.1.0;OK ; 
marvin-0.2.3;BuildFailure ; 
marvin-interpolate-1.1.1;OK ; 
math-functions-0.2.1.0;OK ; 
mathexpr-0.3.0.0;OK ; 
matplotlib-0.4.3;RefactError ; #396
matrices-0.4.4;OK ; 
matrix-0.3.5.0;OK ; 
matrix-market-attoparsec-0.1.0.7;OK ; 
maximal-cliques-0.1.1;OK ; 
mbox-0.3.3;OK ; 
mbox-utility-0.0;RefactError ; #396
mcmc-types-1.0.3;OK ; 
mediabus-0.3.3.0;RefactError ; #396
mediabus-rtp-0.3.2.1;RefactError ; #396
median-stream-0.7.0.0;OK ; 
mega-sdist-0.3.0.2;OK ; 
megaparsec-5.2.0;OK ; 
memory-0.14.5;RefactError ; #396
MemoTrie-0.6.7;RefactError ; #342
mersenne-random-1.0.0.1;OK ; 
mersenne-random-pure64-0.2.2.0;RefactError ; #300
messagepack-0.5.4;OK ; 
messagepack-rpc-0.5.1;OK ; 
metrics-0.4.0.1;RefactError ; #301
MFlow-0.4.6.0;OK ; 
mfsolve-0.3.2.0;OK ; 
microbench-0.1;OK ; 
microformats2-parser-1.0.1.6;BuildFailure ; 
microlens-0.4.8.0;OK ; 
microlens-aeson-2.2.0.1;OK ; 
microlens-contra-0.1.0.1;OK ; 
microlens-ghc-0.4.8.0;OK ; 
microlens-mtl-0.1.10.0;OK ; 
microlens-platform-0.3.8.0;OK ; 
microlens-th-0.4.1.1;OK ; 
midi-0.2.2.1;RefactError ; #396
midi-music-box-0.0.0.3;RefactError ; #396
mighty-metropolis-1.2.0;OK ; 
mime-mail-0.4.13.1;OK ; 
mime-mail-ses-0.3.2.3;OK ; 
mime-types-0.1.0.7;OK ; 
minio-hs-0.2.1;RefactError ; #396
mintty-0.1.1;BuildFailure ; 
misfortune-0.1.1.2;BuildFailure ; 
missing-foreign-0.1.1;OK ; 
MissingH-1.4.0.1;BuildFailure ; 
mixed-types-num-0.1.0.1;WrongCodeError ; #236
mmap-0.5.9;OK ; 
mmorph-1.0.9;OK ; 
mnist-idx-0.1.2.8;OK ; 
mockery-0.3.4;OK ; 
modify-fasta-0.8.2.3;OK ; 
monad-control-1.0.1.0;OK ; 
monad-coroutine-0.9.0.3;OK ; 
monad-extras-0.6.0;OK ; 
monad-http-0.1.0.0;OK ; 
monad-journal-0.7.2;OK ; 
monad-logger-0.3.23;OK ; 
monad-logger-json-0.1.0.0;OK ; 
monad-logger-prefix-0.1.6;OK ; 
monad-logger-syslog-0.1.3.0;BuildFailure ; 
monad-loops-0.4.3;OK ; 
monad-metrics-0.1.0.2;RefactError ; #396
monad-par-0.3.4.8;WrongCodeError ; #395
monad-par-extras-0.3.3;OK ; 
monad-parallel-0.7.2.2;OK ; 
monad-peel-0.2.1.2;OK ; 
monad-primitive-0.1;OK ; 
monad-products-4.0.1;OK ; 
monad-skeleton-0.1.3.2;OK ; 
monad-time-0.2;OK ; 
monad-unlift-0.2.0;OK ; 
monad-unlift-ref-0.2.0;OK ; 
monadcryptorandom-0.7.1;OK ; 
monadic-arrays-0.2.2;OK ; 
monadLib-3.7.3;OK ; 
monadloc-0.7.1;OK ; 
monadplus-1.4.2;OK ; 
MonadPrompt-1.0.0.5;OK ; 
MonadRandom-0.5.1;OK ; 
monads-tf-0.1.0.3;OK ; 
mongoDB-2.1.1.1;OK ; 
mono-traversable-1.0.2;OK ; 
mono-traversable-instances-0.1.0.0;OK ; 
monoid-extras-0.4.2;OK ; 
monoid-subclasses-0.4.3.1;OK ; 
monoid-transformer-0.0.3;OK ; 
monoidal-containers-0.3.0.1;OK ; 
morte-1.6.6;RefactError ; #300
mountpoints-1.0.2;RefactError ; #300
mstate-0.2.7;OK ; 
mtl-2.2.1;OK ; 
mtl-compat-0.2.1.3;OK ; 
mtl-prelude-2.0.3.1;OK ; 
multiarg-0.30.0.10;OK ; 
multimap-1.2.1;OK ; 
multipart-0.1.2;OK ; 
multiset-0.3.3;OK ; 
multiset-comb-0.2.4.1;OK ; 
multistate-0.7.1.1;BuildFailure ; 
murmur-hash-0.1.0.9;OK ; 
mushu-0.1.1;BuildFailure ; 
MusicBrainz-0.2.4;OK ; 
mustache-2.1.3;RefactError ; #396
mutable-containers-0.3.3;OK ; 
mwc-probability-1.3.0;OK ; 
mwc-random-0.13.6.0;OK ; 
mwc-random-monad-0.7.3.1;OK ; 
mysql-0.1.4;BuildFailure ; 
mysql-haskell-0.8.0.0;OK ; 
mysql-haskell-openssl-0.8.0.0;BuildFailure ; 
mysql-simple-0.4.0.1;BuildFailure ; 
nagios-check-0.3.2;OK ; 
names-th-0.2.0.2;OK ; 
nano-erl-0.1.0.1;OK ; 
nanospec-0.2.1;OK ; 
nationstates-0.5.0.0;OK ; 
nats-1.1.1;OK ; 
natural-sort-0.1.2;OK ; 
natural-transformation-0.4;OK ; 
ndjson-conduit-0.1.0.5;OK ; 
neat-interpolation-0.3.2.1;OK ; 
netpbm-1.0.2;OK ; 
nettle-0.2.0;BuildFailure ; 
netwire-5.0.2;OK ; 
netwire-input-0.0.6;OK ; 
netwire-input-glfw-0.0.6;OK ; 
network-2.6.3.1;BuildFailure ; 
network-anonymous-i2p-0.10.0;OK ; 
network-anonymous-tor-0.11.0;OK ; 
network-attoparsec-0.12.2;OK ; 
network-carbon-1.0.9;OK ; 
network-conduit-tls-1.2.2;OK ; 
network-house-0.1.0.2;OK ; 
network-info-0.2.0.8;RefactError ; #300
network-ip-0.3;RefactError ; #396
network-msgpack-rpc-0.0.3;OK ; 
network-multicast-0.2.0;RefactError ; #300
Network-NineP-0.4.1;BuildFailure ; 
network-simple-0.4.0.5;OK ; 
network-transport-0.4.4.0;OK ; 
network-transport-composed-0.2.0.1;OK ; 
network-transport-inmemory-0.5.2;OK ; 
network-transport-tcp-0.5.1;OK ; 
network-transport-tests-0.2.3.0;OK ; 
network-uri-2.6.1.0;OK ; 
newtype-0.2;OK ; 
newtype-generics-0.5;BuildFailure ; 
next-ref-0.1.0.2;BuildFailure ; 
nfc-0.0.1;BuildFailure ; 
nicify-lib-1.0.1;OK ; 
NineP-0.0.2.1;BuildFailure ; 
nix-paths-1.0.0.1;BuildFailure ; 
non-empty-0.3;OK ; 
non-empty-sequence-0.2.0.2;OK ; 
non-negative-0.1.1;RefactError ; #315
nonce-1.0.2;OK ; 
nondeterminism-1.4;OK ; 
NoTrace-0.3.0.1;OK ; 
nsis-0.3.1;OK ; 
numbers-3000.2.0.1;OK ; 
numeric-extras-0.1;OK ; 
numeric-prelude-0.4.2;RefactError ; #396
numeric-quest-0.2.0.1;WrongCodeError ; #305
NumInstances-1.4;OK ; 
numtype-dk-0.5.0.1;OK ; 
oanda-rest-api-0.3.0.0;RefactError ; #396
objective-1.1.1;OK ; 
ObjectName-1.1.0.1;OK ; 
octane-0.18.3;RefactError ; #343
Octree-0.5.4.3;OK ; 
oeis-0.3.9;OK ; 
ofx-0.4.2.0;OK ; 
old-locale-1.0.0.7;OK ; 
old-time-1.1.0.3;RefactError ; #300
once-0.2;OK ; 
one-liner-0.8.1;OK ; 
OneTuple-0.2.1;OK ; 
oo-prototypes-0.1.0.0;OK ; 
opaleye-0.5.3.0;BuildFailure ; 
opaleye-trans-0.3.5;BuildFailure ; 
open-browser-0.2.1.0;OK ; 
open-witness-0.4;RefactError ; #341
OpenAL-1.7.0.4;BuildFailure ; 
OpenGL-3.0.2.0;OK ; 
OpenGLRaw-3.2.4.0;RefactError ; #299
openpgp-asciiarmor-0.1;OK ; 
opensource-0.1.0.0;OK ; 
openssl-streams-1.2.1.0;BuildFailure ; 
operational-0.2.3.5;OK ; 
operational-class-0.3.0.0;OK ; 
opml-conduit-0.6.0.1;OK ; 
optional-args-1.0.1;OK ; 
options-1.2.1.1;BuildFailure ; 
optparse-applicative-0.13.2.0;OK ; 
optparse-generic-1.1.5;OK ; 
optparse-helper-0.2.1.1;OK ; 
optparse-simple-0.0.3;OK ; 
optparse-text-0.1.1.0;OK ; 
osdkeys-0.0;BuildFailure ; 
overloaded-records-0.4.2.0;OK ; 
package-description-remote-0.2.0.0;RefactError ; #396
packdeps-0.4.3;OK ; 
pager-0.1.1.0;BuildFailure ; 
pagerduty-0.0.8;RefactError ; #396
pagination-0.1.1;OK ; 
palette-0.1.0.4;OK ; 
pandoc-1.19.2.1;RefactError ; #396
pandoc-citeproc-0.10.4.1;RefactError ; #396
pandoc-types-1.17.0.5;OK ; 
pango-0.13.3.1;BuildFailure ; 
parallel-3.2.1.1;OK ; 
parallel-io-0.3.3;OK ; 
parseargs-0.2.0.8;OK ; 
parsec-3.1.11;BuildFailure ; 
parsec-numeric-0.1.0.0;OK ; 
ParsecTools-0.0.2.0;OK ; 
parsers-0.12.4;OK ; 
partial-handler-1.0.2;OK ; 
partial-isomorphisms-0.2.2;OK ; 
patat-0.5.1.2;RefactError ; #396
path-0.5.13;RefactError ; #306
path-extra-0.0.3;OK ; 
path-io-1.2.2;OK ; 
path-pieces-0.2.1;OK ; 
pathwalk-0.3.1.2;OK ; 
patience-0.1.1;OK ; 
pattern-arrows-0.0.2;OK ; 
pcre-heavy-1.0.0.2;BuildFailure ; 
pcre-light-0.4.0.4;BuildFailure ; 
pcre-utils-0.1.8.1;OK ; 
pdf-toolbox-content-0.0.5.1;OK ; 
pdf-toolbox-core-0.0.4.1;OK ; 
pdf-toolbox-document-0.0.7.1;OK ; 
pdfinfo-1.5.4;OK ; 
pem-0.2.2;OK ; 
permutation-0.5.0.5;OK ; 
persistable-record-0.4.1.1;OK ; 
persistable-types-HDBC-pg-0.0.1.4;OK ; 
persistent-2.6.1;OK ; 
persistent-mysql-2.6.0.1;BuildFailure ; 
persistent-postgresql-2.6.1;BuildFailure ; 
persistent-redis-2.5.2;OK ; 
persistent-refs-0.4;OK ; 
persistent-sqlite-2.6.2;OK ; 
persistent-template-2.5.2;OK ; 
pgp-wordlist-0.1.0.2;OK ; 
phantom-state-0.2.1.2;OK ; 
picedit-0.2.3.0;BuildFailure ; 
picoparsec-0.1.2.3;BuildFailure ; 
pid1-0.1.0.1;BuildFailure ; 
pinboard-0.9.12.4;OK ; 
pinch-0.3.0.2;OK ; 
pinchot-0.24.0.0;OK ; 
pipes-4.3.3;OK ; 
pipes-attoparsec-0.5.1.5;OK ; 
pipes-bytestring-2.1.4;OK ; 
pipes-cacophony-0.4.1;OK ; 
pipes-category-0.2.0.1;OK ; 
pipes-concurrency-2.0.7;OK ; 
pipes-csv-1.4.3;OK ; 
pipes-extras-1.0.9;OK ; 
pipes-fluid-0.5.0.3;OK ; 
pipes-group-1.0.6;OK ; 
pipes-misc-0.2.5.0;OK ; 
pipes-mongodb-0.1.0.0;OK ; 
pipes-parse-3.0.8;OK ; 
pipes-random-1.0.0.3;OK ; 
pipes-safe-2.2.5;OK ; 
pipes-text-0.0.2.5;OK ; 
pipes-wai-3.2.0;OK ; 
pixelated-avatar-generator-0.1.3;BuildFailure ; 
pkcs10-0.2.0.0;OK ; 
placeholders-0.1;OK ; 
plan-b-0.2.0;OK ; 
plot-0.2.3.7;BuildFailure ; 
plot-gtk-0.2.0.4;BuildFailure ; 
plot-gtk-ui-0.3.0.2;BuildFailure ; 
plot-gtk3-0.1.0.2;BuildFailure ; 
point-octree-0.5.5.3;BuildFailure ; 
pointed-5;OK ; 
pointedlist-0.6.1;OK ; 
pointful-1.0.9;OK ; 
pointless-fun-1.1.0.6;OK ; 
poly-arity-0.1.0;OK ; 
polynomials-bernstein-1.1.2;WrongCodeError ; #305
polyparse-1.12;OK ; 
pooled-io-0.0.2.1;RefactError ; #396
posix-paths-0.2.1.1;BuildFailure ; 
posix-realtime-0.0.0.4;BuildFailure ; 
post-mess-age-0.2.1.0;OK ; 
postgresql-binary-0.9.3;BuildFailure ; 
postgresql-libpq-0.9.3.0;BuildFailure ; 
postgresql-schema-0.1.10;BuildFailure ; 
postgresql-simple-0.5.2.1;BuildFailure ; 
postgresql-simple-migration-0.1.9.0;BuildFailure ; 
postgresql-simple-url-0.2.0.0;BuildFailure ; 
postgresql-transactional-1.1.1;BuildFailure ; 
postgresql-typed-0.5.1;BuildFailure ; 
pqueue-1.3.2.2;OK ; 
pred-set-0.0.1;OK ; 
prednote-0.36.0.4;RefactError ; #315
prefix-units-0.2.0;OK ; 
prelude-compat-0.0.0.1;OK ; 
prelude-extras-0.4.0.3;OK ; 
prelude-safeenum-0.1.1.2;OK ; 
preprocessor-tools-1.0.1;OK ; 
presburger-1.3.1;OK ; 
present-4.1.0;RefactError ; #301
pretty-1.1.3.3;BuildFailure ; 
pretty-class-1.0.1.1;OK ; 
pretty-hex-1.0;OK ; 
pretty-show-1.6.12;RefactError ; #300 
pretty-simple-2.0.0.0;OK ; 
pretty-types-0.2.3.1;OK ; 
prettyclass-1.0.0.0;OK ; 
primes-0.2.1.0;OK ; 
primitive-0.6.1.0;OK ; 
printcess-0.1.0.3;OK ; 
probability-0.2.5.1;OK ; 
process-1.4.3.0;RefactError ; #300
process-extras-0.7.1;OK ; 
product-profunctors-0.7.1.0;OK ; 
profiteur-0.4.2.2;OK ; 
profunctor-extras-4.0;OK ; 
profunctors-5.2;OK ; 
project-template-0.2.0;OK ; 
projectroot-0.2.0.1;BuildFailure ; 
prometheus-client-0.1.1;OK ; 
prometheus-metrics-ghc-0.1.1;OK ; 
prompt-0.1.1.2;OK ; 
proto-lens-0.2.0.1;OK ; 
proto-lens-arbitrary-0.1.0.2;RefactError ; #396
proto-lens-combinators-0.1.0.6;BuildFailure ; 
proto-lens-descriptors-0.2.0.1;RefactError ; #396
proto-lens-optparse-0.1.0.2;RefactError ; #396
proto-lens-protoc-0.2.0.1;RefactError ; #396
protobuf-0.2.1.1;OK ; 
protobuf-simple-0.1.0.4;OK ; 
protocol-buffers-2.4.0;OK ; 
protocol-buffers-descriptor-2.4.0;OK ; 
protolude-0.1.10;OK ; 
proxied-0.2;OK ; 
psql-helpers-0.1.0.0;BuildFailure ; 
PSQueue-1.1;OK ; 
psqueues-0.2.2.3;OK ; 
publicsuffix-0.20170109;OK ; 
pure-cdb-0.1.2;BuildFailure ; 
pure-io-0.2.1;OK ; 
pureMD5-2.1.3;OK ; 
purescript-bridge-0.10.1.0;OK ; 
pusher-http-haskell-1.1.0.4;OK ; 
pwstore-fast-2.4.4;OK ; 
pwstore-purehaskell-2.1.4;OK ; 
QuasiText-0.1.2.6;OK ; 
questioner-0.1.1.0;BuildFailure ; 
quickbench-1.0;OK ; 
QuickCheck-2.9.2;OK ; 
quickcheck-arbitrary-adt-0.2.0.0;OK ; 
quickcheck-assertions-0.3.0;OK ; 
quickcheck-instances-0.3.12;WrongCodeError ; #397
quickcheck-io-0.1.4;OK ; 
quickcheck-simple-0.1.0.1;OK ; 
quickcheck-special-0.1.0.4;OK ; 
quickcheck-text-0.1.2.1;OK ; 
quickcheck-unicode-1.0.0.1;OK ; 
raaz-0.1.1;BuildFailure ; 
rainbow-0.28.0.4;OK ; 
rainbox-0.18.0.10;OK ; 
ramus-0.1.2;OK ; 
random-1.1;OK ; 
random-fu-0.2.7.0;BuildFailure ; 
random-shuffle-0.0.4;OK ; 
random-source-0.3.0.6;RefactError ; #299
random-tree-0.6.0.5;OK ; 
range-0.1.2.0;OK ; 
range-set-list-0.1.2.0;OK ; 
rank-product-0.2.0.1;BuildFailure ; 
rank1dynamic-0.3.3.0;BuildFailure ; 
Rasterific-0.7.2.1;OK ; 
rasterific-svg-0.3.2.1;OK ; 
ratel-0.3.3;OK ; 
ratel-wai-0.2.0;OK ; 
rattletrap-2.1.5;OK ; 
raw-strings-qq-1.1;OK ; 
rawfilepath-0.1.1;BuildFailure ; 
rawstring-qm-0.2.3.0;OK ; 
rdf-0.1.0.1;OK ; 
rdtsc-1.3.0.1;OK ; 
read-editor-0.1.0.2;OK ; 
read-env-var-0.1.0.1;OK ; 
readable-0.3.1;OK ; 
ReadArgs-1.2.3;OK ; 
readline-1.0.3.0;BuildFailure ; 
rebase-1.0.8;OK ; 
recursion-schemes-5.0.1;OK ; 
redis-io-0.7.0;BuildFailure ; 
redis-resp-0.4.0;OK ; 
reducers-3.12.1;OK ; 
reedsolomon-0.0.4.3;BuildFailure ; 
ref-fd-0.4.0.1;OK ; 
refact-0.3.0.2;OK ; 
references-0.3.2.1;OK ; 
refined-0.1.2.1;OK ; 
reflection-2.1.2;OK ; 
reform-0.2.7.1;OK ; 
reform-blaze-0.2.4.3;OK ; 
reform-hamlet-0.0.5.3;WrongCodeError ; #292
reform-happstack-0.2.5.1;OK ; 
reform-hsp-0.2.7.1;OK ; 
RefSerialize-0.4.0;OK ; 
regex-0.5.0.0;WrongCodeError ; #305
regex-applicative-0.3.3;OK ; 
regex-applicative-text-0.1.0.1;OK ; 
regex-base-0.93.2;OK ; 
regex-compat-0.95.1;OK ; 
regex-compat-tdfa-0.95.1.4;OK ; 
regex-pcre-0.94.4;BuildFailure ; 
regex-pcre-builtin-0.94.4.8.8.35;RefactError ; #300
regex-posix-0.95.2;RefactError ; #300
regex-tdfa-1.2.2;OK ; 
regex-tdfa-text-1.0.0.3;OK ; 
reinterpret-cast-0.1.0;OK ; 
relational-query-0.8.3.6;OK ; 
relational-query-HDBC-0.6.0.2;BuildFailure ; 
relational-record-0.1.7.1;OK ; 
relational-schemas-0.1.3.1;OK ; 
renderable-0.2.0.1;OK ; 
repa-3.4.1.2;OK ; 
repa-algorithms-3.4.1.1;OK ; 
repa-io-3.4.1.1;OK ; 
RepLib-0.5.4;OK ; 
repline-0.1.6.0;OK ; 
req-0.2.0;OK ; 
req-conduit-0.1.0;OK ; 
rerebase-1.0.3;OK ; 
reroute-0.4.1.0;WrongCodeError ; #292
resolve-trivial-conflicts-0.3.2.4;BuildFailure ; 
resource-pool-0.2.3.2;OK ; 
resourcet-1.1.9;OK ; 
rest-client-0.5.1.1;OK ; 
rest-core-0.39;RefactError ; #299
rest-gen-0.20.0.0;OK ; 
rest-happstack-0.3.1.1;OK ; 
rest-snap-0.2.0.1;OK ; 
rest-stringmap-0.2.0.6;OK ; 
rest-types-1.14.1.1;OK ; 
rest-wai-0.2.0.1;OK ; 
result-0.2.6.0;OK ; 
rethinkdb-2.2.0.9;OK ; 
rethinkdb-client-driver-0.0.23;OK ; 
retry-0.7.4.2;OK ; 
rev-state-0.1.2;OK ; 
rfc5051-0.1.0.3;OK ; 
riak-1.1.1.0;BuildFailure ; 
riak-protobuf-0.22.0.0;OK ; 
RNAlien-1.3.7;OK ; 
rng-utils-0.2.1;OK ; 
rose-trees-0.0.4.3;OK ; 
rot13-0.1.0.2;OK ; 
rotating-log-0.4.2;OK ; 
RSA-2.2.0;OK ; 
rss-conduit-0.3.0.0;OK ; 
rts-1.0;GetFailure ; 
runmemo-1.0.0.1;OK ; 
rvar-0.2.0.3;OK ; 
s3-signer-0.3.0.0;OK ; 
safe-0.3.14;OK ; 
safe-exceptions-0.1.5.0;OK ; 
safe-exceptions-checked-0.1.0;OK ; 
safecopy-0.9.3.1;RefactError ; #396
SafeSemaphore-0.10.1;WrongCodeError ; #305
sample-frame-0.0.3;OK ; 
sample-frame-np-0.0.4.1;RefactError ; #396
sampling-0.3.2;OK ; 
sandi-0.4.0;OK ; 
sandman-0.2.0.1;OK ; 
say-0.1.0.0;OK ; 
sbv-5.14;RefactError ; #262
scalpel-0.5.1;BuildFailure ; 
scalpel-core-0.5.1;OK ; 
scanner-0.2;OK ; 
scientific-0.3.4.12;OK ; 
scotty-0.11.0;OK ; 
scrape-changes-0.1.0.5;RefactError ; #396
scrypt-0.5.0;OK ; 
sdl2-2.2.0;BuildFailure ; 
sdl2-gfx-0.2;BuildFailure ; 
sdl2-image-2.0.0;BuildFailure ; 
sdl2-mixer-0.1;BuildFailure ; 
search-algorithms-0.1.0;OK ; 
securemem-0.1.9;OK ; 
SegmentTree-0.3;OK ; 
semigroupoid-extras-5;OK ; 
semigroupoids-5.1;OK ; 
semigroups-0.18.2;OK ; 
semiring-simple-1.0.0.1;OK ; 
semver-0.3.3.1;OK ; 
sendfile-0.7.9;BuildFailure ; 
seqalign-0.2.0.4;OK ; 
seqloc-0.6.1.1;OK ; 
serf-0.1.1.0;OK ; 
servant-0.9.1.1;RefactError ; #281
servant-aeson-specs-0.5.2.0;OK ; 
servant-auth-cookie-0.4.4;OK ; 
servant-blaze-0.7.1;RefactError ; #281
servant-cassava-0.8;OK ; 
servant-client-0.9.1.1;RefactError ; #281
servant-docs-0.9.1.1;RefactError ; #281
servant-elm-0.4.0.1;OK ; 
servant-foreign-0.9.1.1;RefactError ; #281
servant-js-0.9.3;OK ; 
servant-JuicyPixels-0.3.0.2;OK ; 
servant-lucid-0.7.1;RefactError ; #281
servant-mock-0.8.1.1;BuildFailure ; 
servant-purescript-0.6.0.0;OK ; 
servant-ruby-0.2.1.0;RefactError ; #396
servant-server-0.9.1.1;BuildFailure ; 
servant-static-th-0.1.0.3;RefactError ; #306
servant-subscriber-0.5.0.3;OK ; 
servant-swagger-1.1.2;OK ; 
servant-swagger-ui-0.2.2.2.2.8;RefactError ; #396
servant-yaml-0.1.0.0;OK ; 
serversession-1.0.1;OK ; 
serversession-backend-acid-state-1.0.3;OK ; 
serversession-frontend-wai-1.0;OK ; 
serversession-frontend-yesod-1.0;OK ; 
servius-1.2.0.2;OK ; 
set-cover-0.0.8;RefactError ; #396
set-monad-0.2.0.0;OK ; 
setenv-0.1.1.3;OK ; 
setlocale-1.0.0.4;RefactError ; #300 
sets-0.0.5.2;OK ; 
SHA-1.6.4.2;OK ; 
shake-0.15.11;OK ; 
shake-language-c-0.10.1;OK ; 
shakespeare-2.0.13;RefactError ; #277
shell-conduit-4.5.2;BuildFailure ; 
ShellCheck-0.4.6;OK ; 
shelly-1.6.8.3;OK ; 
shortcut-links-0.4.2.0;OK ; 
should-not-typecheck-2.1.0;OK ; 
show-prettyprint-0.1.2;RefactError ; #396
sibe-0.2.0.4;BuildFailure ; 
signal-0.1.0.3;OK ; 
silently-1.2.5;OK ; 
simple-0.11.2;OK ; 
simple-download-0.0.2;OK ; 
simple-log-0.5.1;OK ; 
simple-reflect-0.3.2;OK ; 
simple-sendfile-0.2.25;BuildFailure ; 
simple-session-0.10.1.1;OK ; 
simple-smt-0.6.0;OK ; 
simple-templates-0.8.0.1;OK ; 
singleton-bool-0.1.2.0;OK ; 
singletons-2.2;RefactError ; #281
siphash-1.0.3;OK ; 
skein-1.0.9.4;RefactError ; #300
skeletons-0.4.0;OK ; 
skylighting-0.1.1.5;OK ; 
slave-thread-1.0.2;OK ; 
slug-0.1.6;OK ; 
smallcaps-0.6.0.4;OK ; 
smallcheck-1.1.1;OK ; 
smoothie-0.4.2.7;OK ; 
smtLib-1.0.8;OK ; 
smtp-mail-0.1.4.6;OK ; 
snap-blaze-0.2.1.5;OK ; 
snap-core-1.0.2.0;BuildFailure ; 
snap-server-1.0.2.0;BuildFailure ; 
snowflake-0.1.1.1;OK ; 
soap-0.2.3.3;OK ; 
soap-openssl-0.1.0.2;BuildFailure ; 
soap-tls-0.1.1.2;OK ; 
socket-0.7.0.0;RefactError ; #300 
socket-activation-0.1.0.2;BuildFailure ; 
socks-0.5.5;OK ; 
solga-0.1.0.2;OK ; 
solga-swagger-0.1.0.2;OK ; 
sorted-list-0.2.0.0;OK ; 
sourcemap-0.1.6;BuildFailure ; 
sparkle-0.4.0.2;BuildFailure ; 
sparse-linear-algebra-0.2.9.7;RefactError ; #344
spdx-0.2.1.0;OK ; 
speculation-1.5.0.3;OK ; 
speedy-slice-0.3.0;OK ; 
sphinx-0.6.0.2;BuildFailure ; 
Spintax-0.3.1;OK ; 
splice-0.6.1.1;RefactError ; #300
split-0.2.3.1;OK ; 
Spock-0.12.0.0;OK ; 
Spock-api-0.12.0.0;OK ; 
Spock-api-server-0.12.0.0;OK ; 
Spock-core-0.12.0.0;OK ; 
Spock-lucid-0.3.0.0;OK ; 
Spock-worker-0.3.1.0;RefactError ; #302
spool-0.1;OK ; 
spoon-0.3.1;OK ; 
spreadsheet-0.1.3.4;RefactError ; #396
sql-words-0.1.4.1;OK ; 
sqlite-simple-0.4.13.0;OK ; 
sqlite-simple-errors-0.6.0.0;OK ; 
srcloc-0.5.1.0;OK ; 
stache-0.2.2;RefactError ; #277
stack-run-auto-0.1.1.4;BuildFailure ; 
stack-type-0.1.0.0;OK ; 
stackage-curator-0.14.5;RefactError ; #396
stackage-query-0.1.0;RefactError ; #396
stackage-types-1.2.0;OK ; 
state-plus-0.1.3;OK ; 
stateref-0.3;OK ; 
statestack-0.2.0.5;OK ; 
StateVar-1.1.0.4;OK ; 
stateWriter-0.2.8;BuildFailure ; 
static-canvas-0.2.0.3;OK ; 
statistics-0.13.3.0;BuildFailure ; 
stb-image-redux-0.2.1.0;OK ; 
stemmer-0.5.2;OK ; 
stm-2.4.4.1;OK ; 
stm-chans-3.0.0.4;OK ; 
stm-conduit-3.0.0;OK ; 
stm-containers-0.2.15;BuildFailure ; 
stm-delay-0.1.1.1;OK ; 
stm-extras-0.1.0.2;OK ; 
stm-split-0.0.1;OK ; 
stm-stats-0.2.0.0;OK ; 
stm-supply-0.2.0.0;OK ; 
STMonadTrans-0.4.3;OK ; 
stopwatch-0.1.0.4;OK ; 
storable-complex-0.2.2;OK ; 
storable-endian-0.2.6;OK ; 
storable-record-0.0.3.1;OK ; 
storable-tuple-0.0.3.2;OK ; 
storablevector-0.2.12;RefactError ; #396
storablevector-carray-0.0;RefactError ; #396
store-0.4.2;RefactError ; #396
store-core-0.4;OK ; 
Strafunski-StrategyLib-5.0.0.10;OK ; 
stratosphere-0.4.2;RefactError ; Compiling modules. This may take some time. Please wait. Source code problem: tested-package\tests\HLint.hs:1:8: error:     File name does not match module name:     Saw: `Main'     Expected: `HLint' 
streaming-0.1.4.5;OK ; 
streaming-bytestring-0.1.4.6;WrongCodeError ; #397
streaming-commons-0.1.17;RefactError ; #281
streaming-utils-0.1.4.7;RefactError ; #396
streaming-wai-0.1.1;OK ; 
streamproc-1.6.2;OK ; 
streams-3.3;OK ; 
strict-0.3.2;OK ; 
strict-base-types-0.5.0;OK ; 
string-class-0.1.6.5;OK ; 
string-combinators-0.6.0.5;OK ; 
string-conv-0.1.2;OK ; 
string-conversions-0.4.0.1;OK ; 
string-qq-0.0.2;OK ; 
stringable-0.1.3;OK ; 
stringbuilder-0.5.0;OK ; 
stringsearch-0.3.6.6;OK ; 
stripe-core-2.2.1;OK ; 
stripe-haskell-2.2.1;BuildFailure ; 
stripe-http-streams-2.2.1;BuildFailure ; 
stripe-tests-2.2.1;OK ; 
strive-3.0.3;OK ; 
stylish-haskell-0.7.1.0;OK ; 
success-0.2.6;OK ; 
sundown-0.6;RefactError ; #300
superbuffer-0.2.0.1;OK ; 
svg-builder-0.1.0.2;OK ; 
svg-tree-0.6.1;RefactError ; #236
SVGFonts-1.6.0.1;OK ; 
swagger-0.3.0;OK ; 
swagger2-2.1.4;RefactError ; #281
syb-0.6;OK ; 
syb-with-class-0.6.1.7;WrongCodeError ; #397
symbol-0.2.4;OK ; 
symengine-0.1.2.0;BuildFailure ; 
system-argv0-0.1.1;OK ; 
system-fileio-0.3.16.3;RefactError ; #316
system-filepath-0.4.13.4;BuildFailure ; 
system-posix-redirect-1.1.0.1;BuildFailure ; 
syz-0.2.0.0;OK ; 
tabular-0.2.2.7;OK ; 
tagchup-0.4.0.5;RefactError ; #396
tagged-0.8.5;OK ; 
tagged-binary-0.2.0.0;OK ; 
tagged-identity-0.1.1;OK ; 
taggy-0.2.0;OK ; 
taggy-lens-0.1.2;OK ; 
tagshare-0.0;OK ; 
tagsoup-0.14.1;OK ; 
tagstream-conduit-0.5.5.3;OK ; 
tar-0.5.0.3;OK ; 
tar-conduit-0.1.0;OK ; 
tardis-0.4.1.0;OK ; 
tasty-0.11.2;OK ; 
tasty-ant-xml-1.0.5;OK ; 
tasty-auto-0.1.0.2;BuildFailure ; 
tasty-dejafu-0.3.0.2;OK ; 
tasty-discover-1.1.0;BuildFailure ; 
tasty-expected-failure-0.11.0.4;OK ; 
tasty-fail-fast-0.0.2;OK ; 
tasty-golden-2.3.1.1;RefactError ; #303s
tasty-hspec-1.1.3.1;OK ; 
tasty-html-0.4.1.1;OK ; 
tasty-hunit-0.9.2;OK ; 
tasty-kat-0.0.3;OK ; 
tasty-program-1.0.5;OK ; 
tasty-quickcheck-0.8.4;BuildFailure ; 
tasty-rerun-1.1.6;OK ; 
tasty-silver-3.1.10;OK ; 
tasty-smallcheck-0.8.1;OK ; 
tasty-stats-0.2.0.2;OK ; 
tasty-tap-0.0.4;OK ; 
tasty-th-0.1.7;OK ; 
Taxonomy-1.0.2;OK ; 
TCache-0.12.1;OK ; 
tce-conf-1.3;OK ; 
tcp-streams-0.6.0.0;OK ; 
tcp-streams-openssl-0.6.0.0;BuildFailure ; 
tdigest-0.1;OK ; 
tdigest-Chart-0;RefactError ; #396
telegram-api-0.6.1.1;OK ; 
template-0.2.0.10;OK ; 
template-haskell-2.11.1.0;RefactError ; #358
temporary-1.2.0.4;OK ; 
temporary-rc-1.2.0.3;OK ; 
termcolor-0.2.0.0;BuildFailure ; 
terminal-progress-bar-0.1.1;BuildFailure ; 
terminal-size-0.3.2.1;OK ; 
terminfo-0.4.1.0;BuildFailure ; 
test-fixture-0.5.0.0;RefactError ; #301
test-framework-0.8.1.1;OK ; 
test-framework-hunit-0.3.0.2;OK ; 
test-framework-quickcheck2-0.3.0.3;OK ; 
test-framework-smallcheck-0.2;OK ; 
test-framework-th-0.2.4;OK ; 
test-invariant-0.4.5.0;OK ; 
test-simple-0.1.9;OK ; 
testing-feat-0.4.0.3;OK ; 
texmath-0.9.4;OK ; 
text-1.2.2.1;RefactError ; #281
text-all-0.3.1.0;OK ; 
text-binary-0.2.1.1;OK ; 
text-conversions-0.3.0;OK ; 
text-format-0.3.1.1;OK ; 
text-generic-pretty-1.2.1;OK ; 
text-icu-0.7.0.1;BuildFailure ; 
text-latin1-0.3;RefactError ; #396
text-ldap-0.1.1.8;BuildFailure ; 
text-manipulate-0.2.0.1;OK ; 
text-metrics-0.2.0;OK ; 
text-postgresql-0.0.2.2;OK ; 
text-printer-0.5;RefactError ; #396
text-region-0.1.0.1;OK ; 
text-show-3.4.1.1;RefactError ; #281 
text-show-instances-3.5;RefactError ; #281
text-zipper-0.10;OK ; 
textlocal-0.1.0.5;OK ; 
tf-random-0.5;OK ; 
tfp-1.0.0.2;OK ; 
th-data-compat-0.0.2.2;BuildFailure ; 
th-desugar-1.6;OK ; 
th-expand-syns-0.4.3.0;OK ; 
th-extras-0.0.0.4;OK ; 
th-lift-0.7.7;OK ; 
th-lift-instances-0.1.11;OK ; 
th-orphans-0.13.3;OK ; 
th-reify-compat-0.0.1.1;BuildFailure ; 
th-reify-many-0.1.6;OK ; 
th-to-exp-0.0.1.0;OK ; 
th-utilities-0.2.0.1;RefactError ; #308
these-0.7.3;OK ; 
thread-local-storage-0.1.1;RefactError ; #302
threads-0.5.1.4;BuildFailure ; 
threepenny-gui-0.7.0.2;RefactError ; #306
threepenny-gui-flexbox-0.3.0.2;OK ; 
through-text-0.1.0.0;OK ; 
thumbnail-plus-1.0.5;BuildFailure ; 
thyme-0.3.5.5;BuildFailure ; 
tibetan-utils-0.1.1.2;OK ; 
tidal-0.8.2;OK ; 
time-1.6.0.1;BuildFailure ; 
time-compat-0.1.0.3;OK ; 
time-lens-0.4.0.1;OK ; 
time-locale-compat-0.1.1.3;BuildFailure ; 
time-parsers-0.1.2.0;OK ; 
timeit-1.0.0.0;OK ; 
timelens-0.2.0.2;OK ; 
timemap-0.0.4;OK ; 
timerep-2.0.0.2;OK ; 
timespan-0.3.0.0;OK ; 
timezone-olson-0.1.7;OK ; 
timezone-series-0.1.6.1;OK ; 
tinylog-0.14.0;OK ; 
tinytemplate-0.1.2.0;OK ; 
titlecase-0.1.0.3;OK ; 
tls-1.3.10;OK ; 
tls-debug-0.4.4;OK ; 
token-bucket-0.1.0.1;OK ; 
tostring-0.2.1.1;OK ; 
tracy-0.1.4.0;OK ; 
transformers-0.5.2.0;OK ; 
transformers-base-0.4.4;OK ; 
transformers-compat-0.5.1.4;OK ; 
transformers-lift-0.1.0.1;OK ; 
transient-0.4.4.1;OK ; 
transient-universe-0.3.5.1;OK ; 
traverse-with-class-0.2.0.4;RefactError ; #307
tree-fun-0.8.1.0;OK ; 
trifecta-1.6.2.1;RefactError ; #399
true-name-0.1.0.2;OK ; 
tsv2csv-0.1.0.2;OK ; 
ttrie-0.1.2.1;BuildFailure ; 
tttool-1.7.0.2;OK ; 
tuple-0.3.0.2;OK ; 
tuple-th-0.2.5;OK ; 
tuples-homogenous-h98-0.1.1.0;OK ; 
turtle-1.3.3;OK ; 
turtle-options-0.1.0.4;OK ; 
twitter-feed-0.2.0.11;OK ; 
twitter-types-0.7.2.2;RefactError ; #396
twitter-types-lens-0.7.2;RefactError ; #396
type-aligned-0.9.6;OK ; 
type-assertions-0.1.0.0;OK ; 
type-combinators-0.2.4.3;RefactError ; #400
type-eq-0.5;RefactError ; #281
type-fun-0.1.1;OK ; 
type-hint-0.1;OK ; 
type-level-integers-0.0.1;OK ; 
type-level-kv-list-1.1.0;OK ; 
type-level-numbers-0.1.1.1;OK ; 
type-list-0.5.0.0;OK ; 
type-operators-0.1.0.4;OK ; 
type-spec-0.3.0.1;OK ; 
TypeCompose-0.9.12;OK ; 
typed-process-0.1.0.0;OK ; 
typelits-witnesses-0.2.3.0;OK ; 
typography-geometry-1.0.0.1;WrongCodeError ; #305
tz-0.1.2.1;RefactError ; #396
tzdata-0.1.20161123.0;BuildFailure ; 
ua-parser-0.7.3;BuildFailure ; 
uglymemo-0.1.0.1;OK ; 
unbound-0.5.1;OK ; 
unbound-generics-0.3.1;OK ; 
unbounded-delays-0.1.0.10;OK ; 
uncertain-0.3.1.0;RefactError ; #396
unexceptionalio-0.3.0;OK ; 
unfoldable-0.9.2;RefactError ; #396
unfoldable-restricted-0.0.2;BuildFailure ; 
unicode-0.0;OK ; 
unicode-show-0.1.0.2;OK ; 
unicode-transforms-0.2.1;RefactError ; #262
unification-fd-0.10.0.1;OK ; 
union-0.1.1.1;OK ; 
union-find-0.2;OK ; 
uniplate-1.6.12;RefactError ; #302
uniq-deep-1.1.0.0;OK ; 
Unique-0.4.6.1;OK ; 
unique-0;OK ; 
unit-constraint-0.0.0;OK ; 
units-2.4;RefactError ; #299
units-defs-2.0.1.1;OK ; 
units-parser-0.1.0.0;OK ; 
universe-1.0;OK ; 
universe-base-1.0.2.1;OK ; 
universe-instances-base-1.0;OK ; 
universe-instances-extended-1.0.0.1;OK ; 
universe-instances-trans-1.0.0.1;OK ; 
universe-reverse-instances-1.0;OK ; 
unix-2.7.2.1;BuildFailure ; 
unix-bytestring-0.3.7.3;BuildFailure ; 
unix-compat-0.4.3.1;RefactError ; #300
unix-time-0.3.7;BuildFailure ; 
Unixutils-1.54.1;BuildFailure ; 
unlit-0.4.0.0;WrongCodeError ; #305
unordered-containers-0.2.8.0;OK ; 
unsafe-0.0;OK ; 
uri-bytestring-0.2.3.1;OK ; 
uri-encode-1.5.0.5;OK ; 
uri-templater-0.2.1.0;RefactError ; #396
url-2.1.3;OK ; 
urlpath-5.0.0.1;OK ; 
userid-0.1.2.8;OK ; 
users-0.5.0.0;OK ; 
users-postgresql-simple-0.5.0.2;BuildFailure ; 
users-test-0.5.0.1;OK ; 
utf8-light-0.4.2;OK ; 
utf8-string-1.0.1.1;OK ; 
utility-ht-0.0.13;OK ; 
uu-interleaved-0.2.0.0;OK ; 
uu-parsinglib-2.9.1.1;WrongCodeError ; #362
uuid-1.3.13;BuildFailure ; 
uuid-orphans-1.4.1;OK ; 
uuid-types-1.0.3;BuildFailure ; 
vado-0.0.8;OK ; 
validate-input-0.4.0.0;BuildFailure ; 
validation-0.5.4;OK ; 
varying-0.7.0.3;OK ; 
vault-0.3.0.7;RefactError ; #302
vcswrapper-0.1.5;OK ; 
vector-0.11.0.0;BuildFailure ; 
vector-algorithms-0.7.0.1;BuildFailure ; 
vector-binary-instances-0.2.3.5;OK ; 
vector-buffer-0.4.1;OK ; 
vector-fftw-0.1.3.7;BuildFailure ; 
vector-instances-3.4;OK ; 
vector-sized-0.5.1.0;OK ; 
vector-space-0.10.4;OK ; 
vector-split-1.0.0.2;OK ; 
vector-th-unbox-0.2.1.6;OK ; 
vectortiles-1.2.0.4;OK ; 
verbosity-0.2.3.0;OK ; 
versions-3.0.0;OK ; 
vhd-0.2.2;OK ; 
ViennaRNAParser-1.3.2;OK ; 
viewprof-0.0.0.1;BuildFailure ; 
vinyl-0.5.3;BuildFailure ; 
vinyl-utils-0.3.0.0;OK ; 
void-0.7.2;OK ; 
vty-5.15;BuildFailure ; 
wai-3.2.1.1;OK ; 
wai-app-static-3.1.6.1;RefactError ; #306
wai-cli-0.1.1;BuildFailure ; 
wai-conduit-3.0.0.3;OK ; 
wai-cors-0.2.5;OK ; 
wai-eventsource-3.0.0;OK ; 
wai-extra-3.0.19.1;OK ; 
wai-handler-launch-3.0.2.2;OK ; 
wai-logger-2.3.0;OK ; 
wai-middleware-auth-0.1.2.0;RefactError ; #301
wai-middleware-caching-0.1.0.2;OK ; 
wai-middleware-caching-lru-0.1.0.0;OK ; 
wai-middleware-caching-redis-0.2.0.0;OK ; 
wai-middleware-consul-0.1.0.2;OK ; 
wai-middleware-content-type-0.5.0.1;BuildFailure ; 
wai-middleware-crowd-0.1.4.2;OK ; 
wai-middleware-metrics-0.2.4;RefactError ; #396
wai-middleware-prometheus-0.1.1;OK ; 
wai-middleware-rollbar-0.3.0;RefactError ; #396
wai-middleware-static-0.8.1;BuildFailure ; 
wai-middleware-throttle-0.2.1.0;OK ; 
wai-middleware-verbs-0.3.2;OK ; 
wai-predicates-0.9.0;OK ; 
wai-route-0.3.1.1;OK ; 
wai-routes-0.9.10;OK ; 
wai-routing-0.13.0;OK ; 
wai-session-0.3.2;OK ; 
wai-session-postgresql-0.2.1.0;BuildFailure ; 
wai-transformers-0.0.7;OK ; 
wai-websockets-3.0.1.1;OK ; 
waitra-0.0.4.0;OK ; 
warp-3.2.11.2;BuildFailure ; 
warp-tls-3.2.3;OK ; 
wave-0.1.4;OK ; 
wavefront-0.7.1;OK ; 
wavefront-obj-0.1.0.1;OK ; 
web-plugins-0.2.9;OK ; 
web-routes-0.27.11;OK ; 
web-routes-boomerang-0.28.4.2;OK ; 
web-routes-happstack-0.23.10;OK ; 
web-routes-hsp-0.24.6.1;OK ; 
web-routes-th-0.22.6.1;OK ; 
web-routes-wai-0.24.3;OK ; 
webdriver-0.8.5;OK ; 
webdriver-angular-0.1.11;RefactError ; #306
webkitgtk3-0.14.2.1;BuildFailure ; 
webkitgtk3-javascriptcore-0.14.2.1;BuildFailure ; 
webpage-0.0.5;OK ; 
webrtc-vad-0.1.0.3;RefactError ; #300
websockets-0.10.0.0;OK ; 
websockets-rpc-0.0.2;OK ; 
websockets-snap-0.10.2.1;OK ; 
weigh-0.0.4;OK ; 
wikicfp-scraper-0.1.0.8;OK ; 
wild-bind-0.1.0.3;OK ; 
wild-bind-indicator-0.1.0.1;BuildFailure ; 
wild-bind-task-x11-0.1.0.1;BuildFailure ; 
wild-bind-x11-0.1.0.6;BuildFailure ; 
Win32-2.3.1.1;RefactError ; #281 
Win32-extras-0.2.0.1;RefactError ; #300
Win32-notify-0.3.0.1;RefactError ; #300
wire-streams-0.1.1.0;OK ; 
with-location-0.1.0;RefactError ; #307
withdependencies-0.2.4;OK ; 
witherable-0.1.3.4;OK ; 
witness-0.4;OK ; 
wizards-1.0.2;OK ; 
wl-pprint-1.2;OK ; 
wl-pprint-annotated-0.0.1.4;OK ; 
wl-pprint-console-0.1.0.1;OK ; 
wl-pprint-extras-3.5.0.5;OK ; 
wl-pprint-terminfo-3.7.1.4;BuildFailure ; 
wl-pprint-text-1.1.1.0;OK ; 
word-trie-0.3.0;OK ; 
word24-2.0.1;OK ; 
word8-0.1.2;OK ; 
wordpass-1.0.0.7;BuildFailure ; 
Workflow-0.8.3;OK ; 
wrap-0.0.0;OK ; 
wreq-0.5.0.1;RefactError ; #396
writer-cps-full-0.1.0.0;OK ; 
writer-cps-lens-0.1.0.1;OK ; 
writer-cps-morph-0.1.0.2;OK ; 
writer-cps-mtl-0.1.1.4;OK ; 
writer-cps-transformers-0.1.1.3;OK ; 
wuss-1.1.4;OK ; 
X11-1.8;BuildFailure ; 
X11-xft-0.3.1;BuildFailure ; 
x509-1.6.5;OK ; 
x509-store-1.6.2;OK ; 
x509-system-1.6.4;OK ; 
x509-validation-1.6.5;OK ; 
Xauth-0.1;BuildFailure ; 
xdcc-1.1.4;OK ; 
xdg-basedir-0.2.2;OK ; 
xeno-0.1;OK ; 
xenstore-0.1.1;OK ; 
xhtml-3000.2.1;OK ; 
xlsior-0.1.0.1;BuildFailure ; 
xlsx-0.4.3;OK ; 
xlsx-tabular-0.2.2;OK ; 
xml-1.3.14;OK ; 
xml-basic-0.1.1.3;RefactError ; #396
xml-conduit-1.4.0.4;OK ; 
xml-conduit-parse-0.3.1.0;OK ; 
xml-conduit-writer-0.1.1.1;OK ; 
xml-hamlet-0.4.1;OK ; 
xml-html-qq-0.1.0.1;OK ; 
xml-indexed-cursor-0.1.1.0;OK ; 
xml-lens-0.1.6.3;OK ; 
xml-picklers-0.3.6;OK ; 
xml-to-json-fast-2.0.0;OK ; 
xml-types-0.3.6;OK ; 
xmlgen-0.6.2.1;BuildFailure ; 
xmlhtml-0.2.3.5;OK ; 
xmonad-0.13;BuildFailure ; 
xmonad-contrib-0.13;BuildFailure ; 
xss-sanitize-0.3.5.7;OK ; 
yackage-0.8.1;OK ; 
yahoo-finance-api-0.2.0.1;OK ; 
yaml-0.8.22;OK ; 
Yampa-0.10.5.1;WrongCodeError ; #397
YampaSynth-0.2;OK ; 
yes-precure5-command-5.5.3;OK ; 
yesod-1.4.5;WrongCodeError ; #397
yesod-auth-1.4.17;RefactError ; #306
yesod-auth-account-1.4.3;OK ; 
yesod-auth-basic-0.1.0.2;OK ; 
yesod-auth-hashdb-1.6.1;BuildFailure ; 
yesod-bin-1.5.2.2;RefactError ; #306
yesod-core-1.4.33;BuildFailure ; 
yesod-eventsource-1.4.1;OK ; 
yesod-fay-0.8.0;RefactError ; #396
yesod-form-1.4.11;WrongCodeError ; #302
yesod-form-richtext-0.1.0.0;OK ; 
yesod-gitrepo-0.2.1.0;OK ; 
yesod-gitrev-0.1.0.0;OK ; 
yesod-markdown-0.11.4;RefactError ; #396
yesod-newsfeed-1.6;RefactError ; #277
yesod-persistent-1.4.2;OK ; 
yesod-sitemap-1.4.0.1;OK ; 
yesod-static-1.5.2;BuildFailure ; 
yesod-static-angular-0.1.8;OK ; 
yesod-table-2.0.3;OK ; 
yesod-test-1.5.5;OK ; 
yesod-websockets-0.2.6;OK ; 
yi-core-0.13.5;BuildFailure ; 
yi-frontend-vty-0.13.5;BuildFailure ; 
yi-fuzzy-open-0.13.5;BuildFailure ; 
yi-ireader-0.13.5;BuildFailure ; 
yi-keymap-cua-0.13.5;BuildFailure ; 
yi-keymap-emacs-0.13.5;BuildFailure ; 
yi-keymap-vim-0.13.5;BuildFailure ; 
yi-language-0.13.5;RefactError ; #300
yi-misc-modes-0.13.5;BuildFailure ; 
yi-mode-haskell-0.13.5;BuildFailure ; 
yi-mode-javascript-0.13.5;BuildFailure ; 
yi-rope-0.8;BuildFailure ; 
yi-snippet-0.13.5;BuildFailure ; 
yjtools-0.9.18;OK ; 
yoga-0.0.0.1;RefactError ; #300
youtube-0.2.1;OK ; 
zero-0.1.4;OK ; 
zeromq4-haskell-0.6.5;BuildFailure ; 
zip-0.1.10;RefactError ; #396
zip-archive-0.3.0.6;BuildFailure ; 
zippers-0.2.3;OK ; 
ziptastic-client-0.3.0.2;RefactError ; #396
ziptastic-core-0.2.0.2;RefactError ; #396
zlib-0.6.1.2;RefactError ; #300
zlib-bindings-0.1.1.5;OK ; 
zlib-lens-0.1.2.1;OK ; 
zot-0.0.3;BuildFailure ; 
ztail-1.2;BuildFailure ; 
```