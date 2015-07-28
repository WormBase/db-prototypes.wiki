**The pseudoace security model is a work in progress.  Incomplete bits should be noted below.**

The current code exports an HTTP interface which is used both directly by curators, and by scripts.  The security model is intended to meet the needs of both.  One complication is that, being an HTTP-based service, we need to protect the sessions of web-based users from [Cross-site request forgery](https://en.wikipedia.org/wiki/Cross-site_request_forgery) attacks.  However, we don't want to impose unnecessary complications on script-ish clients.

To work around this, we segregate client types by authentication mechanism:

- Web-based users are expected to authenticate with OAuth2 (currently using Google as the provider since this allows us to use wormbase.org accounts -- switching to another provider would be easy, though).
- Scripts are expected to authenticate with HTTPS client certificates.

The expectation is that all traffic should be encrypted (HTTPS), although this isn't currently enforced.

## Database support

## Creating certificates

## TODO: Running on privileged ports.

