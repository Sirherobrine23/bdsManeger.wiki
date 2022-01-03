A small script to manage plugins, textures and add-ons. Keeping up to date with server and integrating with our API.

## Module

This module includes a `class` that starts the platform that will be managed. Returning an `Object` with the plugins installed and available for installation.

## Repository Plugins

The plugins will be saved within a public `URL`, local file or among several supported sites.

## Configuration file to Plugin/Texture/Add-on

Todas a configuração do plugins, texturas e add-ons será salvas dentro do arquivo `config.yaml` ou `config.yml`. outros arquivos de configurações não será suportado, só se utilizar o script Javascript personalizado.

Exemple to pocketmine:

```yml
revision: 1.0
type: plugin
minimun: 4.0
name: VanillaHopper
uuid: 237bd46b-8980-4dda-89eb-a186b075d136
versions:
  - version: 1.3.0
    from: poggit_pmmp
    poggit_id: 148860
```

### Custom script

Você poderá informar um script customizado para obter as versões e extração e configuração do plugins, textura e add-ons.

