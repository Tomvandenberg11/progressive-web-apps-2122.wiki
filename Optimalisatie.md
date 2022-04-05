Voordat ik optimalisatie aanpassingen had gedaan, kwamen er een aantal problemen naar voren. Bijvoorbeeld dat er geen `apple-touch-icon` is toegevoegd en dat de pagina niet scalable is. Het laatste probleem heb ik opgelost door `user-scalable=no` te verwijderen uit de head, zodat de gebruiker de pagina wel kan scalen. 

Een ander probleem is dat mijn images als `background-image` in CSS werden getoond, in plaats van een `<img/>` tag. Dit heb ik toen verandert, zodat ik gebruik kan maken van `srcset`. 


Ook heb ik compression en cache control toegevoegd aan de applicatie. Compression kan toegevoegd worden door de npm compression package te installeren. Cache control kan in express toegevoegd worden door het volgende stukje code:

```javascript
app.use(/.*-[0-9a-f]{10}\..*/, (req, res, next) => {
  res.setHeader('Cache-Control', 'max-age=365000000, immutable')
  next()
})
```

De font van de website heb ik ingeladen via de head van de website. Ik heb mijn font namelijk van Google Fonts. In de link is het mogelijk om display=swap aan te zetten, zodat eerst een fall-back font geladen wordt als het echte font nog niet gedownload is.
 