sa-mailhog
==========

[![CI](https://github.com/softasap/sa-mailhog/actions/workflows/ci.yml/badge.svg)](https://github.com/softasap/sa-mailhog/actions/workflows/ci.yml)


Role to install [MailHog](https://github.com/mailhog/MailHog) on unix based box (systemd families, and openrc on Alpine).

MailHog is a web and API based SMTP testing tool: point your application's
SMTP transport at port `1025` and inspect caught emails via the web UI or
JSON API on port `8025`.

## Upstream status (read before use)

> **Note: MailHog is effectively unmaintained.** The newest — and, at the
> time of writing, final — upstream release is `v1.0.1` (published
> 2020-08-11). For new deployments consider
> [mailpit](https://github.com/axllent/mailpit), the actively maintained
> successor with a compatible catch-and-inspect workflow. This role keeps
> installing MailHog unchanged — no behavior change — and pins the final
> release below.

Version is controlled by  mailhog_version parameter. The default is the
newest upstream release `1.0.1`. GitHub releases publish no checksum files;
the role verifies the download against the sha256 digest derived from the
authentic upstream release artifact at migration time.

Upstart is no longer supported (dropped in the boilerplate migration —
MailHog is installed as a systemd service on systemd families, and via a
role-shipped openrc script on Alpine).

Example:

Simple

```YAML


     - {
         role: "sa-mailhog",
         mailhog_version: "1.0.1"
       }

```

Ports and storage
-----------------

| Interface  | Default       | Purpose
| ---------- | ------------- | ---------
| TCP 1025   | 0.0.0.0:1025  | SMTP — point your app's mail transport here
| TCP 8025   | 0.0.0.0:8025  | Web UI and JSON API (`/api/v2/messages`)

By default MailHog stores caught messages in memory (cleared on service
restart). Switch to maildir or mongodb storage via `mailhog_params` /
`mailhog_env`, e.g. `mailhog_params: "-storage maildir -maildir-path /var/mailhog"`.

The service runs as `mailhog_user` (defaults to `nobody`).

Securing the UI and API (mailhog_users)
---------------------------------------

Provide `mailhog_users` and the role bcrypt-hashes them into
`mailhog_authfile` (default `/etc/mailhog.htpasswd`) with `htpasswd -bB`,
then passes `-auth-file` to the binary — UI and API then require HTTP basic
auth (SMTP delivery itself stays open). To rotate credentials, delete the
auth file and re-run the role: the generation task is guarded by
`creates:` to stay idempotent.

Advanced

you can check table below

| Environment         | Command line    | Default         | Description
| ------------------- | --------------- | --------------- | -----------
| MH_CORS_ORIGIN      | -cors-origin    |                 | If set, a Access-Control-Allow-Origin header is returned for API endpoints
| MH_HOSTNAME         | -hostname       | mailhog.example | Hostname to use for EHLO/HELO and message IDs
| MH_API_BIND_ADDR    | -api-bind-addr  | 0.0.0.0:8025    | Interface and port for HTTP API server to bind to
| MH_UI_BIND_ADDR     | -ui-bind-addr   | 0.0.0.0:8025    | Interface and port for HTTP UI server to bind to
| MH_MAILDIR_PATH     | -maildir-path   |                 | Maildir path (for maildir storage backend)
| MH_MONGO_COLLECTION | -mongo-coll     | messages        | MongoDB collection name for message storage
| MH_MONGO_DB         | -mongo-db       | mailhog         | MongoDB database name for message storage
| MH_MONGO_URI        | -mongo-uri      | 127.0.0.1:27017 | MongoDB host and port
| MH_SMTP_BIND_ADDR   | -smtp-bind-addr | 0.0.0.0:1025    | Interface and port for SMTP server to bind to
| MH_STORAGE          | -storage        | memory          | Set message storage: memory / mongodb / maildir
| MH_OUTGOING_SMTP    | -outgoing-smtp  |                 | JSON file defining outgoing SMTP servers
| MH_UI_WEB_PATH      | -ui-web-path    |                 | WebPath under which the ui is served (without leading or trailing slahes), e.g. 'mailhog'
| MH_AUTH_FILE        | -auth-file      |                 | A username:bcryptpw mapping file

and provide additional configuration options either via `mailhog_env` variable (environment),
or by providing binary cmd arguments via `mailhog_params` string.


```YAML
  vars:
    box_mailhog_env: {
       MH_HOSTNAME: "mailhog.example"
    }
    box_mailhog_users:
      - name: mailhog
        password: test

  roles:
     - {
         role: "sa-mailhog",
         mailhog_version: "1.0.1",
         mailhog_env: "{{ box_mailhog_env }}",
         mailhog_users: "{{ box_mailhog_users }}",
       }

```

Testing (molecule)

```bash
poetry install
make molecule-libvirt    # 4-platform KVM matrix: rocky9, ubuntu2404, debian13, alpine319
make molecule-docker     # CI suite: ubuntu2404 + ubuntu2604 containers
```

The molecule verify performs a real SMTP -> API round-trip: it sends a
uniquely-subjected email over SMTP 1025 with python3 `smtplib`, retrieves it
via `GET /api/v2/messages` on 8025 and asserts the exact subject and payload
came back — plus version, listener, service-definition flag, web UI and
service state asserts.

box-example

```bash
cd box-example
./init_galaxy.sh          # galaxy install of the role
./bootstrap.sh            # python3 + ansible on a fresh debian/ubuntu box
BOX_ADDRESS=10.0.0.5 ./provision_box.sh
```

Usage with ansible galaxy workflow
----------------------------------

If you installed the sa-mailhog role using the command

`
   ansible-galaxy install softasap.sa-mailhog
`

the role will be available in the folder library/softasap.sa-mailhog
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-mailhog"
       }

```



Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles update at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
