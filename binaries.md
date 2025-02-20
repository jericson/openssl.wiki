Some people have offered to provide OpenSSL binary distributions for
selected operating systems. The condition to get a link here is that the
link is stable and can provide continued support for OpenSSL for a
while.

Note: many Linux distributions come with pre-compiled OpenSSL packages.
Those are already well-known among the users of said distributions, and
will therefore not be mentioned here. If you are such a user, we ask you
to get in touch with your distributor first. This service is primarily
for operating systems where there are no pre-compiled OpenSSL packages.

**Important Disclaimer**: *The listing of these third party products
does not imply any endorsement by the OpenSSL project, and these
organizations are not affiliated in any way with OpenSSL other than by
the reference to their independent web sites here.* **In particular any
donations or payments to any of these organizations will not be known
to, seen by, or in any way benefit the OpenSSL project.**

**To make a donation to the project directly go to our [github sponsors
page](https://github.com/sponsors/openssl). Alternatively consider
becoming a [corporate
sponsor](https://www.openssl.org/support/donations.html).**

Use these OpenSSL derived products at your own risk; these products have
not been evaluated or tested by the OpenSSL project.

+----------------------+----------------------+----------------------+
| Product              | Description          | URL                  |
+======================+======================+======================+
| OpenSSL for Web      | OpenSSL 3.0 ported   | OpenSSL-React app:   |
| (using WebAssembly)  | to WebAssembly (in   | <https://g           |
|                      | October 2021). Uses  | ithub.com/cryptool-o |
|                      | Emscripten and       | rg/openssl-webterm>\ |
|                      | xterm.js to emulate  | Basic Wasm terminal: |
|                      | a terminal in your   | <https:              |
|                      | browser. WASI        | //github.com/cryptoo |
|                      | binaries are         | l-org/wasm-webterm>\ |
|                      | supported too. The   | Running sample:      |
|                      | Wasm execution       | <                    |
|                      | happens using        | https://www.cryptool |
|                      | WebWorkers if the    | .org/en/cto/openssl> |
|                      | browser supports     |                      |
|                      | them. Originally     |                      |
|                      | developed for the    |                      |
|                      | cryptology           |                      |
|                      | playground           |                      |
|                      | \"CrypTool-Online\". |                      |
|                      | Code is open-source  |                      |
|                      | on GitHub.           |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpenSSL for Windows  | Works with MSVC++,   | <https://            |
|                      | Builder 3/4/5, and   | slproweb.com/product |
|                      | MinGW. Comes in form | s/Win32OpenSSL.html> |
|                      | of self-install      |                      |
|                      | executables.         |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpenSSL for Solaris  | Versions for Solaris | <http://ww           |
|                      | 2.5 - 11 SPARC and   | w.unixpackages.com/> |
|                      | X86                  |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpensSSL for         | Pre-compiled         | <ht                  |
| Windows, Linux, OSX, | packages at conan.io | tps://www.conan.io>\ |
| Android              | package manager:\    | <https://c           |
|                      | *Windows* x86/x86_64 | onan.io/center/recip |
|                      | (Visual Studio 10,   | es/openssl?version=> |
|                      | 12, 14, 15)\         |                      |
|                      | *Linux* x86/x86_64   |                      |
|                      | (gcc 4.6, 4.8, 4.9,  |                      |
|                      | 5, 6, 7)\            |                      |
|                      | *OSx* (Apple         |                      |
|                      | clang).\             |                      |
|                      | Cross-building ready |                      |
|                      | recipe: Linux ARM,   |                      |
|                      | Android.             |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpenSSL for Windows  | Pre-compiled         | <http://wiki.        |
|                      | Win32/64 1.0.2,      | overbyte.eu/wiki/ind |
|                      | 1.1.0, 1.1.1 and 3.0 | ex.php/ICS_Download> |
|                      | libraries without    |                      |
|                      | external             |                      |
|                      | dependencies,        |                      |
|                      | primarily built for  |                      |
|                      | François Piette\'s   |                      |
|                      | Internet Component   |                      |
|                      | Suite (ICS) for      |                      |
|                      | Embarcadero          |                      |
|                      | (Borland) Delphi and |                      |
|                      | C++ development      |                      |
|                      | tools, but may be    |                      |
|                      | used for any Windows |                      |
|                      | applications. The    |                      |
|                      | OpenSSL DLLs and EXE |                      |
|                      | files are digitally  |                      |
|                      | code signed \'Open   |                      |
|                      | Source Developer,    |                      |
|                      | François PIETTE\',   |                      |
|                      | so applications can  |                      |
|                      | self verify them for |                      |
|                      | corruption.          |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpenSSL for Windows  | OpenSSL 3.3 and 3.0  | [<                   |
|                      | LTS pre-compiled for | https://www.firedaem |
|                      | Microsoft Windows    | on.com/get-openssl>] |
|                      | with no external     | (https://www.firedae |
|                      | dependencies. The    | mon.com/get-openssl) |
|                      | binary distributions |                      |
|                      | can be used          |                      |
|                      | standalone or        |                      |
|                      | integrated into any  |                      |
|                      | Windows application. |                      |
|                      | Installer, EXEs and  |                      |
|                      | DLLs are digitally   |                      |
|                      | signed with          |                      |
|                      | \'FireDaemon         |                      |
|                      | Technologies         |                      |
|                      | Limited\' Extended   |                      |
|                      | Validation (EV) code |                      |
|                      | signing certificate. |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| OpenSSL for NonStop  | Pre-compiled NonStop | [<https:             |
|                      | ia64/x86 executables | //ituglib.connect-co |
|                      | and libraries for    | mmunity.org/apps/Itu |
|                      | the HPE NonStop      | glib/SrchOpenSrcLib. |
|                      | Operating Systems.   | xhtml>](https://itug |
|                      | Threaded versions    | lib.connect-communit |
|                      | are included. The    | y.org/apps/Ituglib/S |
|                      | SPT version depends  | rchOpenSrcLib.xhtml) |
|                      | on FLOSS, otherwise  |                      |
|                      | there are no other   |                      |
|                      | dependencies. 32-bit |                      |
|                      | versions are         |                      |
|                      | available. The       |                      |
|                      | builds are done by   |                      |
|                      | the ITUGLIB          |                      |
|                      | Technical Committee  |                      |
|                      | as part of Connect.  |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+

: Third Party OpenSSL Related Binary Distributions

# Engines

Some third parties provide OpenSSL compatible engines. As for the
binaries above the following disclaimer applies:

**Important Disclaimer**: *The listing of these third party products
does not imply any endorsement by the OpenSSL project, and these
organizations are not affiliated in any way with OpenSSL other than by
the reference to their independent web sites here. In particular any
donations or payments to any of these organizations will not be known
to, seen by, or in any way benefit the OpenSSL project.*

  Product                                          Description                                                                                                                                                                                                                                                                                                                                                                                                                              URL
  ------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------------------
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  Intel® QuickAssist Technology engine             Intel® QuickAssist Technology (http://www.intel.com/content/www/us/en/embedded/technology/quickassist/overview.html) provides acceleration for a number of cryptographic algorithms. QAT_engine adds support for Intel® QuickAssist Technology to OpenSSL-1.1.0 via the ENGINE framework. The definitive list of algorithms exposed into OpenSSL (a subset of those supported in the device) is defined on the associated github page.   <https://github.com/01org/QAT_Engine>
  ATECCX08 engine                                  Support for the Atmel ATECC508A (http://www.atmel.com/devices/ATECC508A.aspx) hardware to provide secure key storage, ECC cryptographic calculations for the ECC NIST P-256 curve, and FIPS certified hardware Random Number Generator.                                                                                                                                                                                                  <https://github.com/AtmelCSO/cryptoauth-openssl-engine>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  GOST engine                                      A reference implementation of the Russian GOST crypto algorithms for OpenSSL. The presence of this engine also enables the built-in OpenSSL support for GOST TLS ciphersuites. (Note: this engine is for OpenSSL version 1.1.0 and above. Previous versions of OpenSSL used a built-in GOST engine)                                                                                                                                      <https://github.com/gost-engine/engine>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  ISARA Radiate Solution Suite OpenSSL Connector   Commercially available engine and source code patch for OpenSSL 1.0.2 branch. The ISARA Radiate OpenSSL Connector lets you implement OpenSSL using quantum safe algorithms. ISARA Radiate (https://www.isara.com/isara-radiate/) gives you the cryptographic building blocks to create applications that will resist attacks by quantum computers.                                                                                       <https://www.isara.com/openssl/1/>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  BEE2EVP engine                                   Implements the Belarusian national cryptography: symmetric and public-key encryption, MAC, AEAD, hashing, digital signature. Encapsulates the Bee2 core cryptographic library into OpenSSL using the EVP interface.                                                                                                                                                                                                                      <https://github.com/bcrypto/bee2evp>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  wolfSSL wolfEngine                               wolfSSL has an OpenSSL engine, wolfEngine. wolfEngine is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL. wolfEngine implements and exposes an OpenSSL engine implementation which wraps the wolfCrypt native API internally. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate #3389.                                                                   <https://github.com/wolfSSL/wolfEngine>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  wolfSSL wolfProvider                             Similar to the wolfEngine above, the wolfSSL team has also created the wolfProvider. The wolfProvider is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL 3.0.0 using the new provider API. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate #3389.                                                                                                      <https://github.com/wolfSSL/wolfProvider>
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            

  : Third Party OpenSSL compatible engines
