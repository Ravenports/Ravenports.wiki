The following abbreviations may be used for SITES definitions.  They are always the first part of the definition.  Most of them represent clusters of servers, so it's the equivalent of adding several sites to each definition.

| Primary code | Short code | Description | Pattern |
| :---         | :---       | :--- | :--- |
| APACHE | | Apache Software Foundation (generic) | _site_/**rest**/
| APACHE_COMMONS_BINARIES | | Apache SF (Commons project binaries) |_site_/commons/**rest**/binaries/
| APACHE_COMMONS_SOURCE   | | Apache SF (Commons project source) | _site_/commons/**rest**/source/
| APACHE_HTTPD            | | Apache SF (HTTP server project) | _site_/httpd/**rest**/
| APACHE_JAKARTA          | | Apache SF (Jakarta project) | _site_/jakarta/**rest**/
| CPAN                    | | Comprehensive Perl Archive Network | _site_/modules/by-module/**rest**/
| CRATES    | | Rust crates repository | **generated-from-tuplet**
| DEBIAN    | | Debian mirror servers | _site_/**rest**/
| FREELOCAL | | FreeBSD's developer pages | _site_/**rest**/
| GCC | | GNU Compiler Collection mirrors | _site_/**rest**/
| GITHUB | | Github.org projects | **generated-from-tuplet**
| GITHUB_CLOUD | GHC | Github.org cloud | _site_/**account**/**project**/
| GITHUB_PRIVATE | GHPRIV | Private repositories at Github.org | **generated-from-tuplet**
| GITLAB | | Public repositories at Gitlab.com | **generated-from-duplet/tuplet**
| GNOME | | Gnome project mirrors | _site_/**rest**/
| GNU | | gnu.org mirrors |  _site_/**rest**/
| GNUPG | | gnupg.org mirrors | _site_/**rest**/
| ISC | | Internet Systems Consortium mirrors | _site_/**rest**/
| MOZILLA | | Mozilla.org mirrors | _site_/**rest**/
| MYSQL | | MySQL (Oracle) mirrors | _site_/**rest**/
| OPENBSD | | OpenBSD.org mirrors |  _site_/**rest**/
| PGSQL | | PostgreSQL.org mirrors | _site_/**rest**/
| PHP | | PHP.net mirrors | _site_/**rest**/
| PYPI | | Python package mirrors | _site_/**rest**/
| RUBY | | ruby-lang.org mirrors | _site_/**rest**/
| SAVANNAH | | GNU Savannah project mirrors | _site_/**rest**/
| SOURCEFORGE | SF | Sourceforge.net (generic) | _site_/**rest**/
| SOURCEWARE | | Sourceware.org mirrors | _site_/**rest**/
| TOR | | Tor Project mirrors | _site_/**rest**/
| UBUNTU | | Ubuntu project mirrors | _site_/**rest**/
| XORG | | X.org project mirrors | _site_/**rest**/
