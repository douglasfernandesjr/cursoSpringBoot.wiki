# Unit Test

Agora a ideia é gerar unit tests simples.

Começamos este passo na branch [01/end](https://github.com/douglasfernandesjr/cursoSpringBoot/tree/01/end).

Todos os testes são feitos _demo/src/test/java/_. Aonde teremos que criar novamente as packages.

## Alteração Base
1. Altere a classe _DemoApplicationTests_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/01/end...02/00#diff-5035738cdeb01cccf16440bdf06d294a). [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/01/01/demo/src/test/java/com/example/demo/DemoApplicationTests.java).
- Na configuração atual do projeto não é possível usar o _SpringBootTest_.
## Unit Test qualquer Classe
1. Na package _com.example.demo.config_ crie a classe _MapperConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/config/MapperConfigTest.java).
2. Na package _com.example.demo.config_ crie a classe _SwaggerConfigTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/config/SwaggerConfigTest.java).
3. Na package _com.example.demo.domain.mapper_ crie a classe _SupplierMapperTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/domain/mapper/SupplierMapperTest.java).


## Unit Test  Repository
1. Na package _com.example.demo.repository_ crie a classe _ProductRepositoryTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/repository/ProductRepositoryTest.java).

## Unit Test  Service
1. Na package _com.example.demo.service_ crie a classe _SupplierServiceTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/service/SupplierServiceTest.java).

## Unit Test Controller
1. Na package _com.example.demo.controller_ crie a classe _SupplierControllerTest_ [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/02/00/demo/src/test/java/com/example/demo/controller/SupplierControllerTest.java).


Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/01/end...02/00)

