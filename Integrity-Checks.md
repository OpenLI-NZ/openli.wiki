Integrity checks are a capability defined in ETSI TS 102 232-1 where (if required by the receiving LEA) a lawful interception system must periodically send a hashed digest of the content sent over a handover to the LEA. The LEMF may use this hashed digest to confirm that it has received all of the expected content and that the content has not been modified in transit.

In addition, the LI system must also occasionally send a second digest that is calculated over the sequence numbers from the preceding hash digest PDUs. This second digest is signed using a private key, which the LEMF can then validate using the corresponding public key to confirm that a third party has not been masquerading as the network operator's LI system. We refer to this signed digest as the "signature".

It's a little bit complicated and tricky to explain, but essentially integrity checks provide certainty to the LEA that they are:
 * receiving all of the intercepted data without any modification or meddling (including from a intervening party)
 * receiving intercepted data from the expected source

As of version **1.1.15**, OpenLI supports the generation of integrity check records. At this stage, the support should be considered experimental as we have not yet been able to confirm that the records produced by OpenLI are able to be parsed by receiving LEMFs.

## Configuration
In OpenLI, integrity checks are configured at the agency level. When configuring an agency, you have the option to "enable" integrity checks and then you may also tweak the frequency at which the two different types of records (digest hashes and signatures) are generated.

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
    "signedhashmethod": "sha-256",  # method to use when generating digest hashes for signatures (sha-1, sha-256, sha-384, or sha-512)
    "hashtimeout": 5,               # maximum number of seconds between generation of digest hashes
    "datapducount": 500,            # maximum number of intercept records sent between generation of digest hashes
    "signtimeout": 300,             # maximum number of seconds between generation of signatures
    "hashpducount": 7               # maximum number of digest hashes sent between generation of signatures
  }
}
```

When determining whether it is due to send a digest hash, OpenLI will produce a hash every `hashtimeout` seconds or `datapducount` records -- whichever limit is exceeded first. Similarly, OpenLI will produce a signature every `signtimeout` seconds or after sending `hashpducount` regular digest hashes -- whichever comes first.

As the signature is calculated over the set of digest hashes that were sent since the last signed digest hash, it does not really make sense for `hashtimeout` to be larger than `signtimeout`.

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

## Keys and Signing

The private key that is used for generating signatures is stored on the provisioner. The provisioner will then distribute the signing key to collectors which are able to successfully authenticate with the provisioner. It is therefore highly recommended that you enable TLS for inter-component communication if you are required to deliver Integrity Checks to any agency, as otherwise your private key may be visible on the network path between your provisioner and the receiving collector.

OpenLI supports three different crypto algorithms for the signing process: DSA, ECDSA, and ED448. DSA is a legacy algorithm and you should not use it for new OpenLI deployments. Support for ED448 was added in OpenLI 1.1.19.

Both DSA and ECDSA will use the agency's configured `signedhashmethod` to generate the digest that will be signed to produce the signature (`sha-256`, by default). ED448 does not compute a digest, so the value of `signedhashmethod` is ignored if an ED448 key is used for signature generation.

### Key generation

The following commands will generate a suitable ED448 public-private key pair for signing Integrity Check digests:

```
sudo openssl genpkey -algorithm ED448 -out /etc/openli/integrity-key.pem
sudo openssl pkey -in /etc/openli/integrity-key.pem -pubout -out /etc/openli/integrity-public.pem
sudo chown openli:openli /etc/openli/integrity-key.pem /etc/openli/integrity-public.pem
sudo chmod 600 /etc/openli/integrity-key.pem /etc/openli/integrity-public.pem
```

Some agencies may not yet support keys that use ED448; in that case, you can generate an ECDSA key instead by running the following commands:
```
sudo openssl ecparam -name prime256v1 -genkey -noout -out /etc/openli/integrity-key.pem
sudo openssl ec -in /etc/openli/integrity-key.pem -pubout -out /etc/openli/integrity-public.pem
sudo chown openli:openli /etc/openli/integrity-key.pem /etc/openli/integrity-public.pem
sudo chmod 600 /etc/openli/integrity-key.pem /etc/openli/integrity-public.pem
```

_Note: if you've installed OpenLI via Debian package, a key pair will have already been created and placed in /etc/openli/. OpenLI versions 1.1.15 through to 1.1.18 will have created an ECDSA key; from 1.1.19 onwards, the auto-generated key will be ED448._

Please check carefully what key algorithms are supported or required by your agencies. This information can usually be found in the country-specific guidelines for lawful interception. Based on this information, you may need to replace your auto-generated key with one that matches the expectations of the agency -- see the above commands for instructions on how to generate a key for ED448 and ECDSA, respectively.

To configure the location of the private key, add the following configuration option to your provisioner config:

```
integrity-signing-private-key: /etc/openli/integrity-key.pem
```

**Currently, OpenLI only supports one signing key per provisioner. As this may prove to be problematic for operators who are required to serve multiple jurisdictions (and therefore potentially different signature requirements), this is going to be addressed in a future release. Please reach out to us if this is affecting you and an immediate solution is required.**

You will need to provide the public key to any agencies that want to validate your Integrity Check signature records. The method of sharing that key is something you should negotiate with the agency directly.

## References

For more information on integrity checks in the ETSI standards, please refer to Annex J of ETSI TS 102 232-1.

For more information on how to configure integrity checks for agencies using the REST API, see [the REST API page on this wiki](Intercept-Configuration-REST-API).
