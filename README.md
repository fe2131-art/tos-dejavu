# dejavu for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dejavu 3.10.0,
packaged unmodified from the official upstream Docker image.
Official site: https://dejavu.reactivesearch.io
Help / documentation: https://github.com/appbaseio/dejavu
Source repository: https://github.com/fe2131-art/tos-dejavu
Publisher: fe2131-art

## Package contents

The submitted package (`dejavu-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dejavu-fe2131art.lang`, `dejavu-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dejavu#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dejavu (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the Dejavu server itself makes no outgoing requests: it only serves the web app files from this NAS, sends no telemetry, performs no update check and calls no analytics service. All connections to your Elasticsearch or OpenSearch cluster are made directly by your browser to the cluster URL you enter, using the custom headers you choose to send; the server never sees or forwards your cluster data or credentials. If you connect with Appbase cloud credentials instead of a cluster URL, your browser connects to scalr.api.appbase.io. If you use the search-UI builder export, your browser sends the generated code to CodeSandbox only when you choose to export it. There is no login: anyone who can reach port 19193 can use Dejavu and connect to any cluster URL they enter, so keep port 19193 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Dejavu / Appbase project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the Dejavu server itself makes no outgoing requests: it only serves the web app files from this NAS, sends no telemetry, performs no update check and calls no analytics service. All connections to your Elasticsearch or OpenSearch cluster are made directly by your browser to the cluster URL you enter, using the custom headers you choose to send; the server never sees or forwards your cluster data or credentials. If you connect with Appbase cloud credentials instead of a cluster URL, your browser connects to scalr.api.appbase.io. If you use the search-UI builder export, your browser sends the generated code to CodeSandbox only when you choose to export it. There is no login: anyone who can reach port 19193 can use Dejavu and connect to any cluster URL they enter, so keep port 19193 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Dejavu / Appbase project.
