# eVaka -järjestelmän kehitystyöhön liittyvät ohjeet

## React -kehitysohjeet

### Memo -käyttö

Kaikki komponentit pitää oletusarvoisesti kääriä `React.memo()` -funktiolla. Funktion rerender pitää minimoida käyttämällä muissa kuin perustyyppisissä properteissa käärimällä ne useMemo() ja useCallback() -funktioilla.

Komponentin rendausta voidaan debugata joko lisäämällä komponentin mukaan 
`<>`
  `{'console.log("Render!!")'}`
  `<YourComponent>...</YourComponent>`
`</>`

Tai chrome React DevToolsin työkaluilla. 