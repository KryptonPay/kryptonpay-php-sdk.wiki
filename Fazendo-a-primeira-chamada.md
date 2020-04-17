Depois de concluir a instalação , você poderá fazer a primeira chamada. Para escrever um aplicativo que use o SDK, você criará seu primeiro script PHP que criará uma transação do Krypton Pay.

### Instruções

Primeiro, crie um arquivo ``first.php`` no local raiz do projeto. Como alternativa, você pode copiar o arquivo completo [aqui]().

#### 1. Carregando o pacote SDK

Carregue automaticamente o pacote SDK. Isso incluirá todos os arquivos e classes no seu carregador automático. Observe que, se você baixou nosso SDK usando o ``Composer``, substitua PayPal-PHP-SDK por ``vendor``. Isso se aplica a todo código de exemplo em nosso SDK.

Caso esteja utilizando o Composer:

```php
<?php
// Used for composer based installation
require __DIR__  . '/vendor/autoload.php';
```

Caso esteja utilizando o Download Direto:

```php
<?php
// Use below for direct download installation
require __DIR__  . '/KryptonPay-PHP-SDK/autoload.php';
```

#### 2. Token de acesso

Forneça o Token de acesso. Substitua o dado por seu Token, que pode ser obtido [aqui](https://kryptonpay.com.br/perfil)

```php
// After Step 1
$apiContext = new KryptonPay\Api\ApiContext();
$apiContext->setApiToken('eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c');
```

#### 3. Ambiente

Forneça o qual ambiente a chamada deverá ser executada:

```php
// After Step 2
$apiContext->setIsSandbox(true);
```

#### 3. Crie uma transação

Forneça o qual ambiente a chamada deverá ser executada:

```php
// After Step 2
$this->transaction->setPaymentType($paymentMethod);
        $this->transaction->setIsQuickSale(false);
        $this->transaction->setApplication(self::ID_APPLICATION_RENOVACAO_ONLINE);
        $this->transaction->setReference(Arr::get($paymentData, 'payment.idOrder'));
```

