# Databaser

Her finner du informasjon om hvordan du kommer i gang med en PostgreSQL-database på SKIP. Databasetjenester driftes av [Team Databaseplattform](https://kartverketgroup.slack.com/archives/C02NYBLRFJS)  kontakt oss på [Slack!](https://kartverketgroup.slack.com/archives/C02NYBLRFJS).

## Database utenfor SKIP

Trenger du database som ikke kjører på SKIP (PostgreSQL Oracle eller MSSQL?) Ta kontakt med [Team Databaseplattform](https://kartverketgroup.slack.com/archives/C02NYBLRFJS)
Dersom du allerede har en database utenfor SKIP, som du trenger tilgang til fra en applikasjon på SKIP
Da er det to ting du må gjøre:

- Bestill brannmuråpning for databasen ved å opprette en sak i PureService. F.eks.:
  Jeg ønsker å bestille en brannmursåpning for en database som skal aksesseres fra SKIP. Det er clusteret “atkv3-dev” som trenger å nå “XXXX.statkart.no” på TCP port XXXX.
- Sett opp tilgang til databasen i Kubernetes. I Skiperator gjøres dette ved hjelp av external accessPolicies. Her må applikasjonen definere at den skal kunne snakke med den eksterne serveren som databasen lever på.

```yaml
accessPolicy:
  outbound:
    external:
    - host: XXXX.statkart.no
      ip: "XXX.XXX.XXX.XXX"
      ports:
        name: db
        port: 5432
        protocol: TCP
```


## 🐘 PostgreSQL på SKIP
Denne løsningen er basert på [CloudNativePG](https://cloudnative-pg.io/docs/).
Du bestiller selv opp databaser på SKIP med [ArgoKit](https://github.com/kartverket/argokit).
I denne løsningen får du en database som automatisk provisjoneres av CNPG på kort tid, med backup, overvåking og alarmer.
Du kan selv enkelt restore basen din eller gjøre endringer etter den er rullet ut.
Kommunikasjonen er kryptert med SSL, og SKIP håndterer automatisk sertifikater og DNS.
Databaseteamet følger med på alarmer fra databasen din, men det er også ditt ansvar.


### Hva trenger jeg? 

1. Et [app-repo](https://skip.kartverket.no/docs/applikasjon-utrulling/argo-cd/hva-er-et-apps-repo) på GitHub

2. Installer [ArgoKit-submodulen](https://skip.kartverket.no/docs/applikasjon-utrulling/argokit/installation-guide) i app-repoet ditt

3. Opprette roller i GSM på forhånd.
   Før du provisjonerer en database, må du selv opprette roller og passord til databasebrukerne dine i Google Secret Manager. \
   Navngi hemmelighetene slik: `pg-role-NAVN`, for eksempel `pg-role-lars`.

```json
{
"username":"lars",
"password":"et_veldig_bra_passord"
}
```

### Slik kommer du i gang

Eksempler på oppsett finnes i ArgoKit-repo:

- [Enkel](https://github.com/kartverket/argokit/blob/main/v2/examples/dbOnprem-no-extension.jsonnet)
- [Med extensions](https://github.com/kartverket/argokit/blob/main/v2/examples/dbOnprem.jsonnet)
- [Avansert](https://github.com/kartverket/argokit/blob/main/v2/examples/dbOnprem-advanced.jsonnet)
- [Restore](https://github.com/kartverket/argokit/blob/main/v2/examples/dbOnprem-Restore.jsonnet)

Kopier eksempelet inn i app repoet ditt i mappen `./env/atkv3-dev-stateful/` om det er dev eller `./env/atkv3-prod-stateful/`om det er prod

 I tillegg til jsonnet-fila for selve databasen trenger man også å legge til en [config.json](../03-applikasjon-utrulling/09-argo-cd/07-configuring-apps-repositories-with-configjson.md) på samme sted, f.eks. `./env/atkv3-dev-stateful/config.json`. Denne må minst inneholde. Endre eksmeplet til dine behov.

```json
{
  "namespaceLabels": {
      "custom.skip.kartverket.no/cnpg": "true"
  }
}
```

Standardverdier gir alle databaser en replika i tillegg til primær (to databaseinstanser totalt).
Dette medfører stor fordel mtp. driftsstabilitet og åpner for lastbalansering.
 I tillegg blir det automatisk opprettet ukentlige backups og PointInTimeRecovery.  
For databaser som krever stor kapasitet for lesing kan vi tilby ytterligere replikaer.


Vi har innført et system med T-skjortestørrelser. Per nå: `S`, `M`, `L`, `XL`. Førstnevnte er standard og anbefales benyttet frem til noe mer kreves. Denne kan settes som f.eks. `resourceSize: 'S',` i deres jsonnet-fil.

| Størrelse | memory         | cpu.request |
|-----------|----------------|-------------|
| `S`       | 1Gi            | 500m        |
| `M`       | 2Gi            | 1000m       |
| `L`       | 8Gi            | 1500m       |
| `XL`      | 16Gi           | 2000m       |


## Databasen er klar, Hvordan kobler jeg til ?

### Fra PCen min
:::warning
Det er påkrevd at tilkoblinger til databasen inneholder følgende to parametere: `sslmode=require` og `sslnegotiation=direct`. 
:::
Her er det viktig å merke seg at sslnegotionation=direct er relativt ny og krever oppdaterte biblioteker for å benytte. 
I Java-biblioteker angir man med camelCase: `sslNegotiation=direct` 

Man får en URL for skriv/les og en URL til ren les, f.eks. `DATABASENAVN-write.db-dev.kartverket-intern.cloud` og `DATABASENAVN-read.db-dev.kartverket-intern.cloud`.  
Eksempel:  `jdbc:postgresql://DATABASENAVN-write.db-dev.kartverket-intern.cloud:5432/DATABASENAVN?user=BRUKERNAVN&password=DITT_SIKRE_PASSORD&sslMode=require&sslNegotiation=direct`


### Fra en applikasjon på SKIP

For å koble til med applikasjon fra SKIP trenger man åpne for utgående trafikk. F.eks. med ArgoKit:

```jsonnet
{
  + app.withOutboundPostgres('DBCLUSTER-write.pg.db-dev.kartverket-intern.cloud', '10.40.10.41')
}
```

Eller manuelt:

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: cluster-local-postgres
spec:
  addresses:
    - 10.40.10.41
  endpoints:
    - address: 10.40.10.41
  exportTo:
    - .
  hosts:
    - DBCLUSTER-write.pg.atkv3-dev-stateful.kartverket-intern.cloud
  ports:
    - name: postgres-port
      number: 5432
      protocol: TCP
  resolution: STATIC
```

### Hvordan overvåker jeg databasen min?
Det ligger [dashboard her](https://monitoring.kartverket.cloud/d/cloudnative-pg-dba/cloudnativepg?from=now-1h&to=now&timezone=browser&var-datasource=P3C08CCCD0A204B5D&var-operatorNamespace=&var-namespace=tokenx-db&var-cluster=tokendings-db-cluster&var-instances=$__all&refresh=30s)

### Hvordan er rollene tenkt i løsningen?
Det benyttes såkalte «managed roles», slik at du deklarativt definerer rollene du ønsker i oppsettet ditt. 
Det er mulig å opprette roller utenom. Det er noen [gotchas](https://cloudnative-pg.io/documentation/1.20/declarative_role_management/)
Trenger du flere roller etter basen er opprettet, legg dem til i google secret manager og så i jsonett filen din.
commit og løsningen hånterer resten


### Kan jeg opprette flere baser i etterkant med f.eks. `CREATE DATABASE`?
Dette er teknisk mulig, men det er tiltenkt én database per deployment av hensyn til backup, restore og andre komplikasjoner.

### Oppgradering?
Databaseteamet er ansvarlig for å holde PostgreSQL og løsningen oppdatert.
Den vil automatisk få sikkerhetsoppdateringer uten nedetid (tilkoblingene vil bli brutt).
Du må selv utføre major-versjonsoppgraderinger ved å spinne opp en ny database med ny versjon og migrere data med en valgfri metode.
Vi hjelper deg gjerne.



### Hvordan gjenoppretter jeg en backup?
For å gjenopprette data ruller du ut en helt ny database på samme måte som den opprinnelige. Den nye databasen blir bootstrappet fra backupen din.
Det vil si at det blir en helt ny deployment. Når den er ferdig, kjøres restore fra angitt backup til angitt tidspunkt. 
Hvis du ikke angir et tidspunkt, gjenopprettes den nyeste tilgjengelige backupen. [Her er lenken til restore-eksemplet](https://github.com/kartverket/argokit/blob/main/v2/examples/dbOnprem-Restore.jsonnet).

 Nå kan du dumpe ut hele databasen eller kun de datene du ønsker og importere de i den opprinnelige databasen.
Er den opprinnelige databasen helt knust kan du bare fortsette å kjøre workloaden din på restore databasen.

### Jeg får ikke tak i databasen min lenger, hva gjør jeg nå?
Sjekk overvåkingen. Det kan skyldes full disk. 
Ta kontakt med [Team Databaseplattform](https://kartverketgroup.slack.com/archives/C02NYBLRFJS).

### Jeg har full disk på databasen
Øk storage size gi i jsonett filen din og commit.


## Database i public cloud

Det jobbes med å tilby PostgreSQL-databaser på SKIP i public cloud, på linje med on-prem-miljøene.
Det er også et oppsett for å kjøre Cloud SQL på Google Public Cloud.

Se [Cloud SQL for PostgreSQL](./03-cloud-sql.md) for mer informasjon om hvordan du setter opp og tar i bruk Cloud SQL for PostgreSQL.
