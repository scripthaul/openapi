# ScriptHaul API — OpenAPI description

The OpenAPI 3.1 document for the [ScriptHaul API](https://api.scripthaul.com/docs): YouTube transcripts, whole-channel bulk jobs, search, video details, channel pages, channel libraries, and monitors. This file is generated from the API's router, and a test in the private service repository asserts the two never disagree, so what is here is what the server does.

- Interactive reference: [api.scripthaul.com/docs/reference](https://api.scripthaul.com/docs/reference)
- Quickstart: [api.scripthaul.com/docs](https://api.scripthaul.com/docs)
- Official clients: [scripthaul-js](https://github.com/scripthaul/scripthaul-js), [scripthaul-python](https://github.com/scripthaul/scripthaul-python)

Use it to generate a client in any language:

~~~sh
npx @openapitools/openapi-generator-cli generate -i openapi.json -g go -o ./scripthaul-go
~~~

Issues about the description itself are welcome here. Questions about the API go to support@scripthaul.com.
