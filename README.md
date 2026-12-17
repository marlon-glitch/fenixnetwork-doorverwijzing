# fenixnetwork.nl

Stuurt bezoekers van fenixnetwork.nl tijdelijk door naar https://fenixagency.nl (sinds 17 dec 2026).

## Hoe het werkt

GitHub Pages toont `index.html` (en `404.html` voor elk ander adres); die stuurt meteen door en houdt het pad vast.
Bij Mijndomein staan hiervoor drie DNS-regels:

| Type | Naam | Nu | Was |
|---|---|---|---|
| A | fenixnetwork.nl | 185.199.108.153 | 213.249.67.10 |
| AAAA | fenixnetwork.nl | 2606:50c0:8000::153 | 2a01:448:2001::10 |
| CNAME | www.fenixnetwork.nl | marlon-glitch.github.io. | bestond niet |

## Opruimen als het domein naar Cloudflare gaat

1. Neem deze drie regels niet mee naar Cloudflare; de site krijgt daar zijn eigen koppeling.
2. Zet de doorstuurregel van fenixagency.nl naar fenixnetwork.nl pas aan als dit niet meer actief is. Anders sturen ze elkaar in een rondje door.
3. Haal daarna het domein uit de Pages-instellingen en archiveer deze repo.
