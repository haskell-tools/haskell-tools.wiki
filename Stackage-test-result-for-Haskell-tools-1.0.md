The testing is done on all packages in the stackage snapshot **nightly-2017-11-16** (GHC 8.2.1). This test is performed to evaluate the **1.0** version of Haskell-tools. The packages were built before refactoring to ensure that they can be compiled. For refactoring we used a variant of the `ProjectOrganizeImports` refactoring. The result is re-built to ensure that the resulting source code still compiles.

For each package, the result is displayed:
  - `OK` means that the refactoring was successful and the result was correct.
  - `BuildFailure` means that the package could not be built. The reason is probably some external artifact needed.
  - `RefactError` means that the package could not be refactored. The problems could range from too much preprocessor usage or unallowed extensions to interternal errors. The corresponding issue is referenced.
  - `WrongCodeError` means thet the code resulting from the compilation does not compile. The problems are mostly with the tested refactoring, in this case, organize imports. Other refactorings are likely to produce correct results. The corresponding issue is referenced.

Results totals (without build failures)
--------------

Type of result | Amount | Percentage
------------ | ------------- | -----------
OK | 1723 | 89%
Error | 213 | 11%

Problems encountered more than once
--------------

Error code | Error name | Occurrences
------------ | ------------- | -----------
#300 | [The tool does not work where some modules are generated](/haskell-tools/haskell-tools/issues/300) | 55
#450 | [No support for build-type: custom](/haskell-tools/haskell-tools/issues/450) | 47
#307 | [ImplicitParams extension not supported](/haskell-tools/haskell-tools/issues/307) | 27
#281 | [#include pragmas are not supported](/haskell-tools/haskell-tools/issues/281) | 20
#302 | [Preprocessor usage is experimental](/haskell-tools/haskell-tools/issues/302) | 14
#305 | [No literate haskell support](/haskell-tools/haskell-tools/issues/305) | 9
#311 | [ApplicativeDo extension not supported](/haskell-tools/haskell-tools/issues/311) | 9
#299 | [Performance problems with refactoring some packages](/haskell-tools/haskell-tools/issues/299) | 5
#453 | [Error while loading: Failed to load interface](/haskell-tools/haskell-tools/issues/453) | 5
#304 | [Separate the dependency analysis of package components](/haskell-tools/haskell-tools/issues/304) | 5
#341 | [Template Haskell symbol not found](/haskell-tools/haskell-tools/issues/341) | 3
#303 | [Ambiguous interfaces problem when cabal file needs packages with same modules](/haskell-tools/haskell-tools/issues/303) | 3
#583 | [Complex TH-based testing failed](/haskell-tools/haskell-tools/issues/583) | 2
#500 | [OrganizeImports should check for names used implicitely](/haskell-tools/haskell-tools/issues/500) | 2
#298 | [Overloaded labels extension is not supported](/haskell-tools/haskell-tools/issues/298) | 2

All results (with issue codes)
-----------


