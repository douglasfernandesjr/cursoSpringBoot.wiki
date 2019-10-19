# Configurando o Swagger!

O Swagger é um interface padrão para API, pode ser usado como documentação e ferramentas. 



Começamos este passo na branch [00/02](https://github.com/douglasfernandesjr/cursoSpringBoot/tree/00/02).

## Adicionar as dependências.

Vamos adicionar ele no projeto,

### Adicionar no Maven:
Vamos editar o arquivo pom.xml, para adicionar duas novas dependências
```
	    <dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger2</artifactId>
			<version>2.9.2</version>
		</dependency>

		<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger-ui</artifactId>
			<version>2.9.2</version>
		</dependency>
```

### Adicionar no Gradle:
Vamos editar o arquivo build.gradle, para adicionar duas novas dependências
```
	compile 'io.springfox:springfox-swagger2:2.9.2'
	compile 'io.springfox:springfox-swagger-ui:2.9.2'
```

## Configurando.
1. Vamos editar o _application.properties_, que está no caminho _demo/src/main/resources/_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/02...00/03#diff-2f9378c536c21abf90c8d22c548157c3). [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/00/03/demo/src/main/resources/application.properties)
- A proposta é demonstrar como conseguimos obter dados no properties.
2. Crie a package: _com.example.demo.config.
3. Dentro da package _com.example.demo.config_, criem uma nova classe _SwaggerConfig_. [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/00/03/demo/src/main/java/com/example/demo/config/SwaggerConfig.java).
- _SwaggerConfig_ é a configuração responsável pelo Swagger.
4. Execute o projeto, e acesse [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/02...00/03)

## Adicionando mais Detalhes

No swagger é possível melhorar a documentação, usando as anotações em nosso controller. Neste projeto na configuração retiramos as configurações padrões através do _.useDefaultResponseMessages(false) //_. Assim podemos exibir somente o que é necessário.

Para mais informações sobre formas de documentação veja a [Documentação do Swagger](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations)

1.  Edite a Classe  _ValueController_. [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/03...00/04#diff-ac8f6b9a3a26c44f0e34c56d89420cac).  [Arquivo final](https://github.com/douglasfernandesjr/cursoSpringBoot/blob/00/04/demo/src/main/java/com/example/demo/controller/ValueController.java).

Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/cursoSpringBoot/compare/00/03...00/04)

Siga para o próximo tópico: [Preparar API](https://github.com/douglasfernandesjr/cursoSpringBoot/wiki/preparar)
