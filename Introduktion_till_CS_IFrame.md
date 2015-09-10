


# Introduktion 

CS-IFrame portlet ?r en iFrame portlet i grunden, som har ut?kats med m?jligheten att spara inloggnings uppgifter f?r anv?ndare i en databas.

IFrame tekniken anv?nds f?r komma ?t en existerande extern webbplats. Dessa externa webbtj?nster kr?ver ofta en inloggning f?r att presentera en personaliserad vy av informationen. 

CS-IFrame klarar basic-authentication och enklare formul?r baserade inloggningar. Inloggnings informationen sparas undan efter f?rsta anv?ndningen s? att man automatiskt blir inloggad n?sta g?ng portleten presenteras. 

# Anv?ndning 

F?rsta g?ngen man g?r in p? portleten kommer man till "Credential" sk?rmen d?r man skriver in anv?ndarnamn och l?senord f?r den externa webplatsen.
Om det finns en sparad inloggningsuppgift s? anv?nds dessa och en inloggning g?rs automatiskt. 

Om inloggningen misslyckas tar den externa webbplatsens normala beteende ?ver och man blir vanligtvis h?nvisad till inloggningssidan igen. Dock, denna g?ng ?r det den externa webbplatsens egna inloggningssida och det g?r inte att spara undan inloggnings uppgifterna. S? om felaktiga inloggningsuppgift angivits, eller om inloggningsuppgifterna ?ndrats m?ste man sj?lv g? in p? "Credential" sk?rmen och ?ndra till korrekta uppgifter f?r att f? automatiken att fungera. 

# Portlet konfiguration 

## Formul?rbaserad inloggning 

CS-IFrame skapar ett eget inloggnings formul?r, det ?r d?rf?r viktigt att efterlikna original formul?ret tillr?ckligt mycket f?r att inloggningen skall lyckas.
Det enda dynamiska inneh?ll man kan p?verka ?r anv?ndarnamn och l?senord s? namnen p? dessa formul?r parametrar m?ste konfigureras.
Vart formul?ret skall skickas beh?ver ocks? konfigureras och om det skall skickas som ett GET eller POST anrop.

Inloggningsuppgifterna sparas per inloggad anv?ndare och en nyckel f?r typ av inloggnings uppgift (SiteKey). En siteKey kan ?teranv?ndas av flera CS-IFrame portlets om de externa webbplatserna anv?nder samma inloggningsuppgifter (?ven om inloggningsformul?ret ser olika ut).

## Lagring av inloggningsuppgifter 

Inloggningsuppgifterna sparas i en databas, i tabellen usersitecredentail: 

CREATE TABLE usersitecredential
(
   uid character varying(20) NOT NULL,
   sitekey character varying(50) NOT NULL,
   siteuser character varying(256),
   sitepassword character varying(20),
   CONSTRAINT vaultkey PRIMARY KEY (uid, sitekey)
);

Inloggningsuppgifterna till databasen sparas i Spring konfigurationsfilen "datasource.properties".

L?senorden i usersitecredential krypteras med en reverserbar algoritm (AES). F?r att det skall fungera beh?ver man en nyckel - filen "cv.key".
Denna nyckelfil skall finnas p? classpath f?r att krypteringen skall fungera.
Nyckelfilen kan skapas med CryptoUtilImpl som finns med i koden genom att k?ra CryptoUtilImpl som ett frist?ende program.

Filen cv.key M?STE hanteras konfidenciellt eftersom alla sparade l?senord kan ?terskapas om man har tillg?ng till den.

# Utvecklingsmilj? - Liferay & Eclipse 

Man beh?ver se till att filen `util-taglib.jar` ligger under `$LIFERAY_HOME\tomcat\lib\ext`