# PHP Hash-based Message Authentication Code (HMAC)

Esta é uma biblioteca flexível para utilização de HMAC em PHP. A personalização do algoritmo é simples, assim como sua utilização.

## Estrutura

Um objeto HMAC() recebe (em sua construção) os seguintes elementos:
* HMACAlgorithm: Define o algoritmo utilizado no cálculo do HMAC
* HMACHash: Define a função de hash utilizada por HMACAlgorithm
* HMACKey: Responsável por informar a chave utilizada no HMAC
* HMACNonce: Tipo de [NONCE](https://en.wikipedia.org/wiki/Cryptographic_nonce) a ser utilizado


# Instalação

## Composer
Inclua no seu projeto com o Composer:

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

## Exemplo - Gerando uma assinatura HMAC
