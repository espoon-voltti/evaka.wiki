# Varda kehitysohjeet

Varda integraatio on toteutettu `VardaUpdateService` -luokassa.

## Varda reset

Varda reset on toiminto joka poistaa lapsen kaiken vanhan varda-datan vardasta, ja vie lapsen koko vardahistorian sinne uudelleen.

Varda päivityksen piirissä on ne lapset jotka on lisätty `varda_reset_child` tauluun. 

Resetointi kaikille resetoimattomille lapsille (eli löytyy reset taulusta reset_timestamp = null) ajetaan esim

`curl -vv -X POST http://evaka-srv.internal.espoon-voltti.fi/varda-dev/reset-children?addNewChildren=false`

