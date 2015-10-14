1. data-pipeline/aws_launcher.py -config config.json -k [aws key] -s [aws secret key] -o [username]

  *config.json*
  ```json
  {"key_name": "[ssh key name]"}
  ```
1. ssh ubuntu@[aws instance]
1. cd /mnt/work
1. wget http://people.mozilla.org/~mtrinkala/hs_telemetry.tgz
1. tar zxf hs_telemetry.tgz
1. sudo dpkg -i luasandbox-0.10.1-Linux-core.deb
1. heka/bin/heka-s3list -schema schema.json -bucket='net-mozaws-prod-us-west-2-pipeline-data' -bucket-prefix='telemetry-2' | heka/bin/heka-s3cat -bucket='net-mozaws-prod-us-west-2-pipeline-data' -format heka -stdin=true -max-message-size=8388608 | hindsight/hindsight_cli hindsight/hindsight.cfg 7

