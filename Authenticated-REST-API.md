By default, the provisioner REST API will accept requests from anyone who pushes an appropriately structured HTTP request to the API's listening port. While we expect that OpenLI users will take appropriate steps to ensure that the API port is only reachable by trusted hosts on their network, we also (as of OpenLI 1.0.6) support some authentication methods that can be used to restrict API access to only those who have appropriate credentials.

At present, OpenLI supports the following authentication methods for the REST API:
 * API keys
 * Digest Authentication

### The Authentication Database

The credentials for authorised users of the REST API are stored in an encrypted SQLite3 database on the host that is running the provisioner. The database is encrypted using [sqlcipher](https://github.com/sqlcipher/sqlcipher) and can therefore only be read or modified in conjunction with the passphrase that was set when the database was created.

The database only contains the one table: `authcreds`, which is created with the following schema:

    CREATE TABLE authcreds(username text primary key, digesthash blob not null, apikey text null);

A bash script is provided within the OpenLI source code that can be used to create the authentication database. The script can be found at `src/provisioner/authsetup/authsetup.sh` and should be run as follows:

    ./src/provisioner/authsetup/authsetup.sh <passphrase> <database file>

This will create a new authentication database, stored in the file at `<database file>` and protected using the passphrase `passphrase`.

If you have installed OpenLI via a Debian or RPM package, then you will find that this script has already been run for you. Your database file will be located at `/var/lib/openli/provauth.db` and the passphrase will be saved to `/etc/openli/provauthdb.phrase`. You should record the passphrase somewhere safe (preferably somewhere other than on the provisioner host!) and then delete the `/etc/openli/provauthdb.phrase` file as soon as possible.


### Adding Users

The easiest way to add a new user is run the `adduser.sh` script that can be found in `./src/provisioner/authsetup/`. If you've installed OpenLI via a Debian or RPM package, this script will be installed into `/usr/share/openli/`.

The script can be run as follows:

    ./src/provisioner/authsetup/adduser.sh <passphrase> <username> <password> <database file>

The `<passphrase>` is the passphrase that was used to encrypt the database file originally.

This script will automatically calculate the md5 digest hash for the given username and password and store that in the `digesthash` column of the `authcreds` table. The user's password is NOT stored in the database, just the derived hash. The script will also generate a random API key for the user, which will be printed to the terminal if the user is added successfully. The API key will also be available by querying directly for the user in the `authcreds` table.

### Using an API Key to Authenticate


### Using Digest Auth to Authenticate


### Modifying or Removing Users