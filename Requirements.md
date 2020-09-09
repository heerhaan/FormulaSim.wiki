Deze webapplicatie is voornamelijk gemaakt in Visual Studio, het kan echter gerund worden zonder deze IDE.
Wat het wel vereist is dit:
- .NET Core
- SQL server (Ik gebruik MSSQL)

Als het de eerste keer gerund moet worden zonder Visual Studio dan is het ook van belang dat er in Powershell "dotnet tool install --global dotnet-ef" gedaan wordt om toegang te krijgen tot de "dotnet ef" command in de .NET Core CLI. Vervolgens nadat je in appsettings.json een geldige Connectionstring toegevoegd hebt moet Powershell in diezelfde map geopend worden en "dotnet ef database update" gebruikt worden.

Vervolgens kan je de applicatie dan elke keer runnen door wederom in Powershell "dotnet run" te gebruiken en de navigeren naar de aangegeven localhost pagina.