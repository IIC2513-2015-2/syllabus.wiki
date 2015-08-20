> Revisen este Gist, está muy bueno: https://gist.github.com/rstacruz/1569572

## Scaffold
Para generar fácilmente recursos puedes hacer:
```
rails generate scaffold User name:string username:string:uniq info:text male:boolean
```

Además de `scaffold`, tienes generadores como:
* `assets`
* `controller`
* `generator`
* `helper`
* `inherited_resources_controller`
* `integration_test`
* `mailer`
* `migration`
* `model`
* `observer`
* `performance_test`
* `resource`
* `responders_controller`
* `scaffold`
* `scaffold_controller`
* `session_migration`
* `task`

## Consola
Recuerda que para acceder a la consola de Rails se hace escribiendo lo siguiente en la terminal:
```shell
rails console
```

Más corto:
```shell
rails c
```

## Servidor
Para inicial el servidor, puedes escribir:
```shell
rails server
```

Más corto:
```shell
rails s
```
