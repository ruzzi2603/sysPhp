# Desenvolvimento do CodeIgniter 4

[![Status da Build](https://travis-ci.org/codeigniter4/CodeIgniter4.svg?branch=develop)](https://travis-ci.org/codeigniter4/CodeIgniter4)
[![Estado da Cobertura](https://coveralls.io/repos/github/codeigniter4/CodeIgniter4/badge.svg?branch=develop)](https://coveralls.io/github/codeigniter4/CodeIgniter4?branch=develop)
<br>

## O que é o CodeIgniter?

O CodeIgniter é um framework web full-stack em PHP, leve, rápido, flexível e seguro.

Mais informações podem ser encontradas no [site oficial](http://codeigniter.com).

Este repositório contém apenas o código-fonte do CodeIgniter 4. A versão 4 é uma reescrita completa para trazer a qualidade e o código para uma versão mais moderna,

mantendo intactos muitos dos elementos que fizeram com que as pessoas adorassem o framework ao longo dos anos.

**Este é um código em pré-lançamento e não deve ser utilizado em sites de produção.**

Mais informações sobre os planos para a versão 4 podem ser encontradas no [anúncio](http://forum.codeigniter.com/thread-62615.html) nos fóruns.

### Documentação

O [User Guide](https://codeigniter4.github.io/userguide/) é a documentação principal do CodeIgniter 4.

O Manual do Utilizador atual, **em desenvolvimento**, pode ser encontrado [aqui](https://codeigniter4.github.io/CodeIgniter4/).

Tal como o restante framework, este é um trabalho em progresso e sofrerá alterações ao longo do tempo na sua estrutura, explicações, etc.

Poderá também estar interessado na [documentação da API](https://codeigniter4.github.io/api/) dos componentes da framework.

## Alteração importante no index.php

O ficheiro index.php já não está na raiz do projeto! Foi movido para dentro da pasta *public*,
para maior segurança e separação dos componentes.

Isto significa que deve configurar o seu servidor web para "apontar" para a pasta *public* do seu projeto,
e não para a raiz do projeto. Uma prática melhor seria configurar um host virtual para apontar para lá. Uma má prática seria apontar o seu servidor web para a raiz do projeto e esperar aceder ao *public/...*, uma vez que o resto da sua lógica e o
 frameworks estão expostos.

**Por favor** leia o guia do utilizador para uma melhor explicação de como funciona o CI4!

A atualização e a implementação do guia do utilizador estão um pouco complicadas neste momento, mas estamos a trabalhar nisso!

## Gestão de Repositório

Utilizamos o Github Issues para acompanhar os **BUGS** e os pacotes de trabalho de **DESENVOLVIMENTO** aprovados.

Utilizamos o nosso [fórum](http://forum.codeigniter.com) para fornecer SUPORTE e discutir
PEDIDOS DE RECURSOS.

Se abrir uma issue aqui relacionada com suporte ou com um pedido de recurso, ela
será encerrada! Se não tiver a certeza se encontrou um bug, abra primeiro um tópico no fórum -
alguém pode ter encontrado o mesmo problema.

Antes de abrir uma nova issue no Github, verifique se o seu bug já não foi
relatado ou corrigido.

Usamos pull requests (PRs) para CONTRIBUIÇÕES para o repositório.
Estamos à procura de contribuições que abordem um dos bugs reportados ou
pacotes de trabalho aprovados.

Não utilize um PR como forma de pedido de recurso.

As contribuições não solicitadas serão consideradas apenas se se enquadrarem bem
no roadmap do framework.

Recorde-se que alguns componentes que faziam parte do CodeIgniter 3 estão a ser movidos
para pacotes opcionais, com os seus próprios repositórios.

## Contribuindo

Estamos a **aceitar** contribuições da comunidade!

Tentaremos gerir o processo, adicionando um label ["help wanted"](https://github.com/codeigniter4/CodeIgniter4/labels/help%20wanted) àqueles em que nos 
especificamente interessados em determinado momento. Participe na discussão destes problemas e avise-nos 
se quiser liderar algum deles.

Neste momento, não estamos à procura de contribuições fora do âmbito, apenas aquelas que seriam consideradas parte da nossa evolução controlada!

Por favor, leia a secção [*Contribuindo para o CodeIgniter*](https://github.com/codeigniter4/CodeIgniter4/blob/develop/CONTRIBUTING.md) no manual do utilizador.

## Requisitos do Servidor

É necessário o PHP versão 7.2 ou superior, com as seguintes extensões instaladas:

- [intl](http://php.net/manual/en/intl.requirements.php)
- [libcurl](http://php.net/manual/en/curl.requirements.php) se planeia utilizar a biblioteca HTTP\CURLRequest

Além disso, certifique-se de que as seguintes extensões estão ativadas no seu PHP:

- json (ativado por defeito - não desativar)
- xml (ativado por defeito - não desativar)
- [mbstring](http://php.net/manual/en/mbstring.installation.php)
- [mysqlnd](http://php.net/manual/en/mysqlnd.install.php)

## Executando Testes do CodeIgniter

As informações sobre como executar o conjunto de testes do CodeIgniter podem ser encontradas no Ficheiro [README.md](tests/README.md) no diretório de testes.
 
