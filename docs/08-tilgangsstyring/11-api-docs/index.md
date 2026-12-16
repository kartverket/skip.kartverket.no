---
title: Kubernetes-ressurser for tilgangsstyring
---

export const css = `
.zt-group { margin: 2rem 0 0.25rem; color: var(--ifm-color-emphasis-600); font-size: 0.75rem; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase; }
.zt-list { border-bottom: 1px solid var(--ifm-color-emphasis-200); }
.zt-item { position: relative; display: flex; flex-wrap: wrap; align-items: baseline; gap: 0.25rem 1rem; padding: 0.7rem 2rem 0.7rem 0.25rem; border-top: 1px solid var(--ifm-color-emphasis-200); }
.zt-item p { margin: 0; }
.zt-item p:first-child { flex: 0 0 13rem; }
.zt-item p + p { flex: 1 1 18rem; color: var(--ifm-color-emphasis-700); font-size: 0.92rem; }
.zt-item a { font-family: var(--ifm-font-family-monospace); font-weight: 600; color: var(--ifm-font-color-base); text-decoration: none; transition: color 0.15s ease; }
.zt-item a::after { content: ''; position: absolute; inset: 0; }
.zt-item::after { content: '→'; position: absolute; right: 0.5rem; top: 50%; transform: translateY(-50%); color: var(--ifm-color-emphasis-500); transition: transform 0.15s ease, color 0.15s ease; }
.zt-item:hover a, .zt-item:hover::after { color: var(--ifm-color-primary); }
.zt-item:hover::after { transform: translate(0.25rem, -50%); }
`;

export const Item = ({children}) => <div className="zt-item">{children}</div>;

<style>{css}</style>

# Kubernetes-ressurser for tilgangsstyring

Her finner du alle Kubernetes-ressursene du kan bruke til tilgangsstyring på SKIP,
med beskrivelse av alle felter i `spec`.
De kan plasseres innenfor følgende kategorier:

<div className="zt-group">Beskytte applikasjonen</div>

<div className="zt-list">

<Item>

[AuthPolicy](./01-ztoperator-authpolicy.mdx)

Validerer tokens, logger inn brukere og autoriserer forespørsler basert på claims i tokenet.

</Item>

</div>

<div className="zt-group">Tokens og finkornet autorisasjon</div>

<div className="zt-list">

<Item>

[SecurityConfig](./02-accesserator-securityconfig.mdx)

Setter opp Texas og OPA ved siden av applikasjonen. Texas konfigureres per identitetstilbyder for validering og uthenting av tokens og token exchange, mens OPA henter regler og data for finkornet autorisasjon fra OPA-bundles i et artefaktregister.

</Item>

</div>

<div className="zt-group">Registrere klienter</div>

<div className="zt-list">

<Item>

[IDPortenClient](./03-digdirator-idportenclient.mdx)

Klient i ID-porten for innlogging av innbyggere.

</Item>

<Item>

[AnsattportenClient](./04-digdirator-ansattportenclient.mdx)

Klient i Ansattporten for innlogging av ansatte på vegne av en virksomhet.

</Item>

<Item>

[MaskinportenClient](./05-digdirator-maskinportenclient.mdx)

Klient i Maskinporten for kommunikasjon mellom virksomheter uten en innlogget bruker.

</Item>

<Item>

[AzureAdApplication](./06-azurerator-azureadapplication.mdx)

Applikasjon i Entra ID for innlogging av ansatte og kommunikasjon mellom tjenester.

</Item>

<Item>

[MaskinportenSchemaResource](./07-altinnator-maskinportenschemaresource.mdx)

Opprettelse og vedlikehold av MaskinportenSchema-ressurser i Altinn, som muliggjør delegering av delegerbare Maskinporten-scopes via Altinn.

</Item>

</div>
