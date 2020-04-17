Depois de concluir a instalação , você poderá fazer a primeira chamada. Para escrever um aplicativo que use o SDK, você criará seu primeiro script PHP que criará uma transação do Krypton Pay.

### Instruções

Primeiro, crie um arquivo ``first.php`` no local raiz do projeto. Como alternativa, você pode copiar o arquivo completo [aqui](https://gist.github.com/KryptonPay/69798dbc97e9f498c86ad0b280eca243).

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

#### 4. Crie uma transação

4.1 Inicie uma transação incluindo os dados mencionados aqui:

```php
// After Step 3
$transaction = new KryptonPay\Api\Transaction();
$transaction->setPaymentType(KryptonPay\Api\ApiContext::SLIPBANK);
$transaction->setIsQuickSale(false);
$transaction->setApplication(1);
$transaction->setReference('0001');
```

4.2 Crie um objeto pagador:

```php
$payerAddress = new KryptonPay\Api\Address();
$payerAddress->setStreet('Rua A');
$payerAddress->setNumber('1');
$payerAddress->setDistrict('Bairro');
$payerAddress->setZipCode('12345678');
$payerAddress->setComplement('Complemento');
$payerAddress->setStateInitials('MG');
$payerAddress->setCityName('Belo Horizonte');
$payerAddress->setCountryName('Brasil');

$payer = new KryptonPay\Api\Payer();
$payer->setType(KryptonPay\Api\ApiContext::PERSON_NATURAL);
$payer->setBirthDate('1995-08-06');
$payer->setName('Nome Pagador');
$payer->setIdentity('12345678911');
$payer->setEmail('usuario@provedor.com');
$payer->setPhone('31999999999');
$payer->setAddress($payerAddress);

$transaction->setPayer($payer);
```

4.3 Crie um objeto item:

```php
$item = new KryptonPay\Api\Item();
$item->setCode('0001');
$item->setDescription('Item nome');
$item->setUnitPrice(1.0);
$item->setQuantity(1);
$transaction->addItem($item); 
```

4.4 **Opcionalmente**, crie um objeto Split:

```php
$split = new KryptonPay\Api\Split();
$split->setDocument('12345678911');
$split->setValue(1.00);
//Value or Tax
//$split->setTax(1.00);
$transaction->addSplit($split);
```

4.5 Crie um objeto com o método de pagamento escolhido:

* Boleto bancário

```php
$slipBank = new KryptonPay\Api\Slip();
$slipBank->setValue(1.00);
$slipBank->setInstruction('Pagar em qualquer correspondente bancário');
$slipBank->setDueDate('2050-01-01');
$slipBank->addObservation('Observação 01');
$slipBank->addObservation('Observação 02');

$transaction->setSlip($slipBank);
```

* Cartão de Crédito

```php
$cardholderAddress = new KryptonPay\Api\Address();
$cardholderAddress->setStreet('Rua A');
$cardholderAddress->setNumber('1');
$cardholderAddress->setDistrict('Bairro');
$cardholderAddress->setZipCode('12345678');
$cardholderAddress->setComplement('Complemento');
$cardholderAddress->setStateInitials('MG');
$cardholderAddress->setCityName('Belo Horizonte');
$cardholderAddress->setCountryName('Brasil');

$creditCard = new KryptonPay\Api\CreditCard();
$creditCard->setValue(5.00);
$creditCard->setNumberInstallments(1);
$creditCard->setExpirationDate('2050-01-01');
$creditCard->setSaleDescription('LOJA*TESTE*COMPRA-123');
$creditCard->setCardNumber('1111222233334444');
$creditCard->setFirstName('John');
$creditCard->setLastName('Doe');
$creditCard->setCardholder('John Doe');
$creditCard->setSecurityCode('111');
$creditCard->setMonthExpiration('01');
$creditCard->setYearExpiration('25');
$creditCard->setAddress($cardholderAddress);
$this->transaction->setCreditCard($creditCard);
```

#### 5. Criando uma chamada

Inclua a transação no contexto da API e inicie a chamada de transação passando o objeto contexto:

```php
// After Step 4
try {
    $apiContext->setTransaction($transaction);
    return KryptonPay\Api\KryptonPay::createPayment($apiContext);
}
catch (\Exception $e) {
    // This will print the detailed information on the exception.
    //REALLY HELPFUL FOR DEBUGGING
    echo $ex->getData();
}
```


