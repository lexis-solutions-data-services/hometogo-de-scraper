## HomeToGo DE Scraper

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.1` |
| **Last Update** | Nov 30, 2025 |

---



![banner](https://i.imgur.com/lc6fEMV.pngg)

**Welcome to the HomeToGo DE Scraper!** This actor extracts vacation rental listings and details from HomeToGo Germany (`hometogo.de`). It collects structured data such as titles, amenities, coordinates, ratings, images, and more.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-pgOO42j3SvewTqTvN-gPf9ZAOWX8-idSPmFcptx_1757504935067.jpeg" alt="Hometogo.de Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/hometogo-de-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


### Introduction

The scraper paginates search results and visits property detail pages to output rich, structured data. You can start by passing a destination (location keyword: city, province/state, region/area, or country) or direct start URLs.

### Use Cases

- **Market research**: Analyze rental supply, pricing ranges, and amenities in a region.
- **Aggregation**: Build feeds of listings filtered by dates, occupants, and property features.
- **Competitor tracking**: Monitor availability and highlights for selected destinations.

## Input 📥

Provide one of the following entry points:

- **startUrls** (array of `{ url: string }`): Mix of search and detail URLs at `hometogo.de`.
- **destination** (string): Location keyword (city, province/state, region/area, or country); the actor resolves it via autocomplete and builds the search URL automatically.
- **maxItems** (number): Hard cap on number of items to extract.
- **proxyConfiguration** (object): Standard Apify proxy configuration.
- **debugMode** (boolean): Enable verbose logs.
- **dateFrom**, **dateTo** (string, ISO or parseable): Stay window. If one is provided, both are required.
- **page** (number): Starting page for list queries.
- **adults** (number)
- **children** (string[]): Child ages; appended as `childrenAges[]` query params.
- **bedrooms**, **bathrooms** (number)
- **minPricePerNight**, **maxPricePerNight** (number, in EUR)
- **properties** (array of keys) and/or individual property flags: `petsAllowed`, `pool`, `internet`, `terrace`, `airConditioning`, `garage`, `kitchen`, `garden`, `tv`, `dishwasher`, `barbecue`, `washingMachineAvailable`, `smokingNotAllowed`, `noDogs`, `whirlpool`, `cot`, `smokingAllowed`, `sauna`, `microwave`, `fireplace`, `fishing`, `detached`, `accessible`, `fenced`
- **types** (array of keys) and/or individual type flags: `holidayHouse`, `holidayApartment`, `holidayPark`, `farm`, `castle`, `campingSuite`, `hotel`, `pension`, `bedAndBreakfast`, `otherAccommodation`, `boat`, `dedicatedRoom`, `hostel`, `sharedRoom`, `agriturismo`
- **saleTypes** (array) and/or `alwaysInstantlyBookable` (boolean)
- **amenities** (object map of amenity -> boolean)
- **rating**, **toWater**, **toSki** (string)

Example input by destination:

```json
{
  "destination": "Berlin, Germany",
  "dateFrom": "2025-06-10",
  "dateTo": "2025-06-15",
  "adults": 2,
  "children": ["6"],
  "bedrooms": 2,
  "bathrooms": 1,
  "minPricePerNight": 60,
  "maxPricePerNight": 180,
  "petsAllowed": true,
  "internet": true,
  "garden": true,
  "rating": "4",
  "maxItems": 50,
  "proxyConfiguration": { "useApifyProxy": true },
  "debugMode": false
}
```

Example input with direct URLs:

```json
{
  "startUrls": [
    { "url": "https://www.hometogo.de/search/5460aeae078f7?toWater=4&toSki=5" }
  ],
  "maxItems": 20,
  "proxyConfiguration": { "useApifyProxy": true }
}
```

Example output item:

```json
{
  "id": "9dfcaac9bed8eec473043d83bfe1c3fc",
  "url": "https://www.hometogo.de/rental/9dfcaac9bed8eec473043d83bfe1c3fc",
  "title": "Ferienhaus mit Garten | Panoramablick | Neben dem Strand | Hunde erlaubt",
  "objectTitle": null,
  "primaryTitle": "100 m² Ferienhaus ∙ 7 Gäste ∙ 3 Schlafzimmer",
  "secondaryTitle": "Ferienhaus mit Garten | Panoramablick | Neben dem Strand | Hunde erlaubt",
  "tiledMultiUnitHeadline": "100 m²  ∙ 3 Schlafzimmer ∙ 7 Gäste",
  "unitTitle": "100 m² Ferienhaus",
  "allowMessageHomeOwner": true,
  "bathrooms": 1,
  "bedrooms": 3,
  "description": "Freuen Sie sich auf einen schönen Urlaub in diesem attraktiven Ferienhaus nahe einem See.<br><br>Das Haus ist hell und ansprechend eingerichtet, hier finden Sie alles, was für einen gelungenen Urlaub nötig ist. Sie haben 3 Schlafzimmer und 1 Bad zur Verfügung und genießen einen wunderschönen Panoramablick auf die umliegende Landschaft. <br><br>Spazieren Sie an den See und genießen Sie herrliche Tage voller Badespaß und Sonne. Restaurants und Einkaufsmöglichkeiten befinden sich ebenfalls in unmittelbarer Nähe. <br> <br>Genießen Sie Ihren Aufenthalt in diesem schönen Ferienhaus.",
  "registrationNumber": "IT043017C2ILDQXSL5   043017-LOC-00005",
  "fishing": "",
  "lat": 43.041102,
  "lon": 13.16854,
  "htgRatings": null,
  "images": [
    "//cdn.hometogo.net/medium/v1/6d6/795/bb649e80ce7e811735d9896130.jpg",
    "//cdn.hometogo.net/medium/v1/f26/de7/0cbd6a1bef742a5a41b438dfd1.jpg"
  ],
  "location": "San Lorenzo Al Lago, Fiastra, Italien",
  "infoGroups": [
    {
      "title": "In der Nähe",
      "name": "surroundings",
      "list": [
        "Grenzt an Naturschutzgebiet",
        "250 m zum Wasser",
        "400 m zu den Einkaufsmöglichkeiten",
        "500 m zum Restaurant",
        "100 m zur nächsten Stadt"
      ]
    }
  ],
  "logo": [
    "https://cdn.hometogo.net/assets/media/pics/216_90/616953e332ddb.png"
  ],
  "multiUnitDetails": "3 Schlafzimmer; max. 7 Gäste; 100 m²; 1 Doppelbett & 2 Einzelbetten & 1 Sofa; Panoramablick",
  "niceId": "HJCSU8X",
  "ownerLegalTitle": "Gastgeber",
  "ownerLegalDescriptions": [
    "Das Angebot wird von einem professionellen Anbieter erstellt. Dieser Gastgeber hat sich verpflichtet, Produkte und Dienstleistungen anzubieten, die den Vorschriften des EU-Rechts entsprechen."
  ],
  "ownerComplianceTitle": "Lizenznummer",
  "ownerComplianceLabels": [
    "IT043017C2ILDQXSL5",
    "IT043017C2ILDQXSL5   043017-LOC-00005"
  ],
  "ownerRulesPolicies": [
    {
      "label": "Rauchen verboten",
      "allowed": false
    }
  ],
  "partnerProgram": false,
  "persons": 7,
  "petFriendly": true,
  "propertyAddress": null,
  "provider": "Novasol",
  "providerLink": "https://www.hometogo.de/deeplink/?params=eJwNyjEOwjAMAMC_eIVKTmxK41cw9AOp7UgZqqAQulT8nd58J1QDgWRFc9a0uS3uyk9CJltoKx6UisIdRt39M_L-vnrE-JgwTchrmIVZAt0wCuL1Suvqa3v1dlTzDjL6139_P_oe-A",
  "ratings": {
    "reviewCount": 1,
    "reviewsWithTextCount": 0,
    "value": "10,0",
    "maxStarValue": "5,0",
    "starValue": "5,0",
    "label": "Exzellent",
    "category": 5,
    "stars": 5,
    "message": "",
    "starMessage": "Durchschnittliche Bewertung: 5,0 von 5",
    "countLabel": "1 Bewertung"
  },
  "rentalObjectId": "9820add40e2c8daa",
  "rooms": [
    {
      "roomType": "2 Schlafzimmer",
      "beds": ["1 Doppelbett"],
      "properties": [],
      "sleepingCapacity": "Für 2 Personen",
      "icons": ["double_bed"]
    }
  ],
  "salesArguments": [
    {
      "type": "rating",
      "slot": 1000000,
      "props": {
        "icon": "star-empty",
        "label": "Exzellent",
        "descriptionText": "[strong]Gäste lieben diese Unterkunft![/strong] Sie hat eine Bewertung von 5,0."
      }
    }
  ],
  "type": "Ferienhaus",
  "videos": [],
  "currency": "EUR",
	"dataCollectedTimestamp": "2025-09-05 04:56",
	"price": 107,
	"duration": 7
}
```

## How many listings can it extract?

Up to `maxItems`. Set a high value to retrieve more results; the actor paginates automatically while respecting the cap.

## Why use this scraper?

- **Targeted**: Fine-grained filtering by dates, occupants, price, types, and features.
- **Rich data**: Titles, coordinates, images, amenities, owner compliance, ratings, and more.

## FAQ 💬

- **Can I combine `startUrls` and `destination`?** Yes. Both can be provided; each valid URL is scheduled.
- **Do I need both `dateFrom` and `dateTo`?** Yes—if either is used, both must be provided.
- **What if the destination is unknown?** The actor queries HomeToGo autocomplete and uses the first suggestion returned by the site to build the URL; if no suggestions are returned, it logs a warning and skips building the URL.

## Need to scrape other real estate platforms?

Check out our other property and rentals scrapers on Apify:

- [Kamernet Scraper](https://apify.com/lexis-solutions/kamernet-scraper) - Rooms and apartments
- [Immovlan Scraper](https://apify.com/lexis-solutions/immovlan) - BE listings
- [OnTheMarket Scraper](https://apify.com/lexis-solutions/onthemarket-com-scraper) - UK property
- [Boligsiden Scraper](https://apify.com/lexis-solutions/boligsiden-dk-scraper) - DK property
- [Hemnet Scraper](https://apify.com/lexis-solutions/hemnet-se-scraper) - SE property
- [HouseSigma Scraper](https://apify.com/lexis-solutions/housesigma) - CA listings

---

**Need help or want a custom solution?**

Lexis Solutions is a certified Apify Partner. We can help with custom data extraction projects.

Contact us via Email at `scraping@lexis.solutions` or on LinkedIn: [Lexis Solutions](https://www.linkedin.com/company/lexis-solutions)
