# GeoAgentic: AI-Native Geospatial Interaction

**GeoAgentic** is a conversational AI agent that queries live geospatial infrastructure—cadastral registries, WFS endpoints, and spatial planning databases—and returns answers in plain language.

Traditional GIS workflows require specialized software and complex query languages. GeoAgentic removes these barriers, allowing you to ask natural language questions about land parcels, zoning, building regulations, and property data. Every response is grounded in live data fetched at query time from authoritative sources.

## MCP Server: Slovenia Cadastre

This repository hosts the configuration for the `slovenia-cadastre` MCP endpoint, providing real-time access to Slovenian land data.

### How to Connect

Add this server to your MCP-compatible client (e.g., Claude Desktop, Cursor, or Zed) by adding the following to your configuration file:

```json
{
  "mcpServers": {
    "slovenia-cadastre": {
      "type": "http",
      "url": "http://geoagentic.app/mcp"
    }
  }
}

```
### Supported Tools

The `slovenia-cadastre` tool enables the following operations:

* **Parcel Lookup**: Resolve addresses and details for specific cadastral parcels.
* **Address Geocoding**: Identify parcel information based on street addresses.
* **Building Queries**: Retrieve building specifics and their associated parcels.
* **Spatial Proximity**: Search for parcels near specific GPS coordinates or named locations (e.g., "Tivoli Park, Ljubljana").

### Tool Specification

You can interface with the `slovenia-cadastre` tool using the following schema:

```json
{
  "name": "slovenia-cadastre",
  "description": "Query Slovenian cadastral data: parcels, addresses, buildings, and location-based properties.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "command": { "type": "string", "description": "Command: parcel, address, building, near-coords, or near-location" },
      "parcel_num": { "type": "string" },
      "ko_id": { "type": "string" },
      "street": { "type": "string" },
      "house_number": { "type": "integer" },
      "city": { "type": "string" },
      "lat": { "type": "number" },
      "lon": { "type": "number" },
      "radius": { "type": "integer" }
    },
    "required": ["command"]
  }
}
```

### Capabilities

* **Live Data**: Queries authoritative infrastructure, not cached or static data.
* **No GIS Required**: Direct, conversational access to complex spatial planning databases.
* **Developer Friendly**: All outputs are returned in structured JSON format for seamless integration into AI workflows.

### Learn More

* **Web**: [geoagentic.app](https://geoagentic.app)
* **Interaction**: Experience the GeoAgentic chatbot directly via our web interface.

---

