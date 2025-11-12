> This is a test of the GitHub Wiki feature for possible migration of the [OpenSSL Wiki](https://wiki.openssl.org/). The primary page (in terms of use) is the list of [Binaries](https://github.com/jericson/openssl/wiki/Binaries). I've manually edited that to look it's best.

## Automation

Eventually I'd like to script the import of the old Mediawiki. Here's a sketch of the process:

"ghcr.io/flexwie/devcontainer-features/op:1": {}

1. Clone the wiki locally:
   ```
   git clone git@github.com:jericson/openssl.wiki.git
   ```
2. Get a copy of the wiki content:
   ```
   curl 'https://wiki.openssl.org/index.php?title=Binaries&action=raw' > Binaries.wiki
   ```
3. Convert to Markdown:
   ```
   pandoc Binaries.wiki -o binaries.md -f mediawiki -t gfm
   ```

I had to edit the Binaries page to get the tables looking right and deal with table captions.