```
abstract-deque-0.3;OK ; 
abstract-deque-tests-0.3;OK ; 
abstract-par-0.3.3;OK ; 
accelerate-1.1.1.0;OK ; 
accelerate-bignum-0.1.0.0;BuildFailure ; 
accelerate-blas-0.1.0.1;BuildFailure ; 
accelerate-examples-1.1.0.0;BuildFailure ; 
accelerate-fft-1.1.0.0;BuildFailure ; 
accelerate-io-1.0.0.1;OK ; 
accelerate-llvm-1.1.0.0;BuildFailure ; 
accelerate-llvm-native-1.1.0.1;BuildFailure ; 
accelerate-llvm-ptx-1.1.0.0;BuildFailure ; 
accuerr-0.2.0.2;OK ; 
ace-0.6;OK ; 
action-permutations-0.0.0.1;OK ; 
active-0.2.0.13;OK ; 
ad-4.3.4;RefactError ; #450
adjunctions-4.3;OK ; 
adler32-0.1.1.0;OK ; 
aeson-1.2.3.0;RefactError ; #281
aeson-better-errors-0.9.1.0;OK ; 
aeson-casing-0.1.0.5;OK ; 
aeson-compat-0.3.7.1;OK ; 
aeson-diff-1.1.0.4;BuildFailure ; 
aeson-extra-0.4.1.0;OK ; 
aeson-generic-compat-0.0.1.0;OK ; 
aeson-injector-1.1.0.0;OK ; 
aeson-pretty-0.8.5;OK ; 
aeson-qq-0.8.2;OK ; 
aeson-utils-0.3.0.2;OK ; 
Agda-2.5.3;RefactError ; #450
alarmclock-0.4.0.3;OK ; 
alerta-0.1.0.6;RefactError ; #582
alerts-0.1.0.0;OK ; 
alex-3.2.3;RefactError ; #450
algebraic-graphs-0.0.5;OK ; 
alsa-core-0.5.0.1;BuildFailure ; 
alsa-mixer-0.2.0.3;BuildFailure ; 
alsa-pcm-0.6.0.4;BuildFailure ; 
alsa-seq-0.6.0.7;BuildFailure ; 
alternative-vector-0.0.0;OK ; 
alternators-0.1.1.1;OK ; 
ALUT-2.4.0.2;BuildFailure ; 
amazonka-1.4.5;OK ; 
amazonka-apigateway-1.4.5;OK ; 
amazonka-application-autoscaling-1.4.5;BuildFailure ; 
amazonka-appstream-1.4.5;OK ; 
amazonka-autoscaling-1.4.5;OK ; 
amazonka-budgets-1.4.5;OK ; 
amazonka-certificatemanager-1.4.5;BuildFailure ; 
amazonka-cloudformation-1.4.5;OK ; 
amazonka-cloudfront-1.4.5;OK ; 
amazonka-cloudhsm-1.4.5;OK ; 
amazonka-cloudsearch-1.4.5;OK ; 
amazonka-cloudsearch-domains-1.4.5;BuildFailure ; 
amazonka-cloudtrail-1.4.5;OK ; 
amazonka-cloudwatch-1.4.5;OK ; 
amazonka-cloudwatch-events-1.4.5;BuildFailure ; 
amazonka-cloudwatch-logs-1.4.5;OK ; 
amazonka-codebuild-1.4.5;OK ; 
amazonka-codecommit-1.4.5;OK ; 
amazonka-codedeploy-1.4.5;OK ; 
amazonka-codepipeline-1.4.5;OK ; 
amazonka-cognito-identity-1.4.5;BuildFailure ; 
amazonka-cognito-idp-1.4.5;OK ; 
amazonka-cognito-sync-1.4.5;OK ; 
amazonka-config-1.4.5;OK ; 
amazonka-core-1.4.5;BuildFailure ; 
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
amazonka-elasticbeanstalk-1.4.5;BuildFailure ; 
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
amazonka-kinesis-analytics-1.4.5;BuildFailure ; 
amazonka-kinesis-firehose-1.4.5;OK ; 
amazonka-kms-1.4.5;OK ; 
amazonka-lambda-1.4.5;OK ; 
amazonka-lightsail-1.4.5;OK ; 
amazonka-marketplace-analytics-1.4.5;BuildFailure ; 
amazonka-marketplace-metering-1.4.5;BuildFailure ; 
amazonka-ml-1.4.5;OK ; 
amazonka-opsworks-1.4.5;OK ; 
amazonka-opsworks-cm-1.4.5;OK ; 
amazonka-pinpoint-1.4.5;OK ; 
amazonka-polly-1.4.5;OK ; 
amazonka-rds-1.4.5;RefactError ; #299
amazonka-redshift-1.4.5;OK ; 
amazonka-rekognition-1.4.5;OK ; 
amazonka-route53-1.4.5;WrongCodeError ; #314
amazonka-route53-domains-1.4.5;OK ; 
amazonka-s3-1.4.5;OK ; 
amazonka-s3-streaming-0.2.0.3;OK ; 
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
amazonka-swf-1.4.5;OK ; 
amazonka-test-1.4.5;OK ; 
amazonka-waf-1.4.5;OK ; 
amazonka-workspaces-1.4.5;OK ; 
amazonka-xray-1.4.5;OK ; 
amqp-0.18.1;OK ; 
annotated-wl-pprint-0.7.0;OK ; 
ansigraph-0.3.0.4;OK ; 
ansi-terminal-0.6.3.1;RefactError ; #281
ansi-wl-pprint-0.6.8.1;OK ; 
apecs-0.2.4.4;BuildFailure ; 
api-field-json-th-0.1.0.2;OK ; 
appar-0.1.4;OK ; 
apply-refact-0.4.1.0;OK ; 
apportionment-0.0.0.2;OK ; 
app-settings-0.2.0.11;OK ; 
arithmoi-0.6.0.0;OK ; 
array-0.5.2.0;OK ; 
array-memoize-0.6.0;OK ; 
arrow-extras-0.1.0.1;OK ; 
arrow-list-0.7;OK ; 
arrowp-qq-0.2.1.1;OK ; 
arrows-0.4.4.1;OK ; 
ascii-progress-0.3.3.0;OK ; 
asn1-encoding-0.9.5;OK ; 
asn1-parse-0.9.4;OK ; 
asn1-types-0.3.2;OK ; 
assert-failure-0.1.2.2;OK ; 
astro-0.4.2.0;RefactError ; #307
async-2.1.1.1;OK ; 
async-dejafu-0.1.3.0;OK ; 
async-extra-0.2.0.0;BuildFailure ; 
async-refresh-0.2.0.2;OK ; 
async-refresh-tokens-0.3.0.1;OK ; 
async-timer-0.1.4.0;OK ; 
atom-basic-0.2.5;OK ; 
atom-conduit-0.5.0.0;OK ; 
atomic-primops-0.8.1;BuildFailure ; 
atomic-write-0.2.0.5;OK ; 
attoparsec-0.13.2.0;BuildFailure ; 
attoparsec-binary-0.2;OK ; 
attoparsec-expr-0.1.1.2;OK ; 
attoparsec-ip-0.0.1;OK ; 
attoparsec-iso8601-1.0.0.0;OK ; 
attoparsec-path-0.0.0.1;OK ; 
attoparsec-uri-0.0.3;OK ; 
audacity-0.0.1.2;OK ; 
authenticate-1.3.3.2;OK ; 
authenticate-oauth-1.6;OK ; 
auto-0.4.3.1;BuildFailure ; 
autoexporter-1.1.2;BuildFailure ; 
auto-update-0.1.4;OK ; 
avers-0.0.17.1;RefactError ; #303
avers-api-0.1.0;OK ; 
avers-server-0.1.0;OK ; 
avwx-0.3.0.2;OK ; 
axiom-0.4.6;OK ; 
b9-0.5.35;BuildFailure ; 
backprop-0.0.3.0;BuildFailure ; 
bake-0.5;OK ; 
bank-holidays-england-0.1.0.6;OK ; 
barrier-0.1.1;OK ; 
base-4.10.0.0;BuildFailure ; 
base16-bytestring-0.1.1.6;OK ; 
base32string-0.9.1;OK ; 
base58string-0.10.0;OK ; 
base64-bytestring-1.0.0.1;OK ; 
base64-string-0.2;OK ; 
base-compat-0.9.3;OK ; 
basement-0.0.4;RefactError ; #307
base-orphans-0.6;OK ; 
base-prelude-1.2.0.1;OK ; 
base-unicode-symbols-0.2.2.4;OK ; 
basic-prelude-0.6.1.1;OK ; 
bcrypt-0.0.10;OK ; 
bench-1.0.6;BuildFailure ; 
benchpress-0.2.2.10;OK ; 
bencode-0.6.0.0;OK ; 
bento-0.1.0;BuildFailure ; 
between-0.11.0.0;OK ; 
bibtex-0.1.0.6;OK ; 
bifunctors-5.4.2;RefactError ; #453
bimap-0.3.3;OK ; 
bimap-server-0.1.0.1;BuildFailure ; 
binary-0.8.5.1;BuildFailure ; 
binary-bits-0.5;OK ; 
binary-conduit-1.2.5;OK ; 
binary-ieee754-0.1.0.0;OK ; 
binary-list-1.1.1.2;OK ; 
binary-orphans-0.1.8.0;OK ; 
binary-parser-0.5.5;BuildFailure ; 
binary-parsers-0.2.3.0;BuildFailure ; 
binary-search-1.0.0.3;OK ; 
binary-tagged-0.1.4.2;OK ; 
bindings-DSL-1.0.23;OK ; 
bindings-libzip-1.0.1;BuildFailure ; 
bioace-0.0.1;OK ; 
bioalign-0.0.5;OK ; 
BiobaseNewick-0.0.0.2;OK ; 
biocore-0.3.1;OK ; 
biofasta-0.0.3;OK ; 
biofastq-0.1;OK ; 
biopsl-0.4;OK ; 
bitarray-0.0.1.1;OK ; 
bitcoin-api-0.12.1;BuildFailure ; 
bitcoin-api-extra-0.9.1;OK ; 
bitcoin-block-0.13.1;OK ; 
bitcoin-script-0.11.1;OK ; 
bitcoin-tx-0.13.1;OK ; 
bitcoin-types-0.9.2;OK ; 
bits-0.5.1;RefactError ; #450
bitset-word8-0.1.1.0;OK ; 
bit-stream-0.1.0.2;OK ; 
bitx-bitcoin-0.11.0.1;OK ; 
blake2-0.2.0;RefactError ; #300
blas-hs-0.1.1.0;BuildFailure ; 
BlastHTTP-1.2.1;OK ; 
blastxml-0.3.2;OK ; 
blaze-bootstrap-0.1.0.1;OK ; 
blaze-builder-0.4.0.2;OK ; 
blaze-html-0.9.0.1;BuildFailure ; 
blaze-markup-0.8.0.0;BuildFailure ; 
blaze-svg-0.3.6.1;OK ; 
blaze-textual-0.2.1.0;OK ; 
bloodhound-0.15.0.0;BuildFailure ; 
blosum-0.1.1.4;OK ; 
bmp-1.2.6.3;OK ; 
bno055-haskell-0.1.0;BuildFailure ; 
boltzmann-samplers-0.1.0.0;BuildFailure ; 
bookkeeping-0.2.1.4;OK ; 
Boolean-0.2.4;OK ; 
boolean-like-0.1.1.0;OK ; 
boolsimplifier-0.1.8;OK ; 
boomerang-1.4.5.3;OK ; 
bordacount-0.1.0.0;OK ; 
both-0.1.1.0;OK ; 
bound-2.0.1;RefactError ; #450
BoundedChan-1.0.3.0;OK ; 
boundingboxes-0.2.3;OK ; 
bower-json-1.0.0.1;OK ; 
boxes-0.1.4;OK ; 
brick-0.29;BuildFailure ; 
brittany-0.8.0.3;RefactError ; #302
broadcast-chan-0.1.1;OK ; 
bson-0.3.2.3;OK ; 
bson-lens-0.1.1;OK ; 
btrfs-0.1.2.3;BuildFailure ; 
buffer-builder-0.2.4.4;RefactError ; #302
buffer-pipe-0.0;OK ; 
butcher-1.1.1.0;RefactError ; #281
bv-0.4.1;OK ; 
byteable-0.1.1;OK ; 
bytedump-1.0;OK ; 
byteorder-1.0.4;OK ; 
bytes-0.15.3;RefactError ; #450
byteset-0.1.1.0;OK ; 
bytestring-0.10.8.2;BuildFailure ; 
bytestring-builder-0.10.8.1.0;OK ; 
bytestring-conversion-0.3.1;OK ; 
bytestring-lexing-0.5.0.2;OK ; 
bytestring-strict-builder-0.4.5;BuildFailure ; 
bytestring-tree-builder-0.2.7.1;BuildFailure ; 
bytestring-trie-0.2.4.1;OK ; 
bzlib-0.5.0.5;RefactError ; #300
bzlib-conduit-0.2.1.5;RefactError ; #300
c2hs-0.28.2;RefactError ; #502
Cabal-2.0.0.2;BuildFailure ; 
cabal2nix-2.6;BuildFailure ; 
cabal-doctest-1.0.3;OK ; 
cabal-file-th-0.2.4;BuildFailure ; 
cabal-install-2.0.0.0;BuildFailure ; 
cabal-toolkit-0.0.3;OK ; 
cache-0.1.0.0;OK ; 
calendar-recycling-0.0;OK ; 
call-stack-0.1.0;RefactError ; #307
carray-0.1.6.8;OK ; 
cartel-0.18.0.2;OK ; 
cased-0.1.0.0;OK ; 
case-insensitive-1.2.0.10;BuildFailure ; 
cases-0.1.3.2;BuildFailure ; 
casing-0.1.2.1;OK ; 
cassava-0.5.0.0;RefactError ; #560
cassava-conduit-0.4.0.0;OK ; 
cassette-0.1.0;OK ; 
cast-0.1.0.2;OK ; 
cayley-client-0.4.1;OK ; 
cereal-0.5.4.0;OK ; 
cereal-conduit-0.7.3;OK ; 
cereal-text-0.1.0.2;OK ; 
cereal-time-0.1.0.0;OK ; 
cereal-vector-0.2.0.1;OK ; 
ChannelT-0.0.0.4;OK ; 
charset-0.3.7.1;OK ; 
charsetdetect-ae-1.1.0.3;OK ; 
Chart-1.8.2;OK ; 
Chart-diagrams-1.8.2;OK ; 
chart-unit-0.5.4;BuildFailure ; 
chaselev-deque-0.5.0.5;OK ; 
chatwork-0.1.1.5;OK ; 
cheapskate-0.1.1;OK ; 
cheapskate-highlight-0.1.0.0;OK ; 
cheapskate-lucid-0.1.0.0;OK ; 
check-email-1.0.2;BuildFailure ; 
checkers-0.4.9.5;OK ; 
chell-0.4.0.1;OK ; 
choice-0.2.2;OK ; 
chunked-data-0.3.0;OK ; 
cipher-aes-0.2.11;BuildFailure ; 
cipher-aes128-0.7.0.3;RefactError ; #450
cipher-blowfish-0.0.3;BuildFailure ; 
cipher-camellia-0.0.2;BuildFailure ; 
cipher-des-0.0.6;BuildFailure ; 
cipher-rc4-0.1.4;BuildFailure ; 
circle-packing-0.1.0.6;OK ; 
cisco-spark-api-0.1.0.0;OK ; 
clang-compilation-database-0.1.0.0;BuildFailure ; 
classy-prelude-1.3.0;OK ; 
classy-prelude-conduit-1.3.0;OK ; 
classy-prelude-yesod-1.3.0;OK ; 
clay-0.12.2;OK ; 
cli-0.1.2;BuildFailure ; 
clientsession-0.9.1.2;OK ; 
Clipboard-2.3.2.0;BuildFailure ; 
clock-0.7.2;RefactError ; #300
clock-extras-0.1.0.2;OK ; 
clr-host-0.2.0.1;RefactError ; #450
clr-inline-0.2.0.1;BuildFailure ; 
clr-marshal-0.2.0.0;OK ; 
clumpiness-0.17.0.0;OK ; 
ClustalParser-1.2.1;OK ; 
clustering-0.3.1;BuildFailure ; 
cmark-0.5.6;BuildFailure ; 
cmark-gfm-0.1.3;BuildFailure ; 
cmark-highlight-0.2.0.0;OK ; 
cmark-lucid-0.1.0.0;OK ; 
cmdargs-0.10.18;OK ; 
code-builder-0.1.3;OK ; 
code-page-0.1.3;RefactError ; #300
codo-notation-0.5.2;WrongCodeError ; #305
colorful-monoids-0.2.1.0;OK ; 
colorize-haskell-1.0.1;OK ; 
colour-2.3.3;OK ; 
colour-accelerate-0.2.0.0;OK ; 
comfort-graph-0.0.2.1;OK ; 
commutative-0.0.1.4;BuildFailure ; 
comonad-5.0.2;RefactError ; #450
comonads-fd-4.0;OK ; 
comonad-transformers-4.0;OK ; 
compact-0.1.0.1;OK ; 
compactmap-0.1.4.2.1;OK ; 
compiler-warnings-0.1.0;OK ; 
composable-associations-0.1.0.0;OK ; 
composable-associations-aeson-0.1.0.0;BuildFailure ; 
composition-1.0.2.1;OK ; 
composition-extra-2.0.0;OK ; 
concise-0.1.0.0;OK ; 
concurrency-1.2.2.0;OK ; 
concurrent-extra-0.7.0.11;OK ; 
concurrent-output-1.10.0;OK ; 
concurrent-split-0.0.1;OK ; 
concurrent-supply-0.1.8;OK ; 
cond-0.4.1.1;OK ; 
conduit-1.2.12.1;RefactError ; #281
conduit-algorithms-0.0.6.1;OK ; 
conduit-combinators-1.1.1;RefactError ; #281
conduit-connection-0.1.0.3;OK ; 
conduit-extra-1.1.17;OK ; 
conduit-iconv-0.1.1.2;BuildFailure ; 
conduit-parse-0.1.2.1;OK ; 
conduit-throttle-0.3.0.0;OK ; 
ConfigFile-1.1.4;OK ; 
config-ini-0.2.1.1;OK ; 
configuration-tools-0.3.0;RefactError ; #450
configurator-0.3.0.0;OK ; 
configurator-export-0.1.0.1;BuildFailure ; 
connection-0.2.8;OK ; 
connection-pool-0.2.1;BuildFailure ; 
console-style-0.0.2.1;OK ; 
constraints-0.9.1;OK ; 
consul-haskell-0.4.2;OK ; 
containers-0.5.10.2;BuildFailure ; 
containers-unicode-symbols-0.3.1.1;BuildFailure ; 
contravariant-1.4;OK ; 
contravariant-extras-0.3.3.1;OK ; 
control-bool-0.2.1;OK ; 
control-monad-free-0.6.1;OK ; 
control-monad-loop-0.1;OK ; 
control-monad-omega-0.3.1;OK ; 
convertible-1.1.1.0;OK ; 
cookie-0.4.3;OK ; 
countable-1.0;OK ; 
courier-0.1.1.5;OK ; 
cpphs-1.20.8;OK ; 
cprng-aes-0.6.1;OK ; 
cpu-0.1.2;OK ; 
cpuinfo-0.1.0.1;OK ; 
cql-3.1.1;OK ; 
cql-io-0.16.0;BuildFailure ; 
crackNum-1.9;OK ; 
criterion-1.2.3.0;BuildFailure ; 
cron-0.6.0;OK ; 
crypto-api-0.13.2;OK ; 
crypto-api-tests-0.3;OK ; 
cryptocipher-0.6.2;OK ; 
crypto-cipher-tests-0.0.11;OK ; 
crypto-cipher-types-0.0.9;OK ; 
crypto-enigma-0.0.2.9;OK ; 
cryptohash-0.11.9;BuildFailure ; 
cryptohash-cryptoapi-0.1.4;OK ; 
cryptohash-md5-0.11.100.1;BuildFailure ; 
cryptohash-sha1-0.11.100.1;BuildFailure ; 
cryptohash-sha256-0.11.101.0;BuildFailure ; 
cryptohash-sha512-0.11.100.1;BuildFailure ; 
cryptonite-0.24;RefactError ; #304
cryptonite-conduit-0.2.0;OK ; 
cryptonite-openssl-0.6;BuildFailure ; 
crypto-numbers-0.2.7;OK ; 
crypto-pubkey-0.2.8;OK ; 
crypto-pubkey-types-0.4.3;OK ; 
crypto-random-0.0.9;OK ; 
crypto-random-api-0.2.0;OK ; 
crypt-sha512-0;OK ; 
csp-1.3.1;OK ; 
css-syntax-0.0.5;OK ; 
css-text-0.1.2.2;OK ; 
csv-0.1.2;OK ; 
csv-conduit-0.6.7;OK ; 
ctrie-0.2;OK ; 
cubicspline-0.1.2;BuildFailure ; 
cublas-0.4.0.0;BuildFailure ; 
cuda-0.9.0.0;BuildFailure ; 
cue-sheet-1.0.0;OK ; 
cufft-0.8.0.0;BuildFailure ; 
curl-1.3.8;BuildFailure ; 
currencies-0.1.1.1;OK ; 
cusolver-0.1.0.0;BuildFailure ; 
cusparse-0.1.0.0;BuildFailure ; 
cutter-0.0;OK ; 
czipwith-1.0.0.0;OK ; 
data-accessor-0.2.2.7;OK ; 
data-accessor-mtl-0.2.0.4;OK ; 
data-accessor-template-0.2.1.14;OK ; 
data-accessor-transformers-0.2.1.7;BuildFailure ; 
data-binary-ieee754-0.4.4;BuildFailure ; 
data-bword-0.1.0.1;OK ; 
data-check-0.1.1;OK ; 
data-checked-0.3;OK ; 
data-clist-0.1.2.0;OK ; 
data-default-0.7.1.1;OK ; 
data-default-class-0.1.2.0;OK ; 
data-default-instances-containers-0.0.1;BuildFailure ; 
data-default-instances-dlist-0.0.1;BuildFailure ; 
data-default-instances-old-locale-0.0.1;BuildFailure ; 
data-diverse-1.2.0.3;OK ; 
data-diverse-lens-0.5.1.0;OK ; 
data-dword-0.3.1.1;OK ; 
data-endian-0.1.1;OK ; 
data-fix-0.2.0;OK ; 
data-has-0.3.0.0;OK ; 
data-hash-0.2.0.1;OK ; 
data-inttrie-0.1.2;OK ; 
data-lens-light-0.1.2.2;OK ; 
data-memocombinators-0.5.1;OK ; 
data-msgpack-0.0.10;OK ; 
data-or-1.0.0.5;OK ; 
data-ordlist-0.4.7.0;OK ; 
data-ref-0.0.1.1;OK ; 
data-reify-0.6.1;OK ; 
data-serializer-0.3;OK ; 
datasets-0.2.5;OK ; 
data-textual-0.3.0.2;OK ; 
data-tree-print-0.1.0.0;OK ; 
dataurl-0.1.0.0;RefactError ; #302
DAV-1.3.1;OK ; 
dawg-ord-0.5.1.0;OK ; 
dbcleaner-0.1.3;BuildFailure ; 
debian-build-0.10.1.0;OK ; 
Decimal-0.4.2;OK ; 
declarative-0.5.1;OK ; 
deepseq-1.4.3.0;OK ; 
deepseq-generics-0.2.0.0;OK ; 
dejafu-0.9.0.3;OK ; 
dependent-map-0.2.4.0;OK ; 
dependent-sum-0.4;OK ; 
dependent-sum-template-0.0.0.6;OK ; 
deque-0.2;OK ; 
derive-2.6.3;OK ; 
deriving-compat-0.3.6;RefactError ; #453
descriptive-0.9.4;OK ; 
dhall-1.8.0;OK ; 
dhall-bash-1.0.6;OK ; 
dhall-json-1.0.8;OK ; 
dhall-nix-1.0.9;OK ; 
dhall-text-1.0.4;OK ; 
diagrams-core-1.4.0.1;OK ; 
diagrams-lib-1.4.1.2;OK ; 
diagrams-postscript-1.4;OK ; 
diagrams-solve-0.1.1;BuildFailure ; 
diagrams-svg-1.4.1.1;OK ; 
dictionaries-0.2.0.3;OK ; 
Diff-0.3.4;OK ; 
diff3-0.3.0;OK ; 
digest-0.0.1.2;RefactError ; #300
digits-0.3.1;OK ; 
dimensional-1.0.1.3;OK ; 
directory-1.3.0.2;RefactError ; #281
directory-tree-0.12.1;OK ; 
direct-rocksdb-0.0.3;BuildFailure ; 
direct-sqlite-2.3.21;RefactError ; #300
discount-0.1.1;BuildFailure ; 
discrimination-0.3;OK ; 
disk-free-space-0.1.0.1;RefactError ; #300
disposable-0.2.0.4;OK ; 
distance-0.1.0.0;BuildFailure ; 
distributed-closure-0.3.4.0;OK ; 
distributed-process-0.7.3;BuildFailure ; 
distributed-process-simplelocalnet-0.2.4;BuildFailure ; 
distributed-process-tests-0.4.11;BuildFailure ; 
distributed-static-0.3.8;OK ; 
distribution-1.1.1.0;OK ; 
distribution-nixpkgs-1.1;OK ; 
distributive-0.5.3;RefactError ; #450
diversity-0.8.1.0;OK ; 
djinn-ghc-0.0.2.3;OK ; 
djinn-lib-0.0.1.2;OK ; 
dlist-0.8.0.3;OK ; 
dlist-instances-0.1.1.1;OK ; 
dlist-nonempty-0.1.1;OK ; 
dns-2.0.13;OK ; 
docker-0.4.1.1;OK ; 
docker-build-cacher-1.7.1;BuildFailure ; 
dockerfile-0.1.0.1;OK ; 
docopt-0.7.0.5;OK ; 
doctemplates-0.2.1;OK ; 
doctest-0.11.4;OK ; 
doctest-discover-0.1.0.7;BuildFailure ; 
doctest-driver-gen-0.1.0.1;BuildFailure ; 
do-list-1.0.1;OK ; 
dom-parser-3.0.0;OK ; 
dotenv-0.5.1.1;OK ; 
dotnet-timespan-0.0.1.0;OK ; 
double-conversion-2.0.2.0;BuildFailure ; 
download-0.3.2.6;BuildFailure ; 
dpor-0.2.0.0;OK ; 
drawille-0.1.2.0;OK ; 
DRBG-0.5.5;OK ; 
drifter-0.2.3;OK ; 
drifter-postgresql-0.1.0;BuildFailure ; 
dsp-0.2.3.1;WrongCodeError ; #305
dual-tree-0.2.1;BuildFailure ; 
dublincore-xml-conduit-0.1.0.1;OK ; 
dvorak-0.1.0.0;OK ; 
dynamic-state-0.3;OK ; 
dyre-0.8.12;OK ; 
Earley-0.12.0.1;OK ; 
easy-file-0.2.1;OK ; 
Ebnf2ps-1.0.15;BuildFailure ; 
echo-0.1.3;OK ; 
ed25519-0.0.5.0;BuildFailure ; 
ede-0.2.8.7;OK ; 
EdisonAPI-1.3.1;OK ; 
EdisonCore-1.3.1.1;OK ; 
edit-distance-0.2.2.1;BuildFailure ; 
edit-distance-vector-1.0.0.4;OK ; 
editor-open-0.6.0.0;BuildFailure ; 
effect-handlers-0.1.0.8;OK ; 
either-4.4.1.1;OK ; 
either-unwrap-1.1;OK ; 
ekg-0.4.0.14;OK ; 
ekg-cloudwatch-0.0.1.6;OK ; 
ekg-core-0.1.1.3;RefactError ; #300
ekg-json-0.1.0.6;OK ; 
ekg-statsd-0.2.2.0;OK ; 
ekg-wai-0.1.0.2;OK ; 
elerea-2.9.0;OK ; 
eliminators-0.3;OK ; 
elm-core-sources-1.0.0;OK ; 
elm-export-0.6.0.1;OK ; 
elm-export-persistent-0.1.2;OK ; 
emailaddress-0.2.0.0;BuildFailure ; 
email-validate-2.3.2;RefactError ; #341
enclosed-exceptions-1.0.2;OK ; 
EntrezHTTP-1.0.4;OK ; 
entropy-0.3.8;RefactError ; #450
enummapset-0.5.2.1;OK ; 
enumset-0.0.4;OK ; 
envelope-0.2.2.0;OK ; 
envparse-0.4;OK ; 
envy-1.3.0.2;BuildFailure ; 
epub-metadata-4.5;BuildFailure ; 
eq-4.0.4;OK ; 
equal-files-0.0.5.3;OK ; 
equivalence-0.3.2;OK ; 
erf-2.0.0.0;OK ; 
errors-2.2.2;OK ; 
error-util-0.0.1.2;OK ; 
ersatz-0.4.1;RefactError ; #450
esqueleto-2.5.3;OK ; 
etcd-1.0.5;OK ; 
ether-0.5.1.0;OK ; 
event-0.1.4;OK ; 
eventful-core-0.2.0;OK ; 
eventful-dynamodb-0.2.0;OK ; 
eventful-memory-0.2.0;OK ; 
eventful-postgresql-0.2.0;BuildFailure ; 
eventful-sql-common-0.2.0;OK ; 
eventful-sqlite-0.2.0;OK ; 
eventful-test-helpers-0.2.0;OK ; 
event-list-0.1.1.3;OK ; 
eventsource-api-1.1.1;BuildFailure ; 
eventsource-geteventstore-store-1.0.4;BuildFailure ; 
eventsource-store-specs-1.0.1;BuildFailure ; 
eventsource-stub-store-1.0.2;BuildFailure ; 
eventstore-0.15.0.2;OK ; 
every-0.0.1;OK ; 
exact-combinatorics-0.2.0.8;RefactError ; #450
exact-pi-0.4.1.2;OK ; 
exceptional-0.3.0.0;OK ; 
exception-mtl-0.4.0.1;OK ; 
exceptions-0.8.3;OK ; 
exception-transformers-0.4.0.5;BuildFailure ; 
executable-hash-0.2.0.4;RefactError ; #450
executable-path-0.0.3.1;OK ; 
exhaustive-1.1.5;OK ; 
expiring-cache-map-0.0.6.1;OK ; 
explicit-exception-0.1.9;OK ; 
exp-pairs-0.1.5.2;OK ; 
extensible-0.4.6;OK ; 
extensible-effects-1.11.1.0;BuildFailure ; 
extensible-exceptions-0.1.1.4;OK ; 
extra-1.6;OK ; 
extractable-singleton-0.0.1;OK ; 
extrapolate-0.2.4;OK ; 
fail-4.9.0.0;OK ; 
farmhash-0.1.0.5;BuildFailure ; 
fasta-0.10.4.2;OK ; 
fast-digits-0.2.1.0;OK ; 
fast-logger-2.4.10;OK ; 
fb-1.1.1;OK ; 
fclabels-2.0.3.2;OK ; 
feature-flags-0.1.0.1;OK ; 
fedora-haskell-tools-0.3;BuildFailure ; 
feed-1.0.0.0;OK ; 
FenwickTree-0.1.2.1;OK ; 
fft-0.1.8.6;BuildFailure ; 
fgl-5.5.4.0;BuildFailure ; 
filecache-0.2.9;BuildFailure ; 
file-embed-0.0.10.1;OK ; 
filelock-0.1.1.2;RefactError ; #300
filemanip-0.3.6.3;OK ; 
file-modules-0.1.2.4;BuildFailure ; 
filepath-1.4.1.2;BuildFailure ; 
fileplow-0.1.0.0;OK ; 
filter-logger-0.6.0.0;BuildFailure ; 
FindBin-0.0.5;OK ; 
find-clumpiness-0.2.3.1;OK ; 
fingertree-0.1.2.1;OK ; 
fingertree-psqueue-0.3;OK ; 
finite-typelits-0.1.2.0;OK ; 
fitspec-0.4.3;OK ; 
fixed-0.2.1.1;OK ; 
fixed-length-0.2;OK ; 
fixed-vector-1.0.0.0;OK ; 
fixed-vector-hetero-0.4.0.0;OK ; 
flac-0.1.2;BuildFailure ; 
flac-picture-0.1.1;BuildFailure ; 
flat-0.3;BuildFailure ; 
flat-mcmc-1.5.0;OK ; 
FloatingHex-0.4;OK ; 
floatshow-0.2.4;OK ; 
flow-1.0.9;BuildFailure ; 
fmlist-0.9;OK ; 
fmt-0.5.0.0;OK ; 
fn-0.3.0.2;OK ; 
focus-0.1.5.2;OK ; 
fold-debounce-0.2.0.6;OK ; 
fold-debounce-conduit-0.1.0.5;OK ; 
foldl-1.3.3;OK ; 
folds-0.7.4;RefactError ; #450
follow-file-0.0.2;BuildFailure ; 
FontyFruity-0.5.3.3;OK ; 
force-layout-0.4.0.6;OK ; 
foreign-store-0.2;OK ; 
ForestStructures-0.0.0.2;OK ; 
forma-0.2.0;OK ; 
format-numbers-0.1.0.0;BuildFailure ; 
formatting-6.2.5;OK ; 
foundation-0.0.17;RefactError ; #300
FPretty-1.1;OK ; 
Frames-0.2.1.1;BuildFailure ; 
free-4.12.4;OK ; 
freenect-1.2.1;BuildFailure ; 
freetype2-0.1.2;RefactError ; #300
free-vl-0.1.4;OK ; 
friendly-time-0.4.1;OK ; 
frisby-0.2.1;OK ; 
from-sum-0.2.1.0;OK ; 
frontmatter-0.1.0.2;OK ; 
fsnotify-0.2.1.1;RefactError ; #307
fsnotify-conduit-0.1.0.0;OK ; 
funcmp-1.8;OK ; 
functor-classes-compat-1;OK ; 
fuzzcheck-0.1.1;OK ; 
fuzzyset-0.1.0.2;OK ; 
gauge-0.1.3;OK ; 
gd-3000.7.3;BuildFailure ; 
gdax-0.6.0.0;OK ; 
Genbank-1.0.3;OK ; 
general-games-1.0.5;OK ; 
generic-aeson-0.2.0.9;OK ; 
generic-arbitrary-0.1.0;OK ; 
generic-deriving-1.11.2;OK ; 
generic-lens-0.4.1.0;RefactError ; #583
GenericPretty-1.2.1;OK ; 
generic-random-1.0.0.0;OK ; 
generics-eot-0.2.1.1;RefactError ; #305
generics-sop-0.3.1.0;OK ; 
generics-sop-lens-0.1.2.1;OK ; 
generic-xmlpickler-0.1.0.5;OK ; 
geniplate-mirror-0.7.5;OK ; 
getopt-generics-0.13.0.1;RefactError ; #307
ghc-8.2.1;BuildFailure ; 
ghc-boot-8.2.1;OK ; 
ghc-boot-th-8.2.1;OK ; 
ghc-compact-0.1.0.0;OK ; 
ghc-core-0.5.6;BuildFailure ; 
ghc-events-0.7.0;RefactError ; #281
ghc-exactprint-0.5.5.0;OK ; 
ghci-8.2.1;RefactError ; #300
ghcid-0.6.8;OK ; 
ghcjs-base-stub-0.1.0.4;OK ; 
ghcjs-codemirror-0.0.0.1;RefactError ; #450
ghcjs-dom-0.9.2.0;OK ; 
ghcjs-dom-jsaddle-0.9.2.0;OK ; 
ghcjs-perch-0.3.3.2;OK ; 
ghc-paths-0.1.0.9;RefactError ; #450
ghc-prim-0.5.1.0;RefactError ; #358
ghc-prof-1.4.0.3;OK ; 
ghc-syb-utils-0.2.3.3;OK ; 
ghc-tcplugins-extra-0.2.1;OK ; 
ghc-typelits-extra-0.2.3;OK ; 
ghc-typelits-knownnat-0.3.1;RefactError ; #341
ghc-typelits-natnormalise-0.5.7;OK ; 
ghost-buster-0.1.1.0;OK ; 
gi-atk-2.0.14;BuildFailure ; 
gi-cairo-1.0.14;BuildFailure ; 
gi-glib-2.0.14;BuildFailure ; 
gi-gobject-2.0.15;BuildFailure ; 
gi-javascriptcore-3.0.14;BuildFailure ; 
ginger-0.7.3.0;OK ; 
giphy-api-0.5.2.0;BuildFailure ; 
git-0.2.0;OK ; 
github-0.18;OK ; 
github-release-1.0.7;OK ; 
github-types-0.2.1;OK ; 
github-webhook-handler-0.0.8;OK ; 
github-webhook-handler-snap-0.0.7;BuildFailure ; 
gitlib-3.1.1;BuildFailure ; 
gitlib-libgit2-3.1.1;BuildFailure ; 
gitlib-test-3.1.0.3;BuildFailure ; 
gitrev-1.3.1;OK ; 
gl-0.8.0;RefactError ; #450
glabrous-0.3.3;OK ; 
glaze-0.3.0.1;OK ; 
glazier-0.11.0.1;OK ; 
glazier-pipes-0.1.5.1;OK ; 
Glob-0.9.1;OK ; 
glob-posix-0.1.0.1;BuildFailure ; 
gloss-1.11.1.1;OK ; 
gloss-accelerate-2.0.0.0;OK ; 
gloss-algorithms-1.11.1.1;OK ; 
gloss-raster-1.11.1.1;OK ; 
gloss-raster-accelerate-2.0.0.0;OK ; 
gloss-rendering-1.11.1.1;OK ; 
GLURaw-2.0.0.3;OK ; 
GLUT-2.7.0.12;OK ; 
gluturtle-0.0.58.1;OK ; 
gnuplot-0.5.4.2;OK ; 
gogol-0.3.0;OK ; 
gogol-adexchange-buyer-0.3.0;BuildFailure ; 
gogol-adexchange-seller-0.3.0;BuildFailure ; 
gogol-admin-datatransfer-0.3.0;BuildFailure ; 
gogol-admin-directory-0.3.0;BuildFailure ; 
gogol-admin-emailmigration-0.3.0;BuildFailure ; 
gogol-admin-reports-0.3.0;OK ; 
gogol-adsense-0.3.0;OK ; 
gogol-adsense-host-0.3.0;BuildFailure ; 
gogol-affiliates-0.3.0;OK ; 
gogol-analytics-0.3.0;BuildFailure ; 
gogol-android-enterprise-0.3.0;BuildFailure ; 
gogol-android-publisher-0.3.0;BuildFailure ; 
gogol-appengine-0.3.0;BuildFailure ; 
gogol-apps-activity-0.3.0;OK ; 
gogol-apps-calendar-0.3.0;OK ; 
gogol-apps-licensing-0.3.0;BuildFailure ; 
gogol-apps-reseller-0.3.0;OK ; 
gogol-apps-tasks-0.3.0;OK ; 
gogol-appstate-0.3.0;OK ; 
gogol-autoscaler-0.3.0;OK ; 
gogol-bigquery-0.3.0;OK ; 
gogol-billing-0.3.0;OK ; 
gogol-blogger-0.3.0;OK ; 
gogol-books-0.3.0;OK ; 
gogol-civicinfo-0.3.0;OK ; 
gogol-classroom-0.3.0;BuildFailure ; 
gogol-cloudmonitoring-0.3.0;BuildFailure ; 
gogol-cloudtrace-0.3.0;OK ; 
gogol-compute-0.3.0;RefactError ; #299
gogol-container-0.3.0;BuildFailure ; 
gogol-core-0.3.0;OK ; 
gogol-customsearch-0.3.0;OK ; 
gogol-dataflow-0.3.0;BuildFailure ; 
gogol-dataproc-0.3.0;OK ; 
gogol-datastore-0.3.0;OK ; 
gogol-debugger-0.3.0;BuildFailure ; 
gogol-deploymentmanager-0.3.0;BuildFailure ; 
gogol-dfareporting-0.3.0;BuildFailure ; 
gogol-discovery-0.3.0;OK ; 
gogol-dns-0.3.0;OK ; 
gogol-doubleclick-bids-0.3.0;BuildFailure ; 
gogol-doubleclick-search-0.3.0;BuildFailure ; 
gogol-drive-0.3.0;OK ; 
gogol-firebase-rules-0.3.0;BuildFailure ; 
gogol-fitness-0.3.0;OK ; 
gogol-fonts-0.3.0;OK ; 
gogol-freebasesearch-0.3.0;OK ; 
gogol-fusiontables-0.3.0;OK ; 
gogol-games-0.3.0;OK ; 
gogol-games-configuration-0.3.0;BuildFailure ; 
gogol-games-management-0.3.0;BuildFailure ; 
gogol-genomics-0.3.0;BuildFailure ; 
gogol-gmail-0.3.0;OK ; 
gogol-groups-migration-0.3.0;OK ; 
gogol-groups-settings-0.3.0;OK ; 
gogol-identity-toolkit-0.3.0;BuildFailure ; 
gogol-kgsearch-0.3.0;OK ; 
gogol-latencytest-0.3.0;BuildFailure ; 
gogol-logging-0.3.0;OK ; 
gogol-maps-coordinate-0.3.0;BuildFailure ; 
gogol-maps-engine-0.3.0;BuildFailure ; 
gogol-mirror-0.3.0;OK ; 
gogol-monitoring-0.3.0;BuildFailure ; 
gogol-oauth2-0.3.0;OK ; 
gogol-pagespeed-0.3.0;OK ; 
gogol-partners-0.3.0;OK ; 
gogol-people-0.3.0;OK ; 
gogol-play-moviespartner-0.3.0;BuildFailure ; 
gogol-plus-0.3.0;OK ; 
gogol-plus-domains-0.3.0;OK ; 
gogol-prediction-0.3.0;OK ; 
gogol-proximitybeacon-0.3.0;BuildFailure ; 
gogol-pubsub-0.3.0;OK ; 
gogol-qpxexpress-0.3.0;OK ; 
gogol-replicapool-0.3.0;BuildFailure ; 
gogol-replicapool-updater-0.3.0;BuildFailure ; 
gogol-resourcemanager-0.3.0;BuildFailure ; 
gogol-resourceviews-0.3.0;OK ; 
gogol-script-0.3.0;OK ; 
gogol-sheets-0.3.0;OK ; 
gogol-shopping-content-0.3.0;BuildFailure ; 
gogol-siteverification-0.3.0;BuildFailure ; 
gogol-spectrum-0.3.0;OK ; 
gogol-sqladmin-0.3.0;OK ; 
gogol-storage-0.3.0;OK ; 
gogol-storage-transfer-0.3.0;BuildFailure ; 
gogol-tagmanager-0.3.0;BuildFailure ; 
gogol-taskqueue-0.3.0;OK ; 
gogol-translate-0.3.0;OK ; 
gogol-urlshortener-0.3.0;OK ; 
gogol-useraccounts-0.3.0;BuildFailure ; 
gogol-vision-0.3.0;OK ; 
gogol-webmaster-tools-0.3.0;BuildFailure ; 
gogol-youtube-0.3.0;RefactError ; #299
gogol-youtube-analytics-0.3.0;BuildFailure ; 
gogol-youtube-reporting-0.3.0;BuildFailure ; 
google-cloud-0.0.4;OK ; 
google-oauth2-jwt-0.2.2;BuildFailure ; 
google-translate-0.4.1;OK ; 
GPipe-2.2.3;OK ; 
gpolyline-0.1.0.1;OK ; 
graph-core-0.3.0.0;RefactError ; #302
graphs-0.7;OK ; 
graphviz-2999.19.0.0;BuildFailure ; 
graph-wrapper-0.2.5.1;OK ; 
gravatar-0.8.0;OK ; 
graylog-0.1.0.1;BuildFailure ; 
groom-0.1.2.1;OK ; 
groundhog-0.8;OK ; 
groundhog-inspector-0.8.0.2;OK ; 
groundhog-mysql-0.8;BuildFailure ; 
groundhog-postgresql-0.8.0.1;BuildFailure ; 
groundhog-sqlite-0.8;RefactError ; #304
groundhog-th-0.8.0.1;OK ; 
group-by-date-0.1.0.2;BuildFailure ; 
grouped-list-0.2.1.3;OK ; 
groupoids-4.0;OK ; 
groups-0.4.0.0;OK ; 
h2c-1.0.0;BuildFailure ; 
hackage-db-2.0;OK ; 
hackage-security-0.5.2.2;BuildFailure ; 
hackernews-1.3.0.0;OK ; 
haddock-library-1.4.3;OK ; 
hailgun-0.4.1.6;OK ; 
hailgun-simple-0.1.0.0;OK ; 
half-0.2.2.3;OK ; 
hamilton-0.1.0.1;BuildFailure ; 
hamlet-1.2.0;OK ; 
HandsomeSoup-0.4.2;OK ; 
handwriting-0.1.0.3;OK ; 
hapistrano-0.3.3.0;OK ; 
happstack-jmacro-7.0.12;BuildFailure ; 
happstack-server-7.5.0.1;BuildFailure ; 
happstack-server-tls-7.1.6.4;BuildFailure ; 
happy-1.19.8;RefactError ; #450
hasbolt-0.1.3.0;OK ; 
hashable-1.2.6.1;BuildFailure ; 
hashable-time-0.2.0.1;OK ; 
hashids-1.0.2.3;OK ; 
hashmap-1.3.2;RefactError ; #281
hashtables-1.2.2.1;BuildFailure ; 
haskeline-0.7.4.0;RefactError ; #300
haskell-gi-0.20.3;BuildFailure ; 
haskell-gi-base-0.20.5;BuildFailure ; 
haskell-gi-overloading-1.0;OK ; 
haskell-import-graph-1.0.3;OK ; 
haskell-lexer-1.0.1;OK ; 
haskell-lsp-0.1.0.0;OK ; 
haskell-names-0.9.0;RefactError ; #307
haskell-neo4j-client-0.3.2.4;OK ; 
HaskellNet-0.5.1;OK ; 
HaskellNet-SSL-0.3.4.0;OK ; 
haskell-spacegoo-0.2.0.1;OK ; 
haskell-src-1.0.2.0;RefactError ; #300
haskell-src-exts-1.19.1;RefactError ; #300
haskell-src-exts-simple-1.19.0.0;BuildFailure ; 
haskell-src-exts-util-0.2.1.2;OK ; 
haskell-src-meta-0.8.0.1;OK ; 
haskintex-0.8.0.0;OK ; 
hasmin-1.0;OK ; 
hasql-1.1;BuildFailure ; 
hasql-migration-0.1.3;BuildFailure ; 
hasql-optparse-applicative-0.2.4;BuildFailure ; 
hasql-pool-0.4.3;BuildFailure ; 
hasql-transaction-0.5.2;BuildFailure ; 
hastache-0.6.1;BuildFailure ; 
hasty-hamiltonian-1.3.0;OK ; 
HaTeX-3.17.3.1;OK ; 
haxl-0.5.1.0;RefactError ; #311
haxl-amazonka-0.1.1;OK ; 
HaXml-1.25.4;OK ; 
haxr-3000.11.2;BuildFailure ; 
hbeanstalk-0.2.4;OK ; 
Hclip-3.0.0.4;OK ; 
HCodecs-0.5;OK ; 
hdaemonize-0.5.4;BuildFailure ; 
HDBC-2.4.0.2;OK ; 
HDBC-session-0.1.1.1;OK ; 
heap-1.0.3;BuildFailure ; 
heaps-0.3.5;RefactError ; #450
heatshrink-0.1.0.0;BuildFailure ; 
hebrew-time-0.1.1;OK ; 
hedgehog-0.5;OK ; 
hedgehog-quickcheck-0.1;OK ; 
hedis-0.9.12;OK ; 
here-1.2.11;OK ; 
heredoc-0.2.0.0;OK ; 
heterocephalus-1.0.5.1;OK ; 
hex-0.1.2;OK ; 
hexml-0.3.3;OK ; 
hexml-lens-0.2.1;OK ; 
hexpat-0.20.13;BuildFailure ; 
hexstring-0.11.1;OK ; 
hformat-0.3.1.0;OK ; 
hfsevents-0.1.6;OK ; 
hid-0.2.2;BuildFailure ; 
hidapi-0.1.4;RefactError ; #300
hidden-char-0.1.0.1;OK ; 
hierarchical-clustering-0.4.6;OK ; 
higher-leveldb-0.4.0.1;BuildFailure ; 
highjson-0.4.0.0;OK ; 
highjson-swagger-0.4.0.0;OK ; 
highjson-th-0.4.0.0;OK ; 
highlighting-kate-0.6.4;OK ; 
hindent-5.2.4.1;OK ; 
hinotify-0.3.9;BuildFailure ; 
hint-0.7.0;OK ; 
histogram-fill-0.8.5.0;OK ; 
hit-0.6.3;OK ; 
hjsmin-0.2.0.2;RefactError ; #281
hjsonpointer-1.3.0;OK ; 
hjsonschema-1.7.1;BuildFailure ; 
hledger-1.4;OK ; 
hledger-api-1.4;OK ; 
hledger-iadd-1.2.6;BuildFailure ; 
hledger-interest-1.5.1;OK ; 
hledger-lib-1.4;OK ; 
hledger-ui-1.4;OK ; 
hledger-web-1.4;OK ; 
hlibgit2-0.18.0.16;BuildFailure ; 
hlibsass-0.1.6.1;BuildFailure ; 
hlint-2.0.10;OK ; 
hmatrix-0.18.1.0;BuildFailure ; 
hmatrix-gsl-0.18.0.1;BuildFailure ; 
hmatrix-gsl-stats-0.4.1.7;BuildFailure ; 
hmatrix-morpheus-0.1.1.1;BuildFailure ; 
hmatrix-special-0.4.0.1;BuildFailure ; 
hmpfr-0.4.3;RefactError ; #300
hnix-0.3.4;OK ; 
hoauth2-1.5.0;OK ; 
hocilib-0.2.0;BuildFailure ; 
Hoed-0.4.0;OK ; 
holy-project-0.2.0.1;BuildFailure ; 
hoogle-5.0.13;OK ; 
hoopl-3.10.2.2;BuildFailure ; 
hOpenPGP-2.5.5;BuildFailure ; 
hopenpgp-tools-0.19.5;BuildFailure ; 
hopenssl-2.2.1;BuildFailure ; 
hopfli-0.2.2.1;RefactError ; #300
hosc-0.15;OK ; 
hostname-1.0;OK ; 
hostname-validate-1.0.0;OK ; 
hourglass-0.2.10;OK ; 
hourglass-orphans-0.1.0.0;OK ; 
hp2pretty-0.8.0.2;OK ; 
hpack-0.19.3;OK ; 
hpc-0.6.0.3;RefactError ; #300
hpc-coveralls-1.0.10;BuildFailure ; 
HPDF-1.4.10;RefactError ; #302
hpio-0.9.0.2;BuildFailure ; 
hpp-0.4.1;OK ; 
hpqtypes-1.5.1.1;BuildFailure ; 
hprotoc-2.4.5;RefactError ; #300
hquantlib-0.0.4.0;BuildFailure ; 
hreader-1.1.0;OK ; 
hreader-lens-0.1.3.0;OK ; 
hruby-0.3.4.4;BuildFailure ; 
hsass-0.5.0;BuildFailure ; 
hsb2hs-0.3.1;OK ; 
hs-bibutils-6.2.0.1;RefactError ; #300
hscolour-1.24.1;OK ; 
hsdns-1.7;BuildFailure ; 
hsebaysdk-0.4.0.0;OK ; 
hsemail-2;OK ; 
hset-2.2.0;OK ; 
HSet-0.0.1;OK ; 
hsexif-0.6.1.4;BuildFailure ; 
hs-GeoIP-0.3;BuildFailure ; 
hsignal-0.2.7.5;BuildFailure ; 
hsinstall-1.6;BuildFailure ; 
hslogger-1.2.10;OK ; 
hslua-0.9.2;RefactError ; #300
hslua-aeson-0.3.0.1;OK ; 
hsndfile-0.8.0;BuildFailure ; 
hsndfile-vector-0.5.2;BuildFailure ; 
HsOpenSSL-0.11.4.11;BuildFailure ; 
HsOpenSSL-x509-system-0.1.0.3;BuildFailure ; 
hsp-0.10.0;OK ; 
hspec-2.4.4;OK ; 
hspec-attoparsec-0.1.0.2;OK ; 
hspec-checkers-0.1.0.2;OK ; 
hspec-contrib-0.4.0;OK ; 
hspec-core-2.4.4;OK ; 
hspec-discover-2.4.4;OK ; 
hspec-expectations-0.8.2;RefactError ; #307
hspec-expectations-lifted-0.10.0;BuildFailure ; 
hspec-expectations-pretty-diff-0.7.2.4;BuildFailure ; 
hspec-golden-aeson-0.3.0.0;OK ; 
hspec-megaparsec-1.0.0;OK ; 
hspec-meta-2.4.4;OK ; 
hspec-pg-transact-0.1.0.2;BuildFailure ; 
hspec-smallcheck-0.4.2;OK ; 
hspec-wai-0.9.0;OK ; 
hspec-wai-json-0.9.0;OK ; 
hspec-webdriver-1.2.0;OK ; 
hsshellscript-3.4.1;BuildFailure ; 
hstatistics-0.3;BuildFailure ; 
hstatsd-0.1;OK ; 
HStringTemplate-0.8.6;OK ; 
HSvm-0.1.0.3.22;RefactError ; #300
hsx2hs-0.14.1.1;RefactError ; #304
hsx-jmacro-7.3.8;OK ; 
hsyslog-5.0.1;BuildFailure ; 
htaglib-1.1.1;BuildFailure ; 
HTF-0.13.2.2;BuildFailure ; 
html-1.0.1.2;OK ; 
html-conduit-1.2.1.2;OK ; 
html-email-validate-0.2.0.0;OK ; 
htoml-1.0.0.3;OK ; 
HTTP-4000.3.7;RefactError ; #307
http2-1.6.3;BuildFailure ; 
http-api-data-0.3.7.1;RefactError ; #450
http-client-0.5.7.1;OK ; 
http-client-openssl-0.2.1.1;BuildFailure ; 
http-client-tls-0.3.5.1;OK ; 
http-common-0.8.2.0;OK ; 
http-conduit-2.2.3.2;OK ; 
http-date-0.0.6.1;OK ; 
httpd-shed-0.4.0.3;OK ; 
http-link-header-1.0.3;OK ; 
http-media-0.7.1.1;OK ; 
http-reverse-proxy-0.4.5;OK ; 
http-streams-0.8.5.3;BuildFailure ; 
http-types-0.9.1;OK ; 
human-readable-duration-0.2.0.3;OK ; 
HUnit-1.6.0.0;OK ; 
HUnit-approx-1.1.1.1;RefactError ; #307
hunit-dejafu-0.7.0.2;OK ; 
hvect-0.4.0.0;OK ; 
hw-balancedparens-0.2.0.1;OK ; 
hw-bits-0.7.0.2;OK ; 
hw-conduit-0.2.0.3;OK ; 
hw-diagnostics-0.0.0.5;OK ; 
hweblib-0.6.3;BuildFailure ; 
hw-excess-0.2.0.0;OK ; 
hw-hedgehog-0.1.0.1;OK ; 
hw-hspec-hedgehog-0.1.0.0;OK ; 
hw-int-0.0.0.3;OK ; 
hw-json-0.6.0.0;OK ; 
hw-mquery-0.1.0.1;OK ; 
hworker-0.1.0.1;OK ; 
hw-parser-0.0.0.3;OK ; 
hw-prim-0.5.0.0;OK ; 
hw-rankselect-0.10.0.3;OK ; 
hw-rankselect-base-0.2.0.2;OK ; 
hw-string-parse-0.0.0.4;OK ; 
hw-succinct-0.1.0.1;OK ; 
hw-xml-0.1.0.1;OK ; 
hxt-9.3.1.16;OK ; 
hxt-charproperties-9.2.0.1;OK ; 
hxt-css-0.1.0.3;OK ; 
hxt-curl-9.1.1.1;BuildFailure ; 
hxt-expat-9.1.1;BuildFailure ; 
hxt-http-9.1.5.2;OK ; 
hxt-pickle-utils-0.1.0.3;OK ; 
hxt-regex-xmlschema-9.2.0.3;OK ; 
hxt-tagsoup-9.1.4;OK ; 
hxt-unicode-9.0.2.4;OK ; 
hybrid-vectors-0.2.1;OK ; 
hyphenation-0.7;RefactError ; #450
ical-0.0.1;OK ; 
iconv-0.4.1.3;BuildFailure ; 
identicon-0.2.2;OK ; 
ieee754-0.8.0;OK ; 
if-0.1.0.0;OK ; 
iff-0.0.6;OK ; 
ignore-0.1.1.0;BuildFailure ; 
ihs-0.1.0.1;OK ; 
ilist-0.3.1.0;OK ; 
imagesize-conduit-1.1;OK ; 
Imlib-0.1.2;BuildFailure ; 
immortal-0.2.2.1;OK ; 
include-file-0.1.0.3;RefactError ; #450
incremental-parser-0.2.5.2;OK ; 
indentation-core-0.0.0.1;OK ; 
indentation-parsec-0.0.0.1;OK ; 
indents-0.4.0.0;OK ; 
inflections-0.4.0.0;OK ; 
influxdb-1.2.2;OK ; 
ini-0.3.5;OK ; 
inline-c-0.6.0.5;OK ; 
inline-c-cpp-0.2.1.0;OK ; 
insert-ordered-containers-0.2.1.0;BuildFailure ; 
inspection-testing-0.1.1.2;RefactError ; #583
instance-control-0.1.2.0;OK ; 
integer-gmp-1.0.1.0;GetFailure ; 
integer-logarithms-1.0.2;OK ; 
integration-0.2.1;OK ; 
intern-0.9.1.4;OK ; 
intero-0.1.23;OK ; 
interpolate-0.1.1;OK ; 
interpolatedstring-perl6-1.0.0;RefactError ; #450
Interpolation-0.3.0;OK ; 
interpolation-0.1.0.2;OK ; 
IntervalMap-0.5.3.1;OK ; 
intervals-0.8.1;RefactError ; #450
intro-0.3.0.1;OK ; 
invariant-0.4.3;RefactError ; #453
invertible-0.2.0.2;OK ; 
io-choice-0.0.6;OK ; 
io-machine-0.2.0.0;OK ; 
io-manager-0.1.0.2;OK ; 
io-memoize-1.1.1.0;OK ; 
io-region-0.1.1;OK ; 
io-storage-0.3;OK ; 
io-streams-1.4.1.0;OK ; 
io-streams-haproxy-1.0.0.2;OK ; 
ip-1.1.0;BuildFailure ; 
ip6addr-0.5.3;OK ; 
iproute-1.7.1;OK ; 
IPv6Addr-1.0.1;OK ; 
IPv6DB-0.2.3;OK ; 
ipython-kernel-0.9.0.0;BuildFailure ; 
irc-0.6.1.0;OK ; 
irc-client-1.0.0.1;OK ; 
irc-conduit-0.2.2.4;OK ; 
irc-ctcp-0.1.3.0;OK ; 
irc-dcc-2.0.1;BuildFailure ; 
islink-0.1.0.0;OK ; 
iso3166-country-codes-0.20140203.8;BuildFailure ; 
iso639-0.1.0.3;OK ; 
iso8601-time-0.1.4;OK ; 
iterable-3.0;OK ; 
ixset-typed-0.3.1.1;OK ; 
ix-shapable-0.1.0;OK ; 
jack-0.7.1.1;BuildFailure ; 
jailbreak-cabal-1.3.2;OK ; 
javascript-extras-0.3.2.0;RefactError ; #311
jmacro-0.6.14;OK ; 
jmacro-rpc-0.3.2;OK ; 
jmacro-rpc-happstack-0.3.2;BuildFailure ; 
jmacro-rpc-snap-0.3;OK ; 
jni-0.4.0;BuildFailure ; 
jose-0.6.0.3;RefactError ; #304
jose-jwt-0.7.7;OK ; 
jsaddle-0.9.4.0;RefactError ; #307
jsaddle-dom-0.9.2.0;RefactError ; #307
js-flot-0.8.3;OK ; 
js-jquery-3.2.1;OK ; 
json-0.9.1;OK ; 
json-autotype-1.0.18;OK ; 
json-builder-0.3;OK ; 
json-rpc-generic-0.2.1.2;OK ; 
json-schema-0.7.4.1;OK ; 
JuicyPixels-3.2.9.1;OK ; 
JuicyPixels-extra-0.2.2;OK ; 
JuicyPixels-scale-dct-0.1.1.2;BuildFailure ; 
justified-containers-0.2.0.1;OK ; 
jwt-0.7.2;OK ; 
kan-extensions-5.0.2;OK ; 
katip-0.5.1.0;BuildFailure ; 
katip-elasticsearch-0.4.0.3;OK ; 
katydid-0.1.1.0;OK ; 
kawhi-0.3.0;BuildFailure ; 
kdt-0.2.4;OK ; 
keycode-0.2.2;OK ; 
keys-3.11;OK ; 
kmeans-0.1.3;OK ; 
koofr-client-1.0.0.3;OK ; 
kraken-0.1.0;OK ; 
l10n-0.1.0.1;RefactError ; #307
labels-0.3.3;RefactError ; #298
lackey-0.4.6;BuildFailure ; 
lame-0.1.1;BuildFailure ; 
language-c-0.6.1;RefactError ; #300
language-c-quote-0.12.1;RefactError ; #281
language-dockerfile-0.3.6.0;BuildFailure ; 
language-fortran-0.5.1;RefactError ; #300
language-glsl-0.2.1;OK ; 
language-haskell-extract-0.2.4;OK ; 
language-java-0.2.8;RefactError ; #300
language-javascript-0.6.0.10;RefactError ; #300
language-nix-2.1.0.1;OK ; 
language-puppet-1.3.12.1;BuildFailure ; 
largeword-1.2.5;OK ; 
latex-0.1.0.3;OK ; 
lattices-1.7;OK ; 
lazyio-0.1.0.4;OK ; 
lazysmallcheck-0.6;OK ; 
lca-0.3;OK ; 
leancheck-0.6.7;BuildFailure ; 
leapseconds-announced-2017.1.0.1;BuildFailure ; 
lens-4.15.4;RefactError ; #450
lens-accelerate-0.1.0.0;OK ; 
lens-action-0.2.2;RefactError ; #450
lens-aeson-1.0.2;RefactError ; #450
lens-datetime-0.3;BuildFailure ; 
lens-family-1.2.2;OK ; 
lens-family-core-1.2.2;OK ; 
lens-family-th-0.5.0.1;BuildFailure ; 
lens-labels-0.1.0.2;OK ; 
lens-regex-0.1.0;OK ; 
lens-simple-0.1.0.9;OK ; 
leveldb-haskell-0.6.5;BuildFailure ; 
lexer-applicative-2.1.0.1;OK ; 
libffi-0.1;BuildFailure ; 
libgit-0.3.1;OK ; 
libgraph-1.14;OK ; 
libinfluxdb-0.0.4;OK ; 
libmpd-0.9.0.7;BuildFailure ; 
liboath-hs-0.0.1.0;BuildFailure ; 
librato-0.2.0.1;OK ; 
libsystemd-journal-1.4.2;BuildFailure ; 
LibZip-1.0.1;BuildFailure ; 
licensor-0.2.1;OK ; 
lifted-async-0.9.3;OK ; 
lifted-base-0.2.3.11;BuildFailure ; 
lift-generics-0.1.1;OK ; 
line-4.0.1;OK ; 
linear-1.20.7;RefactError ; #450
linear-accelerate-0.5.0.1;RefactError ; #450
linked-list-with-iterator-0.1.1.0;BuildFailure ; 
linux-file-extents-0.2.0.0;BuildFailure ; 
linux-namespaces-0.1.2.0;BuildFailure ; 
List-0.6.2;OK ; 
ListLike-4.5.1;OK ; 
list-prompt-0.1.1.0;BuildFailure ; 
listsafe-0.1.0.1;OK ; 
list-t-1.0.0.1;RefactError ; #302
llvm-hs-5.1.0;BuildFailure ; 
llvm-hs-pure-5.1.0;OK ; 
lmdb-0.2.5;BuildFailure ; 
loch-th-0.2.1;OK ; 
log-base-0.7.4.0;OK ; 
logfloat-0.13.3.3;OK ; 
logger-thread-0.1.0.2;OK ; 
logging-effect-1.2.1;RefactError ; #307
logging-effect-extra-1.2.0;OK ; 
logging-effect-extra-file-1.1.1;OK ; 
logging-effect-extra-handler-1.1.0;BuildFailure ; 
logging-facade-0.3.0;OK ; 
logging-facade-syslog-1;BuildFailure ; 
logict-0.6.0.2;OK ; 
log-postgres-0.7.0.2;BuildFailure ; 
loop-0.3.0;OK ; 
lrucache-1.2.0.0;OK ; 
lrucaching-0.3.2;OK ; 
lucid-2.9.9;OK ; 
lxd-client-0.1.0.3;BuildFailure ; 
lxd-client-config-0.1.0.1;OK ; 
lzma-conduit-1.1.3.3;BuildFailure ; 
machines-0.6.3;RefactError ; #450
machines-binary-0.3.0.3;OK ; 
machines-directory-0.2.1.0;OK ; 
machines-io-0.2.0.13;OK ; 
magicbane-0.1.3;BuildFailure ; 
mainland-pretty-0.6.1;OK ; 
makefile-1.1.0.0;BuildFailure ; 
mallard-0.6.1.1;BuildFailure ; 
managed-1.0.5;OK ; 
mandrill-0.5.3.2;OK ; 
markdown-0.1.16;OK ; 
markdown-unlit-0.4.0;OK ; 
markov-chain-0.0.3.4;OK ; 
markup-4.0.3;OK ; 
marvin-0.2.5;BuildFailure ; 
marvin-interpolate-1.1.2;OK ; 
mathexpr-0.3.0.0;OK ; 
math-functions-0.2.1.0;OK ; 
matplotlib-0.6.0;OK ; 
matrices-0.4.5;OK ; 
matrix-0.3.5.0;OK ; 
matrix-market-attoparsec-0.1.0.8;BuildFailure ; 
maximal-cliques-0.1.1;OK ; 
mbox-0.3.4;OK ; 
mbox-utility-0.0.1;OK ; 
mbtiles-0.6.0.0;OK ; 
mcmc-types-1.0.3;OK ; 
median-stream-0.7.0.0;OK ; 
med-module-0.1.1;OK ; 
megaparsec-6.2.0;RefactError ; #302
mega-sdist-0.3.0.2;OK ; 
memory-0.14.8;RefactError ; #361
MemoTrie-0.6.8;OK ; 
mercury-api-0.1.0.1;RefactError ; #300
mersenne-random-pure64-0.2.2.0;RefactError ; #300
messagepack-0.5.4;OK ; 
messagepack-rpc-0.5.1;OK ; 
metrics-0.4.1.1;OK ; 
MFlow-0.4.6.0;OK ; 
microformats2-parser-1.0.1.7;BuildFailure ; 
microlens-0.4.8.1;RefactError ; #307
microlens-aeson-2.2.0.2;OK ; 
microlens-contra-0.1.0.1;OK ; 
microlens-ghc-0.4.8.0;OK ; 
microlens-mtl-0.1.11.0;OK ; 
microlens-platform-0.3.9.0;OK ; 
microlens-th-0.4.1.1;OK ; 
microspec-0.1.0.0;OK ; 
microstache-1.0.1.1;OK ; 
midi-0.2.2.1;OK ; 
mighty-metropolis-1.2.0;OK ; 
milena-0.5.2.0;OK ; 
mime-mail-0.4.14;OK ; 
mime-mail-ses-0.4.0.0;OK ; 
mime-types-0.1.0.7;OK ; 
minimorph-0.1.6.1;OK ; 
miniutter-0.4.6.0;OK ; 
mintty-0.1.1;OK ; 
miso-0.9.0.0;OK ; 
missing-foreign-0.1.1;OK ; 
MissingH-1.4.0.1;BuildFailure ; 
mixed-types-num-0.3.1.3;WrongCodeError ; #500
mltool-0.1.0.2;BuildFailure ; 
mmap-0.5.9;OK ; 
mmorph-1.1.0;OK ; 
mnist-idx-0.1.2.8;OK ; 
mockery-0.3.5;OK ; 
model-0.4.2;BuildFailure ; 
modern-uri-0.1.1.0;OK ; 
modify-fasta-0.8.2.3;OK ; 
moesocks-1.0.0.42;BuildFailure ; 
mole-0.0.6;BuildFailure ; 
monad-control-1.0.2.2;OK ; 
monad-control-aligned-0.0.1;OK ; 
monad-coroutine-0.9.0.3;OK ; 
monadcryptorandom-0.7.1;OK ; 
monad-extras-0.6.0;OK ; 
monad-http-0.1.0.0;OK ; 
monadic-arrays-0.2.2;OK ; 
monad-journal-0.8.0;OK ; 
monadloc-0.7.1;OK ; 
monad-logger-0.3.25.1;RefactError ; #307
monad-logger-json-0.1.0.0;OK ; 
monad-logger-prefix-0.1.6;OK ; 
monad-logger-syslog-0.1.4.0;BuildFailure ; 
monad-loops-0.4.3;OK ; 
monad-memo-0.4.1;BuildFailure ; 
monad-metrics-0.2.0.0;OK ; 
monad-mock-0.2.0.0;BuildFailure ; 
monadoid-0.0.2;OK ; 
monad-par-0.3.4.8;RefactError ; #302
monad-parallel-0.7.2.2;OK ; 
monad-par-extras-0.3.3;OK ; 
monad-peel-0.2.1.2;OK ; 
monadplus-1.4.2;OK ; 
monad-products-4.0.1;OK ; 
MonadRandom-0.5.1;OK ; 
monad-recorder-0.1.0;BuildFailure ; 
monad-skeleton-0.1.5;OK ; 
monad-st-0.2.4.1;OK ; 
monads-tf-0.1.0.3;OK ; 
monad-time-0.2;OK ; 
monad-unlift-0.2.0;OK ; 
monad-unlift-ref-0.2.0;OK ; 
mongoDB-2.3.0;OK ; 
monoidal-containers-0.3.0.2;OK ; 
monoid-extras-0.4.2;OK ; 
monoid-subclasses-0.4.4;OK ; 
monoid-transformer-0.0.3;OK ; 
mono-traversable-1.0.4.0;OK ; 
mono-traversable-instances-0.1.0.0;BuildFailure ; 
morte-1.6.11;RefactError ; #300
mountpoints-1.0.2;RefactError ; #300
mstate-0.2.7;OK ; 
mtl-2.2.1;OK ; 
mtl-compat-0.2.1.3;OK ; 
mtl-prelude-2.0.3.1;OK ; 
multiarg-0.30.0.10;OK ; 
multimap-1.2.1;OK ; 
multipart-0.1.2;OK ; 
multiset-0.3.3;OK ; 
multistate-0.7.1.2;OK ; 
murmur-hash-0.1.0.9;OK ; 
MusicBrainz-0.3.1;OK ; 
mustache-2.2.3;OK ; 
mutable-containers-0.3.3;OK ; 
mwc-probability-1.3.0;OK ; 
mwc-random-0.13.6.0;BuildFailure ; 
mwc-random-accelerate-0.1.0.0;OK ; 
mysql-0.1.4;BuildFailure ; 
mysql-haskell-0.8.3.0;OK ; 
mysql-haskell-openssl-0.8.3.0;BuildFailure ; 
mysql-simple-0.4.4;BuildFailure ; 
nagios-check-0.3.2;OK ; 
nakadi-client-0.3.0.0;RefactError ; #311
names-th-0.2.0.3;OK ; 
nano-erl-0.1.0.1;OK ; 
nanospec-0.2.1;OK ; 
naqsha-0.2.0.1;OK ; 
nats-1.1.1;OK ; 
natural-transformation-0.4;OK ; 
ndjson-conduit-0.1.0.5;OK ; 
neat-interpolation-0.3.2.1;RefactError ; #302
netpbm-1.0.2;OK ; 
nettle-0.2.0;BuildFailure ; 
netwire-5.0.2;OK ; 
netwire-input-0.0.6;OK ; 
network-2.6.3.2;RefactError ; #281
network-anonymous-i2p-0.10.0;OK ; 
network-anonymous-tor-0.11.0;WrongCodeError ; #305
network-attoparsec-0.12.2;OK ; 
network-carbon-1.0.10;OK ; 
network-conduit-tls-1.2.2;OK ; 
network-house-0.1.0.2;OK ; 
network-info-0.2.0.8;RefactError ; #300
network-ip-0.3.0.2;OK ; 
network-msgpack-rpc-0.0.3;OK ; 
network-multicast-0.2.0;RefactError ; #300
Network-NineP-0.4.1;BuildFailure ; 
network-simple-0.4.0.5;OK ; 
network-transport-0.5.2;OK ; 
network-transport-composed-0.2.1;OK ; 
network-transport-inmemory-0.5.2;BuildFailure ; 
network-transport-tcp-0.6.0;OK ; 
network-transport-tests-0.2.4.2;OK ; 
network-uri-2.6.1.0;OK ; 
newtype-0.2;OK ; 
newtype-generics-0.5.1;OK ; 
next-ref-0.1.0.2;BuildFailure ; 
nfc-0.1.0;BuildFailure ; 
nicify-lib-1.0.1;OK ; 
NineP-0.0.2.1;RefactError ; #497
nix-paths-1.0.0.1;BuildFailure ; 
NoHoed-0.1.1;OK ; 
nonce-1.0.4;OK ; 
nondeterminism-1.4;OK ; 
non-empty-0.3;OK ; 
non-empty-sequence-0.2.0.2;OK ; 
non-negative-0.1.1.2;OK ; 
normaldistribution-1.1.0.3;OK ; 
normalization-insensitive-2.0.1;OK ; 
nsis-0.3.1;OK ; 
n-tuple-0.0.1.1;OK ; 
numbers-3000.2.0.1;OK ; 
numeric-extras-0.1;OK ; 
numeric-prelude-0.4.2;WrongCodeError ; #500
numhask-0.1.2;BuildFailure ; 
numhask-range-0.1.1;BuildFailure ; 
NumInstances-1.4;OK ; 
numtype-dk-0.5.0.1;OK ; 
nvim-hs-0.2.4;BuildFailure ; 
nvim-hs-contrib-0.2.0;BuildFailure ; 
nvim-hs-ghcid-0.2.0;BuildFailure ; 
nvvm-0.8.0.1;BuildFailure ; 
objective-1.1.1;OK ; 
ObjectName-1.1.0.1;OK ; 
oeis-0.3.9;RefactError ; #450
ofx-0.4.2.0;OK ; 
old-locale-1.0.0.7;OK ; 
old-time-1.1.0.3;RefactError ; #300
once-0.2;OK ; 
one-liner-0.9.1;OK ; 
OneTuple-0.2.1;OK ; 
online-0.2.0;BuildFailure ; 
Only-0.1;OK ; 
oo-prototypes-0.1.0.0;OK ; 
opaleye-0.6.0.0;BuildFailure ; 
OpenAL-1.7.0.4;BuildFailure ; 
open-browser-0.2.1.0;OK ; 
openexr-write-0.1.0.1;BuildFailure ; 
OpenGL-3.0.2.0;OK ; 
OpenGLRaw-3.2.5.0;RefactError ; #299
openpgp-asciiarmor-0.1;OK ; 
opensource-0.1.0.0;OK ; 
openssl-streams-1.2.1.3;BuildFailure ; 
open-witness-0.4.0.1;OK ; 
operational-0.2.3.5;OK ; 
operational-class-0.3.0.0;OK ; 
opml-conduit-0.6.0.3;OK ; 
optional-args-1.0.1;OK ; 
options-1.2.1.1;BuildFailure ; 
optparse-applicative-0.14.0.0;OK ; 
optparse-generic-1.2.3;OK ; 
optparse-simple-0.0.4;OK ; 
optparse-text-0.1.1.0;BuildFailure ; 
package-description-remote-0.2.0.0;BuildFailure ; 
packdeps-0.4.4;OK ; 
pager-0.1.1.0;BuildFailure ; 
pagerduty-0.0.8;OK ; 
pagination-0.2.1;OK ; 
palette-0.1.0.5;OK ; 
pandoc-2.0.2;BuildFailure ; 
pandoc-citeproc-0.12.1;BuildFailure ; 
pandoc-types-1.17.3;OK ; 
papillon-0.1.0.5;OK ; 
parallel-3.2.1.1;OK ; 
parallel-io-0.3.3;OK ; 
parseargs-0.2.0.8;OK ; 
parsec-3.1.11;BuildFailure ; 
parsec-numeric-0.1.0.0;OK ; 
ParsecTools-0.0.2.0;OK ; 
parser-combinators-0.2.0;OK ; 
parsers-0.12.7;RefactError ; #450
partial-handler-1.0.2;OK ; 
partial-isomorphisms-0.2.2.1;OK ; 
partial-order-0.1.2.1;BuildFailure ; 
partial-semigroup-0.3.0.2;OK ; 
path-0.6.1;BuildFailure ; 
path-extra-0.0.6;OK ; 
path-io-1.3.3;OK ; 
path-pieces-0.2.1;OK ; 
pathtype-0.8;BuildFailure ; 
pathwalk-0.3.1.2;OK ; 
patience-0.1.1;OK ; 
pattern-arrows-0.0.2;OK ; 
pcf-font-0.2.2.0;BuildFailure ; 
pcf-font-embed-0.1.1.0;BuildFailure ; 
pcre-heavy-1.0.0.2;BuildFailure ; 
pcre-light-0.4.0.4;BuildFailure ; 
pcre-utils-0.1.8.1.1;OK ; 
pdfinfo-1.5.4;OK ; 
pdf-toolbox-content-0.0.5.1;OK ; 
pdf-toolbox-core-0.0.4.1;OK ; 
pdf-toolbox-document-0.0.7.1;OK ; 
pell-0.1.1.0;BuildFailure ; 
pem-0.2.2;OK ; 
perf-0.3.0;OK ; 
persistable-record-0.6.0.0;OK ; 
persistable-types-HDBC-pg-0.0.1.5;BuildFailure ; 
persistent-2.7.1;OK ; 
persistent-mongoDB-2.6.0;OK ; 
persistent-mysql-2.6.2.1;BuildFailure ; 
persistent-mysql-haskell-0.3.5;OK ; 
persistent-postgresql-2.6.2;BuildFailure ; 
persistent-refs-0.4;OK ; 
persistent-sqlite-2.6.3;OK ; 
persistent-template-2.5.3;OK ; 
pgp-wordlist-0.1.0.2;RefactError ; #303
pg-transact-0.1.0.1;BuildFailure ; 
phantom-state-0.2.1.2;OK ; 
picedit-0.2.3.0;BuildFailure ; 
picoparsec-0.1.2.3;BuildFailure ; 
picosat-0.1.4;BuildFailure ; 
pid1-0.1.2.0;BuildFailure ; 
pinboard-0.9.12.6;OK ; 
pinch-0.3.2.0;OK ; 
pipes-4.3.6;BuildFailure ; 
pipes-aeson-0.4.1.8;OK ; 
pipes-attoparsec-0.5.1.5;OK ; 
pipes-bytestring-2.1.6;OK ; 
pipes-category-0.3.0.0;OK ; 
pipes-concurrency-2.0.8;OK ; 
pipes-csv-1.4.3;OK ; 
pipes-extras-1.0.12;OK ; 
pipes-fastx-0.3.0.0;OK ; 
pipes-fluid-0.6.0.0;OK ; 
pipes-group-1.0.8;OK ; 
pipes-misc-0.4.0.1;OK ; 
pipes-mongodb-0.1.0.0;OK ; 
pipes-network-0.6.4.1;OK ; 
pipes-parse-3.0.8;OK ; 
pipes-safe-2.2.5;OK ; 
pipes-text-0.0.2.5;OK ; 
pipes-wai-3.2.0;OK ; 
pixelated-avatar-generator-0.1.3;BuildFailure ; 
pkcs10-0.2.0.0;BuildFailure ; 
placeholders-0.1;OK ; 
plan-b-0.2.1;OK ; 
pointed-5;OK ; 
pointedlist-0.6.1;OK ; 
pointful-1.0.9;OK ; 
pointless-fun-1.1.0.6;OK ; 
poll-0.0;BuildFailure ; 
poly-arity-0.1.0;OK ; 
polynomials-bernstein-1.1.2;WrongCodeError ; #305
polyparse-1.12;OK ; 
pooled-io-0.0.2.1;OK ; 
postgresql-binary-0.12.1;BuildFailure ; 
postgresql-libpq-0.9.3.1;BuildFailure ; 
postgresql-schema-0.1.13;BuildFailure ; 
postgresql-simple-0.5.3.0;BuildFailure ; 
postgresql-simple-migration-0.1.11.0;BuildFailure ; 
postgresql-simple-queue-0.5.1.1;BuildFailure ; 
postgresql-simple-url-0.2.0.0;BuildFailure ; 
postgresql-transactional-1.1.1;BuildFailure ; 
post-mess-age-0.2.1.0;OK ; 
pqueue-1.3.2.3;OK ; 
pred-set-0.0.1;OK ; 
pred-trie-0.5.1.2;OK ; 
prefix-units-0.2.0;OK ; 
prelude-compat-0.0.0.1;OK ; 
prelude-extras-0.4.0.3;OK ; 
prelude-safeenum-0.1.1.2;OK ; 
preprocessor-tools-1.0.1;OK ; 
present-4.1.0;OK ; 
pretty-1.1.3.3;BuildFailure ; 
prettyclass-1.0.0.0;OK ; 
pretty-class-1.0.1.1;OK ; 
pretty-hex-1.0;OK ; 
prettyprinter-1.1.1;RefactError ; #281
prettyprinter-ansi-terminal-1.1.1.1;BuildFailure ; 
prettyprinter-compat-annotated-wl-pprint-1;BuildFailure ; 
prettyprinter-compat-ansi-wl-pprint-1.0.1;BuildFailure ; 
prettyprinter-compat-wl-pprint-1.0.0.1;BuildFailure ; 
pretty-show-1.6.13;RefactError ; #300
pretty-simple-2.0.1.0;OK ; 
pretty-types-0.2.3.1;BuildFailure ; 
prim-array-0.2.1;OK ; 
primes-0.2.1.0;OK ; 
primitive-0.6.2.0;OK ; 
printcess-0.1.0.3;BuildFailure ; 
probability-0.2.5.1;OK ; 
process-1.6.1.0;RefactError ; #300
process-extras-0.7.2;OK ; 
product-isomorphic-0.0.3.1;OK ; 
product-profunctors-0.8.0.3;OK ; 
profiterole-0.1;OK ; 
profiteur-0.4.3.0;OK ; 
profunctor-extras-4.0;OK ; 
profunctors-5.2.1;OK ; 
projectroot-0.2.0.1;BuildFailure ; 
project-template-0.2.0;OK ; 
prometheus-client-0.2.0;OK ; 
prometheus-metrics-ghc-0.2.0;OK ; 
promises-0.3;OK ; 
prompt-0.1.1.2;OK ; 
protobuf-0.2.1.1;BuildFailure ; 
protobuf-simple-0.1.0.4;OK ; 
protocol-buffers-2.4.5;OK ; 
protocol-buffers-descriptor-2.4.5;BuildFailure ; 
proto-lens-0.2.2.0;OK ; 
proto-lens-arbitrary-0.1.1.1;OK ; 
proto-lens-combinators-0.1.0.8;BuildFailure ; 
proto-lens-descriptors-0.2.2.0;OK ; 
proto-lens-optparse-0.1.0.4;OK ; 
proto-lens-protobuf-types-0.2.2.0;BuildFailure ; 
proto-lens-protoc-0.2.2.3;OK ; 
protolude-0.2;RefactError ; #307
proxied-0.3;OK ; 
psql-helpers-0.1.0.0;BuildFailure ; 
PSQueue-1.1;OK ; 
psqueues-0.2.4.0;OK ; 
pthread-0.2.0;BuildFailure ; 
publicsuffix-0.20170802;OK ; 
pure-io-0.2.1;OK ; 
pureMD5-2.1.3;RefactError ; #304
purescript-bridge-0.11.1.1;OK ; 
pwstore-fast-2.4.4;OK ; 
qchas-1.0.1.0;BuildFailure ; 
qm-interpolated-string-0.2.1.0;RefactError ; #564
QuasiText-0.1.2.6;OK ; 
questioner-0.1.1.0;BuildFailure ; 
quickbench-1.0;BuildFailure ; 
QuickCheck-2.10.1;OK ; 
quickcheck-arbitrary-adt-0.2.0.0;BuildFailure ; 
quickcheck-assertions-0.3.0;OK ; 
quickcheck-classes-0.1;OK ; 
quickcheck-combinators-0.0.2;OK ; 
quickcheck-instances-0.3.16;OK ; 
quickcheck-io-0.2.0;OK ; 
quickcheck-properties-0.1;OK ; 
quickcheck-simple-0.1.0.2;OK ; 
quickcheck-special-0.1.0.6;OK ; 
quickcheck-text-0.1.2.1;OK ; 
quickcheck-unicode-1.0.1.0;OK ; 
raaz-0.2.0;RefactError ; #300
rainbow-0.28.0.4;OK ; 
rainbox-0.18.0.10;OK ; 
rakuten-0.1.0.3;RefactError ; #298
ramus-0.1.2;BuildFailure ; 
random-1.1;OK ; 
random-shuffle-0.0.4;OK ; 
random-tree-0.6.0.5;OK ; 
range-0.1.2.0;OK ; 
range-set-list-0.1.2.0;OK ; 
rank1dynamic-0.4.0;OK ; 
Rasterific-0.7.2.1;OK ; 
ratel-0.3.7;BuildFailure ; 
ratel-wai-0.3.1;BuildFailure ; 
rattletrap-3.1.0;BuildFailure ; 
rawfilepath-0.2.4;BuildFailure ; 
rawstring-qm-0.2.3.0;OK ; 
raw-strings-qq-1.1;RefactError ; #341
rdf-0.1.0.2;OK ; 
rdtsc-1.3.0.1;OK ; 
reactive-banana-1.1.0.1;OK ; 
readable-0.3.1;OK ; 
ReadArgs-1.2.3;OK ; 
read-editor-0.1.0.2;OK ; 
read-env-var-1.0.0.0;OK ; 
readline-1.0.3.0;BuildFailure ; 
rebase-1.1.1;OK ; 
recursion-schemes-5.0.2;RefactError ; #453
redis-io-0.7.0;BuildFailure ; 
redis-resp-0.4.0;OK ; 
reducers-3.12.2;OK ; 
refact-0.3.0.2;OK ; 
references-0.3.3.0;OK ; 
ref-fd-0.4.0.1;OK ; 
refined-0.1.2.1;OK ; 
reflection-2.1.2;OK ; 
reform-0.2.7.1;OK ; 
reform-blaze-0.2.4.3;OK ; 
reform-hamlet-0.0.5.3;OK ; 
reform-happstack-0.2.5.2;BuildFailure ; 
reform-hsp-0.2.7.1;OK ; 
RefSerialize-0.4.0;OK ; 
ref-tf-0.4.0.1;OK ; 
regex-applicative-0.3.3;OK ; 
regex-applicative-text-0.1.0.1;OK ; 
regex-base-0.93.2;OK ; 
regex-compat-0.95.1;OK ; 
regex-compat-tdfa-0.95.1.4;OK ; 
regex-pcre-0.94.4;BuildFailure ; 
regex-pcre-builtin-0.94.4.8.8.35;BuildFailure ; 
regex-pcre-text-0.94.0.1;OK ; 
regex-posix-0.95.2;RefactError ; #300
regex-tdfa-1.2.2;OK ; 
regex-tdfa-text-1.0.0.3;OK ; 
reinterpret-cast-0.1.0;OK ; 
relational-query-0.10.0.0;OK ; 
relational-query-HDBC-0.6.5.0;OK ; 
relational-record-0.2.0.0;OK ; 
relational-schemas-0.1.5.0;OK ; 
rematch-0.2.0.0;BuildFailure ; 
renderable-0.2.0.1;OK ; 
repa-3.4.1.3;OK ; 
repa-algorithms-3.4.1.2;OK ; 
repa-io-3.4.1.1;OK ; 
req-0.4.0;OK ; 
req-conduit-0.2.1;OK ; 
reroute-0.4.1.0;OK ; 
resource-pool-0.2.3.2;OK ; 
resourcet-1.1.9;OK ; 
rest-client-0.5.1.1;OK ; 
rest-core-0.39;OK ; 
rest-gen-0.20.0.1;OK ; 
rest-happstack-0.3.1.1;BuildFailure ; 
rest-snap-0.3.0.0;OK ; 
rest-stringmap-0.2.0.6;OK ; 
rest-types-1.14.1.1;OK ; 
rest-wai-0.2.0.1;OK ; 
result-0.2.6.0;OK ; 
rethinkdb-client-driver-0.0.25;OK ; 
retry-0.7.4.3;OK ; 
rev-state-0.1.2;OK ; 
rfc5051-0.1.0.3;OK ; 
RNAlien-1.3.7;OK ; 
rng-utils-0.3.0;OK ; 
roles-0.2.0.0;RefactError ; #450
rose-trees-0.0.4.4;OK ; 
rot13-0.2.0.1;OK ; 
RSA-2.3.0;OK ; 
rts-1.0;GetFailure ; 
runmemo-1.0.0.1;OK ; 
s3-signer-0.3.0.0;OK ; 
safe-0.3.15;RefactError ; #307
safecopy-0.9.3.3;OK ; 
safe-exceptions-0.1.6.0;RefactError ; #307
safe-exceptions-checked-0.1.0;OK ; 
safeio-0.0.4.0;BuildFailure ; 
SafeSemaphore-0.10.1;WrongCodeError ; #305
sample-frame-0.0.3;OK ; 
sample-frame-np-0.0.4.1;OK ; 
sampling-0.3.2;OK ; 
sandi-0.4.1;OK ; 
sandman-0.2.0.1;OK ; 
say-0.1.0.0;OK ; 
sbp-2.3.0;OK ; 
sbv-7.4;BuildFailure ; 
scalendar-1.2.0;OK ; 
SCalendar-1.1.0;OK ; 
scalpel-0.5.1;BuildFailure ; 
scalpel-core-0.5.1;OK ; 
scanner-0.2;OK ; 
scientific-0.3.5.2;OK ; 
scotty-0.11.0;OK ; 
scrypt-0.5.0;OK ; 
sdl2-2.3.0;BuildFailure ; 
sdl2-gfx-0.2;BuildFailure ; 
sdl2-image-2.0.0;BuildFailure ; 
sdl2-mixer-0.1;BuildFailure ; 
sdl2-ttf-2.0.1;BuildFailure ; 
search-algorithms-0.2.0;OK ; 
securemem-0.1.9;OK ; 
SegmentTree-0.3;OK ; 
selda-0.1.11.1;OK ; 
selda-postgresql-0.1.7.0;BuildFailure ; 
selda-sqlite-0.1.6.0;OK ; 
semigroupoid-extras-5;OK ; 
semigroupoids-5.2.1;RefactError ; #450
semigroups-0.18.3;OK ; 
semiring-simple-1.0.0.1;BuildFailure ; 
semver-0.3.3.1;OK ; 
sendfile-0.7.9;RefactError ; #300
sensu-run-0.4.0.2;RefactError ; #311
seqalign-0.2.0.4;OK ; 
seqloc-0.6.1.1;OK ; 
serf-0.1.1.0;OK ; 
servant-0.11;RefactError ; #450
servant-auth-cookie-0.5.0.5;OK ; 
servant-blaze-0.7.1;RefactError ; #281
servant-cassava-0.9;OK ; 
servant-checked-exceptions-0.4.1.0;BuildFailure ; 
servant-client-0.11;RefactError ; #281
servant-docs-0.11;RefactError ; #281
servant-elm-0.4.0.1;OK ; 
servant-foreign-0.10.1;RefactError ; #281
servant-js-0.9.3.1;BuildFailure ; 
servant-JuicyPixels-0.3.0.3;OK ; 
servant-kotlin-0.1.0.1;OK ; 
servant-lucid-0.7.1;RefactError ; #281
servant-mock-0.8.3;BuildFailure ; 
servant-pandoc-0.4.1.4;OK ; 
servant-purescript-0.9.0.1;OK ; 
servant-rawm-0.2.0.2;BuildFailure ; 
servant-server-0.11.0.1;BuildFailure ; 
servant-static-th-0.1.0.6;OK ; 
servant-subscriber-0.6.0.1;OK ; 
servant-swagger-1.1.4;RefactError ; #450
servant-swagger-ui-0.2.4.3.4.0;OK ; 
servant-websockets-1.0.0;OK ; 
servant-yaml-0.1.0.0;OK ; 
serversession-1.0.1;OK ; 
serversession-backend-persistent-1.0.4;BuildFailure ; 
serversession-backend-redis-1.0.2;BuildFailure ; 
serversession-frontend-wai-1.0;OK ; 
serversession-frontend-yesod-1.0;BuildFailure ; 
servius-1.2.0.3;OK ; 
ses-html-0.4.0.0;BuildFailure ; 
set-cover-0.0.8;OK ; 
setenv-0.1.1.3;OK ; 
setlocale-1.0.0.5;RefactError ; #300
set-monad-0.2.0.0;OK ; 
sets-0.0.5.2;OK ; 
SHA-1.6.4.2;BuildFailure ; 
shake-0.16;OK ; 
shake-language-c-0.11.0;OK ; 
shakespeare-2.0.14;OK ; 
ShellCheck-0.4.6;RefactError ; #450
shell-conduit-4.6.1;BuildFailure ; 
shell-escape-0.2.0;OK ; 
shelly-1.6.8.4;OK ; 
shikensu-0.3.7;OK ; 
shortcut-links-0.4.2.0;OK ; 
should-not-typecheck-2.1.0;BuildFailure ; 
show-prettyprint-0.2;OK ; 
signal-0.1.0.4;OK ; 
silently-1.2.5;OK ; 
simple-0.11.2;OK ; 
simple-log-0.9.3;RefactError ; #307
simple-reflect-0.3.2;OK ; 
simple-sendfile-0.2.25;BuildFailure ; 
simple-session-0.10.1.1;OK ; 
simple-templates-0.8.0.1;OK ; 
singleton-bool-0.1.2.0;OK ; 
singleton-nats-0.4.0.3;OK ; 
singletons-2.3.1;BuildFailure ; 
siphash-1.0.3;OK ; 
skein-1.0.9.4;RefactError ; #300
skeletons-0.4.0;OK ; 
skylighting-0.4.3.2;OK ; 
slack-web-0.2.0.1;OK ; 
slave-thread-1.0.2;RefactError ; #302
slug-0.1.7;OK ; 
smallcheck-1.1.2;OK ; 
smoothie-0.4.2.7;OK ; 
smtp-mail-0.1.4.6;OK ; 
snap-blaze-0.2.1.5;OK ; 
snap-core-1.0.3.1;OK ; 
snap-server-1.0.3.3;BuildFailure ; 
snowflake-0.1.1.1;OK ; 
snowtify-0.1.0.3;BuildFailure ; 
soap-0.2.3.5;BuildFailure ; 
soap-openssl-0.1.0.2;BuildFailure ; 
soap-tls-0.1.1.2;BuildFailure ; 
socket-0.8.0.1;RefactError ; #300
socket-activation-0.1.0.2;BuildFailure ; 
socks-0.5.5;OK ; 
sort-1.0.0.0;OK ; 
sorted-list-0.2.0.0;OK ; 
sourcemap-0.1.6;BuildFailure ; 
sox-0.2.2.7;OK ; 
soxlib-0.0.3;BuildFailure ; 
sparse-linear-algebra-0.2.9.8;RefactError ; #311
spdx-0.2.2.0;OK ; 
special-values-0.1.0.0;OK ; 
speculate-0.3.0;OK ; 
speculation-1.5.0.3;OK ; 
speedy-slice-0.3.0;OK ; 
sphinx-0.6.0.2;BuildFailure ; 
Spintax-0.3.2;OK ; 
splice-0.6.1.1;RefactError ; #300
split-0.2.3.2;OK ; 
splitmix-0;OK ; 
Spock-0.12.0.0;OK ; 
Spock-api-0.12.0.0;OK ; 
Spock-api-server-0.12.0.0;OK ; 
Spock-core-0.12.0.0;OK ; 
Spock-lucid-0.4.0.1;OK ; 
Spock-worker-0.3.1.0;RefactError ; #302
spreadsheet-0.1.3.5;OK ; 
sqlite-simple-0.4.14.0;OK ; 
sqlite-simple-errors-0.6.0.0;OK ; 
sql-words-0.1.5.1;OK ; 
squeal-postgresql-0.1.1.4;BuildFailure ; 
srcloc-0.5.1.1;OK ; 
stache-1.2.1;OK ; 
stackage2nix-0.3.0;BuildFailure ; 
stackage-curator-0.15.1.0;OK ; 
stack-type-0.1.0.0;OK ; 
state-codes-0.1.3;OK ; 
stateref-0.3;OK ; 
statestack-0.2.0.5;OK ; 
StateVar-1.1.0.4;OK ; 
stateWriter-0.2.9;OK ; 
statistics-0.14.0.2;OK ; 
stm-2.4.4.1;OK ; 
stm-chans-3.0.0.4;RefactError ; #450
stm-conduit-3.0.0;OK ; 
stm-containers-0.2.16;BuildFailure ; 
stm-delay-0.1.1.1;OK ; 
stm-extras-0.1.0.3;OK ; 
STMonadTrans-0.4.3;OK ; 
stm-split-0.0.2;OK ; 
stm-stats-0.2.0.0;OK ; 
stopwatch-0.1.0.4;OK ; 
storable-complex-0.2.2;OK ; 
storable-endian-0.2.6;OK ; 
storable-record-0.0.3.1;OK ; 
storable-tuple-0.0.3.3;OK ; 
storablevector-0.2.12.1;OK ; 
store-0.4.3.2;BuildFailure ; 
store-core-0.4.1;OK ; 
Strafunski-StrategyLib-5.0.0.10;BuildFailure ; 
stratosphere-0.11.0;BuildFailure ; 
Stream-0.4.7.2;OK ; 
streaming-commons-0.1.18;RefactError ; #281
streamproc-1.6.2;OK ; 
streams-3.3;OK ; 
strict-0.3.2;RefactError ; #307
strict-base-types-0.5.0;OK ; 
strict-concurrency-0.2.4.2;OK ; 
strict-types-0.1.2;OK ; 
stringable-0.1.3;OK ; 
stringbuilder-0.5.0;OK ; 
string-class-0.1.6.5;OK ; 
string-combinators-0.6.0.5;OK ; 
string-conv-0.1.2;OK ; 
string-conversions-0.4.0.1;OK ; 
string-qq-0.0.2;RefactError ; #450
stringsearch-0.3.6.6;OK ; 
string-transform-0.1.0;OK ; 
stripe-core-2.2.3;OK ; 
stripe-haskell-2.2.3;BuildFailure ; 
stripe-http-streams-2.2.3;BuildFailure ; 
stripe-tests-2.2.3;OK ; 
strive-4.0.1;BuildFailure ; 
structured-haskell-mode-1.1.0;OK ; 
stylish-haskell-0.8.1.0;OK ; 
sum-type-boilerplate-0.1.1;OK ; 
sundown-0.6;RefactError ; #300
superbuffer-0.3.1.1;BuildFailure ; 
svg-builder-0.1.0.2;OK ; 
SVGFonts-1.6.0.3;OK ; 
swagger-0.3.0;OK ; 
swagger2-2.1.6;RefactError ; #450
swagger-petstore-0.0.1.6;OK ; 
swish-0.9.1.10;BuildFailure ; 
syb-0.7;RefactError ; #307
symbol-0.2.4;OK ; 
symengine-0.1.2.0;BuildFailure ; 
sysinfo-0.1.1;RefactError ; #300
system-argv0-0.1.1;OK ; 
system-fileio-0.3.16.3;BuildFailure ; 
system-filepath-0.4.13.4;BuildFailure ; 
system-posix-redirect-1.1.0.1;BuildFailure ; 
tabular-0.2.2.7;OK ; 
tagchup-0.4.1;OK ; 
tagged-0.8.5;OK ; 
tagged-binary-0.2.0.1;OK ; 
tagged-identity-0.1.2;OK ; 
tagsoup-0.14.1;OK ; 
tagstream-conduit-0.5.5.3;OK ; 
tar-0.5.0.3;BuildFailure ; 
tar-conduit-0.1.1;OK ; 
tardis-0.4.1.0;OK ; 
tasty-0.11.3;RefactError ; #307
tasty-ant-xml-1.1.0;OK ; 
tasty-auto-0.2.0.0;BuildFailure ; 
tasty-dejafu-0.7.0.3;RefactError ; #566
tasty-discover-4.1.1;BuildFailure ; 
tasty-expected-failure-0.11.0.4;OK ; 
tasty-fail-fast-0.0.3;OK ; 
tasty-golden-2.3.1.1;RefactError ; #303
tasty-hedgehog-0.1.0.1;OK ; 
tasty-hspec-1.1.3.2;OK ; 
tasty-html-0.4.1.1;OK ; 
tasty-hunit-0.9.2;OK ; 
tasty-kat-0.0.3;OK ; 
tasty-program-1.0.5;OK ; 
tasty-quickcheck-0.9.1;BuildFailure ; 
tasty-rerun-1.1.7;OK ; 
tasty-silver-3.1.10;RefactError ; #307
tasty-smallcheck-0.8.1;OK ; 
tasty-stats-0.2.0.3;OK ; 
tasty-tap-0.0.4;OK ; 
tasty-th-0.1.7;OK ; 
Taxonomy-1.0.3;OK ; 
TCache-0.12.1;OK ; 
tce-conf-1.3;BuildFailure ; 
tcp-streams-1.0.1.0;OK ; 
tcp-streams-openssl-1.0.1.0;BuildFailure ; 
tdigest-0.1;RefactError ; #450
teardown-0.3.0.0;OK ; 
template-0.2.0.10;OK ; 
template-haskell-2.12.0.0;OK ; 
temporary-1.2.1.1;OK ; 
temporary-rc-1.2.0.3;OK ; 
tensorflow-test-0.1.0.0;OK ; 
termcolor-0.2.0.0;BuildFailure ; 
terminal-size-0.3.2.1;OK ; 
terminfo-0.4.1.0;BuildFailure ; 
test-fixture-0.5.1.0;OK ; 
test-framework-0.8.1.1;OK ; 
test-framework-hunit-0.3.0.2;OK ; 
test-framework-quickcheck2-0.3.0.4;BuildFailure ; 
test-framework-smallcheck-0.2;OK ; 
test-framework-th-0.2.4;OK ; 
texmath-0.10;OK ; 
text-1.2.2.2;BuildFailure ; 
text-all-0.4.1.1;OK ; 
text-binary-0.2.1.1;OK ; 
text-conversions-0.3.0;BuildFailure ; 
text-format-0.3.1.1;OK ; 
text-icu-0.7.0.1;BuildFailure ; 
text-latin1-0.3;OK ; 
text-ldap-0.1.1.8;OK ; 
textlocal-0.1.0.5;OK ; 
text-manipulate-0.2.0.1;OK ; 
text-metrics-0.3.0;OK ; 
text-postgresql-0.0.2.3;OK ; 
text-printer-0.5;OK ; 
text-region-0.3.0.0;OK ; 
text-short-0.1.1;BuildFailure ; 
text-show-3.6.2;RefactError ; #281
text-show-instances-3.6.2;OK ; 
text-zipper-0.10.1;OK ; 
tfp-1.0.0.2;OK ; 
tf-random-0.5;OK ; 
th-abstraction-0.2.6.0;OK ; 
th-data-compat-0.0.2.5;OK ; 
th-desugar-1.7;OK ; 
these-0.7.4;OK ; 
th-expand-syns-0.4.3.0;OK ; 
th-extras-0.0.0.4;OK ; 
th-lift-0.7.7;OK ; 
th-lift-instances-0.1.11;OK ; 
th-orphans-0.13.4;OK ; 
thread-hierarchy-0.2.0.0;OK ; 
thread-local-storage-0.1.2;RefactError ; #302
threads-0.5.1.5;RefactError ; #450
threads-extras-0.1.0.2;OK ; 
threepenny-editors-0.5.6;OK ; 
threepenny-gui-0.8.2.0;OK ; 
threepenny-gui-flexbox-0.4.2;OK ; 
th-reify-compat-0.0.1.3;OK ; 
th-reify-many-0.1.8;OK ; 
throttle-io-stream-0.2.0.1;OK ; 
through-text-0.1.0.0;OK ; 
throwable-exceptions-0.1.0.9;BuildFailure ; 
th-strict-compat-0.1.0.1;OK ; 
th-to-exp-0.0.1.1;BuildFailure ; 
thumbnail-plus-1.0.5;BuildFailure ; 
th-utilities-0.2.0.1;OK ; 
thyme-0.3.5.5;BuildFailure ; 
tidal-0.9.4;OK ; 
tile-0.3.0.0;OK ; 
time-1.8.0.2;BuildFailure ; 
time-compat-0.1.0.3;OK ; 
timeit-1.0.0.0;OK ; 
timelens-0.2.0.2;OK ; 
time-lens-0.4.0.1;OK ; 
time-locale-compat-0.1.1.3;OK ; 
timemap-0.0.4;OK ; 
time-parsers-0.1.2.0;OK ; 
timerep-2.0.0.2;OK ; 
timespan-0.3.0.0;BuildFailure ; 
timezone-olson-0.1.8;OK ; 
timezone-series-0.1.8;OK ; 
tinylog-0.14.0;OK ; 
tinytemplate-0.1.2.0;OK ; 
titlecase-1.0.1;OK ; 
tldr-0.2.2;BuildFailure ; 
tls-1.4.0;OK ; 
tls-debug-0.4.5;OK ; 
tls-session-manager-0.0.0.1;OK ; 
tmapchan-0.0.3;OK ; 
tmapmvar-0.0.3;OK ; 
tmp-postgres-0.1.1.1;BuildFailure ; 
tostring-0.2.1.1;OK ; 
transformers-0.5.2.0;OK ; 
transformers-base-0.4.4;OK ; 
transformers-compat-0.5.1.4;OK ; 
transformers-lift-0.2.0.1;OK ; 
transient-0.5.9.2;OK ; 
transient-universe-0.4.6.1;OK ; 
traverse-with-class-1.0.0.0;OK ; 
tree-fun-0.8.1.0;OK ; 
tries-0.0.4.2;OK ; 
trifecta-1.7.1.1;RefactError ; #450
triplesec-0.1.2.0;OK ; 
tsv2csv-0.1.0.2;OK ; 
tuple-0.3.0.2;OK ; 
tuples-homogenous-h98-0.1.1.0;OK ; 
tuple-th-0.2.5;OK ; 
turtle-1.4.4;BuildFailure ; 
turtle-options-0.1.0.4;BuildFailure ; 
twitter-conduit-0.2.2.2;RefactError ; #450
twitter-types-0.7.2.2;OK ; 
twitter-types-lens-0.7.2;OK ; 
type-aligned-0.9.6;OK ; 
type-assertions-0.1.0.0;BuildFailure ; 
type-combinators-0.2.4.3;OK ; 
type-combinators-singletons-0.1.0.0;BuildFailure ; 
TypeCompose-0.9.12;OK ; 
typed-process-0.1.1;OK ; 
type-fun-0.1.1;OK ; 
type-hint-0.1;OK ; 
type-level-integers-0.0.1;OK ; 
type-level-kv-list-1.1.0;OK ; 
type-level-numbers-0.1.1.1;OK ; 
typelits-witnesses-0.2.3.0;OK ; 
type-operators-0.1.0.4;OK ; 
type-spec-0.3.0.1;BuildFailure ; 
typography-geometry-1.0.0.1;WrongCodeError ; #305
tz-0.1.3.0;BuildFailure ; 
tzdata-0.1.20170320.0;BuildFailure ; 
ua-parser-0.7.4.1;BuildFailure ; 
uglymemo-0.1.0.1;OK ; 
unagi-chan-0.4.0.0;OK ; 
unbounded-delays-0.1.1.0;OK ; 
unbound-generics-0.3.1;OK ; 
unboxed-ref-0.4.0.0;OK ; 
uncertain-0.3.1.0;RefactError ; #307
unexceptionalio-0.3.0;OK ; 
unfoldable-0.9.4;OK ; 
unfoldable-restricted-0.0.3;OK ; 
unicode-0.0;OK ; 
unicode-show-0.1.0.2;OK ; 
unicode-transforms-0.3.3;BuildFailure ; 
unification-fd-0.10.0.1;OK ; 
union-0.1.1.2;OK ; 
union-find-0.2;OK ; 
uniplate-1.6.12;RefactError ; #302
uniq-deep-1.1.0.0;OK ; 
unique-0;BuildFailure ; 
unit-constraint-0.0.0;OK ; 
units-parser-0.1.1;OK ; 
universe-1.0;OK ; 
universe-base-1.0.2.1;OK ; 
universe-instances-base-1.0;OK ; 
universe-instances-extended-1.0.0.1;BuildFailure ; 
universe-instances-trans-1.0.0.1;BuildFailure ; 
universe-reverse-instances-1.0;OK ; 
universum-0.7.1.1;OK ; 
unix-2.7.2.2;OK ; 
unix-bytestring-0.3.7.3;BuildFailure ; 
unix-compat-0.4.3.1;RefactError ; #300
unix-time-0.3.7;BuildFailure ; 
unliftio-0.1.1.0;RefactError ; #307
unliftio-core-0.1.0.0;OK ; 
unlit-0.4.0.0;WrongCodeError ; #305
unordered-containers-0.2.8.0;BuildFailure ; 
unordered-intmap-0.1.0.0;OK ; 
unsafe-0.0;OK ; 
uri-bytestring-0.3.0.1;OK ; 
uri-bytestring-aeson-0.1.0.4;OK ; 
uri-encode-1.5.0.5;OK ; 
uri-templater-0.3.1.0;OK ; 
url-2.1.3;OK ; 
urlpath-7.0.1;OK ; 
users-0.5.0.0;OK ; 
users-persistent-0.5.0.2;OK ; 
users-postgresql-simple-0.5.0.2;BuildFailure ; 
users-test-0.5.0.1;OK ; 
utf8-light-0.4.2;OK ; 
utf8-string-1.0.1.1;OK ; 
utility-ht-0.0.14;OK ; 
uuid-1.3.13;BuildFailure ; 
uuid-types-1.0.3;BuildFailure ; 
vado-0.0.9;OK ; 
validate-input-0.4.0.0;BuildFailure ; 
validation-0.6.2;BuildFailure ; 
varying-0.7.0.3;OK ; 
vault-0.3.0.7;RefactError ; #302
vcswrapper-0.1.6;OK ; 
vector-0.12.0.1;BuildFailure ; 
vector-algorithms-0.7.0.1;BuildFailure ; 
vector-binary-instances-0.2.3.5;OK ; 
vector-buffer-0.4.1;OK ; 
vector-builder-0.3.4.1;BuildFailure ; 
vector-fftw-0.1.3.8;BuildFailure ; 
vector-instances-3.4;OK ; 
vector-mmap-0.0.3;OK ; 
vector-sized-0.6.1.0;OK ; 
vector-space-0.12;OK ; 
vector-split-1.0.0.2;OK ; 
vector-th-unbox-0.2.1.6;OK ; 
verbosity-0.2.3.0;OK ; 
vhd-0.2.2;OK ; 
ViennaRNAParser-1.3.3;OK ; 
viewprof-0.0.0.11;BuildFailure ; 
vinyl-0.6.0;OK ; 
vivid-0.3.0.2;OK ; 
vivid-osc-0.3.0.0;OK ; 
vivid-supercollider-0.3.0.0;OK ; 
void-0.7.2;OK ; 
vty-5.18.1;BuildFailure ; 
wai-3.2.1.1;OK ; 
wai-app-static-3.1.6.1;OK ; 
wai-cli-0.1.1;BuildFailure ; 
wai-conduit-3.0.0.3;OK ; 
wai-cors-0.2.5;OK ; 
wai-eventsource-3.0.0;OK ; 
wai-extra-3.0.20.0;OK ; 
wai-handler-launch-3.0.2.3;OK ; 
wai-logger-2.3.0;OK ; 
wai-middleware-auth-0.1.2.1;OK ; 
wai-middleware-caching-0.1.0.2;OK ; 
wai-middleware-caching-lru-0.1.0.0;BuildFailure ; 
wai-middleware-caching-redis-0.2.0.0;BuildFailure ; 
wai-middleware-consul-0.1.0.2;OK ; 
wai-middleware-crowd-0.1.4.2;OK ; 
wai-middleware-metrics-0.2.4;OK ; 
wai-middleware-prometheus-0.2.0;GetFailure ; 
wai-middleware-static-0.8.1;BuildFailure ; 
wai-predicates-0.10.0;OK ; 
wai-route-0.3.1.2;OK ; 
wai-routing-0.13.0;OK ; 
wai-session-0.3.2;OK ; 
wai-slack-middleware-0.2.0;OK ; 
wai-transformers-0.0.7;OK ; 
wai-websockets-3.0.1.1;WrongCodeError ; #305
warp-3.2.13;BuildFailure ; 
warp-tls-3.2.4;OK ; 
wave-0.1.5;OK ; 
webdriver-0.8.5;OK ; 
webdriver-angular-0.1.11;OK ; 
webpage-0.0.5;OK ; 
web-plugins-0.2.9;OK ; 
web-routes-0.27.12;OK ; 
web-routes-boomerang-0.28.4.2;OK ; 
web-routes-happstack-0.23.11;BuildFailure ; 
web-routes-hsp-0.24.6.1;OK ; 
web-routes-th-0.22.6.2;OK ; 
web-routes-wai-0.24.3;OK ; 
webrtc-vad-0.1.0.3;RefactError ; #300
websockets-0.12.2.0;BuildFailure ; 
websockets-rpc-0.6.0;OK ; 
websockets-simple-0.0.6.3;OK ; 
websockets-snap-0.10.2.3;OK ; 
weeder-0.1.7;OK ; 
weigh-0.0.5;OK ; 
wide-word-0.1.0.5;OK ; 
wikicfp-scraper-0.1.0.9;OK ; 
wild-bind-0.1.0.3;OK ; 
wild-bind-x11-0.1.0.7;BuildFailure ; 
Win32-2.5.4.1;RefactError ; #281
Win32-notify-0.3.0.3;RefactError ; #300
wire-streams-0.1.1.0;OK ; 
withdependencies-0.2.4.1;OK ; 
witherable-0.2;OK ; 
with-location-0.1.0;RefactError ; #307
witness-0.4;OK ; 
wizards-1.0.2;OK ; 
wl-pprint-1.2;OK ; 
wl-pprint-annotated-0.1.0.0;OK ; 
wl-pprint-console-0.1.0.1;OK ; 
wl-pprint-extras-3.5.0.5;OK ; 
wl-pprint-terminfo-3.7.1.4;BuildFailure ; 
wl-pprint-text-1.1.1.0;OK ; 
word24-2.0.1;OK ; 
word8-0.1.3;OK ; 
word-trie-0.3.0;OK ; 
word-wrap-0.4.1;OK ; 
Workflow-0.8.3;OK ; 
wrap-0.0.0;OK ; 
wrecker-1.2.2.0;BuildFailure ; 
wreq-0.5.1.0;BuildFailure ; 
wreq-stringless-0.5.1.0;BuildFailure ; 
writer-cps-full-0.1.0.0;OK ; 
writer-cps-lens-0.1.0.1;OK ; 
writer-cps-morph-0.1.0.2;OK ; 
writer-cps-mtl-0.1.1.4;OK ; 
writer-cps-transformers-0.1.1.3;OK ; 
wuss-1.1.5;BuildFailure ; 
X11-1.8;BuildFailure ; 
X11-xft-0.3.1;BuildFailure ; 
x11-xim-0.0.9.0;BuildFailure ; 
x509-1.7.2;OK ; 
x509-store-1.6.5;OK ; 
x509-system-1.6.6;OK ; 
x509-validation-1.6.9;OK ; 
Xauth-0.1;BuildFailure ; 
xdg-basedir-0.2.2;OK ; 
xeno-0.2;BuildFailure ; 
xenstore-0.1.1;OK ; 
xhtml-3000.2.2;OK ; 
xls-0.1.0;BuildFailure ; 
xlsx-0.6.0;OK ; 
xlsx-tabular-0.2.2;OK ; 
xml-1.3.14;OK ; 
xml-basic-0.1.2;OK ; 
xml-conduit-1.7.0;OK ; 
xml-conduit-parse-0.3.1.1;OK ; 
xml-conduit-writer-0.1.1.2;OK ; 
xmlgen-0.6.2.1;BuildFailure ; 
xml-hamlet-0.4.1.1;OK ; 
xmlhtml-0.2.5.1;OK ; 
xml-html-qq-0.1.0.1;OK ; 
xml-indexed-cursor-0.1.1.0;OK ; 
xml-isogen-0.2.1;OK ; 
xml-lens-0.1.6.3;OK ; 
xml-picklers-0.3.6;OK ; 
xml-to-json-2.0.1;BuildFailure ; 
xml-to-json-fast-2.0.0;OK ; 
xml-types-0.3.6;OK ; 
xmonad-0.13;BuildFailure ; 
xmonad-contrib-0.13;BuildFailure ; 
xmonad-extras-0.13.2;BuildFailure ; 
xss-sanitize-0.3.5.7;OK ; 
xturtle-0.2.0.0;BuildFailure ; 
xxhash-0.0.2;BuildFailure ; 
xxhash-ffi-0.2.0.0;RefactError ; #300
yahoo-finance-api-0.2.0.2;OK ; 
yaml-0.8.25;OK ; 
Yampa-0.10.6.2;OK ; 
YampaSynth-0.2;OK ; 
yeshql-3.0.1.3;RefactError ; #572
yesod-1.4.5;OK ; 
yesod-alerts-0.1.1.0;OK ; 
yesod-auth-1.4.19;OK ; 
yesod-auth-basic-0.1.0.2;OK ; 
yesod-auth-fb-1.8.1;OK ; 
yesod-auth-hashdb-1.6.2;BuildFailure ; 
yesod-bin-1.5.2.6;OK ; 
yesod-core-1.4.37;OK ; 
yesod-eventsource-1.4.1;OK ; 
yesod-fb-0.4.0;OK ; 
yesod-form-1.4.16;OK ; 
yesod-form-bootstrap4-0.1.0.2;OK ; 
yesod-form-richtext-0.1.0.2;OK ; 
yesod-gitrepo-0.2.1.0;OK ; 
yesod-gitrev-0.1.0.0;OK ; 
yesod-newsfeed-1.6;OK ; 
yesod-persistent-1.4.2;OK ; 
yesod-recaptcha2-0.2.3;OK ; 
yesod-sitemap-1.4.0.1;OK ; 
yesod-static-1.5.3.1;OK ; 
yesod-static-angular-0.1.8;OK ; 
yesod-table-2.0.3;OK ; 
yesod-test-1.5.8;RefactError ; #307
yesod-websockets-0.2.6;OK ; 
yes-precure5-command-5.5.3;OK ; 
yi-core-0.17.1;OK ; 
yi-frontend-vty-0.17.1;BuildFailure ; 
yi-fuzzy-open-0.17.1;OK ; 
yi-ireader-0.17.1;OK ; 
yi-keymap-cua-0.17.1;OK ; 
yi-keymap-emacs-0.17.1;OK ; 
yi-keymap-vim-0.17.1;OK ; 
yi-language-0.17.1;RefactError ; #300
yi-misc-modes-0.17.1;RefactError ; #300
yi-mode-haskell-0.17.1;RefactError ; #300
yi-mode-javascript-0.17.1;RefactError ; #300
yi-rope-0.10;OK ; 
yi-snippet-0.17.1;OK ; 
yjsvg-0.2.0.1;OK ; 
yjtools-0.9.18;OK ; 
yoga-0.0.0.1;RefactError ; #300
youtube-0.2.1.1;OK ; 
zero-0.1.4;OK ; 
zeromq4-haskell-0.6.7;BuildFailure ; 
zip-0.2.0;OK ; 
zip-archive-0.3.1.1;OK ; 
zippers-0.2.4;RefactError ; #450
ziptastic-client-0.3.0.3;OK ; 
ziptastic-core-0.2.0.3;OK ; 
zlib-0.6.1.2;BuildFailure ; 
zlib-bindings-0.1.1.5;OK ; 
zlib-lens-0.1.2.1;OK ; 
zm-0.3.1;BuildFailure ; 
zot-0.0.3;BuildFailure ; 
```