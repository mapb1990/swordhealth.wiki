# Introdução

A solução proposta foi construída com recurso à framework [Laravel](https://laravel.com/).

# Base de Dados

A base de dados é construída e populada através de [migrações](https://github.com/mapb1990/swordhealth/tree/master/database/migrations) e [seeders](https://github.com/mapb1990/swordhealth/tree/master/database/seeds).

## Diagrama EER
 
![eer](https://raw.githubusercontent.com/mapb1990/swordhealth/master/images/eer.png)

**Notas:**

* O campo `users:role` define se um utilizador é um `administrador` ou um `profissional`. É a partir deste campo que são definidas as permissões de cada tipo de utilizador. Por ser um sistema pequeno as **abilities** foram definidas no [AuthServiceProvider](https://github.com/mapb1990/swordhealth/blob/master/app/Providers/AuthServiceProvider.php).
* Os tipos dos campos da tabela `patients` são quase todos do tipo `text` devido à encriptação dos mesmos. Esta é feito no modelo (`gets/sets`).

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