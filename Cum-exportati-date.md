Va alegeti de la http://data.gov.ro/dataset un set de date

Creati o clasa
```csharp
 public class ClasaMea: RopLoader
    {       
        public override async Task<RopDocument[]> FillDate()
        {


```

Adaugati in LoadData.cshtml
```csharp
   new Tuple<string, string, bool>("ClasaMea", html(typeof (ClasaMea).AssemblyQualifiedName), names.Contains(typeof (ClasaMea).AssemblyQualifiedName))
```

Faceti comit.

Exemple: 
Medici, Farmacii, StatisticaLocalitati, Casatorii, ParcAuto