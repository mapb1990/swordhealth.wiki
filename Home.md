# Introdução

A solução proposta foi construída com recurso à framework [Laravel](https://laravel.com/).

# Base de Dados

A base de dados é construída e populada através de [migrações](https://github.com/mapb1990/swordhealth/tree/master/database/migrations) e [seeders](https://github.com/mapb1990/swordhealth/tree/master/database/seeds).

## Diagrama EER
 
![eer](https://raw.githubusercontent.com/mapb1990/swordhealth/master/images/eer.png)

# Comandos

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