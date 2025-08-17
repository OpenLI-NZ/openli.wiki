In some jurisdictions, the agencies may mandate that the CC and IRI content for an intercept must be encrypted as per the specifications in Annex G of the ETSI TS 102 232-1 standard.

### Encryption support in OpenLI 1.1.15 onwards

Encryption capabilities in OpenLI have been moved from the collectors to the mediators, but configuration of payload encryption is still handled through the OpenLI provisioner.

Encryption can now be configured at the agency level (i.e. automatically applied to all intercepts for that agency), or they can be configured at the intercept level (which will override any agency level configuration).

The name and meaning of the configuration fields are the same in both cases; just add them to the "agency" configuration to have them apply to the entire agency, or to the "intercept" configuration to apply them to a specific intercept.

Do not enable encryption for an intercept unless explicitly requested by the agency.

The configuration options that affect encryption are:

 * `payloadencryption` -- the encryption method to use when encrypting payload content. If not specified or set to `none`, no encryption is performed.
 * `encryptionkey` -- the key to use when encrypting payload content. The encryption key SHOULD be provided by the agency.

The supported payload encryption methods are:
 * `aes-192-cbc`
 * `none`

More encryption methods may be added upon request.

### Encryption support in OpenLI 1.1.1 through to OpenLI 1.1.14

Collectors are able to perform this encryption for all supported intercept types. To enable this capability, two additional configuration options must be provided when adding the intercept to the provisioner:

 * `payloadencryption` -- the encryption method to use when encrypting payload content. If not specified or set to `none`, no encryption is performed for this intercept.
 * `encryptionkey` -- the key to use when encrypting payload content. The encryption key SHOULD be provided by the agency that is requesting the intercept.

The supported payload encryption methods are:
 * `aes-192-cbc`
 * `none`

More encryption methods may be added upon request.

Note that these options must be specified on a per-intercept basis, i.e. each encrypted intercept should have its own unique encryption key.

Do not enable encryption for an intercept unless explicitly requested by the agency.

## Encryption keys
An encryption key should be 24 bytes (or characters) in length. If the provided key is shorter than 24 bytes, OpenLI will use null bytes to pad the key to the full length. If the provided key is longer, OpenLI will truncate the key to the first 24 bytes.

### Testing encryption
Our preferred testing software, `tracepktdump`, will by default not attempt to decrypt encrypted payload and simply dump the encrypted bytes to the terminal.

However, you may provide `tracepktdump` with the encryption key by setting the `LIBWANDDER_ETSILI_DECRYPTION_KEY` environment variable to the hexadecimal ASCII representation of the encryption key prior to running `tracepktdump`. The tool will then use this key to try and decrypt the encrypted container and display it to you as conventional ETSI encoded payload.

For example, if your encryption key was `abcdef`, then you should run `export LIBWANDDER_ETSILI_DECRYPTION_KEY=616263646566` before using `tracepktdump`. `61` is the hex ASCII representation of `a`, `62` is `b` and so on.

Use your preferred search engine to search for `ascii hex table` to find a full list of hex representations for the different ASCII characters.