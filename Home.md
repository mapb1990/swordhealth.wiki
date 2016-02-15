# Introdução

A solução proposta foi construída com recurso à framework [Laravel](https://laravel.com/).

# Base de Dados

A base de dados é construída e populada através de [migrações](https://github.com/mapb1990/swordhealth/tree/master/database/migrations) e [seeders](https://github.com/mapb1990/swordhealth/tree/master/database/seeds).

## Diagrama EER
 
![eer](https://raw.githubusercontent.com/mapb1990/swordhealth/master/images/eer.png)

**Notas:**

* O campo `users:role` define se um utilizador é um `administrador` ou um `profissional`. É a partir deste campo que são definidas as permissões de cada tipo de utilizador. Por ser um sistema pequeno as **abilities** foram definidas no [AuthServiceProvider](https://github.com/mapb1990/swordhealth/blob/master/app/Providers/AuthServiceProvider.php).
* Os tipos dos campos da tabela `patients` são quase todos do tipo `text` devido à encriptação dos mesmos. Esta é feito no modelo (`gets/sets`).

## Utilizadores de teste

Foram criados os seguintes utilizadores para testes:

```
**Username:** admin@gmail.com
**Password:** 123456
**Role:** admin
```

```
**Username:** prof@gmail.com
**Password:** 123456
**Role:** professional
```

# [Comandos](https://github.com/mapb1990/swordhealth/tree/master/app/Console/Commands)

Foram criados 3 comandos de suporte à instalação:

* `app:install` - Install application
* `app:refresh` - Refresh the application installation
* `app:seed` - Populate the database

**Nota:** o commando `app:seed`é automaticamente executado pelos outros dois.

Foi também criado o comando `notify:rehabilitations` que é automaticamente executado 2 vezes por dia pelo [Task Scheduling](https://laravel.com/docs/5.2/scheduling) da framework.

# API

```
+--------+-----------+--------------------------------------------------------------+--------------------------------------+------------------------------------------------------------------+------------+
| Domain | Method    | URI                                                          | Name                                 | Action                                                           | Middleware |
+--------+-----------+--------------------------------------------------------------+--------------------------------------+------------------------------------------------------------------+------------+
|        | POST      | api/v1/clinics                                               | api.v1.clinics.store                 | App\Http\Controllers\Api\v1\ClinicController@store               | api        |
|        | GET|HEAD  | api/v1/clinics                                               | api.v1.clinics.index                 | App\Http\Controllers\Api\v1\ClinicController@index               | api        |
|        | GET|HEAD  | api/v1/clinics/{clinics}                                     | api.v1.clinics.show                  | App\Http\Controllers\Api\v1\ClinicController@show                | api        |
|        | PUT|PATCH | api/v1/clinics/{clinics}                                     | api.v1.clinics.update                | App\Http\Controllers\Api\v1\ClinicController@update              | api        |
|        | GET|HEAD  | api/v1/clinics/{clinics}/patients                            | api.v1.clinics.patients.index        | App\Http\Controllers\Api\v1\ClinicPatientController@index        | api        |
|        | POST      | api/v1/clinics/{clinics}/patients                            | api.v1.clinics.patients.store        | App\Http\Controllers\Api\v1\ClinicPatientController@store        | api        |
|        | GET|HEAD  | api/v1/clinics/{clinics}/patients/{patients}                 | api.v1.clinics.patients.show         | App\Http\Controllers\Api\v1\ClinicPatientController@show         | api        |
|        | PUT|PATCH | api/v1/clinics/{clinics}/patients/{patients}                 | api.v1.clinics.patients.update       | App\Http\Controllers\Api\v1\ClinicPatientController@update       | api        |
|        | POST      | api/v1/clinics/{clinics}/patients/{patients}/rehabilitations | api.v1.rehabilitation.store          | App\Http\Controllers\Api\v1\RehabilitationController@store       | api        |
|        | PUT       | api/v1/clinics/{clinics}/patients/{patients}/status          | api.v1.clinics.patients.status       | App\Http\Controllers\Api\v1\ClinicPatientController@status       | api        |
|        | POST      | api/v1/clinics/{clinics}/professionals                       | api.v1.clinics.professionals.store   | App\Http\Controllers\Api\v1\ClinicProfessionalController@store   | api        |
|        | GET|HEAD  | api/v1/clinics/{clinics}/professionals                       | api.v1.clinics.professionals.index   | App\Http\Controllers\Api\v1\ClinicProfessionalController@index   | api        |
|        | GET|HEAD  | api/v1/clinics/{clinics}/professionals/{professionals}       | api.v1.clinics.professionals.show    | App\Http\Controllers\Api\v1\ClinicProfessionalController@show    | api        |
|        | DELETE    | api/v1/clinics/{clinics}/professionals/{professionals}       | api.v1.clinics.professionals.destroy | App\Http\Controllers\Api\v1\ClinicProfessionalController@destroy | api        |
|        | POST      | api/v1/password/reset                                        |                                      | App\Http\Controllers\Api\v1\PasswordController@reset             | api        |
+--------+-----------+--------------------------------------------------------------+--------------------------------------+------------------------------------------------------------------+------------+
```

**Notas:**

* A API funciona à base de recursos e sub-recursos.
* Cada recurso tem o seu próprio [controllador](https://github.com/mapb1990/swordhealth/tree/master/app/Http/Controllers/Api/v1).
* É necessário estar autenticado para aceder à API.
* As colecções são construídas por [transformers](https://github.com/mapb1990/swordhealth/tree/master/app/Transformers) onde para além dos atributos de cada entidade são adicionados campos de hypermedia.
* As colecções são paginadas.
* Foram utilizados os códigos HTTP nas respostas da API (200, 201, 403, 404, ...). 
* [PostMan API Collection](https://github.com/mapb1990/swordhealth/blob/master/api.json) para testes

## Exemplos

### GET api/v1/clinics

```javascript
{
    "data": [
        {
            "id": 1,
            "name": "Clínica do Porto",
            "created_at": "2016-02-15 20:27:33",
            "updated_at": "2016-02-15 20:27:33",
            "links": [
                {
                    "rel": "self",
                    "uri": "clinics/1"
                },
                {
                    "rel": "professionals",
                    "uri": "clinics/1/professionals/"
                },
                {
                    "rel": "patients",
                    "uri": "clinics/1/patients/"
                }
            ]
        },
        {
            "id": 2,
            "name": "Ariana Pinheiro Lda",
            "created_at": "2016-02-15 20:27:36",
            "updated_at": "2016-02-15 20:27:36",
            "links": [
                {
                    "rel": "self",
                    "uri": "clinics/2"
                },
                {
                    "rel": "professionals",
                    "uri": "clinics/2/professionals/"
                },
                {
                    "rel": "patients",
                    "uri": "clinics/2/patients/"
                }
            ]
        },
        // ...
    ],
    "meta": {
        "pagination": {
            "total": 100,
            "count": 20,
            "per_page": 20,
            "current_page": 1,
            "total_pages": 5,
            "links": {
                "next": "http://localhost:8000/api/v1/clinics?page=2"
            }
        }
    }
}
```

### GET api/v1/clinics/1/patients

```javascript
{
    "data": {
        "id": 4,
        "name": "Bruna Anna Mendes Faria Amaral",
        "birthday": "1987-03-08",
        "email": "Ines47@yahoo.com",
        "clinic_id": 1,
        "activated": true,
        "created_at": "2016-02-15 20:27:36",
        "updated_at": "2016-02-15 20:27:36",
        "rehabilitations": {
            "data": [
                {
                    "id": 12,
                    "name": "Vero commodi.",
                    "professional": {
                        "id": 1,
                        "name": "Dr. João Moura"
                    },
                    "started_at": "2016-02-15 20:28:33",
                    "ended_at": "2016-02-24 22:49:40",
                    "created_at": "2016-02-15 20:27:37",
                    "updated_at": "2016-02-15 20:28:33",
                    "links": [
                        {
                            "rel": "patients",
                            "uri": "clinics/1/patients/4"
                        },
                        {
                            "rel": "professionals",
                            "uri": "clinics/1/professionals/1"
                        }
                    ]
                },
                {
                    "id": 13,
                    "name": "Quo debitis ex.",
                    "professional": {
                        "id": 1,
                        "name": "Dr. João Moura"
                    },
                    "started_at": "2016-02-18 00:40:17",
                    "ended_at": "2016-03-15 20:10:29",
                    "created_at": "2016-02-15 20:27:37",
                    "updated_at": "2016-02-15 20:27:37",
                    "links": [
                        {
                            "rel": "patients",
                            "uri": "clinics/1/patients/4"
                        },
                        {
                            "rel": "professionals",
                            "uri": "clinics/1/professionals/1"
                        }
                    ]
                }
            ]
        },
        "links": [
            {
                "rel": "self",
                "uri": "clinics/1/patients/4/"
            },
            {
                "rel": "clinics",
                "uri": "clinics/1/"
            }
        ]
    }
}
```

### GET api/v1/clinics/1/professional/2

```javascript
{
    "data": {
        "id": 1,
        "name": "Dr. João Moura",
        "email": "prof@gmail.com",
        "specialty": {
            "id": 7,
            "name": "Cirurgia Geral"
        },
        "created_at": "2016-02-15 20:27:33",
        "updated_at": "2016-02-15 20:27:33",
        "links": [
            {
                "rel": "self",
                "uri": "clinics/1/professionals/1"
            },
            {
                "rel": "clinics",
                "uri": "clinics/1"
            },
            {
                "rel": "specialty",
                "uri": "specialties/7"
            },
            {
                "rel": "user",
                "uri": "users/2"
            }
        ]
    }
}
```

# Eventos

Foi criado o evento [ProfessionalCreated](https://github.com/mapb1990/swordhealth/blob/master/app/Events/ProfessionalCreated.php) que é lançado após a criação de um novo profissional. Foi também criado o listener [ProfessionalEventListener](https://github.com/mapb1990/swordhealth/blob/master/app/Listeners/ProfessionalEventListener.php) que é executado após o lançamento do anterior evento e que responsável pelo envio do token po email para a mudança de password do profissional.

# Configurações

As configurações da app são colocadas nas variáveis ambiente do SO ou no ficheito .env na raiz do projecto.

## Exemplo

```
APP_ENV=local
APP_DEBUG=true
APP_KEY=peJMFWfst7oJdX6UL1G79uy1d7VutCZV

DB_HOST=127.0.0.1
DB_DATABASE=sword
DB_USERNAME=root
DB_PASSWORD=mysql

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_DRIVER=sync

MAIL_DRIVER=log
MAIL_HOST=mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

**Nota:** Com o driver **log** para os email, estes são escritos num [ficheiro](https://github.com/mapb1990/swordhealth/tree/master/storage/logs) em vez de serem enviados. Útil para desenvolvimento.

# Melhorias

1. Criação de repositórios de dados (repository pattern)
2. Criação de validadores específicos (services)
3. Criação de contratos (interfaces) para cada entidade
4. Criação de serviços (facades) que encapsulava o acesso aos repositórios e validadores.

Desta forma não se acedia diretamente ao ORM para a obtenção dos dados e facilitava um futura possível migração/extensão do sistema.
