O [Composer](https://getcomposer.org/) é a maneira recomendada de instalar o SDK. Como alternativa, se você preferir não usar o Composer, mas quiser instalar nosso SDK, faça isso fazendo um download direto

Atualmente, o Krypton Pay PHP SDK está disponível em [Packagist](https://packagist.org/packages/kryptonpay/kryptonpay-php-sdk) . Para usá-lo em seu projeto, você precisa incluí-lo como uma dependência no arquivo ``composer.json`` de seu projeto.

## Instruções

#### 1. Baixe o [Composer](https://getcomposer.org/) se ainda não estiver instalado.

#### 2. Vá para o diretório de seu projeto. Se você não tiver um, basta criar um diretório.

```shell
$ cd project
```

#### 3. Execute o comando de instalação do SDK via _composer_

```shell
$ composer require kryptonpay/kryptonpay-php-sdk
```

Obs.: Substitua o ``composer`` por ``composer.phar``, se necessário. A saída deve ser algo como isto:

```shell
Using version ^2.0 for kryptonpay/kryptonpay-php-sdk
./composer.json has been updated
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 16 installs, 0 updates, 0 removals
  - Installing symfony/polyfill-mbstring (v1.15.0): Loading from cache
  - Installing symfony/var-dumper (v5.0.7): Loading from cache
  - Installing tightenco/collect (v7.6.1): Downloading (100%)         
  - Installing symfony/polyfill-ctype (v1.15.0): Loading from cache
  - Installing symfony/inflector (v5.0.7): Loading from cache
  - Installing symfony/property-access (v5.0.7): Loading from cache
  - Installing symfony/serializer (v5.0.7): Loading from cache
  - Installing ralouphie/getallheaders (3.0.3): Downloading (100%)         
  - Installing psr/http-message (1.0.1): Downloading (100%)         
  - Installing guzzlehttp/psr7 (1.6.1): Downloading (100%)         
  - Installing guzzlehttp/promises (v1.3.1): Downloading (100%)         
  - Installing guzzlehttp/guzzle (6.5.2): Downloading (100%)         
  - Installing symfony/translation-contracts (v2.0.1): Loading from cache
  - Installing symfony/translation (v5.0.7): Loading from cache
  - Installing nesbot/carbon (2.32.2): Loading from cache
  - Installing kryptonpay/kryptonpay-php-sdk (2.0.16): Downloading (100%)         
Writing lock file
Generating autoload files

```

#### 4. É isso aí. Você tem o Krypton Pay PHP SDK instalado!