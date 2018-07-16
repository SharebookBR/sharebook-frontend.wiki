# DEPLOY MANUAL AMBIENTE DEV ( BACK + FRONT )      


## 1 - PUBLICAR BACKEND EM PASTA LOCAL

C:/_sharebook-dist/publish


## 2 - COLOCAR O web.config EM MODO DEVELOPMENT.
Substituir a tag "aspNetCore":

```xml
	<aspNetCore processPath="dotnet" arguments=".\ShareBook.Api.dll" stdoutLogEnabled="true" stdoutLogFile=".\logs\stdout" >
		<environmentVariables>
			<environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
      </environmentVariables>
	</aspNetCore>
```

## 3 - BUILD FRONTEND EM PASTA LOCAL

```bash
npm run build-dev

#depois peque o conteudo dentro da pasta "dist\angular" e copie para
C:\_sharebook-dist\deploy\wwwroot
```
	

## 4 - ZIPAR A PASTA "publish"


## 5 - ENTRAR NO SMARTERASP
- www.smarterasp.net
- peça a senha pro Raffa lá no Slack


## 6 - SUBIR E DESCOMPACTAR O ZIP USANDO O GERENCIADOR ONLINE.
- pasta: sharebookdev


## 7 - FAÇA UMA VERIFICAÇÃO SE AS ROTAS ESTÃO FUNCIONANDO.

- swagger, api e spa.
- cuidado com o cache do chome. Pode te enganar.

- http://dev.sharebook.com.br/swagger
- http://dev.sharebook.com.br/swagger/v1/swagger.json

- http://dev.sharebook.com.br/api/Book/FreightOptions

- http://dev.sharebook.com.br/
- http://dev.sharebook.com.br/quem-somos


## 8 - FAÇA UM TESTE LOCAL COM TUDO INTEGRADO ( OPCIONAL )

```bash
cd C:\_sharebook-dist\deploy
set ASPNETCORE_ENVIRONMENT=Development
dotnet ShareBook.Api.dll
```


	