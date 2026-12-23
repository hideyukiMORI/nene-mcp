---
layout: home
hero:
  name: 'nene-mcp'
  text: 'MCP-Brücke für NeNe'
  tagline: Standalone Composer stdio MCP — NENE2-Kataloge.
  actions:
    - theme: brand
      text: Loslegen →
      link: /de/tutorial/getting-started
    - theme: alt
      text: Packagist
      link: https://packagist.org/packages/hideyukimori/nene-mcp
    - theme: alt
      text: NENE2 (PHP)
      link: https://hideyukimori.github.io/NENE2/
features:
  - icon: 📦
    title: Installation über Composer
    details: 'composer require hideyukimori/nene-mcp — kein NeNe-Fork nötig. vendor/bin/nene-mcp startet über stdio für Cursor, Claude Desktop und andere MCP-Hosts.'
  - icon: 🔌
    title: NENE2-kompatible Kataloge
    details: Die eingecheckte docs/mcp/tools.json bildet OpenAPI-Operationen auf MCP-Tools ab. NENE2_LOCAL_*-Aliasse für Umgebungsvariablen werden akzeptiert und erleichtern die Angleichung.
  - icon: 🛡️
    title: Sichere Standardwerte
    details: Schreib-Tools arbeiten ohne Bearer-Token fail-closed. HTTP-Weiterleitungen wird nicht gefolgt. Doppelte Katalognamen werden beim Laden abgelehnt.
  - icon: ⚡
    title: Minimale Oberfläche
    details: Das eingebaute Tool nene_mcp_about genügt für den Smoke-Test am ersten Tag. Den Katalog ergänzen Sie, sobald HTTP-Tools bereitstehen — bis dahin lassen Sie TOOLS_JSON weg.
  - icon: 🔗
    title: Teil des Ökosystems
    details: PHP-Laufzeit in NENE2/NeNe; TypeScript-Client in nene2-js; MCP bleibt in diesem Paket — kein Framework-Fork.
  - icon: 🔬
    title: Geprüft durch Field Trials
    details: Qualitätsorientierte Field-Trial-Methodik mit Einzelberichten, PHPUnit, Regressionsprüfung in der CI und Issue-gesteuerten Korrekturen.
---
