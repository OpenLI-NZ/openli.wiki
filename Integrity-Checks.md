Integrity checks are a capability defined in ETSI TS 102 232-1 where (if required by the receiving LEA) a lawful interception system must periodically send a hashed digest of the content sent over a handover to the LEA. The LEMF may use this hashed digest to confirm that it has received all of the expected content and that the content has not been modified in transit.

In addition, the LI system must also occasionally send a digest of the aforementioned hashes that has been signed using a private key, which the LEMF can then use to confirm that a third party has not been masquerading as the network operator's LI system.

It's a little bit complicated and tricky to explain, but essentially integrity checks provide certainty to the LEA that they are:
 * receiving all of the intercepted data without any modification or meddling (including from a intervening party)
 * receiving intercepted data from the expected source

As of version **1.1.15**, OpenLI supports the generation of integrity check records. At this stage, the support should be considered experimental as we have not yet been able to confirm that the records produced by OpenLI are able to be parsed by receiving LEMFs.

## Configuration
In OpenLI, integrity checks are configured at the agency level. When configuring an agency, you have the option to "enable" integrity checks and then you may also tweak the frequency at which the two different types of records (digest hashes and signed hashes) are generated.

Here is some example JSON for an agency configuration that includes the full set of integrity check configuration options:
```
{
  "agencyid": "exampleagency",
  "hi3address": "127.0.2.2",
  "hi2address": "127.0.2.2",
  "hi3port": "43333",
  "hi2port": "43332",
  "keepalivefreq": 60,
  "keepalivewait": 30,
  "connectretrywait": 5,
  "resendwindow": 0,
  "timestampformat": "generalized",
  "integrity": {
    "enabled": true,                # set to false to disable integrity checks
    "hashmethod": "sha-256",        # method to use when generating digest hashes (sha-1, sha-256, sha-384, or sha-512)
    "signedhashmethod": "sha-256",  # method to use when generating signed hashes (sha-1, sha-256, sha-384, or sha-512)
    "hashtimeout": 5,               # maximum number of seconds between generation of digest hashes
    "datapducount": 500,            # maximum number of intercept records sent between generation of digest hashes
    "signtimeout": 300,             # maximum number of seconds between generation of signed digest hashes
    "hashpducount": 7               # maximum number of digest hashes sent between generation of signed digest hashes
  }
}
```

When determining whether it is due to send a digest hash, OpenLI will produce a hash every `hashtimeout` seconds or `datapducount` records -- whichever limit is exceeded first. Similarly, OpenLI will produce a signed digest hash every `signtimeout` seconds or after sending `hashpducount` regular digest hashes -- whichever comes first.

As the signed digest hash is calculated over the set of digest hashes that were sent since the last signed digest hash, it does not really make sense for `hashtimeout` to be larger than `signtimeout`.

Note that integrity checks are produced separately both for each handover AND for each individual call/session that is being intercepted.

## Defaults

If not specified in the agency configuration, the following default values apply for each integrity check option:

```

"enabled": false,
"hashmethod": "sha-256",
"signedhashmethod": "sha-256",
"hashtimeout": 1,
"datapducount": 1000,
"signtimeout": 300,
"hashpducount": 15

```

## References

For more information on integrity checks in the ETSI standards, please refer to Annex J of ETSI TS 102 232-1.

For more information on how to configure integrity checks for agencies using the REST API, see [the REST API page on this wiki](Intercept-Configuration-REST-API).
