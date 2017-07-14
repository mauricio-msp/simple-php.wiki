### Instalação

Após a instalação do simple-php em seu ambiente de desenvolvimento, você deverá fazer a seguinte alteração no aquivo __.env__ que se encontra na raiz do projeto.

###### .env 
``` php 
   # CONFIG BASE URL #
    
   BASE_URL = http://127.0.0.1/simple-php/
```

Você irá alterar a base da URL de acordo com as configurações do seu servidor apache.

###### Exemplos
``` php 
   # CONFIG BASE URL #
   
   // Exemplo 1
   BASE_URL = http://127.0.0.1/cadastro_alunos/

   // Exemplo 2
   BASE_URL = http://127.0.0.1:8080/cadastro_alunos/

   // Exemplo 3
   BASE_URL = http://localhost:8080/cadastro_alunos/

   // Exemplo 4
   BASE_URL = http://localhost/cadastro_alunos/
```

Configurar sua URL base de acordo com alguns dos exemplos acima. Por exemplo, o simple-php se encontra no servidor apache WAMP, logo a configuração da URL base esta igual ao exemplo 1, pois essa é a configuração padrão do WAMP.
