# project beschrijving
Deze applicatie heeft als doeleinde een klant of koopjesjager een makkelijk overzicht te geven waar het goedkoopst boodschappen te halen zijn. 
Als frontend wordt nextjs gebruikt, dit is een javascript framework die gebruik maakt van typescipt.
Voor de back-end wordt nestjs gebruikt.

De webapplicatie laat lijstjes zien van verschillende winkels waar producten kunnen worden toegevoegt. De prijs wordt hier dan van berekend en vergeleken.

## Web application

### Full-stack
Een user interact met de front-end door hier producten toe te voegen. De front-end haalt de gegevens van de toegevoegde producten op bij de back-end.

Via de volgende code word in de front-end de back-end aangeroepen.

```
export async function fetchProducts(userInput) {
  console.log(userInput);
  try {
    const response = await fetch('http://localhost:8000/product/${userInput}');
    const responseBody = await response.text();
    console.log(response)
    console.log(responseBody)
    if (responseBody.trim() !== "") {
      const data = JSON.parse(responseBody);
      console.log(data)
      return data;
    }
  } catch (error) {
    console.error("Error fetching data:", error);
    throw error;
  }
}
```

bijvoorbeeld deze code vraagt om de 5 eerst gevonden producten terug van de back-end en zal via de controller de volgende code aanroepen.

```
async findproducts(name: string) {
    const products = await this.prisma.product.findMany({
      where: {
        name: {
          contains: name,
        },
      },
      take: 5,
    });
  
    if (products.length === 0) {
      throw new NotFoundException(`No products closely resembling the name ${name} found`);
    }
  
    return products;
  }
```
Hiermee krijgt de koopjesjager de gevonden producten uit de database te zien wanneer deze aan de lijst worden toegevoegd.

## Agile method
Dit project word door middel van sprints ingeplant. Deze sprints duren 2 weken. Hierin worden user stories gemaakt en de taken die bij de user stories horen. Deze planning word door middel van jira bijgehouden. 
Een sprintplanning kan er als volgende uitzien:
![image](https://github.com/remcp/koopjesjager-backend/assets/114666486/47b6e822-caf8-410b-9924-345c78f32cec)
