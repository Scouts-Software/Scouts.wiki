# Inscription
Es la parte de la página donde se trabaja con todos los afiliados, el único usuario que puede trabajar con esta parte el es Administrador.

## Base de Datos:
- Sections:
 - name
- Stages:
 - name
- Affiliate:
 - name
 - dni
 - birthday
 - gender
 - phone
 - adress
 - email
- Scout:
 - tutor
 - section
 - stage
 - picture
 - account
- Adult:
 - formation

## Signals
- sender : Scout
- name : create_personal_account
- does : Crea una PersonalAccount cuando se crea un nuevo afiliado