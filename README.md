# <img src="https://www.koozali.org/images/koozali/Logo/Png/Koozali_logo_2016.png" width="25%" vertical="auto" style="vertical-align:bottom"> smeserver-manager-locale

SMEServer Koozali developed git repo for smeserver-manager-locale smeserver

## Wiki
<br />https://wiki.koozali.org/

## Bugzilla
Show list of outstanding bugs: [here](https://bugs.koozali.org/buglist.cgi?quicksearch=smeserver-manager-locale)

## Description

smeserver-manager-locale contains the localization catalogs for the Koozali SME Server smeserver-manager web interface. 

Translations are stored as gettext PO files organized by module and language under root/usr/share/smanager/lib/SrvMngr/I18N/po/<Module>/<lang>.po (for example Dnf/en.po, Dnf/de.po). 

Each module’s en.po provides the English reference strings used by the UI, while other language files contain the corresponding translated msgstr values; untranslated or pending entries may be left empty or marked with an (en)... placeholder. 

These catalogs are used by smeserver-manager to render localized interface text.
