# Preparando a estrutura!
Este de começarmos o desenvolvimento da nossa API real, vamos criar algumas packages, para fazer a organização padrão no nosso projeto.

Começamos este passo na branch [00/02](https://github.com/douglasfernandesjr/cursoSpringBoot/tree/00/04).

Não vamos criar todas as packages agora, pois como estas são pastas, quando a pasta está vazia ela não é versionada. A proposta é listar e descrever suas responsabilidades

Lista de packages importantes:
- _config_ Classes de configuração, _@Configuration_ do spring.
- _controller_ Classe que representam os Controllers / APIs da aplicação., _@RestController_ do spring.
- _domain_ Modelos de dados da aplicação, e classes responsáveis por conversão e mapemamento de dados. Aqui fica as DTO, Entities, etc.
- _exception_ Todas as Exceções customizadas, e arquivos relacionados, como classes estáticas com lista de mensagens. 
- _repository_ Repositórios de acesso a dados, _@Repository_ do spring.
- _service_ Classe utilizadas para regras de negocios, e integrações com sistemas externos. _@Service_ do spring, entre outros.
- _util_ Constantes com os paths das apis, e helpers gerais.

## Configurações Padrões
1. Dentro da package _com.example.demo.exception_, criem uma nova classe _DataNotFoundException_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/00/05/demo/src/main/java/com/example/demo/exception/DataNotFoundException.java). 

Siga para o próximo tópico: [Primeiro End Point](https://github.com/douglasfernandesjr/cursoSpringBoot/wiki/primeiroendpoint)

