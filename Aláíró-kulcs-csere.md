<p lang="hu">
# Első szintű címsor

**Lehetőséget biztosítani arra, hogy az aláíró kulcs lecserélhető legyen API hívással, új regisztráció nélkül.**

Az alábbi eljárás teljesen automatikusan végrehajtható, nem szükséges felhasználói tevékenység!  

![Egy szép kép](https://github.com/TamasPill/wiki-expirience/blob/main/docs/wikicontent/Kubizmus.png)

## Második szintű címsor

Több felhasználási módja is lehet: 

A kliens által saját policy-ja miatti, korrumpálódás veszélye vagy egyéb okból szükségesnek minősített kulcscsere lebonyolítása 
Ez lehetne az alapja egy M2M key retention policy kialakításának, 
Ha később szükségesnek látszik válik az aláíró kulcs hosszának növelése, ott is alkalmazható ez az eljárás. 
Lépései nagyjából a következőképpen nézhetnének ki:

***

* A kliens generál (vagy elővesz valahonnan) egy aszimmetrikus kulcspárt.  
* A nyilvános kulcsot a meglévő aláíró kulccsal hitelesített üzenetben megküldi a NAV-nak. 
> A NAV generál egy új aláíró kulcsot, és a kapott nyilvános kulccsal titkosítva megküldi a kliensnek (a titkosításra az esetleges man-in-the-middle támadás miatt van szükség, így biztosan end-to-end titkosított forgalom zajlik, ami kivédi az ilyen támadást). 
* A kliens küld egy nyugtát az új aláíró kulccsal hitelesítve.
  * A nyugta vételekor a NAV "nyugdíjazza" a régi aláíró kulcsot, és aktiválja az újat. 

Lorem ipsum dokumentum:
[Dokumentum megtekintése](https://github.com/TamasPill/wiki-expirience/blob/main/docs/wikicontent/Lorem%20Ipsum%20sz%C3%B6veg.pdf)

Itt meg egy másik oldal:
[Második oldal](https://github.com/TamasPill/wiki-expirience/wiki/M%C3%A1sodik-oldal)

## XML kódrészlet:

```xml
<Chain_elem>
	<FieldGroup_120544>
	<!-- true -->
		<Field_0TXXXXB033A>Igen</Field_0TXXXXB033A>
	</FieldGroup_120544>
</Chain_elem>
```

## Yaml kódrészlet

```yaml
openapi: 3.0.0
x-generator-comment: 'Generalt service: NavM2mAdozo'
info:
  title: NavM2mAdozo
  description: OpenAPI leíró a NAV M2M Adózó adatszolgáltatáshoz.
  version: '1.0'
```
<details>
<summary> táblázat megjelenítése </summary>

# Táblázat

|első|második|harmadik|negyedik|
|:-|:-:|-:|:-:|
|a|1|q|9|
|b|2|w|8|
|c|3|e|7|
|d|4|r|6|
|e|5|t|5|
|f|6|z|4|

</details>
</p>