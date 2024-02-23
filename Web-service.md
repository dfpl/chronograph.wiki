# Chronoweb REST web service

Chronoweb is an open-source web information system that analyzes temporal information diffusion with a unified RESTful web service. Users are able to create, retrieve, update, delete, and traverse graph elements such as vertices, edges, vertex events and edge events. Furthermore, the server allows subscribing a specific vertex source with an incremental computation program.

## Resource Pattern in regular expression

The following resource pattern enables to represent a graph element in a unified way.
- Vertex: ^[^|_]+$
- Edge: ^[^|_]+\\|[^|_]+\\|[^|_]+$
- VertexEvent: ^[^|_]+_[+-]?[0-9]+$
- EdgeEvent: ^[^|_]+\\|[^|_]+\\|[^|_]+_[+-]?[0-9]+$

## CRUD example
- Create or Update an edge event
```bash
HTTP.PUT /graph/{edgeEventID}
```
- Retrieve an edge event
```bash
HTTP.GET /graph/{edgeEventID}
```
- Delete an edge event
```bash
HTTP.DELETE /graph/{edgeEventID}
```

## OpenAPI 3.1 Specification

The full description of the web service can be found in the followings: 
- [Chronoweb OpenAPI 3.1 specification](https://github.com/dfpl/chronograph/blob/main/openapi/chronoweb.json)
- [over Swagger-UI](https://app.swaggerhub.com/apis/BJW0829/Chronoweb/1.0.0)