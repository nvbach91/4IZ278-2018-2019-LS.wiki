### Návod použití serveru eso.vse.cz

0. Přístup k serveru **eso.vse.cz** je možný pouze ze školní sítě. Pokud se připojujete z domova, musíte se přihlásit do školní VPN pomocí Cisco Any Connect, viz https://internet.vse.cz/vpn/nastaveni-vpn/
1. Spusťte program WinSCP a připojte se pomocí:
    - Host name: **eso.vse.cz**
    - User name: **XNAME**
    - Password: **heslo do InSISu**
2. Zde uvidíte složku **public_html**. Do této složky budete nahrávat veškeré zdrojové kódy.
    - např. jestli v ní máte složku `cv01/index.php`, tak tato stránka bude dostupná na https://eso.vse.cz/~xname/cv01/
3. Vedle ni uvidíte soubor **mysql-heslo.txt**, ve kterém najdete **heslo** do **http://eso.vse.cz/phpmyadmin**