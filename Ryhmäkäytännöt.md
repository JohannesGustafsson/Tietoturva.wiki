# Toimialueen ryhmäkäytännöt (Default Domain Policy)

Toimialuetta koskevaan ryhmmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittu kolmesta väärästä salasanasta
* Ainoastaan järjestelmänvalvoja voi avata lukituksen
* Virheellisten salasanojen laskuri nollautuu 24 tunnissa
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella 

## Skripti ryhmäkäytäntöjen dokumentointiin

Ryhnäkäytännöt voi dokumentoida skriptin GPOraportti.ps1 avulla.

```Powershell
# Skripti, joka tuottaa HTML-pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjältä tiedoston nimi ja polku
$Tiedosto = Read-Host -Prompt " Anna tiedoston polku ja nimi"

# Luodaan kaikki GPO:t sisätltävä HTML-raportti ja tallennetaan se
Get-GPOReport -All -ReportType html -Path $Tiedosto
```

## Ryhmäkäytäntöraportti

Viimeisin raportti löytyy code-sivulta