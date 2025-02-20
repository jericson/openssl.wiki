::: {#globalWrapper}
::: {#column-content}
::: {#content .mw-body role="main"}
[]{#top}

::: {.mw-indicators .mw-body-content}
:::

# Binaries {#firstHeading .firstHeading lang="en"}

::: {#bodyContent .mw-body-content}
::: {#siteSub}
From OpenSSLWiki
:::

::: {#contentSub lang="en" dir="ltr"}
:::

::: {#jump-to-nav}
:::

[Jump to navigation](#column-one){.mw-jump-link}[Jump to
search](#searchInput){.mw-jump-link}

::: {#mw-content-text .mw-content-ltr lang="en" dir="ltr"}
::: mw-parser-output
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
page](https://github.com/sponsors/openssl){.external .text
rel="nofollow"}. Alternatively consider becoming a [corporate
sponsor](https://www.openssl.org/support/donations.html){.external .text
rel="nofollow"}.**

Use these OpenSSL derived products at your own risk; these products have
not been evaluated or tested by the OpenSSL project.

\

  ----------------------- ----------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  Product                 Description             URL

  OpenSSL for Web (using  OpenSSL 3.0 ported to   OpenSSL-React app: [https://github.com/cryptool-org/openssl-webterm](https://github.com/cryptool-org/openssl-webterm){.external .free rel="nofollow"}\
  WebAssembly)            WebAssembly (in October Basic Wasm terminal: [https://github.com/cryptool-org/wasm-webterm](https://github.com/cryptool-org/wasm-webterm){.external .free rel="nofollow"}\
                          2021). Uses Emscripten  Running sample: [https://www.cryptool.org/en/cto/openssl](https://www.cryptool.org/en/cto/openssl){.external .free rel="nofollow"}
                          and xterm.js to emulate 
                          a terminal in your      
                          browser. WASI binaries  
                          are supported too. The  
                          Wasm execution happens  
                          using WebWorkers if the 
                          browser supports them.  
                          Originally developed    
                          for the cryptology      
                          playground              
                          \"CrypTool-Online\".    
                          Code is open-source on  
                          GitHub.                 

  OpenSSL for Windows     Works with MSVC++,      [https://slproweb.com/products/Win32OpenSSL.html](https://slproweb.com/products/Win32OpenSSL.html){.external .free rel="nofollow"}
                          Builder 3/4/5, and      
                          MinGW. Comes in form of 
                          self-install            
                          executables.            

  OpenSSL for Solaris     Versions for Solaris    [http://www.unixpackages.com/](http://www.unixpackages.com/){.external .free rel="nofollow"}
                          2.5 - 11 SPARC and X86  

  OpensSSL for Windows,   Pre-compiled packages   [https://www.conan.io](https://www.conan.io){.external .free rel="nofollow"}\
  Linux, OSX, Android     at conan.io package     [https://conan.io/center/recipes/openssl?version=](https://conan.io/center/recipes/openssl?version=){.external .free rel="nofollow"}
                          manager:\               
                          *Windows* x86/x86_64    
                          (Visual Studio 10, 12,  
                          14, 15)\                
                          *Linux* x86/x86_64 (gcc 
                          4.6, 4.8, 4.9, 5, 6,    
                          7)\                     
                          *OSx* (Apple clang).\   
                          Cross-building ready    
                          recipe: Linux ARM,      
                          Android.                

  OpenSSL for Windows     Pre-compiled Win32/64   [http://wiki.overbyte.eu/wiki/index.php/ICS_Download](http://wiki.overbyte.eu/wiki/index.php/ICS_Download){.external .free rel="nofollow"}
                          1.0.2, 1.1.0, 1.1.1 and 
                          3.0 libraries without   
                          external dependencies,  
                          primarily built for     
                          François Piette\'s      
                          Internet Component      
                          Suite (ICS) for         
                          Embarcadero (Borland)   
                          Delphi and C++          
                          development tools, but  
                          may be used for any     
                          Windows applications.   
                          The OpenSSL DLLs and    
                          EXE files are digitally 
                          code signed \'Open      
                          Source Developer,       
                          François PIETTE\', so   
                          applications can self   
                          verify them for         
                          corruption.             

  OpenSSL for Windows     OpenSSL 3.3 and 3.0 LTS [https://www.firedaemon.com/get-openssl](https://www.firedaemon.com/get-openssl){.external .text rel="nofollow"}
                          pre-compiled for        
                          Microsoft Windows with  
                          no external             
                          dependencies. The       
                          binary distributions    
                          can be used standalone  
                          or integrated into any  
                          Windows application.    
                          Installer, EXEs and     
                          DLLs are digitally      
                          signed with             
                          \'FireDaemon            
                          Technologies Limited\'  
                          Extended Validation     
                          (EV) code signing       
                          certificate.            

  OpenSSL for NonStop     Pre-compiled NonStop    [https://ituglib.connect-community.org/apps/Ituglib/SrchOpenSrcLib.xhtml](https://ituglib.connect-community.org/apps/Ituglib/SrchOpenSrcLib.xhtml){.external
                          ia64/x86 executables    .text rel="nofollow"}
                          and libraries for the   
                          HPE NonStop Operating   
                          Systems. Threaded       
                          versions are included.  
                          The SPT version depends 
                          on FLOSS, otherwise     
                          there are no other      
                          dependencies. 32-bit    
                          versions are available. 
                          The builds are done by  
                          the ITUGLIB Technical   
                          Committee as part of    
                          Connect.                
  ----------------------- ----------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------

  : Third Party OpenSSL Related Binary Distributions

# [Engines]{#Engines .mw-headline}[[\[]{.mw-editsection-bracket}[edit](/index.php?title=Binaries&action=edit&section=1 "Edit section: Engines")[\]]{.mw-editsection-bracket}]{.mw-editsection}

Some third parties provide OpenSSL compatible engines. As for the
binaries above the following disclaimer applies:

**Important Disclaimer**: *The listing of these third party products
does not imply any endorsement by the OpenSSL project, and these
organizations are not affiliated in any way with OpenSSL other than by
the reference to their independent web sites here. In particular any
donations or payments to any of these organizations will not be known
to, seen by, or in any way benefit the OpenSSL project.*

  ------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
  Product                                          Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      URL
  Intel® QuickAssist Technology engine             Intel® QuickAssist Technology ([http://www.intel.com/content/www/us/en/embedded/technology/quickassist/overview.html](http://www.intel.com/content/www/us/en/embedded/technology/quickassist/overview.html){.external .free rel="nofollow"}) provides acceleration for a number of cryptographic algorithms. QAT_engine adds support for Intel® QuickAssist Technology to OpenSSL-1.1.0 via the ENGINE framework. The definitive list of algorithms exposed into OpenSSL (a subset of those supported in the device) is defined on the associated github page.   [https://github.com/01org/QAT_Engine](https://github.com/01org/QAT_Engine){.external .free rel="nofollow"}
  ATECCX08 engine                                  Support for the Atmel ATECC508A ([http://www.atmel.com/devices/ATECC508A.aspx](http://www.atmel.com/devices/ATECC508A.aspx){.external .free rel="nofollow"}) hardware to provide secure key storage, ECC cryptographic calculations for the ECC NIST P-256 curve, and FIPS certified hardware Random Number Generator.                                                                                                                                                                                                                                           [https://github.com/AtmelCSO/cryptoauth-openssl-engine](https://github.com/AtmelCSO/cryptoauth-openssl-engine){.external .free rel="nofollow"}
  GOST engine                                      A reference implementation of the Russian GOST crypto algorithms for OpenSSL. The presence of this engine also enables the built-in OpenSSL support for GOST TLS ciphersuites. (Note: this engine is for OpenSSL version 1.1.0 and above. Previous versions of OpenSSL used a built-in GOST engine)                                                                                                                                                                                                                                                              [https://github.com/gost-engine/engine](https://github.com/gost-engine/engine){.external .free rel="nofollow"}
  ISARA Radiate Solution Suite OpenSSL Connector   Commercially available engine and source code patch for OpenSSL 1.0.2 branch. The ISARA Radiate OpenSSL Connector lets you implement OpenSSL using quantum safe algorithms. ISARA Radiate ([https://www.isara.com/isara-radiate/](https://www.isara.com/isara-radiate/){.external .free rel="nofollow"}) gives you the cryptographic building blocks to create applications that will resist attacks by quantum computers.                                                                                                                                       [https://www.isara.com/openssl/1/](https://www.isara.com/openssl/1/){.external .free rel="nofollow"}
  BEE2EVP engine                                   Implements the Belarusian national cryptography: symmetric and public-key encryption, MAC, AEAD, hashing, digital signature. Encapsulates the Bee2 core cryptographic library into OpenSSL using the EVP interface.                                                                                                                                                                                                                                                                                                                                              [https://github.com/bcrypto/bee2evp](https://github.com/bcrypto/bee2evp){.external .free rel="nofollow"}
  wolfSSL wolfEngine                               wolfSSL has an OpenSSL engine, wolfEngine. wolfEngine is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL. wolfEngine implements and exposes an OpenSSL engine implementation which wraps the wolfCrypt native API internally. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate #3389.                                                                                                                                                                                           [https://github.com/wolfSSL/wolfEngine](https://github.com/wolfSSL/wolfEngine){.external .free rel="nofollow"}
  wolfSSL wolfProvider                             Similar to the wolfEngine above, the wolfSSL team has also created the wolfProvider. The wolfProvider is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL 3.0.0 using the new provider API. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate #3389.                                                                                                                                                                                                                              [https://github.com/wolfSSL/wolfProvider](https://github.com/wolfSSL/wolfProvider){.external .free rel="nofollow"}
  ------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------

  : Third Party OpenSSL compatible engines
:::
:::

::: printfooter
Retrieved from
\"[https://wiki.openssl.org/index.php?title=Binaries&oldid=3239](https://wiki.openssl.org/index.php?title=Binaries&oldid=3239){dir="ltr"}\"
:::

::: {#catlinks .catlinks .catlinks-allhidden mw="interface"}
:::

::: visualClear
:::
:::
:::

::: visualClear
:::
:::

::: {#column-one lang="en" dir="ltr"}
## Navigation menu

::: {#p-cactions .portlet role="navigation" aria-labelledby="p-cactions-label"}
### Page actions {#p-cactions-label lang="en" dir="ltr"}

::: pBody
-   [[Page](/index.php/Binaries "View the content page [c]"){accesskey="c"}]{#ca-nstab-main}
-   [[Discussion](/index.php?title=Talk:Binaries&action=edit&redlink=1 "Discussion about the content page (page does not exist) [t]"){rel="discussion"
    accesskey="t"}]{#ca-talk}
-   [[Edit](/index.php?title=Binaries&action=edit "Edit this page [e]"){accesskey="e"}]{#ca-edit}
-   [[History](/index.php?title=Binaries&action=history "Past revisions of this page [h]"){accesskey="h"}]{#ca-history}
:::
:::

::: {#p-cactions-mobile .portlet role="navigation" aria-labelledby="p-cactions-mobile-label"}
### Page actions {#p-cactions-mobile-label lang="en" dir="ltr"}

::: pBody
-   [[Page](/index.php/Binaries "Page")]{#ca-nstab-main-mobile}
-   [[Discussion](/index.php?title=Talk:Binaries&action=edit&redlink=1 " (page does not exist)"){rel="discussion"}]{#ca-talk-mobile}
-   [[More](#p-cactions)]{#ca-more}
-   [[Tools](#p-tb "Tools")]{#ca-tools}
-   [[In other languages](#p-lang "In other languages")]{#ca-languages}
:::
:::

::: {#p-personal .portlet role="navigation" aria-labelledby="p-personal-label"}
### Personal tools {#p-personal-label lang="en" dir="ltr"}

::: pBody
-   [Not logged in]{#pt-anonuserpage}
-   [[Talk](/index.php/Special:MyTalk "Discussion about edits from this IP address [n]"){accesskey="n"}]{#pt-anontalk}
-   [[Contributions](/index.php/Special:MyContributions "A list of edits made from this IP address [y]"){accesskey="y"}]{#pt-anoncontribs}
-   [[Log
    in](/index.php?title=Special:UserLogin&returnto=Binaries "You are encouraged to log in; however, it is not mandatory [o]"){accesskey="o"}]{#pt-login}
:::
:::

::: {#p-logo .portlet role="banner"}
[](/index.php/Main_Page "Visit the main page"){.mw-wiki-logo}
:::

::: {#sidebar}
::: {#p-navigation .portlet .generated-sidebar role="navigation" aria-labelledby="p-navigation-label"}
### Navigation {#p-navigation-label lang="en" dir="ltr"}

::: pBody
-   [[Main
    page](/index.php/Main_Page "Visit the main page [z]"){accesskey="z"}]{#n-mainpage-description}
-   [[Recent
    changes](/index.php/Special:RecentChanges "A list of recent changes in the wiki [r]"){accesskey="r"}]{#n-recentchanges}
-   [[Random
    page](/index.php/Special:Random "Load a random page [x]"){accesskey="x"}]{#n-randompage}
-   [[Help about
    MediaWiki](https://www.mediawiki.org/wiki/Special:MyLanguage/Help:Contents)]{#n-help-mediawiki}
:::
:::

::: {#p-search .portlet role="search"}
### Search {#p-search-label lang="en" dir="ltr"}

::: {#searchBody .pBody}
 
:::
:::

::: {#p-tb .portlet role="navigation" aria-labelledby="p-tb-label"}
### Tools {#p-tb-label lang="en" dir="ltr"}

::: pBody
-   [[What links
    here](/index.php/Special:WhatLinksHere/Binaries "A list of all wiki pages that link here [j]"){accesskey="j"}]{#t-whatlinkshere}
-   [[Related
    changes](/index.php/Special:RecentChangesLinked/Binaries "Recent changes in pages linked from this page [k]"){rel="nofollow"
    accesskey="k"}]{#t-recentchangeslinked}
-   [[Special
    pages](/index.php/Special:SpecialPages "A list of all special pages [q]"){accesskey="q"}]{#t-specialpages}
-   [[Printable
    version](javascript:print(); "Printable version of this page [p]"){rel="alternate"
    accesskey="p"}]{#t-print}
-   [[Permanent
    link](/index.php?title=Binaries&oldid=3239 "Permanent link to this revision of the page")]{#t-permalink}
-   [[Page
    information](/index.php?title=Binaries&action=info "More information about this page")]{#t-info}
:::
:::
:::

[](#sidebar "navigation"){#sidebar-toggle
.menu-toggle}[](#p-personal "user tools"){#p-personal-toggle
.menu-toggle}[](#globalWrapper "back to top"){#globalWrapper-toggle
.menu-toggle}
:::

::: visualClear
:::

::: {#footer .mw-footer role="contentinfo" lang="en" dir="ltr"}
::: {#f-copyrightico .footer-icons}
[![the OpenSSL License](){width="88" height="31"
loading="lazy"}](http://www.openssl.org/source/license.html)
:::

::: {#f-poweredbyico .footer-icons}
[![Powered by
MediaWiki](/resources/assets/poweredby_mediawiki_88x31.png){srcset="/resources/assets/poweredby_mediawiki_132x47.png 1.5x, /resources/assets/poweredby_mediawiki_176x62.png 2x"
width="88" height="31" loading="lazy"}](https://www.mediawiki.org/)
:::

-   [This page was last edited on 6 June 2024, at 10:57.]{#lastmod}
-   [Content is available under [the OpenSSL
    License](/index.php/License "License") unless otherwise
    noted.]{#copyright}
-   [[Privacy
    policy](/index.php/OpenSSLWiki:Privacy_policy "OpenSSLWiki:Privacy policy")]{#privacy}
-   [[About
    OpenSSLWiki](/index.php/OpenSSLWiki:About "OpenSSLWiki:About")]{#about}
-   [[Disclaimers](/index.php/OpenSSLWiki:General_disclaimer "OpenSSLWiki:General disclaimer")]{#disclaimer}
:::
:::
