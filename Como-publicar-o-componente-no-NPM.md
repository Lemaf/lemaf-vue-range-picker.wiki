## Acessar o npm

Primeiramente é necessário ter uma conta registrada no `npm`. Caso não tenha, crie uma usando o comando `npm adduser`. Após o registro, faça login utilizando o comando `npm login`. Certifique-se que está logado com o comando `npm whoami`.

## Build do componente

No arquivo `package.json` ajuste o atributo `version` com a versão correta do componente. Execute o comando `npm run build-bundle` para fazer o build do compomente.

## Publicar

Para publicar o componente, execute o comando `npm publish --access public --scope lemaf`