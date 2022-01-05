A small script to manage plugins, textures and add-ons. Keeping up to date with server and integrating with our API.

## Module

Será uma módulo independente para o gerenciamento de Plugins, texturas e add-ons. Mas por enquanto só funciona com o Pocketmine-MP (Bds Platform: `pocketmine`). importe o módulo e utilise a função `PluginManeger` para iniciar o gerenciamento para a plataforma especificada.

## Repository Plugins

As configurações do plugins será salvas no repository ([este repository](https://github.com/The-Bds-Maneger/Plugins_Repository)) no seguinte path `<platform/<fist letter lower>/<Plugin name>/config.y[a]ml`.

## Configuration file to Plugins

Todas a configuração do plugins, texturas e add-ons será salvas dentro do arquivo `config.yaml` ou `config.yml`. outros arquivos de configurações não será suportado, só se utilizar o script Javascript personalizado.

Exemple to pocketmine:

```yml
revision: v1
type: plugin
minimun: 4.0 # Ainda não foi implorando.
name: VanillaHopper
versions:
  - version: 1.3.0
    from: poggit_pmmp
    poggit_id: 148860
  - version: 1.2.0
    from: poggit_pmmp
    # omit poggit_id to download from API url
```

General example:

```yml
revision: v1
type: <plugin|texture|custom>
name: <Plugin Name>
versions:
  # <Example>
  #
  # From Poggit pmmp with ID
  - version: <String Version>
    type: poggit_pmmp
    poggit_id: <String|Number>
  # From Poggit without ID
  - version: <String Version>
    type: poggit_pmmp
  # From Direct Url
  - version: <String Version>
    type: url
    url: https://goog.le/ani8187amala
  # From Github release Pages
  - version: <String Version>
    type: github_release
    repository: <Github Repository>
    file_name: <String File Name|undefined>
  # file directly repository
  - version: <String Version>
    type: file
    file: <File path on Repository>
```

### Custom script

Você poderá informar um script customizado para obter as versões e extração e configuração do plugins, textura e add-ons.

