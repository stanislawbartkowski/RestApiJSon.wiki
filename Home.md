Welcome to the RestApiJSon wiki!

# RestApi request and response description

| Key | Type | Default | Description 
| - | - | - | - | 
| proc | PYTHON3\|SQL\|SHELL\|RESOURCE| PYTHON3 | Response business logic type 
| format | JSON\|TEXT\|ZIP\|JS\|XML | JSON | Response type
| action | string | (mandatory) | Depends on *proc*
| pars | Table {name, type} | (no params) | REST/API URL query params
