# Primeiro EndPoint.

Nosso primeiro passo será criar uma entidade simples para listagem de fornecedores.

**Importante**: Será utilizada uma base SQL Server para os teste a partir deste ponto. Para construção de sua própria base de dados, que pode ser feita em SQL Server Express, utilize os seguintes arquivos:  [Criação da estrutura do banco](files/sample-model.sql) e [Massa de dados Inícial](files/sample-data.sql).

**Importante**: Este projeto foi feito usando Gradle, desta forma a configuração é no arquivo  _build.gradle_

Começamos este passo na branch [00/end](https://github.com/douglasfernandesjr/cursoSpringBoot/tree/00/end).

## Configurando o spring
1. Edite o arquivo _build.gradle_. [Diff](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/end...01/00#diff-4164ff7a0fe340f7c053d921b76f5e3a). [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/build.gradle).
- Aqui configuramos o JPA e o Acesso ao SQLServer.
- Também configuramos o ModelMapper
2. Vamos editar o _application.properties_, que está no caminho _demo/src/main/resources/_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/end...01/00#diff-2f9378c536c21abf90c8d22c548157c3). [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/resources/application.properties).
- Use a connection string do seu banco de dados.

## Criando o Acesso a Dados
1. Na package _com.example.demo.domain.entities_ crie a classe _Supplier_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/domain/entities/Supplier.java).
2. Na package _com.example.demo.domain.dto.response_ crie a classe _SupplierListResponse_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/domain/dto/response/SupplierListResponse.java).
3. Na package _com.example.demo.domain.mapper_ crie a classe _SupplierMapper_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/domain/mapper/SupplierMapper.java).
4. Na package _com.example.demo.repository_ crie a classe _SupplierRepository_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/repository/SupplierRepository.java).


## Criando o Serviço
1. Na package _com.example.demo.config_ crie a classe _MapperConfig_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/config/MapperConfig.java).
2. Na package _com.example.demo.service_ crie a classe _SupplierService_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/service/SupplierService.java).

## Criando o Controller
1. Na package _com.example.demo.util_ crie a classe _Paths_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/util/Paths.java).
2. Na package _com.example.demo.controller_ crie a classe _SupplierController_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/00/demo/src/main/java/com/example/demo/controller/SupplierController.java).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/end...01/00)

Siga para o próximo tópico: [End Point Completo](https://github.com/douglasfernandesjr/cursoSpringBoot/wiki/endpointcompleto)