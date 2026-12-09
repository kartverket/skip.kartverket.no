# 🔐 Tilgangsstyring

## Målbilde for tilgangsstyring på SKIP
Vi tilbyr plattformfunksjonalitet som gjør det enkelt for teamene på SKIP å levere sikre tjenester, basert på
prinsipper om least privilege og zero trust, samt bruk av nasjonale felleskomponenter og moderne autentiserings- og
autorisasjonsmekanismer.

En fordel med å tilby slik funksjonaliteten på plattformnivå er at de samme mekanismene kan brukes, på samme måte,
uavhengig av applikasjonen den skal beskytte. Dette gir Kartverket målbarhet og konsistens i hvordan tilgangsstyring
håndteres, uavhengig av applikasjon, team eller divisjon. Innebygd tilgangsstyringsfunksjonalitet i plattformen hjelper
oss å opprettholde et høyt minimumsnivå av sikkerhet i alle applikasjoner.

### Funksjonalitet vi tilbyr
- [Dokumentasjon og anbefalinger](01-valg-av-identitetstilbyder/index.mdx) av relevante identitetstilbydere
- [Klientregistrering](02-klientregistrering/index.mdx) mot relevante identitetstilbydere
- [Innlogging og sesjonshåndtering](03-innlogging/index.mdx)
- [Grovkornet autorisasjon](04-grovkornet-autorisasjon/index.mdx), som lar deg autorisere hvilke requests som slippes gjennom til din applikasjon
- [Finkornet autorisasjon](05-finkornet-autorisasjon/index.mdx) med Open Policy Agent, som hjelper deg å implementere komplekse og domenespesifikke autorisasjonsregler
- [Token Exchange](06-token-exchange/index.mdx)
- [Verktøy for uthenting og validering av tokens](07-token-uthenting-og-validering/index.mdx)
- [Tilpassede, interne grensesnitt](10-grensesnitt-mot-nasjonale-felleslosninger/index.mdx) mot utvalgt funksjonalitet i de 
  nasjonale fellesløsningene

Mye av denne funksjonaliteten tilbys via to Kubernetes-operatorer og tilhørende Kubernetes-ressurser:
- [Ztoperator](08-ztoperator/index.mdx): en Kubernetes-operator for innlogging, sesjonshåndtering og claims-validering, via
  Kubernetes-ressursen `AuthPolicy`
- [Accesserator](09-accesserator/index.mdx): en Kubernetes-operator for token exchange, finkornet autorisasjon, token-uthenting av m2m-tokens og
  token-validering, via Kubernetes-ressursen `SecurityConfig`
