**The pseudoace security model is a work in progress.  Incomplete bits should be noted below.**

The current code exports an HTTP interface which is used both directly by curators, and by scripts.  The security model is intended to meet the needs of both.  One complication is that, being an HTTP-based service, we need to protect the sessions of web-based users from [Cross-site request forgery](https://en.wikipedia.org/wiki/Cross-site_request_forgery) attacks.  However, we don't want to impose unnecessary complications on script-ish clients.

To work around this, we segregate client types by authentication mechanism:

- Web-based users are expected to authenticate with OAuth2 (currently using Google as the provider since this allows us to use wormbase.org accounts -- switching to another provider would be easy, though).
- Scripts are expected to authenticate with HTTPS client certificates.

The expectation is that all traffic should be encrypted (HTTPS), although this isn't currently enforced (change this once we have properly-signed SSL certificates).

## Implementation

The authentication system is implemented with [friend](https://github.com/cemerick/friend) and [friend-oauth2](https://github.com/ddellacosta/friend-oauth2).  There is a custom friend workflow in the web.ssl namespace for authentication using SSL client certs.

`web.anti-forgery` contains a slightly-modified version of the standard `ring-anti-forgery` middleware, which trusts any request that is accompanied by a client certificate.

It should be possible to add additional friend authentication workflows to the stack in the usual manner, but remember to consider interactions with the anti-CSRF layer.

## Database support

Users are identified by entities in the main database (would be reasonably straightforward to switch to using a secondary DB for users if required).  The following attributes are allowed.

    :user/name (string)       ;; Human-readable name token for user/password login systems
    :user/email (string)      ;; E-mail address for OAuth2-based login
    :user/x500-cn (string)    ;; CN of an SSL client certificate than can be used for login
    :user/bcrypt-passwd (string) ;; bcrypt-encoded password (deprecated)
    :user/wbperson (ref)      ;; reference to a Person entity

The `:user/wbperson` attribute is currently also treated as a "this user has curation rights".

## Roles

Friend supports roles.  These could be stored in the database in the same was they were for namedb, but currently aren't used in the main curation system.

## Creating certificates

## TODO: Running on privileged ports.

