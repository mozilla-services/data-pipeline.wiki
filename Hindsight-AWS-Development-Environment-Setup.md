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

   *schema.json* controls which data is pulled out of S3 (configure as desired)
   ```json
{
  "version": 1,
  "dimensions": [
    { "field_name": "submissionDate",   "allowed_values": "20150928" },
    { "field_name": "sourceName",       "allowed_values": "telemetry" },
    { "field_name": "sourceVersion",    "allowed_values": "4" },
    { "field_name": "docType",          "allowed_values": ["main", "crash"]},
    { "field_name": "appName",          "allowed_values": "Firefox" },
    { "field_name": "appUpdateChannel", "allowed_values": "beta" },
    { "field_name": "appVersion",       "allowed_values": "*" },
    { "field_name": "appBuildId",       "allowed_values": "*"}
  ]
}
```

  *hindsight/run/input/stdin.lua* controls what is generated for the derived stream (this version outputs the existing stream without snappy encoding).
   ```lua
-- This Source Code Form is subject to the terms of the Mozilla Public
-- License, v. 2.0. If a copy of the MPL was not distributed with this
-- file, You can obtain one at http://mozilla.org/MPL/2.0/.

require "io"
require "heka_stream_reader"
require "string"
require "snappy"

local hsr = heka_stream_reader.new("stdin")
local dhsr = heka_stream_reader.new("snappy")
local cnt = 0

local function snappy_decode(msgbytes)
    local ok, uc = pcall(snappy.uncompress, msgbytes)
    if ok then
        return uc
    end
    return msgbytes
end

function process_message()
    local fh = io.stdin
    local found, read, consumed
    repeat
        repeat
            found, consumed, read = hsr:find_message(fh, false) -- don't protobuf decode
            if found then
                local pbm = snappy_decode(hsr:read_message("raw"))
                local ok = pcall(dhsr.decode_message, dhsr, pbm)
                if ok then
                    transform_message(dhsr)
                    cnt = cnt + 1
                end
            end
        until not found
    until read == 0
    return 0
end


function transform_message(dhsr)
    inject_message(dhsr)
end
```

  Modify the transform_message function to create your derived stream.  After Hindsight is run the resulting stream will be located in `hindsight/output/input/#.log`; to view the stream run `heka/bin/heka-cat hindsight/output/input/0.log`

