# PHP Hash-based Message Authentication Code (HMAC)

Esta é uma biblioteca flexível para utilização de HMAC em PHP. A personalização do algoritmo é simples, assim como sua utilização.

Veja também como utiliza-la para autenticação de cliente/servidor em API's HTTP:
[rb-sphinx-hmac-zf2](https://github.com/reinaldoborges/rb-sphinx-hmac-zf2/wiki)

## Estrutura

Um objeto HMAC() recebe (em sua construção) os seguintes elementos:
* HMACAlgorithm: Define o algoritmo utilizado no cálculo do HMAC
* HMACHash: Define a função de hash utilizada por HMACAlgorithm
* HMACKey: Responsável por informar a chave utilizada no HMAC
* HMACNonce: Tipo de [NONCE](https://en.wikipedia.org/wiki/Cryptographic_nonce) a ser utilizado


# Instalação

## Composer
Inclua no seu projeto com o Composer:
```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/reinaldoborges/rb-sphinx-hmac.git"
    }
  ],
  "require": {
    "rb/sphinx-hmac": "dev-develop"
  }
}
```

## Exemplos

### Gerar assinatura HMAC
```php
use RB\Sphinx\Hmac\HMAC;
use RB\Sphinx\Hmac\Algorithm\HMACv0;
use RB\Sphinx\Hmac\Hash\PHPHash;
use RB\Sphinx\Hmac\Key\StaticKey;
use RB\Sphinx\Hmac\Nonce\SimpleTSNonce;

$hmacClient = new HMAC( new HMACv0(), new PHPHash('sha1'), new StaticKey( 'SEGREDO123' ), new SimpleTSNonce ( 4 ) );
$hmacClient->setKeyId ( 'IDaplicacao' );
$hmac = $hmacClient->getHmac ( 'minha mensagem' );
echo 'Nonce: ', $hmacClient->getNonceValue(), PHP_EOL;
echo 'HMAC: ', $hmac;
```

### Verificar assinatura HMAC
```php
use RB\Sphinx\Hmac\HMAC;
use RB\Sphinx\Hmac\Algorithm\HMACv0;
use RB\Sphinx\Hmac\Hash\PHPHash;
use RB\Sphinx\Hmac\Key\StaticKey;
use RB\Sphinx\Hmac\Nonce\SimpleTSNonce;
use RB\Sphinx\Hmac\Exception\HMACException;

$hmacServer = new HMAC( new HMACv0(), new PHPHash('sha1'), new StaticKey( 'SEGREDO123' ), new SimpleTSNonce ( 4 ) );
$hmacServer->setKeyId ( 'IDaplicacao' );
$hmacServer->setNonceValue ( $nonceRecebido );
try {
    $hmacServer->validate ( $mensagemRecebida, $hmacRecebido );
    echo 'HMAC Válido', PHP_EOL;
} catch( HMACException $exception ) {
    echo 'HMAC Inválido: ', $exception->getMessage(), PHP_EOL;
}
```

### IMPORTANTE
Os parâmetros de configuração do HMAC (algoritmo, função de hash e tipo de nonce) devem ser os mesmos para cliente e para o servidor. Para verificar essa configuração pode-se utilizar `HMAC->getDescription()`

# Personalização

Para personalizar a biblioteca, estenda as classes de algoritmo, hash, nonce e chave. Use as existentes como exemplo.