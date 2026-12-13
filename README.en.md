# h1756

[Español](README.md) · English · [h1756.es](https://h1756.es/)

**Financial data from Spain and the European Union, with a date and an official source for each figure.**

I bring together public records from the CNMV, ESMA, GLEIF and Banco de España. You can look up a figure online and check it against the original document.

## Query the data from your AI assistant

[Connection guide](https://mcp.h1756.es/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=es.h1756.mcp&version=latest)

Add `https://mcp.h1756.es/mcp` as a remote MCP server. Try these questions and ask for links to the sources.

- What do the official records and risk profile show for Banco Santander (ES0113900J37)?
- What does ESMA report about liquidity for Solaria (ES0165386014), and which short positions has the CNMV published?

## Financial data websites

| Website | What you can look up | Source | Data as of |
|---|---|---|---|
| [ISIN España](https://isin-es.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | Which instruments have a Spanish ISIN, a Spanish issuer in GLEIF or a listing in Spain? | ESMA FIRDS · GLEIF · BORME | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fisin-es.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [DLT register](https://isin-es.h1756.es/dlt?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | Which DLT issues appear in the records of CNMV-registered ERIRs? | CNMV (ERIR) | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fisin-es.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [OpenVenue](https://openvenue.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | Where does an instrument trade in Europe, who issued it and is it eligible as ECB collateral? | ESMA FIRDS · GLEIF · BCE | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopenvenue.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [Short positions](https://shorts.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | Who has disclosed net short positions since 2010, and in which issuers? | CNMV | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fshorts.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [Fund disclosures](https://fondos-watch.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | What disclosures has the CNMV published about a fund, SICAV or other collective investment vehicle? | CNMV | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ffondos-watch.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [Sanctions](https://sanciones.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | Which sanctions have Banco de España and the CNMV published, and what has changed? | Banco de España · CNMV | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsanciones.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [Listed company accounts](https://cuentas.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | What did Spanish listed companies report each year? Missing items are marked as undisclosed and kept separate from zero values. | ESEF reports (filings.xbrl.org) · GLEIF | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcuentas.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |
| [AI in banking](https://banca-ia.h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) | How do statements by banks about AI compare with official employment and branch figures? | Banco de España · AEB · INE | ![](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fbanca-ia.h1756.es%2Festado.json&query=%24.data_as_of&label=&color=0b7285) |

The dates come from each website's public `estado.json` file and show the latest period covered.

## Check the figures

Each website explains its methodology and links to source documents. For example, you can reproduce the short position totals using the CNMV spreadsheet.

## Other projects

Explore [h1756.es](https://h1756.es/?utm_source=github&utm_medium=profile&utm_campaign=perfil-2026-12) for public data on jobs, civil service exams, scholarships, grants, transport and healthcare waiting lists.

The code is private. Each publisher's terms apply to its data.

[Contact @rllzops on X](https://x.com/rllzops)
