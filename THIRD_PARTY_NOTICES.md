# Third-party notices / Hinweise zu Drittkomponenten

BYOBAI – Bring Your Own Brain to AI · FLYINGFOX CREATIONS · 23 December / Dezember 2026

## Scope / Geltungsbereich

EN: The BYOBAI documentation and its example configurations refer to public third-party components. It does not redistribute the full implementations of the Synology MCP server, MCP Proxy, the MCP Python SDK or the OpenAI Tunnel Client. The example files in this repository are development templates using their documented interfaces and options, not a fully tested installer. No claim is made that all referenced versions are compatible. Third-party components retain their own licenses. The documentation's own terms do not supersede them.

DE: Die BYOBAI-Dokumentation und ihre Beispielkonfigurationen verweisen auf öffentliche Drittkomponenten. Sie verbreitet nicht die vollständigen Implementierungen des Synology MCP Servers, MCP Proxy, MCP Python SDK oder OpenAI Tunnel Clients. Die Beispieldateien in diesem Repository sind Entwicklungsvorlagen auf Grundlage der dokumentierten Schnittstellen und Optionen, kein vollständig getesteter Installer. Eine Kompatibilität aller referenzierten Versionen wird nicht behauptet. Drittkomponenten behalten ihre eigenen Lizenzen; die Nutzungsbedingungen der Dokumentation ersetzen sie nicht.

## Referenced components / Referenzierte Komponenten

| Component and acknowledgement / Komponente und Anerkennung | Source and reference / Quelle und Referenz | Original notices / Originalhinweise |
|---|---|---|
| Synology MCP Server — Tien Chu (vocweb) | [Repository](https://github.com/vocweb/synology-mcp-server); [LICENSE](https://github.com/vocweb/synology-mcp-server/blob/master/LICENSE); documentation 03b/03c | [MIT](LICENSES/vocweb-synology-mcp-server-MIT.txt) |
| MCP Proxy — Sergey Parfenyuk | [v0.13.0](https://github.com/sparfenyuk/mcp-proxy/tree/v0.13.0); [LICENSE](https://github.com/sparfenyuk/mcp-proxy/blob/v0.13.0/LICENSE); documentation 03c/05a | [MIT](LICENSES/mcp-proxy-MIT.txt) |
| OpenAI Tunnel Client — OpenAI | [v0.0.17](https://github.com/openai/tunnel-client/tree/v0.0.17); [LICENSE](https://github.com/openai/tunnel-client/blob/v0.0.17/LICENSE); [NOTICE](https://github.com/openai/tunnel-client/blob/v0.0.17/NOTICE); documentation 03c/05a | [Apache 2.0](LICENSES/openai-tunnel-client-Apache-2.0.txt), [NOTICE](LICENSES/openai-tunnel-client-NOTICE.txt) |
| MCP Python SDK — contributors; original license copyright Anthropic, PBC | [v1.30.0](https://github.com/modelcontextprotocol/python-sdk/tree/v1.30.0); [LICENSE](https://github.com/modelcontextprotocol/python-sdk/blob/v1.30.0/LICENSE); historical reference in 03c | [MIT](LICENSES/mcp-python-sdk-MIT.txt) |

EN: The licenses at the documented upstream base commit and referenced tags, and the default-branch licenses of the first three projects (including the Tunnel Client NOTICE) were retrieved and compared on 23 December 2026; they matched byte for byte. Historical versions are reference evidence, not recommendations to install those versions now. Preserve license and attribution notices when redistributing third-party software or substantial portions, and comply with the applicable license of the actual selected versions and dependencies. For the Apache-licensed Tunnel Client, retain applicable notices and mark modified files when distributing modified versions. This list acknowledges the main directly referenced software, not every transitive dependency of a future installation.

DE: Die Lizenzdateien am dokumentierten Ausgangscommit und an den genannten Tags sowie die Lizenzdateien der Standardzweige der ersten drei Projekte (einschließlich Tunnel Client NOTICE) wurden am 23. Dezember 2026 abgerufen und bytegenau abgeglichen; sie stimmen überein. Historische Versionen dienen als Referenznachweise, nicht als heutige Installationsempfehlung. Bei Weitergabe fremder Software oder wesentlicher Bestandteile Lizenz- und Urheberhinweise erhalten und die Lizenzen der tatsächlich gewählten Versionen und Abhängigkeiten beachten. Beim Apache-lizenzierten Tunnel Client sind bei Weitergabe veränderter Fassungen die anwendbaren Hinweise zu erhalten und geänderte Dateien zu kennzeichnen. Dieses Verzeichnis würdigt die direkt referenzierten Hauptkomponenten, nicht sämtliche transitiven Abhängigkeiten einer zukünftigen Installation.

## Independent development / Eigenständige Entwicklung

EN: Using a documented interface, discussing a concept, drawing inspiration from an approach and copying actual code are different forms of use. Record actual code reuse, dependencies and independent additions separately. Acknowledge useful inspiration voluntarily without misrepresenting independent work as copied code.

DE: Die Nutzung einer dokumentierten Schnittstelle, die Beschreibung eines Konzepts, Inspiration durch einen Ansatz und tatsächliche Codeübernahme sind unterschiedliche Nutzungsformen. Tatsächliche Codeübernahmen, Abhängigkeiten und eigenständige Erweiterungen getrennt dokumentieren. Wertvolle Inspiration freiwillig anerkennen, ohne eigenständige Arbeit als übernommenen Code darzustellen.

See / siehe [chapter 03b](Markdown/03b_Minimalbeispiel.md), [03c](Markdown/03c_Erste_Datei_NAS_ChatGPT.md), [05a](Markdown/05a_Transport_und_Anmeldung.md) and / und [12](Markdown/12_Quellen-und-Status.md).
