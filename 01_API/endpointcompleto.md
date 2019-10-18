# Primeiro EndPoint.

Agora vamos criar um API para cadastrar produtos para os fornecedores.

Começamos este passo na branch [01/00](https://github.com/douglasfernandesjr/cursoSpringBoot/tree/01/00).

## Ajustando o Util
1. Vamos editar o _application.properties_, que está no caminho _demo/src/main/resources/_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/01/00...01/01#diff-2f9378c536c21abf90c8d22c548157c3). [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/resources/application.properties).
- Para deixar a url da aplicação na configuração.
2. Na package _com.example.demo.util_ crie a classe _ApiProperties_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/util/ApiProperties.java).
3. Na package _com.example.demo.util_ edite a classe _Paths_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/01/00...01/01#diff-1831aab3cd297a15c2168d245668ddd4) [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/util/Paths.java).
- Para adicionar a URL do novo endpoint

## Criando o Acesso a Dados
1. Na package _com.example.demo.domain.entities_ crie a classe _Product _ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/domain/entities/Product.java).
2. Na package _com.example.demo.repository_ crie a classe _ProductRepository_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/repository/ProductRepository.java).
3. Na package _com.example.demo.domain.dto.response_ crie a classe _ProductListResponse_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/domain/dto/response/ProductListResponse.java).
4. Na package _com.example.demo.domain.dto.request_ crie a classe _ProductUpdateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/domain/dto/request/ProductUpdateRequest.java).
5. Na package _com.example.demo.domain.dto.request_ crie a classe _ProductCreateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/domain/dto/request/ProductCreateRequest.java).

## Criando o Serviço
1. Na package _com.example.demo.domain.mapper_ crie a classe _ProductMapper_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/domain/mapper/ProductMapper.java).
2. Na package _com.example.demo.service_ crie a classe _ProductService_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/service/ProductService.java).

## Criando o Controller
1. Na package _com.example.demo.controller_ crie a classe _ProducController_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/main/java/com/example/demo/controller/ProducController.java).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/01/00...01/01)

Siga para o próximo tópico: [End Point Completo](https://github.com/douglasfernandesjr/cursoSpringBoot/wiki/unittest)